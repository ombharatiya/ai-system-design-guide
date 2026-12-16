# KV Cache and Context Caching

The KV Cache is the most significant memory consumer in long-context AI systems. Managing this cache effectively is the difference between a system that scales to 1M+ tokens and one that crashes at 10k.

## Table of Contents

- [The KV Cache Problem](#the-kv-cache-problem)
- [GQA: Grouped Query Attention](#gqa-grouped-query-attention)
- [Context Caching (Self-hosted)](#context-caching-self-hosted)
- [API-level Context Caching (Prompt Caching)](#api-level-context-caching-prompt-caching)
- [Paid Cache Writes: Break-Even Math](#paid-cache-writes-break-even-math)
- [KV Compression and Compact Architectures](#kv-compression-and-compact-architectures)
- [Interview Questions](#interview-questions)
- [References](#references)

---

## The KV Cache Problem

During generation, the model needs the Key (K) and Value (V) tensors for all previous tokens. Storing these in memory is expensive.

**VRAM Calculation (Llama 3.3 70B, standard GQA):**
- **Tokens**: 128,000
- **Precision**: BF16 (2 bytes per value)
- **Memory**: `2 (KV) * layers (80) * context (128k) * kv_heads (8) * head_dim (128) * 2 bytes`
- **Per token**: 320 KiB
- **Total**: **~42 GB per user** in 128k context.

This formula only holds for standard multi-head or grouped-query attention. Many 2026 open flagships use latent, sparse, sliding-window, or linear attention, where KV per token differs by two orders of magnitude or more (see [KV Compression and Compact Architectures](#kv-compression-and-compact-architectures)). Size each model with its own architecture.

---

## GQA: Grouped Query Attention

GQA is the standard way to reduce KV Cache size without losing performance in conventional transformers.

| Method | Ratio | KV Cache Reduction | Quality Loss |
|--------|-------|-------------------|--------------|
| **Multi-Head (MHA)** | 1:1 | 1x (Baseline) | 0% |
| **Grouped Query (GQA)** | 8:1 | **8x** | < 0.2% |
| **Multi-Query (MQA)** | All:1 | 64x-128x | 2-3% |
| **Multi-head Latent (MLA)** | Compressed latent per token | DeepSeek-V2 reported 93.3% less KV than its 67B MHA predecessor | Small (DeepSeek-reported) |

**Nuance**: GQA allows the model to attend to the same KV "memory" from multiple "reasoning" heads, drastically reducing the memory bandwidth needed during the Decode phase.

---

## Context Caching (Self-hosted)

Production systems use **Shared KV Caches** for prompts with common prefixes (e.g., a 100-page knowledge base shared by 1,000 users).

### Tiered KV Storage
- **GPU HBM**: Instant access, strictly limited size.
- **Host DRAM**: Larger, a PCIe or NVLink-C2C hop away.
- **Disk, shared storage, or peer nodes**: Slower, nearly unlimited.

Both major open engines now implement this hierarchy. **SGLang HiCache** is three-tier (GPU, CPU host memory, storage through Mooncake, 3FS, or NIXL backends). **vLLM's tiered KV offloading** is host-centric: all KV flows through pinned host DRAM, GPU memory is freed as soon as the copy completes, and secondary tiers (filesystem, object store, remote peers) are fed from host; v0.28.0 added a disk tier. A canonical host layout means nodes with different tensor-parallel sizes can share cached chunks. NVIDIA Dynamo deprecated its separate KV block manager (KVBM) in favor of this engine-native offload, so do not start new designs on it.

Three design consequences:
- **Hybrid attention needs a smarter prefix cache.** SGLang v0.5.20 caches sliding-window state at the prefix branch point; on DeepSeek-V4-Flash with a shared system prompt, token hit rate rose from 43.8% to 60.8% and mean TTFT fell from 1.57 s to 1.07 s.
- **Host DRAM is not free capacity.** Memory makers expect demand to exceed supply through 2028 (Micron, per The Register), and some models now park parameters there too: Qwen3.8-Flash-Next adds a 51B-parameter N-gram embedding designed for host memory, and Qwen4-35B-A3B (December 2026) needs 20.5 GB of host RAM at FP8, or 41 GB at BF16, for its n-gram table. Both compete with your KV tier for the same DRAM.
- **Agent-edited caches break prefix-only keys.** Research engines now let an agent edit its own KV cache: AKV (arXiv 2610.28577, October 2026, open source on SGLang) supports "drop" (exclude cached tokens from future attention) and "repos" (re-rotate retained key positions), reporting up to 1.2x output throughput and 1.5x faster P95 latency (author-reported). Once caches are edited in place, two requests with identical tokens can hold different cache states, so the cache key has to include the edit history, not just the token prefix.

**Multi-tenant caveat: the prefix cache is a side channel.** If tenants share a cache, a tenant can detect whether another tenant sent a given prefix from cache-hit timing. Engines mitigate this with a per-tenant `cache_salt`, but it must hold on every code path: vLLM fixed a bug (GHSA-935w-9g4m-p28p, fixed in v0.30.0) where tool-continuation turns on one API path dropped the salt and reopened the cross-tenant oracle. Salt by tenant, test it per endpoint, and stay on a patched engine (current floors are in [Serving Infrastructure](06-serving-infrastructure.md#operational-posture)).

---

## API-level Context Caching (Prompt Caching)

Major providers (OpenAI, Anthropic, Google, DeepSeek) offer **Prompt Caching** discounts, and the multipliers differ by model, not just by vendor. Rates below are as of December 16, 2026.

| Provider | Feature Name | Pricing (per 1M tokens) | Notes |
|----------|--------------|------------------------|----------|
| **Anthropic** | Prompt caching (explicit breakpoints) | Reads 0.1x on most models (Haiku 5.5: $0.01), 0.05x on Opus 5.5 ($0.20) and Sonnet 5.5 ($0.10), 0.025x on Fable 5.2 ($0.20) and Fable 5.1 ($0.25). Writes 1.25x (5-minute TTL) or 2x (1-hour) | Fable 5.2 and the 5.5 models cache prompts from 512 tokens; a beta lets you add tools mid-conversation without invalidating the cache. On Haiku 5.5, cache reads and writes count toward the 100K-token prompt length above which the whole request bills at 5x |
| **OpenAI** | Prompt caching (automatic) | GPT-5.6 and later: writes 1.25x (30-minute TTL) or 2.5x (12-hour TTL, Responses API only); reads 0.05x on GPT-6.1 and later (GPT-6.3 Astra $0.40, GPT-6.2 Sol $0.10, GPT-6.1 Terra $0.05) and 0.1x before that (GPT-6 Luna $0.01). Older models: no write fee | Minimum 1,024 tokens. On GPT-6.2 and later, top-level `instructions` are appended after `input` and bill at the uncached rate even on a hit, so put stable rules in a first `developer` message. Entries written by discounted 2h/8h background requests cannot be reused by Standard requests |
| **Google, Gemini 4** | Context Caching (implicit only) | Reads 0.05x: Carbon $0.20, Neon $0.15, Hydrogen $0.075. Writes free until January 12, 2027, then 1.25x (scheduled) | Minimum 4,096 tokens. Since December 4, 2026, evicted prefixes can persist on SSD for up to 12 hours, best effort, with no storage fee (zero-retention projects stay RAM-only) |
| **Google, Gemini 3.8 Flash** | Context Caching (implicit and explicit) | Reads $0.075 (0.1x, promo price through December 31, 2026; $0.15 from January 1, 2027) plus storage $0.50 per 1M tokens per hour ($1.00 from January 1, 2027) | Storage is billed per hour, so long-lived explicit caches need enough traffic to cover it. No write charge planned for Gemini 3 and earlier |
| **DeepSeek** | Context Caching (automatic) | V4.1-Flash cache hit $0.006 peak / $0.003 off-peak; V4-Pro $0.044 / $0.022 | Peak is 01:00-04:00 and 06:00-10:00 UTC on weekdays, excluding Chinese public holidays |

**Cache diagnostics exist, so use them.** The math below matters less than your **hit rate**: TTL expiry between agent turns, prefixes that change (timestamps, reordered tools, per-user IDs near the top), and prompts below the minimum cacheable length. OpenAI's Responses API and the Claude API both expose cache diagnostics (since September 2026), so treat hit rate as an SLO and alert on it. Keeping the prefix stable inside an agent loop is its own discipline; see [Append-Only Context](../05-prompting-and-context/05-context-engineering.md#append-only-context-thinking-is-bound-to-the-conversation).

**Price spread**: DeepSeek V4.1-Flash's peak cache-hit price ($0.006) is about 17x below GPT-6.2 Sol's cached input ($0.10), less than 2x below GPT-6 Luna's and Claude Haiku 5.5's ($0.01), and 3x above Muse Ember 1.1's ($0.002, list price since December 16, 2026). Date-stamp any cost model built on these numbers.

---

## Paid Cache Writes: Break-Even Math

Caching used to be a free option: reads were discounted and a miss cost the normal rate. Once writes cost more than plain input, a cache that never hits is a surcharge. Anthropic and OpenAI (GPT-5.6 and later) already charge for writes, and Gemini 4 joins on January 12, 2027 (scheduled).

Let `w` be the write multiplier, `r` the read multiplier, and `h` the share of cacheable tokens that hit. Two questions, two formulas:

- **One prefix, `n` requests inside the TTL**: caching wins when `w + (n - 1) * r < n`.
- **A traffic mix**: caching wins when `h * r + (1 - h) * w < 1`, which means `h > (w - 1) / (w - r)`.

| Write / read | Where | Hits needed per write | Break-even hit rate |
|---|---|---|---|
| 1.25x / 0.1x | Claude Haiku 5.5 (5 min), GPT-6 Luna (30 min) | 1 (1.35 vs 2) | 22% |
| 1.25x / 0.05x | Opus 5.5 and Sonnet 5.5 (5 min), GPT-6.1 and later (30 min), Gemini 4 from January 12, 2027 | 1 (1.30 vs 2) | 21% |
| 1.25x / 0.025x | Fable 5.2 (5 min) | 1 (1.275 vs 2) | 20% |
| 2x / 0.05x | Opus 5.5 and Sonnet 5.5 (1 hour) | 2 (2.10 vs 3) | 51% |
| 2.5x / 0.05x | GPT-6.1 and later (12 hours, Responses API) | 2 (2.60 vs 3) | 61% |

Read the last column first. A chat or agent workload clears 21% easily. Single-use prompts (RAG answers, extraction, classification over unique documents) sit near 0% and pay up to 25% more for input. The long TTLs need a hit rate above half, so buy them for prefixes reused across hours, not as a default.

**Writes can be on without you asking.**
- **Gemini 4, from January 12, 2027**: the 1.25x write applies by default, with a 5-minute default minimum TTL. Single-use traffic must send `cache_control: {"mode": "off"}` on every turn; reads still work. The flag is accepted today, so ship it before the date. Batch is exempt for now. The Gemini API applies the charge to all Gemini 4 models, while Google Cloud lists write prices for Neon ($3.75) and Hydrogen ($1.875) and N/A for Carbon and Argon. Example: 1M one-shot Hydrogen requests a month with 20K unique input tokens each go from $30,000 to $37,500 of input.
- **OpenAI Decisions API**: shared `input` of 1,024 tokens or more gets an implicit 30-minute cache breakpoint, so a document you ask about once likely bills at $0.125 per 1M instead of $0.10 (derived). Setting `prompt_cache_options.mode` to `explicit` with no breakpoint turns it off.

**Three things the formula misses.** Caching never lowers the prompt length a long-context threshold sees: a Haiku 5.5 request with a 120K-token cached prefix still bills at the 5x rate. Parameters can be part of the key: on Gemini 4, `thinking_level` sits first in the prefix, so per-request effort routing drops the whole cache and turns every turn into a write, while a changed `response_format` schema does not. And split traffic splits the cache: caches are scoped to a model, and OpenAI's discounted background windows write entries Standard requests cannot read. Measure `cached_tokens` and `cache_write_tokens` per route, compute `h`, and turn writes off where it sits below the break-even.

---

## KV Compression and Compact Architectures

Beyond dtype (FP8 or 4-bit KV, covered in the [Quantization Deep Dive](../03-training-and-adaptation/07-quantization-deep-dive.md#kv-cache-quantization-the-vram-saver)), there are two families of ways to shrink KV.

**1. Architectural (trained into the model, lossless relative to that model).** The 2026 open flagships all ship a non-standard attention or KV scheme:

| Model | Scheme | KV implication |
|-------|--------|----------------|
| Llama 3.3 70B | GQA, BF16 | 320 KiB per token (baseline) |
| DeepSeek V4.1-Flash | Causal encoder-decoder; decoder global KV projected from encoder states; Compressed Sparse Attention 2; FP4 main KV | About 890 bytes of global KV per token, roughly 4x below V4-Flash (DeepSeek-reported) |
| MiMo-V2.6-Pro | 60 sliding-window layers (128-token window) plus 10 global layers | Only the 10 global layers grow with context |
| Qwen3.8-Flash-Next | Gated DeltaNet linear attention in 3 of every 4 layers, Qwen Sparse Attention in the fourth | Linear layers keep a fixed-size state; only every fourth layer keeps a growing KV cache |
| Qwen4-35B-A3B | Same 3-to-1 pattern (Gated DeltaNet, then Qwen Sparse Attention) over 40 layers, native 1M context | Only 10 of 40 layers keep a growing KV cache |
| GLM-5.3-Flash | Hybrid of linear (KDA) and DeepSeek-style sparse attention | Linear layers keep fixed state; sparse layers cut attention compute more than KV size |
| Tencent Hy4 preview | Gated DeepSeek-style sparse attention with an index cache | Needs engine kernels for the sparse path, or you pay dense cost |

The trend is fast: Epoch AI (December 10, 2026) measured 79 large open-weight models and found that context tokens stored per GB of memory per layer rose 2.3x a year since July 2023. At FP8, Llama 3.1 70B needs 2,048 bytes per token per layer, DeepSeek V3 576, and DeepSeek V4 Pro about 82. The figure is per layer, so multiply by layer count before you size a node.

**2. Runtime compression (applied at serving time, lossy).** Keep a few "attention sink" tokens plus a recent window (StreamingLLM), or evict tokens with low accumulated attention (H2O, SnapKV). These help long chat sessions but can silently drop the one fact a retrieval-heavy prompt needed, so run needle-style and task evals before enabling them.

They can also drop the system prompt's authority. A December 2026 preprint (arXiv 2612.14376) ran three common compressors on three instruction-tuned models: they reversed 2,055 of 7,200 decisions the uncompressed models got right, following lower-authority text instead of the governing instruction. Protecting spans by chat role and provenance, at the same budget, removed 91% of the reversals. Answer-quality benchmarks do not show this failure, so add instruction-hierarchy tests to the acceptance suite for any eviction or compression change.

The practical consequence: "how many concurrent 1M-token sessions fit on a node" now depends more on the architecture and the engine's support for it (sliding-window-aware prefix caching, sparse-attention kernels, host-resident sparse KV tiers such as vLLM's HiSparse) than on GPU count.

---

## Interview Questions

### Q: How does PagedAttention help with KV Cache management? (Simplified)

**Strong answer:**
Standard KV caches require contiguous memory allocation (one giant block of RAM). This leads to **External Fragmentation** (memory exists but is in unusable gaps). PagedAttention (used in vLLM) breaks the KV cache into small, fixed-size "pages" (like OS virtual memory). This allows the cache to be non-contiguous, meaning we can allocate memory exactly when needed and share pages between different requests that have the same prefix. The vLLM paper measured earlier systems wasting 60-80% of KV memory to fragmentation and over-reservation, against under 4% waste with paging, which is where the 2-4x throughput gain came from.

### Q: Why is Context Caching better than RAG for a 50k token document?

**Strong answer:**
With cheap context caching, RAG is often "overkill" for a medium-sized document that gets asked about repeatedly.
1. **Recall**: Context caching gives 100% retrieval recall (the whole doc is in the window), whereas RAG depends on retrieval accuracy. The model can still miss details in a long window, so test with needle-style evals at your document length.
2. **Coherence**: The model can see cross-references across the whole document.
3. **Economics**: At 50k tokens, a cached read costs $0.005 on GPT-6.2 Sol or Claude Sonnet 5.5 and $0.01 on Claude Opus 5.5, often less than the complexity of maintaining a vector database and retrieval pipeline. This holds only if the document is reused inside the TTL; for one question per document, you pay the write premium and get nothing back.

### Q: Your LLM bill for a document-extraction service rises 25% on input with no code or traffic change. What happened, and what do you do?

**Strong answer:**
I would suspect paid cache writes. Extraction sends a unique document each time, so almost nothing is ever read back, and if the provider caches by default at 1.25x, every prompt pays a premium for a cache entry nobody uses. Gemini 4 starts exactly this on January 12, 2027. I would confirm it from the usage fields (high cache-write tokens, near-zero cached tokens), then compute the break-even: the hit rate has to exceed (w - 1) / (w - r), about 21% at a 1.25x write and a 0.05x read. For single-use routes I would turn writes off explicitly, or move the work to Batch, where the Gemini write charge does not apply for now. For routes with a shared rubric or schema, I would put the stable part first and the document last, so the shared prefix is the part that gets reused. The process fix is to track hit rate and write tokens per route, and to treat provider pricing notices as change events with an owner.

### Q: Your capacity plan used `2 × layers × kv_heads × head_dim × bytes` per token for every model in the fleet. What breaks?

**Strong answer:**
That formula is right only for standard MHA or GQA. The 2026 open flagships mostly are not: DeepSeek uses latent or compressed sparse attention with an FP4 main KV (about 890 bytes of global KV per token on V4.1-Flash, versus 320 KiB for a BF16 Llama-3.3-70B), MiMo uses mostly sliding-window layers, and Qwen's newest design uses linear attention in three of four layers, which keeps a fixed-size state. So per-token KV varies by more than 300x across models, and the formula overestimates memory for some by orders of magnitude while ignoring fixed state and sliding-window costs for others. I would compute KV per model from its config, confirm the engine actually implements the compact scheme (otherwise you pay full-size KV), include prefix-cache behavior (sliding-window models need branch-point-aware caching to get good hit rates), and validate with a load test at the target context length. Prefill and decode can even have different active-parameter counts now, so I would size those pools separately too.

---

## References
- Kwon et al. "Efficient Memory Management with PagedAttention" (2023)
- DeepSeek-AI. "DeepSeek-V2" (MLA) arXiv:2405.04434 (2024)
- Xiao et al. "Efficient Streaming Language Models with Attention Sinks" (StreamingLLM, 2023)
- Anthropic. [Pricing, including cache multipliers](https://platform.claude.com/docs/en/about-claude/pricing)
- OpenAI. [Prompt caching guide](https://developers.openai.com/api/docs/guides/prompt-caching) and [Decisions guide](https://developers.openai.com/api/docs/guides/decisions)
- Google. [Gemini 4 caching price changes](https://ai.google.dev/gemini-api/docs/caching#gemini-4-caching-pricing-changes) (announced December 11, 2026)
- Epoch AI. [Context cache efficiency of open models](https://epoch.ai/data-insights/context-cache-efficiency-open-models) (2026)
- [KV-cache compression and instruction authority](https://arxiv.org/abs/2612.14376) (arXiv 2612.14376, 2026)
- vLLM Blog. ["Tiered KV offloading"](https://vllm.ai/blog/2026-09-10-tiered-kv-offloading) (2026)
- SGLang. [HiCache design](https://docs.sglang.io/advanced_features/hicache_design.html)

---

*Next: [Speculative Decoding](03-speculative-decoding.md)*
