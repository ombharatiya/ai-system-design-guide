# Cost Optimization Playbook

AI costs are no longer "magic." They are measurable, predictable, and highly optimizable. Per-token API prices kept falling in late 2026: the ceiling tier went from $10/$50 to $8/$40 per 1M tokens (Claude Fable 5.2, GPT-6.2 and 6.3 Astra), the Opus tier to $4/$20, and the cheapest closed tier to $0.07/$0.35 (Muse Ember 1.1). GPU rental prices rose over the same months. So the cost lever is mostly *routing*, *caching*, *effort* and *service-tier selection*, not just picking a cheaper provider. This chapter covers the strategies to reduce inference costs by 10x without sacrificing quality.

## Table of Contents

- [The Unit Economics of AI](#the-unit-economics-of-ai)
- [Model Cascading (Efficiency Tiers)](#model-cascading-efficiency-tiers)
- [Small Language Models (SLMs)](#small-language-models-slms-for-production)
- [Service Tiers and Price Multipliers](#service-tiers-and-price-multipliers)
- [Spot Instances and GPU Pricing](#spot-instance-strategies)
- [The "Token Tax" Optimization](#the-token-tax-optimization)
- [Interview Questions](#interview-questions)
- [References](#references)

---

## The Unit Economics of AI

We measure success by **Tokens per Dollar ($)** at a given quality bar and latency SLO.

| Component | Cost Driver | Optimization |
|-----------|-------------|--------------|
| **Compute** | GPU Time ($/hr) | Better utilization (Batching). |
| **VRAM** | KV Cache Size | GQA, Quantization. |
| **Network** | Payload Size | Compression, Local serving. |
| **API** | Per-token pricing | Caching, Model selection, Service tier. |

---

## Model Cascading (Efficiency Tiers)

The most effective cost-saving strategy is to use the **cheapest model capable of the task.**

**The cascade pattern** (list prices per 1M input/output tokens as of December 16, 2026):
1. **Classifier**: A tiny self-hosted model (0.5B) determines query complexity (near $0), or a hosted decision model does: it returns a typed answer with a probability, bills input only, and lists from $0.02 to $0.10 per 1M tokens for most options ([Decision Models and Decision APIs](../02-model-landscape/05-decision-models-and-decision-apis.md)). Fit thresholds per question on your own traffic, because the direction of miscalibration varies by model and question.
2. **Tier 1 (Small/cheap)**: 90% of queries (greetings, simple Q&A, extraction) go to GPT-6 Luna ($0.10/$0.50), Claude Haiku 5.5 ($0.10/$0.50 for prompts up to 100K tokens), Muse Ember 1.1 ($0.07/$0.35, new in December 2026, so check rate limits and data terms), or a self-hosted small model ($).
3. **Tier 2 (Mid)**: 9% of queries (complex reasoning) go to GPT-6.2 Sol ($2/$10), Claude Sonnet 5.5 ($2/$10) at moderate effort, GPT-6.1 Terra ($1/$5), or Gemini 4 Hydrogen ($1.50/$7.50, the price Gemini 3.8 Flash also reaches on January 1, 2027) ($$$).
4. **Tier 3 (Frontier reasoning)**: 1% of queries (expert-level) go to Claude Opus 5.5 ($4/$20), GPT-6.3 Astra ($8/$40), or Claude Fable 5.2 ($8/$40) at high reasoning effort ($$$$$).

**Net result**: about 80% cost reduction vs. sending all traffic to a $2/$10 Tier 2 model, at equal tokens per query.

**List price is not cost per task.** Artificial Analysis's Intelligence Index v5.0.2 (read December 16, 2026) reports both, and the cheaper rate card often loses:

| Model and effort | Score | Cost per index task |
|---|---|---|
| GPT-6.1 Terra, max ($1/$5) | 51 | $0.96 |
| GPT-6.2 Sol, max ($2/$10) | 57 | $1.01 |
| GPT-6.3 Astra, medium ($8/$40) | 57 | $1.01 |
| Gemini 4 Hydrogen, xhigh ($1.50/$7.50) | 54 | $3.16 |
| Claude Sonnet 5.5, max ($2/$10) | 55 | $10.02 |
| Claude Opus 5.5, max ($4/$20) | 59 | $10.04 |

Two rules follow. Stepping down a tier while raising effort can save nothing: Terra at `max` costs almost as much as Sol and scores 6 points lower, and Sonnet 5.5 at `max` costs the same as Opus 5.5. And a ceiling model at `medium` can match a mid-tier model at `max` on both score and cost while finishing sooner (2.2 against 10.0 minutes per task here). These are benchmark averages, so run the same comparison on your own tasks before you fix the tiers.

**Caching breaks tier monotonicity.** Opus 5.5 and Fable 5.2 both read cached input at $0.20 per 1M, a tenth of an uncached Sonnet 5.5 token ($2). For an agent loop that rereads a long cached context, Opus 5.5 can cost less than poorly cached Sonnet traffic, and Fable's input premium over Opus mostly disappears. Price cascades on *effective* cost per task, including cache hit rate, not on list input prices.

**Prompt length breaks it too.** Claude Haiku 5.5 bills the whole request at $0.50/$2.50 (5x) once the prompt passes 100,000 tokens, and cache reads and writes count toward that length. A Tier 1 route that accumulates agent history drifts into a 5x price without any routing change, so cap or compact Haiku 5.5 context below the threshold, or route long prompts elsewhere.

---

## Small Language Models (SLMs) for Production

Small open models (IBM Granite 4.2 3B and 8B, Gemma 4 12B, Qwen4-35B-A3B) and the cheapest API tiers (GPT-6 Luna, Claude Haiku 5.5) now match or beat the original GPT-4 from 2023 on most benchmarks.
- **Use Case**: Entity extraction, sentiment analysis, simple RAG, routing.
- **Cost**: about 80x cheaper per token (GPT-6 Luna and Claude Haiku 5.5 at $0.10 / $0.50) than the $8 / $40 ceiling tier (Claude Fable 5.2, GPT-6.3 Astra); self-hosted small models only go lower at high utilization. Two caveats on Haiku 5.5: the rate holds only for prompts up to 100K tokens, and its newer tokenizer produces about 30% more tokens than Haiku 4.5 for the same text, so the real saving per unit of text is smaller than the rate card suggests.
- **Latency**: < 100ms response times for short outputs.

### The Price Floor: GPT-6 Luna and DeepSeek V4.1-Flash

As of December 16, 2026 the cheapest closed option is **Muse Ember 1.1** (Meta, December 8): $0.07 / $0.35 per 1M tokens, cached input $0.002, flat at any context length. It scored 41 on Artificial Analysis Intelligence Index v5.0.2 at `max` effort for $0.077 per index task, so it is cheap per task, not only per token. Treat it as a trial: its free window ended December 15, Meta has not stated the post-promotion rate limit for 1.1, and effort defaults to `max`. **GPT-6 Luna** ($0.10 / $0.50, cached $0.01) is the safer default, and **Claude Haiku 5.5** matches its list and cached prices for prompts up to 100K tokens.

**DeepSeek V4.1-Flash** (`deepseek-flash`) costs more: $0.30 input / $1.20 output at peak and half that off-peak, with cache hits at $0.006 peak and $0.003 off-peak. Peak hours are 01:00-04:00 and 06:00-10:00 UTC on weekdays only, excluding Chinese public holidays, so weekends are entirely off-peak. **V4-Pro** (V4-Pro-0813) stays available at $1.32 / $3.96 peak and $0.66 / $1.98 off-peak. DeepSeek's edges are MIT weights you can self-host, the top score under a no-conditions license (41, same index), and a cache-hit price below Luna's. Its trap is the alias: the build behind `deepseek-flash` was swapped in place on October 17 and again on December 14 (now V4.1-Flash-1214), at unchanged prices. Both swaps were announced, but the API name does not pin a build, so rerun evals on changelog events or self-host a dated checkpoint.

For high-volume batch work the practical floor is "GPT-6 Luna or Claude Haiku 5.5 at batch rates, Muse Ember 1.1 if your evals and data terms allow it, or DeepSeek V4.1-Flash off-peak when you need open weights," chosen by eval quality on your task. Verify on the [Meta](https://dev.meta.ai/docs/pricing-rate-limits), [DeepSeek](https://api-docs.deepseek.com/quick_start/pricing) and [OpenAI](https://developers.openai.com/api/docs/pricing) pricing pages before committing.

---

## Service Tiers and Price Multipliers

The same model can span a 6x to 12x price range by tier alone, so a cost model needs a tier policy per workload class (interactive, agent inner loop, offline), not one per-token price.

| Lever | Multiplier on Standard | Where (as of December 16, 2026) |
|-------|------------------------|--------------------------------|
| **Batch** | 0.5x | OpenAI, Anthropic and Gemini Batch; OpenRouter's Batch API is generally 50% off on 70+ models. Not universal: xAI's batch discount is 20%, and Amazon Ergo on Bedrock has none |
| **Background windows** | 0.7x (2 hours) or 0.6x (8 hours) | OpenAI Responses API, public beta since November 17, 2026, on GPT-6.3 Astra, 6.2 Astra, 6.2 Sol, 6.1 Terra and 6 Luna. Covers follow-up requests, so tool-calling agent runs qualify |
| **Flex / Deferred** | 0.5x | Gemini Flex, Bedrock Flex, Google Cloud's Deferred tier (GA November 16, 24-hour target). OpenAI Flex is winding down and is not offered on GPT-6.2 or later |
| **Off-peak scheduling** | 0.5x | DeepSeek off-peak hours and weekends |
| **Cache reads** | 0.1x typical; 0.05x on Opus 5.5, Sonnet 5.5, GPT-6.1 and later, and Gemini 4; 0.025x on Fable 5.1 and 5.2 | All major APIs. Writes cost 1.25x to 2.5x where charged, including Gemini 4 from January 12, 2027; see the [break-even math](02-kv-cache-and-context-caching.md#paid-cache-writes-break-even-math) |
| **Priority / Fast** | about 1.75x to 2.5x | OpenAI Fast 2x (2.5x on GPT-5.5); Gemini Priority 1.8x; Bedrock Priority 1.75x; Anthropic fast mode 2x on Opus 5.5 ($8/$40) and Fable 5.2 ($16/$80). Opus 4.8 fast mode was removed November 30 and now errors |
| **Ultrafast** | 3x, then 6x | OpenAI: 3x on GPT-6.2 Sol ($6/$30) and GPT-6.2 Astra ($24/$120) through February 28, 2027, 6x from March 1; 6x on GPT-6.1 Sol ($12/$60) and GPT-6 Astra; not on GPT-6.3 Astra |
| **Long context** | Whole request repriced | OpenAI above 272K input tokens (GPT-6.3 Astra $16/$60, GPT-6.2 Sol $4/$15, GPT-6.1 Terra $2/$7.50); Claude Haiku 5.5 above 100K prompt tokens, cache reads and writes included ($0.50/$2.50, 5x); xAI doubles all tokens at 200K+; other Claude 4.6 and later models are flat to 1M |
| **Data residency** | about 1.1x | Anthropic `inference_geo: "us"`, OpenAI residency endpoints, regional Claude on Bedrock and Google Cloud, Mistral EU |

**Batch or background?** Batch suits independent one-shot requests: nothing in the job waits for anything else. A multi-step agent cannot use it, because each step needs the previous tool result. Set `background: true` with a `completion_window` of `2h` or `8h` for nightly agents, large refactors and research runs. The window is a target per response, it needs the Standard tier and no streaming, and response data is stored temporarily even under zero data retention. See [Long-Running and Async Agents](../07-agentic-systems/13-long-running-and-async-agents.md).

Two traps. Long-context surcharges apply to the *whole* request once you cross the threshold: trimming a 280K-token GPT-6.2 Sol prompt to 270K halves its input rate and cuts its output rate by a third, and on Haiku 5.5 a 101K-token prompt costs about $0.05 in input against about $0.01 for a 99K one. And promotional prices should be budgeted at list, because they end on schedule: Gemini 4 Argon doubled to $4/$20 on December 1, GPT-5.6 Sol went back to $5/$30 from a $4/$20 promotion, and Gemini 3.8 Flash doubles to $1.50/$7.50 on January 1, 2027.

---

## Spot Instance Strategies

For non-real-time workloads (batch processing, data extraction), use **GPU Spot Instances** (AWS Spot, Google Cloud Spot VMs, Azure Spot).

- **Risk**: The GPU can be reclaimed with short notice: two minutes on AWS, about 30 seconds on Google Cloud and Azure.
- **Mitigation**: Make work restartable. Checkpoint batch progress, keep requests idempotent, and requeue in-flight requests on the reclamation signal. Engines with tiered KV offload to shared storage can preserve prefix caches across a reclaim, but do not count on live migration of in-flight decode state.

### GPU Pricing in 2026: Up, and Longer Terms Are Cheaper

GPU rental prices rose through 2026 as memory-bound inference demand grew. Silicon Data's neo-cloud indexes, per GPU-hour:

| GPU | November 5, 2026 | December 15, 2026 | Change |
|---|---|---|---|
| B300 | $7.56 | $9.06 | +20% |
| B200 | $6.70 | $7.55 | +13% |
| H200 | $3.51 | $3.75 | +7% |
| H100 | $2.97 | $3.20 | +8% |

Read the daily table on each index page: the FAQ text shows stale "current" prices, and a figure labeled "7D" in December was really the change since November 16. Lambda's announced increase took effect on November 16 (8x HGX H100 $4.59 and 8x HGX B200 $7.69 per GPU-hour), which puts an 8x H100 node at about $26,800 a month. RunPod's secure cloud lists H100 SXM $4.39, H200 $5.29, B200 $8.99 and B300 $9.29. AWS publishes Capacity Block prices for Vera Rubin: $25.83 per GPU-hour for the 8-GPU P7-Rubin instance and $28.93 for the 72-GPU P7-VeraRubin, against $16.15 for P6-B300, with the next price update due in January 2027.

Term structure inverted the old advice: on September 7 the B200 index was $5.73 for 3-month terms and $5.39 for 12-month terms, so locking in longer was cheaper. Every rise pushes self-host break-even further toward APIs. Read neocloud contract terms carefully; SemiAnalysis's ClusterMAX 3.0 flagged prepayments reaching 100% on some 1-year commitments.

---

## The "Token Tax" Optimization

- **Prompt caching**: Keep prefixes byte-stable (no timestamps or per-user IDs near the top, stable tool order) so repeated context bills at cache-read rates (0.025x to 0.1x). Match the TTL to the reuse interval, and turn paid writes off for single-use prompts. On GPT-6.2 and later, move stable rules out of top-level `instructions`, which bill uncached on every call, into a first `developer` message.
- **Input dominates agent cost**: Anthropic's Claude Code telemetry (September 24, 2026, vendor-reported) shows the input-to-output token ratio rising from 189:1 to 324:1. At that ratio, cache hit rate and the cached-input price drive cost, not the output price. Cursor (now Grok Build) reported 7% lower user token costs after trimming about two-thirds of its system prompt and loading tools dynamically (vendor-reported).
- **Trim the harness before you trim the model**: with the model held fixed, UC Berkeley and Arena (arXiv 2612.05657, December 3, 2026) measured cost varying by a factor of about 1.5 across Claude Code, Codex and Pi, while success varied by only 1.8 points (one standard deviation each). Much of the extra cost was re-sent prefix: system prompt, unused tool definitions and accumulated context. Turning on subagents in Codex cost 3x on Terminal-Bench 2.0 at high effort with no success gain. See [Loop Engineering](../07-agentic-systems/12-loop-engineering.md).
- **Reasoning effort**: Set it explicitly per route. Defaults differ by model and change between versions: Claude Opus 5.5 defaults to `medium` (Opus 5 was `high`), Sonnet 5.5 and Fable 5.2 to `high` (Fable is `medium` in Claude Code and the Claude apps), Muse Ember 1.1 to `max`, and OpenAI does not state a default for GPT-6.3 Astra. Many newer models cannot turn thinking off at all, so effort is the remaining dial, and the top of it is steep: GPT-6.3 Astra went from 57 at `medium` to 64 at `max` on Artificial Analysis's index (v5.0.2) for 6x the cost per task. A measured policy: arXiv 2610.34491 (October 25, 2026; AIME 2026, GPQA Diamond, Terminal-Bench 2.1, SWE-Bench Pro) found top effort cost up to 42x the lowest on tasks every level solved, that higher effort often failed tasks lower effort solved by lengthening trajectories, and that starting at the lowest effort and escalating only after a verified failure matched or beat fixed top effort on every model and benchmark while costing less for most proprietary models. That policy needs a verifier, which is the real engineering work.
- **Output Truncation**: Strictly limit `max_tokens`.
- **Concise-output instructions**: Asking for terse answers (and a fixed output schema) cuts output tokens; measure the saving on your own prompts rather than assuming a fixed percentage, since reasoning tokens often dominate and are not affected.

---

## Interview Questions

### Q: How do you justify the cost of an AI system to a CFO?

**Strong answer:**
I focus on the **ROI of Efficiency.** First, I implement "Model Cascading" to ensure that 90% of our traffic is handled by models priced well under $1 per million tokens. Second, I implement "Semantic Caching" and prompt caching to prevent paying for the same answer, or the same context, twice. Third, I assign a service tier per workload (batch at half price for independent offline jobs, a discounted background window for offline agents, priority only where the SLO needs it). Fourth, I set up "Inference Quotas" and "Chargeback Models" so each business unit is accountable for their usage. By treating AI as a "Commodity Resource" with tiered pricing, we can transition from "unbounded experimentation" to a "predictable OpEx" model.

### Q: When is a self-hosted individual GPU cluster cheaper than an API?

**Strong answer:**
The "Crossover Point" happens at **constant high throughput**, and it depends heavily on which API tier you are replacing. Worked with December 2026 inputs: two H100s at the Silicon Data index ($3.20 per GPU-hour on December 15) cost about $4,700 a month, enough for a 70B-class open model. At a 3:1 input-to-output blend, Claude Sonnet 5.5 or GPT-6.2 Sol ($2/$10) costs about $4 per million tokens, so the tie is around 1.2B tokens a month; against Opus 5.5 ($4/$20) it is about 580M, and against GPT-6.1 Terra ($1/$5, about $2 blended) about 2.3B. Against GPT-6 Luna or Claude Haiku 5.5 ($0.10/$0.50, about $0.20 blended) it is around 23B tokens a month, roughly 8,900 tokens per second around the clock, which is at or beyond what two GPUs serving a 70B model sustain, so in practice you will not beat the cheapest API tier on price alone. And a self-hosted 70B is not equivalent in quality to a frontier API, so compare against the API tier that meets your quality bar, not the most expensive one. Spiky or business-hours traffic pushes the answer toward APIs because they let you "pay for the silence," and API cache reads at 0.1x or less push break-even further out for agentic workloads. Self-hosting wins when utilization is steady and high, when data cannot leave your boundary, or when you need a fine-tuned open model, and rising GPU rental prices in 2026 raise the bar further.

---

## References
- Google Cloud. "Cost Optimization for Generative AI" (2024)
- Anyscale. "LLM Inference: API vs. Self-Hosted Costs" (2024)
- OpenAI. [API pricing](https://developers.openai.com/api/docs/pricing); Anthropic. [Pricing](https://platform.claude.com/docs/en/about-claude/pricing); DeepSeek. [Models and pricing](https://api-docs.deepseek.com/quick_start/pricing)
- Silicon Data. [B200 rental index](https://www.silicondata.com/products/silicon-index/b200), [B300 index](https://www.silicondata.com/products/silicon-index/b300), [H200 index](https://www.silicondata.com/products/silicon-index/h200) and [H100 index](https://www.silicondata.com/products/silicon-index/h100)
- OpenAI. [Background mode and completion windows](https://developers.openai.com/api/docs/guides/background)
- Artificial Analysis. [Model leaderboard](https://artificialanalysis.ai/leaderboards/models) (Intelligence Index v5.0.2)
- RunPod. [Pricing](https://www.runpod.io/pricing); Lambda. [Instances](https://lambda.ai/instances); AWS. [Capacity Blocks pricing](https://aws.amazon.com/ec2/capacityblocks/pricing/)
- [The harness tax](https://arxiv.org/abs/2612.05657) (arXiv 2612.05657, 2026)
- Sun et al. "What Effort Level Should I Choose?" (arXiv 2610.34491, 2026)

---

*Next: [Diffusion Language Models](08-diffusion-llms.md)*
