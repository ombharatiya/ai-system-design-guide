# Serving Infrastructure

Deploying LLMs at scale requires an infrastructure layer that handles load balancing, model parallelism, and multi-tenant isolation. The focus has shifted from "serving a model" to "orchestrating an inference fleet": KV-aware routing, separate prefill and decode pools, and in the premium tier, different chips for different phases.

## Table of Contents

- [The Inference Gateway](#the-inference-gateway)
- [Model Parallelism (Tensor, Pipeline, Expert, Context)](#model-parallelism)
- [Multi-GPU Orchestration](#multi-gpu-orchestration)
- [Streaming and Long-Lived Connections](#streaming-and-long-lived-connections)
- [Inference Engines (December 2026)](#inference-engines-december-2026)
- [Interview Questions](#interview-questions)
- [References](#references)

---

## The Inference Gateway

The gateway is the "Traffic Controller" for your AI workload.

| Component | Responsibility |
|-----------|---------------------------|
| **Auth & Rate Limiting** | Token-based quotas and tenant isolation. |
| **Model Router** | Directing requests to specific model versions (Canary/A-B). |
| **KV-Aware Router** | Sending a request to the replica that already holds its prefix in cache, weighted by load and predicted latency. This replaced plain sticky sessions: Kubernetes Gateway API Inference Extension (GAIE) plus the llm-d Endpoint Picker, or NVIDIA Dynamo's router. Google reports under 1% routing overhead for multi-cluster GKE Inference Gateway. |
| **Admission & Failover** | Rejecting over-context or over-capacity requests before a stream opens, and failing over to another backend if no token arrives in time (Envoy AI Gateway v1.1's `streamIdleTimeout`). |
| **Output Filter** | Real-time safety and PII scrubbing on streaming responses. |

The gateway also concentrates every provider credential you own, which makes it a prime target. In 2026 LiteLLM alone had an unauthenticated RCE (CVE-2026-37004, CVSS 9.8), an authenticated `api_base` redirect that sent the operator's stored provider keys to an attacker host (CVE-2026-84377), an unauthenticated file read that leaks the master key on Enterprise-licensed proxies (CVE-2026-145672, CVSS 10.0), a readable SSRF open to any key holder through `/v1beta/agents` (GHSA-mr5r-2ffj-28wp, December 5), and on October 21 a poisoned 1.107.0 release published with stolen CI credentials, whose images carried a valid signature from LiteLLM's old cosign key, so a green `cosign verify` proved nothing. The floor is now 1.113.5 (see [Operational Posture](#operational-posture)). Pin and patch the gateway like any internet-facing service, and allowlist routing parameters instead of accepting them from clients. Failover has to cross vendors when you call hosted APIs, because a vendor outage takes down its API, chat app, and coding agent together: OpenAI's September 29, 2026 incident ran about 5 hours 20 minutes across all three, and Anthropic's status page logged at least 12 major or critical incidents between August 16 and September 29. Gateway design is covered in depth in the [AI gateways chapter](../11-infrastructure-and-mlops/03-ai-gateways-and-model-routing.md).

---

## Model Parallelism

For models that don't fit on a single GPU (e.g., Llama 3.1 405B needs about 810 GB for BF16 weights alone, before any KV cache), we must split them.

### 1. Tensor Parallelism (TP)
Splits individual layers/tensors across multiple GPUs.
- **Latency**: Low (Fastest).
- **Communication**: High (Requires NVLink).
- **Standard**: Used for 90% of production serving within a single node (8x GPUs) or a single NVLink domain (up to 72 GPUs on an NVL72 rack).

### 2. Pipeline Parallelism (PP)
Splits different layers (e.g., layers 1-40 on GPU 1, 41-80 on GPU 2).
- **Latency**: High on GPUs (Micro-batching overhead).
- **Efficiency**: Lower util (Bubble time).
- **Standard**: Used for massive models spanning multiple nodes. The exception proves the rule: wafer-scale systems pipeline at layer boundaries because only activations cross between wafers; OpenAI previewed GPT-5.6 Sol Ultrafast this way across multiple Cerebras CS-3 systems at up to 750 output tok/s.

### 3. Expert Parallelism (EP)
Spreads the experts of an MoE model across GPUs and routes each token's hidden state to the GPUs holding its selected experts with an all-to-all exchange (DeepEP is the common kernel library). EP plus data-parallel attention is the standard layout for DeepSeek, Kimi, and Qwen-class MoE models.

### 4. Context Parallelism (CP)
Splits a long sequence across GPUs. Decode context parallelism (DCP) shards the KV cache of very long contexts; SGLang runs it on its default Blackwell MLA backend and has verified DSpark speculation under disaggregated serving with DCP up to 256K input on 8x B300.

### 5. Attention-FFN Disaggregation (experimental)
Runs attention (which owns the KV cache) and the FFN or expert layers as separately scaled services. vLLM has an experimental plugin for MoE on NVIDIA GPUs and Ascend NPUs, and NVIDIA lists it as one Vera Rubin plus Groq 3 LPX serving mode.

---

## Multi-GPU Orchestration

Kubernetes is the default substrate, with LLM-specific layers on top: **KubeRay** for Ray-based serving (Ray 2.61.0, December 5, 2026, turns on token authentication by default, so dashboards, job clients and Prometheus scrapers fail on upgrade until they carry the token; KubeRay 1.8.0 and later turns it off again unless you set `authOptions: {mode: token}`, and on 1.7.x and earlier the head does not start without it), **LeaderWorkerSet** for multi-node replicas, **llm-d** for KV-aware routing and autoscaling on the Gateway API Inference Extension, and **NVIDIA Dynamo** as an orchestration layer above vLLM, SGLang, and TensorRT-LLM.

- **Heterogeneous Clusters**: Mixing H100s for frontier models and L4s for small models in the same cluster. Mixed vendors in one pool are now benchmarked too: Cisco's MLPerf Inference v6.1 submission ran 8 H200 plus 8 MI350X as one inference pool.
- **Autoscaling**: Scaling based on **KV Cache utilization** and queue depth rather than CPU or standard memory usage. Dynamo's Kubernetes planner can also clamp scaling to a total GPU power limit.
- **Cold Start**: Model load time dominates scale-out. vLLM v0.30.0's **Fast Start** (`--load-format ipc_cache`) keeps a per-GPU daemon holding already-quantized, tensor-parallel-sharded weights and maps them into a restarted engine over CUDA IPC. SGLang's overlapped checkpoint staging (`--startup-weight-load-mode overlap`) started Qwen3-32B on an H100 2.38x faster (35.6 s versus 84.8 s).
- **Plan by simulation**: SGLang's CPU-only Simulator runs the real scheduler and cache with a latency model and predicts TTFT within about 6% (up to 10% on 32K to 128K traces); Dynamo's AISimulate (formerly AIConfigurator) does configuration search. Simulate before you buy or rent GPUs.

---

## Streaming and Long-Lived Connections

LLMs are almost always served via **Server-Sent Events (SSE)** or **WebSockets**.

**Infrastructure challenge**: Standard load balancers (Layer 4) struggle with long-lived AI connections.
- **The Fix**: Use **Layer 7 Load Balancers** (Envoy/Istio) that understand the "End of Sequence" token and can re-balance traffic *between* user turns rather than just at the connection level.
- **Fail before the first token, not after.** Envoy AI Gateway v1.1 can fail over to the next backend if no token arrives within `streamIdleTimeout`; once tokens have streamed, a backend failure surfaces as a 504 rather than a silently duplicated answer. Dynamo's frontend likewise rejects over-context requests before the stream opens and returns 503 on overload. Retries after the first token belong in the client or agent loop, with idempotent tool calls.

---

<a id="inference-engines-november-2026"></a>

## Inference Engines (December 2026)

The engine choice is no longer a question of "which one is fastest." Each leading engine has won a workload category, and an orchestration layer (Dynamo or llm-d) now sits above the engines in large fleets. The right answer is engine-per-workload, pinned to a patched version.

| Component | Current (as of December 16, 2026) | What changed that matters |
|-----------|----------------------------------|---------------------------|
| **vLLM** | v0.35.0 (Dec 8) | 0.35 (breaking): default wheels and images on CUDA 13.2.1, images on Python 3.14, ROCm 10.1; `lm-format-enforcer` backend, Mamba1, DBRX and `--disable-cascade-attn` removed; new `/health_generate` readiness endpoint that exercises generation; legacy `api_server`, `run_batch` and `grpc_server` deprecated for removal in 0.37. 0.34 (Nov 16, breaking): KV cache sized from free memory after warmup with `gpu_memory_utilization` defaulting to 1.0, default `--block-size` 64 instead of 16 ([why it matters](05-paged-attention.md#kv-cache-sharing-copy-on-write)), Model Runner V1 removed, ROCm 7.2 images no longer published, `huggingface_hub` 2.0 required. Still in force from 0.32 and 0.33: no default CORS origins, `max_tokens` as an upper bound rather than a reservation, and decision routes (`/v1/systemone`, `/v1/decisions`) on by default |
| **SGLang** | v1.0.0 (Dec 4) | Still unpatched for both October criticals (see below). Admin routes (weight updates, LoRA load, profiling, pause) return 403 unless the server starts with `--admin-api-key`, and `--api-key` alone no longer unlocks them. Settings that 0.5 silently ignored now fail at startup or per request. Breaking: 0.5's deprecated flags are gone (`--dp-size N --enable-dp-attention` becomes `--attn-dp-size N`), and `sgl-model-gateway` is replaced by `sgl-router` 0.1.0, which does not yet cover every old gateway feature. Rust frontend is experimental and off |
| **TensorRT-LLM** | v1.3.0 stable (Nov 20); v1.4.0rc7 (Dec 15) | First stable release since v1.2.1 in April: preview support for Rubin, NVFP4 KV cache, disk cache, KV Cache Manager V2 by default for most families, Anthropic Messages API. 1.4.0rc7 adds `/v1/systemone` and `/v1/decisions` but lists a known issue where the default cache manager can crash under chunked prefill, so keep production on 1.3.0 |
| **NVIDIA Dynamo** | v1.7.1 (Dec 4) | 1.7.0 (Nov 24) added a Global Router (one frontend, many pools, session affinity) and deadline-ordered queues. With the Dynamo Sidecar beside an unmodified engine, the frontend moves in-flight requests to another worker when an engine dies. Bundled engines are vLLM 0.33.0, SGLang 0.5.23 and TensorRT-LLM 1.4.0rc2, so the first two sit below the floors under [Operational Posture](#operational-posture) |
| **llm-d / GAIE** | llm-d v1.1.0 (Dec 7); GAIE v1.6.2 (Sep 17) | 1.1.0 is a security release (Batch Gateway had no authentication of its own) and adds per-flow queue bounds with `Retry-After`, autoscaling of prefill on uncached concurrency, and experimental multi-cluster routing. From 1.0: priority- and fairness-aware flow control, router HA, and `DisaggregatedSet`, which needs LeaderWorkerSet v0.11.1 or newer |

### vLLM: The Default Open Engine

[vLLM](https://docs.vllm.ai/) remains the default open engine when the workload is "Llama / Mistral / Qwen / DeepSeek under continuous batching": broadest model coverage, easiest to operate, and the fastest same-week security patches. It also has the largest attack surface. Between December 8 and 11, 2026 alone it published 47 advisories, 37 of which name 0.35.0 as the first fix; all were rated medium or low, and most let one request exhaust memory or crash the engine. The ones from this year that teach something:

- **CVE-2026-90553** (high, fixed in 0.28.0): a model processor loader executed a malicious repo's code even with `trust_remote_code=False`.
- **CVE-2026-93592** (high, fixed in 0.28.0): one unauthenticated request with a negative token ID to `/v1/embeddings` or `/pooling` poisons the CUDA context and kills the engine for every client until restart.
- **GHSA-935w-9g4m-p28p** (low, fixed in 0.30.0): a code path dropped the per-tenant `cache_salt`, reopening a cross-tenant prefix-cache timing oracle.
- **GHSA-4xqp-c3mv-qff7** (moderate, fixed in 0.31.0): one request with a null `max_tokens` and an oversized `min_tokens` killed the engine's input thread. `/health` kept returning 200 while every generation request hung, and nothing restarted it.
- **CVE-2026-115915** (high, CVSS 8.1, fixed in 0.32.0): the image loader let Pillow pick the decoder by sniffing bytes, ignoring the declared MIME type, so an EPS file labeled PNG reached Ghostscript. On a host with a vulnerable Ghostscript build that is command execution.
- **GHSA-qrj2-j723-m6w8** (moderate, fixed in 0.33.0): a crafted repository's `speculators_config` could point vLLM at any local directory and expose its tokenizer vocabulary. It only bites when you serve repositories you do not control, which is exactly what a shared fine-tuning or model-hosting platform does.
- **GHSA-gjxg-fg82-xghr** (CVSS 6.5, fixed in 0.35.0): a `--root-path` that is a partial prefix of a guarded route, such as `/v`, skipped the `--api-key` check entirely. Authentication at the gateway would have covered it.
- **GHSA-mcj5-2fwq-8jq4** (CVSS 5.3, fixed in 0.35.0): a 32-bit offset overflow in CUDA kernels could read or write another user's activations in the same batch once batch tokens times hidden size reached 2^32, about 524,000 tokens at a hidden size of 8,192. Requests that share a batch are only as isolated as the kernels underneath them.

**Baseline: vLLM 0.35.0 for any endpoint untrusted clients can reach.** Read the breaking defaults first. Hosts stuck on 0.32 or 0.33 need a gateway that caps media, stop strings and list sizes. Two things 0.35.0 does not fix for you. It still depends on **orjson**, which has critical vulnerabilities and no fixed upstream release (see [Patching the AI Stack](../12-security-and-access/03-patching-and-secure-defaults.md)). And "NVIDIA driver 580 or newer" satisfies CUDA 13, not security: CVE-2026-65152 (CVSS 8.8, December 7, 2026) lets an unprivileged local user with GPU access modify read-only memory shared with the host, and the data center driver floors are 580.196.11, 595.112.13 and 620.70.10. Shared-GPU container platforms are the exposed case.

The lessons generalize: a GPU engine is a shared-fate domain, so validate inputs before they reach the device, allowlist media formats instead of trusting a decoder's autodetection, salt the prefix cache on every path, authenticate in front of the engine, only load models from repos you trust, and health-check by generating, because a liveness endpoint can stay green while the engine serves nothing.

### SGLang: Prefix-Heavy and Structured Workloads

[SGLang](https://github.com/sgl-project/sglang) leads on workloads with heavy prefix reuse and structured output: **RadixAttention** prefix caching, constrained decoding overlapped with the forward pass, and first-class MoE serving (DeepEP v2, W4A8 MXFP4 MoE on Hopper, decode context parallelism on Blackwell). Its radix tree caches sliding-window state at prefix branch points (see [Context Caching](02-kv-cache-and-context-caching.md#context-caching-self-hosted) for the measured gain).

**Security posture**: a 1.0 label did not close the two October criticals. Both were checked in the v1.0.0 source:

- **CVE-2026-111391** (CVSS v4 9.2): `eval()` injection through the unauthenticated `/dumper/configure` debug endpoint, exposed when `DUMPER_SERVER_PORT` is set. `dumper.py` still calls `eval()` on filter strings, and fix PR #45998 was still open on December 16, 2026.
- **CVE-2026-93034** (CVSS 9.8): `pickle.loads` in the ZMQ message decoder, remotely reachable when data-parallel attention runs with a non-loopback `--dist-init-addr`. Setting `SGLANG_USE_PICKLE_IPC=false` does not close it, and `SGLANG_ZMQ_ALLOWED_PEERS` is a no-op until you set it.

Older fixes need correcting too. SGLang's own December advisories say the 0.5.10 fix for **CVE-2026-3060** (encoder disaggregation) was incomplete: code execution stayed possible through 0.5.20 and was closed in 0.5.21, the same release that fixed **CVE-2026-15969** (CVSS 9.8, an unpickler bypass through the tensor weight-update and LoRA-load routes). CVE-2026-3059 was fixed in 0.5.10 as recorded. Four newer denial-of-service CVEs list no fixed version; the one to design for is CVE-2026-149106, where an out-of-vocabulary token ID kills the server.

So no released version is clean, and the defense is configuration, not an upgrade. When an advisory lists no patched version, read the code rather than trusting a version bump. Run 1.0.0, set `--admin-api-key` and `SGLANG_ZMQ_ALLOWED_PEERS`, leave `DUMPER_SERVER_PORT` unset, keep `--dist-init-addr` and every internal ZMQ or RPC socket on loopback or a pod-private network enforced by network policy, reject out-of-range token IDs at the gateway, and do not enable custom logit processors for untrusted callers. SGLang 1.0.0 also still depends on orjson.

### TensorRT-LLM: Peak NVIDIA Throughput

[TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM) remains the throughput leader on pure NVIDIA hardware for hand-tuned models, with custom FP4/FP8 kernels on Blackwell often ahead of open engines and tight integration with Triton and NIM. The old operational objection, a multi-hour engine build for every model, no longer applies: since 1.0 the PyTorch backend is the default and models load like any other engine's. The remaining costs are **NVIDIA lock-in** and **slow stable releases** (seven months passed between v1.2.1 in April and v1.3.0 in November 2026, with the fixes arriving in release candidates). If you front it with Triton Inference Server, run 26.05 or later, which fixes two unauthenticated denial-of-service bugs. If you are committed to NVIDIA and have one or two flagship models that need every token per second, it pays; otherwise vLLM or SGLang is the more flexible fit.

### Orchestration Above the Engine: Dynamo and llm-d

At fleet scale the decisions that move cost (which replica gets a request, when to disaggregate, how to scale) live above the engine. **NVIDIA Dynamo** routes on KV-cache overlap with pluggable scorer and picker policies and hard or soft session affinity, indexes cache events from SGLang HiCache and vLLM disk tiers, sends short requests straight to decode, and supports TLS/mTLS on its transports. **llm-d** plays the same role in the Kubernetes Gateway API world, with load shedding, router HA and the `DisaggregatedSet` API. Both move fast; pin versions and read the deprecations (Dynamo's KVBM, GAIE's removed alpha APIs).

Two security habits for this layer. Check what the orchestration image bundles: Dynamo 1.7.1 ships vLLM 0.33.0 and SGLang 0.5.23, so a current Dynamo release does not mean a patched engine; its Sidecar lets you run your own engine image instead. And do not rely on the external gateway as the only authentication: before llm-d 1.1.0, anyone who could reach the Batch Gateway API server directly could act on files and batches across tenants (GHSA-7g8c-7633-fqhp, CVSS 9.1). 1.1.0 requires a verified proxy token and tenant identity by default.

A precision caveat from the same ecosystem: Dynamo's refreshed Nemotron 3.5 Lightning recipe measured BF16 80% faster than NVFP4 with Marlin kernels and 12% faster with CuTeDSL. Benchmark precision per model and kernel backend; see the [Quantization Deep Dive](../03-training-and-adaptation/07-quantization-deep-dive.md).

### MoE-Aware Serving (Llama 4 Maverick, DeepSeek V4, Kimi K3)

MoE models broke the assumption that serving cost scales smoothly with batch size. The properties that matter for an MoE serving engine:

- **Expert weight residency**: a 400B-parameter MoE with 17B active per token (Llama 4 Maverick) spends most of its VRAM on experts that a given token does not use. The engine has to be aware of expert-to-token routing and either spread experts with expert parallelism, pin hot experts, or stream cold ones.
- **Expert routing latency**: the router decision happens **per token** and adds a measurable cost. Engines now batch routing decisions across the batch dimension.
- **Non-monotonic batching profile**: adding requests to the batch can *decrease* throughput if it forces a colder set of experts to be active. Optimal batch size depends on the **distribution of routing patterns** in the batch, not just batch count.
- **Phase-specific and tiered parameters**: DeepSeek V4.1-Flash activates about 8B parameters per token in prefill and 16B in decode, and Qwen3.8-Flash-Next adds a 51B-parameter N-gram memory meant to live in host DRAM. Size prefill pools, decode pools, and host memory separately.
- **New models may outrun the stable engine**: on December 16, 2026, vLLM's recipe for Amazon Ergo (1.1T parameters, 55B active) needed a dedicated image, and the one for Qwen4-35B-A3B a 0.36 nightly or a dedicated image. A day-one model can therefore mean running an engine build outside your patch process.
- **Precision per component**: DeepSeek-V4 ships FP4 expert weights with FP8 for most other parameters, so kernel support for mixed-precision MoE decides real throughput.

| Engine | MoE path |
|--------|------------------------|
| vLLM 0.30+ | Expert parallelism; bundled DSpark/MTP speculation with adaptive verification; HiSparse host-resident KV tier for sparse-MLA decode; experimental attention-FFN plugin |
| SGLang 0.5.20+ | DeepEP v2; W4A8 MXFP4 MoE on Hopper (+12% DeepSeek-V4-Flash output throughput); DCP on Blackwell MLA; DSpark under disaggregated serving |
| TensorRT-LLM 1.3.0 | FP4 MLA and an MLA-backed DSpark drafter arrived during the 1.3 and 1.4 release candidates; confirm your model's path in the stable release |

The interview-ready insight: **MoE serving is no longer "vLLM with bigger weights."** It is a different scheduling and memory-placement problem, and the engines have all built dedicated MoE paths.

### Premium Latency Tiers: Cross-Chip Disaggregation

The old shortcut was "for sub-50ms TTFT on a large model, call Cerebras or Groq." The 2026 pattern is **heterogeneous prefill and decode**: compute-dense HBM accelerators for prefill, SRAM or wafer-scale parts for bandwidth-bound decode. With NVIDIA and AWS both offering a version, it is a pattern now, not one vendor's product.

| Pairing | Status | Notes |
|---------|--------|-------|
| NVIDIA Vera Rubin NVL72 plus Groq 3 LPX | LPX in full production since August 24, 2026; Nebius first cloud | 256 LPUs and 128 GB of SRAM per rack. Modes: P/D (Rubin prefill, LPX decode), attention-FFN split, or LPX as a speculative drafter. The Register estimates one LPX rack tops out around batch 12 at 100K-token inputs because of SRAM capacity |
| AWS Trainium3SR | Limited preview since December 1, 2026 | Trainium3 for prefill, a new SRAM-based chip for decode. AWS reports Amazon's Ergo model at up to 2,200 output tok/s against 400+ on Trainium3 alone (vendor-reported; no price for the fast mode) |
| AMD Helios plus Cerebras WSE | Announced; first through Cerebras Cloud in H2 2026 | Helios for prompt and large-context processing, Cerebras for decode; up to 5x tokens/s per watt versus Cerebras alone (AMD/Cerebras modeling) |
| GPUs plus SambaNova RDUs (SambaNova and Intel) | Blueprint (April 8, 2026) | GPUs for prefill, SambaNova RDUs for decode, Intel Xeon 6 CPUs for agentic tool execution |

Three business facts behind the table: NVIDIA's December 2025 deal with Groq is a non-exclusive technology license plus hires (terms undisclosed, reported at about $17-20B), and GroqCloud continues as an independent NVIDIA Cloud Partner deploying LPX and Rubin. SambaNova was not acquired; it announced a $1B first close at an $11B valuation on July 8. AMD completed its purchase of Taalas (announced November 17, 2026) and plans to fold the technology into its accelerator roadmap, with no product or date given.

Speed is also sold as an API tier. OpenAI's Ultrafast costs 3x Standard on GPT-6.2 Sol ($6/$30 per 1M tokens) and GPT-6.2 Astra ($24/$120) through February 28, 2027, then 6x; it stays 6x on GPT-6.1 Sol and GPT-6 Astra and does not exist on GPT-6.3 Astra, so upgrading to the newest model loses the tier. On GPT-6.2 it is US-only. Anthropic's fast mode is 2x on Opus 5.5 ($8/$40) and Fable 5.2 ($16/$80, up to 2.5x output speed). The small batch ceilings above are why those tiers carry a premium. The hidden cost in any self-built cross-chip design is moving KV between pools; budget it per request.

### Decision Framework: Engine per Workload

```mermaid
flowchart TD
    A[Workload type] --> B{Premium latency tier?}
    B -->|Yes| L[Ultrafast or fast-mode API tier, or cross-chip prefill and decode]
    B -->|No| C{Multimodal?}
    C -->|Yes| D[vLLM 0.35 plus]
    C -->|No| E{Long shared prefixes or structured-output heavy?}
    E -->|Yes| F[SGLang 1.0.0, admin key set, debug and ZMQ endpoints locked down]
    E -->|No| G{Large MoE or long context at fleet scale?}
    G -->|Yes| H[vLLM or SGLang under Dynamo or llm-d, disaggregated]
    G -->|No| I{NVIDIA-only, one flagship model, peak throughput?}
    I -->|Yes| J[TensorRT-LLM]
    I -->|No| K[vLLM 0.35 plus]
```

A more explicit mapping for the workloads teams actually deploy:

| Workload | Engine Choice (December 2026) | Why |
|----------|---------------------------|-----|
| Public chatbot (mixed traffic, must be patched fast) | **vLLM 0.35+** | Easiest to operate, best security cadence |
| JSON function-calling backend, agent loops with long shared prefixes | **SGLang 1.0.0** (pinned, admin key set, dumper off, ZMQ peer allowlist set, internal sockets in-pod) | RadixAttention prefix reuse and overlapped constrained decoding |
| Single-model latency-critical (one model, one team) | **TensorRT-LLM** on B300 or Rubin | Peak NVIDIA throughput, no longer an engine-build tax |
| Multimodal (image, audio, video in) | **vLLM 0.35+** | Broadest multimodal model coverage; SGLang is viable on a verified pinned version |
| Reasoning model (long CoT, low concurrency) | **vLLM** or **SGLang** with the publisher's MTP or DSpark drafter | Decode-bound; speculative decoding with adaptive verification is the main lever |
| MoE at fleet scale (DeepSeek V4, Kimi K3, Llama 4 Maverick) | **vLLM** or **SGLang** under **Dynamo** or **llm-d**, disaggregated | Expert parallelism, KV-aware routing, separate prefill and decode pools |
| Premium sub-50ms TTFT and very high tok/s per user | **API speed tier** (Ultrafast, fast mode) or **cross-chip P/D** | GPUs alone cannot reach these per-user speeds on large models at reasonable batch |

### Operational Posture

- **Always be on a patched version.** Inference engines and gateways now have a CVE cadence comparable to web servers. Floors as of December 16, 2026 (patch order, opt-in fixes and transitive dependencies are covered in [Patching the AI Stack and Secure Defaults](../12-security-and-access/03-patching-and-secure-defaults.md)):

| Component | Floor | Reason |
|-----------|-------|--------|
| vLLM | 0.35.0 | 37 of the December advisories name it as the first fix, including the bearer-auth bypass and the cross-request CUDA overflow. Still depends on orjson |
| SGLang | 1.0.0, plus mitigations | CVE-2026-111391 and CVE-2026-93034 (critical) have no fixed release: set `--admin-api-key` and `SGLANG_ZMQ_ALLOWED_PEERS`, leave `DUMPER_SERVER_PORT` unset and keep `--dist-init-addr`, ZMQ and RPC endpoints off any shared network |
| TensorRT-LLM | 1.3.0 | Includes the October fixes for CVE-2026-65119 (CVSS 8.4, local vector: `KvCacheAwareRouter` tokenizer loading can pull in untrusted code) and two SSRF bugs, first patched in 1.3.0rc25 |
| Triton Inference Server | 26.05 | Two unauthenticated remote denial-of-service bugs (CVE-2026-100969, CVE-2026-100965, CVSS 7.5 each) in every release through 26.04 |
| NVIDIA data center driver | 580.196.11, 595.112.13 or 620.70.10 | CVE-2026-65152: an unprivileged local user with GPU access can modify read-only memory shared with the host |
| NVIDIA Dynamo | 1.7.1 with your own engine images | Bundled vLLM 0.33.0 and SGLang 0.5.23 are below their floors |
| llm-d | 1.1.0 | Critical Batch Gateway authentication gap, two high-severity denial-of-service bugs in the endpoint picker |
| Ray (if used) | 2.57.0; 2.61.0 preferred | CVE-2026-126195: `ray.data.read_numpy()` unpickled untrusted files. 2.61.0 turns token auth on by default |
| Ollama (dev or edge) | 0.35.0 | CVE-2026-103663 (CVSS v4 9.4): path traversal in `/api/pull` that can plant a binary that runs as root on restart. Never expose `/api/pull`; mirror the models you serve |
| LiteLLM (if used) | 1.113.5; or LTS 1.108.31 only without SSO or JWT email sign-in | GHSA-mr5r-2ffj-28wp (CVSS 8.8, readable SSRF for any key holder) and an environment-variable leak that can include the master key both affect 1.108.0. The LTS line lacks the fix for CVE-2026-93355 (email fallback can sign in as another user). Never install 1.82.7, 1.82.8 or 1.107.0 (compromised builds; see [Securing the Gateway](../11-infrastructure-and-mlops/03-ai-gateways-and-model-routing.md#securing-the-gateway)); install by hash from a mirror and pull images by digest |

- **Health-check by generating, not by pinging.** A liveness endpoint proves the HTTP server is up, not that the engine produces tokens; in the vLLM advisory fixed in 0.31.0, `/health` returned 200 while every generation hung. vLLM 0.35.0 ships `/health_generate` for this; on other engines, run a synthetic request through the real generation path (a few tokens, a hard timeout) as the readiness probe. Restart on failure, and alert when probe latency drifts.
- **Assume one request can take down every tenant on a replica.** Validate token IDs, media, and sizes at the gateway, run untrusted tenants on separate replicas when the blast radius matters, and alert on engine restarts.
- **Run a canary on a second engine.** Production traffic on vLLM, 1-5% canary on SGLang or TensorRT-LLM, alert on quality or latency divergence. This catches engine-specific bugs and gives you a faster migration path.
- **Treat the engine as part of the deployment manifest.** A model is not "Llama 4 Maverick"; it is "Llama 4 Maverick on vLLM v0.35.0 with this batch config, this kernel backend, and this speculative method on this hardware." Pin all of it, because defaults change between releases: kernel backends and batch budgets, in 0.32 the CORS policy and the meaning of `max_tokens`, in 0.33 the speculative methods on offer and a new default-on route, and in 0.34 the KV block size and how much GPU memory the engine takes.
- **Rebuild images when trust stores change.** On October 18, 2026 eMudhra revoked eight intermediate CAs with weak private keys, and Mozilla and Chrome distrusted the intermediates and moved to drop the emSign ECC Root CA - G3 root. Go 1.27.3 and 1.26.10 distrust the intermediates only in binaries rebuilt with the new toolchain, Python stacks pick up the root removal through certifi 2026.10.18 or later, and RHEL- and UBI-based containers must be rebuilt once base images update (details in [LLM Security](../12-security-and-access/01-llm-security.md#securing-the-ai-stack-itself)). The flip side: an image refresh such as Dynamo 1.6.1 can break TLS to any endpoint that chains only to the removed root, so test outbound TLS after every base-image bump.
- **Benchmark on Pareto curves.** Use throughput-versus-interactivity curves on agentic traffic: SemiAnalysis InferenceX AgentX, or MLPerf Endpoints v1.0, which has reported a curve from a live API endpoint since November 2026. See [Inference Fundamentals](01-inference-fundamentals.md#measure-on-the-pareto-curve-not-at-batch-1).
- **Watch the security advisory feeds**, not just the release notes: [vLLM advisories](https://github.com/vllm-project/vllm/security/advisories), [SGLang advisories](https://github.com/sgl-project/sglang/security/advisories), [TensorRT-LLM CVE list](https://nvd.nist.gov/vuln/search/results?form_type=Basic&search_type=all&query=tensorrt-llm), and [NVIDIA product security](https://github.com/NVIDIA/product-security), where NVIDIA publishes TensorRT-LLM and NeMo bulletins instead of the repository's advisories tab.

---

## Interview Questions

### Q: Why is Tensor Parallelism preferred over Pipeline Parallelism for low-latency serving?

**Strong answer:**
Tensor Parallelism (TP) performs the matrix multiplications of a single layer across multiple GPUs simultaneously. This means the latency of that layer is reduced by the number of GPUs. Pipeline Parallelism (PP), conversely, processes different layers sequentially. While GPU 2 is working on layers 40-80, GPU 1 is idle unless you have a deep pipeline of multiple requests (batching). For a single user's request, PP adds the latency of all GPUs, whereas TP divides the latency across all GPUs. The nuance: TP needs very fast interconnect for its per-layer all-reduces, so across slow links PP wins, and on wafer-scale hardware, where each stage is enormously fast and only activations cross between wafers, pipelining is how the fastest per-user speeds are achieved.

### Q: How do you handle "Noisy Neighbors" in a multi-tenant LLM cluster?

**Strong answer:**
We handle noisy neighbors through **Tiered Iteration-Level Scheduling**. Each tenant is assigned a "share" of the total GPU cycles. In the continuous batching loop, the scheduler ensures that a single tenant doesn't occupy 100% of the KV cache slots. If Tenant A is overwhelming the system, the scheduler will prioritize "Prefill" steps for Tenant B and C, or only process a subset of Tenant A's decode iterations per cycle. This is enforced at the Gateway via token-bucket rate limiting and at the serving engine via specific scheduling policies, plus queue-level admission control (bounded queued requests and tokens) so excess load is rejected early instead of inflating everyone's TTFT.

### Q: A single malformed request crashed a vLLM replica and every tenant on it lost service. What is the design lesson?

**Strong answer:**
A GPU inference engine is a shared-fate domain. In CVE-2026-93592, one unauthenticated request with a negative token ID to the embeddings endpoint tripped a CUDA device-side assertion that poisoned the CUDA context, and no try/except can catch that, so the whole engine died until restart. Patching fixes that bug, but the class keeps coming back: SGLang's CVE-2026-149106, with no fixed version listed as of December 16, 2026, is the same out-of-range token ID. The lesson is architectural. Validate inputs before they reach the device: token IDs in range, media decoded and size-checked in a separate process, request sizes bounded at the gateway. Limit blast radius: separate replicas or pools for untrusted tenants and for endpoints you do not need (disable embeddings or pooling routes if unused). Detect and recover fast: a readiness probe that runs a real generation rather than hitting `/health` (another vLLM bug hung every generation while `/health` kept returning 200), automatic restart, and Fast Start-style weight caching so a restart takes seconds, not minutes. Treat the same class of risk for the prefix cache, which is a cross-tenant side channel unless every path salts it per tenant.

### Q: Design a premium low-latency tier for an agent product that needs very high tokens per second per user.

**Strong answer:**
First I would check whether buying it is enough: OpenAI's Ultrafast tier (3x Standard on GPT-6.2 Sol and Astra through February 28, 2027, then 6x) and Anthropic's fast mode (2x on Opus 5.5 and Fable 5.2) sell exactly this, and for most teams the 2-6x price premium is cheaper than building it. If we self-host, the 2026 pattern is cross-chip disaggregation: HBM GPUs (Vera Rubin) for compute-bound prefill, SRAM or wafer-scale parts (Groq 3 LPX, Cerebras, AWS's Trainium3SR in preview) for bandwidth-bound decode, with a KV-aware router choosing when to disaggregate. The numbers to get right are the KV transfer cost per request between pools (hundreds of KiB per token for dense models, far less for latent or sparse attention), and the batch ceiling of SRAM-limited decode (The Register estimates one LPX rack tops out near batch 12 at 100K-token contexts), which sets cost per user. I would add speculative decoding with the publisher's drafter, route only latency-critical traffic to the tier, price it separately, and keep a GPU-only fallback, because these are new parts with limited cloud availability.

---

## References
- Narayanan et al. "Efficient Large-Scale Language Model Training on GPU Clusters Using Megatron-LM" (2021)
- Shoeybi et al. "Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism" (2019)
- vLLM. [Releases](https://github.com/vllm-project/vllm/releases) and ["Disaggregated serving guide"](https://vllm.ai/blog/2026-09-29-disaggregated-serving-guide) (2026)
- SGLang. [v1.0.0 release](https://github.com/sgl-project/sglang/releases/tag/v1.0.0) and [GHSA-xmq5-469h-5mwf](https://github.com/sgl-project/sglang/security/advisories/GHSA-xmq5-469h-5mwf) (CVE-2026-3060 correction) (2026)
- llm-d. [v1.1.0 release](https://github.com/llm-d/llm-d/releases/tag/v1.1.0) and [GHSA-7g8c-7633-fqhp](https://github.com/llm-d/llm-d/security/advisories/GHSA-7g8c-7633-fqhp) (2026)
- vLLM. [v0.35.0](https://github.com/vllm-project/vllm/releases/tag/v0.35.0) and [v0.34.0](https://github.com/vllm-project/vllm/releases/tag/v0.34.0) release notes (2026)
- vLLM. [GHSA-4xqp-c3mv-qff7](https://github.com/vllm-project/vllm/security/advisories/GHSA-4xqp-c3mv-qff7) (engine hang behind a healthy `/health`) and [GHSA-h3rc-j82p-2c3h](https://github.com/vllm-project/vllm/security/advisories/GHSA-h3rc-j82p-2c3h) (CVE-2026-115915)
- NVIDIA. [Dynamo v1.7.1](https://github.com/ai-dynamo/dynamo/releases/tag/v1.7.1), [TensorRT-LLM v1.3.0](https://github.com/NVIDIA/TensorRT-LLM/releases/tag/v1.3.0), [GPU driver bulletin](https://github.com/NVIDIA/product-security/blob/main/2026/5950/5950.md) (December 2026), [TensorRT-LLM security bulletin](https://raw.githubusercontent.com/NVIDIA/product-security/main/2026/5883/5883.md) (October 27, 2026) and ["Groq 3 LPX now in full production"](https://nvidianews.nvidia.com/news/nvidia-groq-3-lpx-now-in-full-production-with-world-class-speed-for-agentic-ai) (2026)
- Kubernetes SIGs. [Gateway API Inference Extension v1.6.2](https://github.com/kubernetes-sigs/gateway-api-inference-extension/releases/tag/v1.6.2)
- AWS. [Trainium3SR announcement](https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip) (December 1, 2026)
- MLCommons. [MLPerf Inference v6.1 results](https://mlcommons.org/2026/09/mlperf-inference-v6-1-results/) (2026)

---

*Next: [Cost Optimization Playbook](07-cost-optimization-playbook.md)*
