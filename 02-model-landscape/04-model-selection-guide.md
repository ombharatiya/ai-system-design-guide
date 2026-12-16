# Model Selection Guide

A practical framework for choosing the right LLM for your use case, considering capability, cost, latency, and operational factors.

## Table of Contents

- [Selection Framework](#selection-framework)
- [Capability Comparison](#capability-comparison)
- [Use Case Mapping](#use-case-mapping)
- [Cost Analysis](#cost-analysis)
- [Operational Considerations](#operational-considerations)
- [Multi-Model Strategies](#multi-model-strategies)
- [Interview Questions](#interview-questions)
- [References](#references)

---

## Selection Framework

<a id="decision-tree-november-2026"></a>
### Decision Tree (December 2026)

```mermaid
flowchart TD
    A["New workload"] --> T{"Is the answer only a yes/no,<br/>a fixed choice or a score?"}
    T -- Yes --> U["Decision model at $0.01 to $0.24 input,<br/>output free, tested on your labels"]
    T -- No --> B{"Do your evals show Opus 5.5 or<br/>GPT-6.2 Sol at high effort falling short?"}
    B -- Yes --> C["Capability ceiling at $8 / $40:<br/>GPT-6.3 Astra, then Claude Fable 5.2"]
    B -- No --> D{"Must run on open weights<br/>or inside your VPC?"}
    D -- Yes --> E["DeepSeek V4.1-Flash-1214 (MIT);<br/>Qwen4-35B-A3B on one GPU;<br/>Kimi K3.1 Pro or Amazon Ergo (license gates)"]
    D -- No --> F{"Agentic coding or<br/>long-horizon agents?"}
    F -- Yes --> G["GPT-6.2 Sol at $2 / $10 when cost counts;<br/>Claude Opus 5.5 at $4 / $20 on the Claude stack"]
    F -- No --> H{"Prompts regularly<br/>above 100K tokens?"}
    H -- Yes --> I["Sonnet 5.5, Opus 5.5 or Gemini 4 (no length tiers);<br/>not Haiku 5.5; GPT-6 models under 272K;<br/>or compaction / RAG"]
    H -- No --> J{"High volume,<br/>cost first?"}
    J -- Yes --> K["GPT-6 Luna or Claude Haiku 5.5 at $0.10 / $0.50;<br/>trial Muse Ember 1.1 at $0.07 / $0.35"]
    J -- No --> L["Default: GPT-6.2 Sol or Sonnet 5.5 at $2 / $10,<br/>Gemini 4 Hydrogen at $1.50 / $7.50"]
```

Three things changed the tree between November 6 and December 16, 2026:

- **The ceiling got cheaper and the workhorse caught up with it.** Claude Fable 5.2 (November 9) and GPT-6.3 Astra (December 11) both list at $8 / $40, down from $10 / $50. But GPT-6.2 Sol (November 17) scores 57 on the Artificial Analysis (AA) index at $1.01 per task, the same number GPT-6 Astra had on the previous index version at five times the list price, so fewer workloads need the escalation. Anthropic's own guidance still says to start with **Opus 5.5** and move to Fable only when evals at `xhigh` or `max` fall short.
- **"Try the cheaper tier first" stopped being free advice.** At max effort, GPT-6.1 Terra costs $0.96 per AA task and scores 51, against $1.01 and 57 for GPT-6.2 Sol, which also finishes sooner (10.0 against 15.2 minutes). Sonnet 5.5 at max costs as much per task as Opus 5.5 ($10.02 against $10.04) and scores 4 points lower. Cheaper tiers pay off only at lower effort settings that pass your evals.
- **Google filled its mid tier.** Gemini 4 Hydrogen lists at exactly what Gemini 3.8 Flash will cost from January 1, 2027, and scores 23 points higher on AA.

The long-prompt branch sits at 100K because Haiku 5.5 bills the whole request at 5x once the prompt, cached tokens included, passes 100,000 tokens. The cheapest Anthropic model is the wrong choice for exactly the long-context work where Anthropic's other models carry no surcharge.

For the first branch, see [Decision Models and Decision APIs](05-decision-models-and-decision-apis.md).

### Key Selection Factors

| Factor | Weight | Considerations |
|--------|--------|----------------|
| **Agentic Reliability** | High | Tool-calling accuracy, multi-step planning, binary task completion |
| **Cost per Task** | High | Tokens per task × price, not price per token. Agentic loops consume 5x-10x more tokens, and models differ several-fold in tokens per task |
| **Context Recall and Pricing** | High | Recall at 1M, and whether the vendor bills a long-context cliff (Claude Haiku 5.5 above 100K at 5x, OpenAI above 272K, xAI at 200K) |
| **Rate Limit Ceiling** | High | **(Principal Nuance)**: Can the provider handle your P99 throughput without 429 errors, and will a monthly spend cap hard-stop traffic? |
| **Data Handling** | High | ZDR availability (yes on Opus 5.5 and Sonnet 5.5; Fable 5.2 only through Enterprise Frontier Safeguards, in beta since November 23 and closed to organizations with a BAA; none on the OpenAI Agents API) and the ~10% residency premium |
| **Ecosystem Maturity** | High | Production track record, SDK support, and Enterprise SLA. SDK majors can change the API contract: Anthropic's current SDKs send API version `2026-10-21`, which rejects sampling parameters on every model |
| **Lifecycle Runway** | Medium | Retirement floor and notice period per platform (Opus 5.5 and Sonnet 5.5: not before September 2027; Fable 5.2: not before November 9, 2027), and whether the vendor honors its stated dates (OpenAI gave its GA GPT-4o and GPT-4.1 snapshots about 3 months, and moved its fine-tuning cutoff forward from January 6, 2027 to December 15, 2026) |

---

## Capability Comparison

<a id="frontier-model-comparison-november-2026"></a>
### Frontier Model Comparison (December 2026)

Scores below were read on December 16, 2026. "AA" is the Artificial Analysis Intelligence Index v5.0.2, with AA's cost per index task (Claude rows carry its "Default Fallback" label). "TB" is the tbench.ai Terminal-Bench 4.1 leaderboard, where the 95% interval is about ±2 to 3 points. Both are at max effort unless noted. Do not compare them with AA v5.0 or v5.0.1, or with Terminal-Bench 4.0.

| Model | Strengths | Cons | Context | Best For |
|-------|-----------|------|---------|----------|
| **GPT-6.3 Astra** ($8 / $40) | AA 64 at $6.13; TB 68.18%, the top single model. Effort is a real dial: AA 57 at `medium` for $1.01 in 2.2 minutes. Native audio and video understanding in OpenAI's own API. 0.05x cache reads | $16 / $60 for the whole request above 272K; no Flex, Ultrafast or Pro mode; OpenAI does not state the default effort, so set it; rated Critical for cyber | 1.05M / 128K out | The hard ceiling, and fast `medium`-effort work where latency matters. GPT-6.2 Astra (same price, AA 62) still has Ultrafast |
| **Claude Fable 5.2** ($8 / $40) | Highest AA score, 65. Leads ARC-AGI-3 Standard (81.2%) and HLE-Diamond (72.4). Flat to 1M; cache reads $0.20, the same as Opus 5.5 | $26.54 and 42 minutes per AA task, over 4x GPT-6.3 Astra for 1 point; TB 65.76%, tied with Opus 5.5 at 3.5x the run cost. 30-day retention unless Enterprise Frontier Safeguards (beta) covers you. No other model except Mythos 5.2 can read its thinking blocks | 1M / 128K | Tasks where Opus 5.5 at `xhigh` or `max` still fails your evals; advisor or orchestrator over cheaper models |
| **Claude Opus 5.5** ($4 / $20) | Anthropic's recommended starting point. AA 59; TB 65.76%. 0.05x cache reads; fast mode ($8 / $40); ZDR available | $10.04 per AA task, about 10x GPT-6.2 Sol for 2 points; default effort is `medium`; thinking cannot be disabled; forced `tool_choice` returns 400 | 1M / 128K | Agentic coding, computer use and hard production work on the Claude stack |
| **GPT-6.2 Sol** ($2 / $10) | AA 57 at $1.01; TB 61.52% for a $349 run, not separable from GPT-6 Astra at a fifth of its list price. 0.05x cache reads; Ultrafast at 3x through February 28, 2027 | 272K cliff; no `none` effort, sampling parameters or Flex; tools need the Responses API; editing earlier conversation items drops reasoning, and top-level `instructions` bill uncached | 1.05M / 128K | Default for cost-aware agents, coding and professional work |
| **Claude Sonnet 5.5** ($2 / $10) | AA 55; TB 63.94%. Flat to 1M, 0.05x cache reads, ZDR available | At max effort it saves nothing over Opus 5.5 ($10.02 per AA task; TB run $7,334 against $4,719); `thinking: disabled` returns 400; thinking blocks are bound to the producing account | 1M / 128K | Agent fleets and default chat at `medium` or `high` effort |
| **Gemini 4 Neon** ($3 / $15) | AA 62 at `xhigh` for $6.44, above the pricier Carbon; TB 61.21%. Text, image, video, audio and PDF in; computer use | Implicit caching only, and cache writes bill 1.25x from January 12, 2027; no free tier | 1M shared in and out | Hard interactive work on the Google stack |
| **Gemini 4 Carbon** ($4 / $20) | AA 60 at `high`; TB 64.55% for $1,358. GA since November 10 | Tops out at `high` effort (default `medium`); $7.76 per AA task; synchronous output stops at 65,536 tokens; same cache-write change | 1M shared | Long asynchronous work, Google's own positioning. Replaced Gemini 4 Argon, whose Gemini API traffic routes here from December 15 at the same price |
| **Gemini 4 Hydrogen** ($1.50 / $7.50) | AA 54 at `xhigh` for $3.16. Free tier | No explicit caching; same cache-write change | 1M shared | Google-stack default for everyday coding, subagents and RAG |
| **GPT-6.1 Terra** ($1 / $5) | AA 51 at $0.96; `none` effort for latency-sensitive paths | At max effort, GPT-6.2 Sol is 6 points better for 5 cents more per AA task; AA 38 at the default `medium`; 272K cliff | 1.05M / 128K | General production at `none` to `medium` effort where your evals pass |
| **Qwen4-Max** ($1.50 / $4.50 international) | AA 43 at $3.27; no input-length tiers | API only since its November 16 launch: do not plan on the Max tier's weights opening | 1M | Alibaba-stack work that needs a flagship |
| **Gemini 3.8 Flash** ($0.75 / $3.75 to Dec 31; $1.50 / $7.50 from Jan 1, 2027) | Keeps explicit caching, which Gemini 4 lacks; ties GPT-6 Astra and Opus 5 at 74% on DeepSWE v1.1 (September board) at the lowest cost per task, $2.36 | AA 31 (`high`) at $3.02 per task, nearly Hydrogen's cost for 23 fewer points, and that is at the promotional price | 1M / 65K | Existing integrations that depend on explicit caches |
| **Grok 4.7** ($2 / $6) | Cheapest output among $2-input models | Whole request doubles at 200K; AA 35 (`xhigh`) at $12.43 per task, more than every model here except Fable 5.2 | 500K | Output-heavy work under 200K, after a cost-per-task check |
| **Muse Wonder** ($4 / $20, Meta-labeled preview) | 1M context; computer use across browsers, desktop and mobile apps (Meta's description) | AA 44 at $6.95: Opus 5.5's list price at 15 fewer points. The stronger Muse Wonder Full (AA 50) is sold only inside Muse Code subscriptions | 1M | Teams already on Meta's stack |
| **Muse Spark 1.3** ($1.25 / $4.25) | Priced under the $2 / $10 tier | AA 37 at $2.39 per task, behind Meta's own Muse Ember 1.1 (41 at $0.077). The discounted `-contributor` ID left pay-as-you-go on December 16 | 1M | Existing integrations; test Ember first |

**Superseded but still served:** GPT-6 Astra (still $10 / $50, so anyone pinned to it overpays), GPT-6.1 Sol and GPT-6 Sol; GPT-5.6 Sol, back at $5 / $30 since its promotion ended; Claude Fable 5.1 ($10 / $50), Opus 5, Sonnet 5, Opus 4.8 and Haiku 4.5. Claude Sonnet 4.5 was retired on the Claude API on November 30, 2026 and runs on Bedrock until April 8, 2027. Claude Opus 4.5 retires on the Claude API on January 22, 2027.

**Gated, not callable by most developers (as of December 16, 2026):** **Claude Mythos 5.2** ($8 / $40), **GPT-6 Rosalind** ($10 / $50, promotional at least through December 31) and **GPT-6-Cyber** ($20 / $100, and $40 / $150 above 272K). Do not plan around any of them.

### Budget Model Comparison

| Model | Cost (per 1M input/output) | Quality Signal | Context | Best For |
|-------|----------------------------|----------------|---------|----------|
| **GPT-6 Luna** | $0.10 / $0.50 ($0.20 / $0.75 above 272K) | AA 28 at $0.20 per task; TB 15.15% | 1.05M | Routing, classification, extraction; also the model behind OpenAI's Decisions API |
| **Claude Haiku 5.5** | $0.10 / $0.50 up to a 100K-token prompt; $0.50 / $2.50 on the whole request above | TB 40% | 1M | Anthropic-stack fast tier for short prompts; route anything near 100K tokens elsewhere |
| **Muse Ember 1.1** | $0.07 / $0.35, flat at any length | AA 41 at $0.077 per task; TB 47.27% for a $34 run | 1M (524K out) | Cheap agent loops, as a trial: released December 8, effort defaults to `max`, and Meta has not stated the post-promotion rate limits. Check your dashboard and data terms first |
| **GPT-6.1 Terra** | $1.00 / $5.00 | AA 51 at max, 38 at `medium` | 1.05M | The step up from Luna at low effort; at max, buy GPT-6.2 Sol instead |
| **Gemini 4 Hydrogen** | $1.50 / $7.50 | AA 54 (`xhigh`) | 1M | RAG and coding on the Google stack |
| **DeepSeek V4.1-Flash** | $0.30 / $1.20 peak; half off-peak | AA 41 at max for $0.86 per task (1214 build) | 1M | Batch work scheduled off-peak (weekends are entirely off-peak). Verbose: 208K output tokens per AA task |
| **GLM-5.3-Flash** | $0.15 / $0.50 | AA 28 | 1M | MIT weights: same model by API or self-hosted |
| **MiMo-V2.6-Flash** | $0.14 / $0.28 (OpenRouter) | AA 27 | 1M | MIT, 309B / 15B active; fits one 8-GPU node when you outgrow the API |
| **Qwen4-35B-A3B** | $0.06 / $0.36 (listed by AA) | AA 25 at `xhigh`, 23 at `high` | 1M | Apache 2.0; the same weights fit one GPU |
| **Claude Haiku 4.5** | $1.00 / $5.00 | Superseded; 10x Haiku 5.5's price below 100K | 200K | Only where prefill or `budget_tokens` code cannot move yet; Foundry now lists it for retirement February 22, 2027 |

### Open-Weight Models

Scores are AA v5.0.2 at each model's best published effort, read December 16, 2026; "-" means no score on that version.

| Model | Parameters | License | AA | Best For |
|-------|------------|---------|----|----------|
| **Moonshot Kimi K3.1 Pro** | 2.8T / 104B active | Kimi K3.1-Pro License (separate deal for MaaS above US$20M revenue; show the model name above 100M monthly users or US$20M revenue) | 47 | Top open score, and AA now labels it open weights; TB 59.7%. $2 / $10 hosted by Moonshot, or about 1.56 TB of MXFP4 weights to serve yourself |
| **DeepSeek V4.1-Flash-1214** | 552B; 8B active on prefill, 16B on decode | MIT | 41 (max) | Best score with no license gate. It replaced the 1017 build behind the same API name on December 14, so self-host or use a dated build to pin it |
| **Amazon Ergo 1.0** | 1.1T / 55B active, text only | Amazon Ergo Open-Weights License (separate deal for MaaS above US$20M revenue) | 38 | Top US-origin open score; $1 / $3 on Bedrock with ZDR by default. Effort values `low` to `max` are accepted but change nothing, and Batch is not discounted |
| **Tencent Hy4** | 770B / 49B active | Tencent Hy License (separate deal for MaaS above US$50M revenue or products above 100M monthly users) | 35 | Weights arrived November 20. Only the August preview checkpoint is Apache 2.0 |
| **Ant Group Ling-3.2-flash** | 560B / 25B active | MIT | 33 | Permissive mid-size option with image and video input; the 1M window extends a 262K native length |
| **Z.ai GLM-5.3** | 744B / 40B active | MIT plus security review for MaaS operators above US$10B revenue | 32 (max) | Agentic coding; also on Amazon Bedrock |
| **Thinking Machines Inkling 2 Small** | 594B / 17B active | Apache 2.0 | 31 | Best Apache 2.0 model of US origin; text and image in; needs at least 500 GB of VRAM |
| **Xiaomi MiMo-V2.6-Pro** | 1.02T / 42B active | MIT | 30 | Omni-modal input; two 8-GPU nodes |
| **MiniMax-M3.1-Flash** | ~428B / 23B active | MiniMax Community License (notice for any commercial use; authorization above US$20M yearly revenue) | 29 | Only if the license fits |
| **Z.ai GLM-5.3-Flash** | 320B / 18B active | MIT | 28 | Smaller self-host candidate for agentic coding; TB 36.97% |
| **Qwen3.8-Flash-Next** | 125B / 6B active + 51B N-gram memory | Qwen Community 1.0 (separate license for any MaaS or coding/office-assistant business) | 28 | Internal use with host-RAM parameter memory |
| **Mistral Large 4** | ~1T / 49B active | Mistral Ecosystem Open-Weight License (separate license for any MaaS business) | 26 (`high`, default) | Internal self-hosting; not for resale without a deal. Reasoning modes are Low, Medium and High, so preview code asking for no reasoning must send low |
| **Qwen4-35B-A3B** | 35B / 3B active + 20B n-gram table | Apache 2.0 | 25 (`xhigh`) | Default single-GPU pick since December 4. The FP8 build needs 39.7 GB of GPU memory for weights plus 20.5 GB of host RAM for the table |
| **Meta Muse Spark Open** | 816B / 42B active | Muse Model License (attribution; separate deal for MaaS above US$20M revenue) | 25 | Text, image, video and audio in. $1.25 / $4.25 on Fireworks |
| **Inkling 2 Mini** | 26.4B / 5.4B effective active | Apache 2.0 | 20 | Small US-origin Apache model; 32 GB or more of VRAM recommended |
| **Qwen3.8-27B / Nanbeige4.3-33B** | 27B / 33B dense | Apache 2.0 | 20 | Single-GPU dense models with no host-RAM table |
| **Reflection AI Beam 1.0** | 501B / 23B active | Apache 2.0 | 18 | A provenance pick, not a capability pick. Beam 2.0 is still in post-training, with no weights |
| **Nanbeige4.3-3B** | 4.17B dense | Apache 2.0 | 15 | Edge tier; text only |
| **Aleph Alpha Bienenelfe 1.1** | 75B / 3.44B active | Apache 2.0 | - | EU-origin with no license gate; German and English; about 78 GB of memory |
| **StepFun Step 5 Preview** | 600B / 27B active | StepFun Model License 1.0 (separate deal for MaaS above US$20M revenue and for any branded device) | - | Superseded by Step 5 (AA 40), which is API-only |
| **NVIDIA Nemotron 3.5 Super VL** | 120B / 12B active | OpenMDW-1.1 | - | NVIDIA-stack open agents with image and video input, on four H100s |

**"Open" in the launch post, no weights to download (as of December 16, 2026):** MiniMax-M4 (AA 47, $0.80 / $3.10) and Z.ai GLM-5.4 (AA 42, $1.40 / $4.40). Both vendors promise weights without a date, and there is no license to read. Gate on the repository and the LICENSE file, not the announcement.

Check the license before the benchmark. Several leading open models carry revenue-gated terms aimed at Model-as-a-Service resellers, and Mistral Large 4 requires a separate license for any MaaS business at any revenue. By weight availability, the best open model trails the best closed model by 18 points (47 vs 65); counting only MIT and Apache licenses, the gap is 24 (41 vs 65). The weight-availability gap was 13 points in early November (46 vs 59), but on AA v5.0.1, so treat the widening as approximate. Open weights no longer win on price by default either: closed Muse Ember 1.1 ties DeepSeek at 41 for about a tenth of the cost per task. They win on control, residency and fine-tuning. Llama 4 shipped only Scout (109B total) and Maverick (about 400B total); there is no Llama 4 8B, 70B or 405B.

---

## Use Case Mapping

<a id="by-application-type-november-2026"></a>
### By Application Type (December 2026)

| Use Case | Recommended Models | Rationale |
|----------|-------------------|-----------|
| **Capability-ceiling research / hardest problems** | GPT-6.3 Astra, then Claude Fable 5.2 | 64 against 65 on AA at under a quarter of the cost per task. Fable stays flat-priced to 1M and leads on ARC-AGI-3 Standard and HLE-Diamond; Astra doubles its input price above 272K |
| **Autonomous Dev** | GPT-6.2 Sol, Claude Opus 5.5; GPT-6.3 Astra for the hard tail | On Terminal-Bench 4.1, Opus 5.5 ties Fable 5.2 at 65.76% for under a third of the run cost, and GPT-6.2 Sol reaches 61.52% for $349. Use Sonnet 5.5 for fleets at effort settings below max |
| **Enterprise RAG** | Claude Sonnet 5.5, Gemini 4 Hydrogen, GPT-6 Luna for extraction | Flat 1M pricing on Sonnet 5.5 (not on Haiku 5.5, which bills 5x above 100K); keep OpenAI prompts under 272K. On Gemini 4, turn cache writes off for single-use prompts from January 12, 2027 |
| **Customer Support** | GPT-6 Luna, Claude Haiku 5.5 | Low latency and cost. Haiku 5.5 only while history plus retrieved context stays under 100K tokens; escalate hard tickets to GPT-6.2 Sol or Sonnet 5.5 |
| **Typed decisions** (routing, moderation, rubric checks) | A decision model, then GPT-6 Luna | Pick OpenAI's Decisions API for data controls and caching, Gemini Decision 2 for audio, video or PDF input. See [Decision Models and Decision APIs](05-decision-models-and-decision-apis.md) |
| **Reasoning / Debug** | Claude Opus 5.5 (`high` or `xhigh`), GPT-6.3 Astra | Effort is the dial; pay for max only where evals show a gain. GPT-6.3 Astra's `persistent` mode scored no better than max on AA (63 vs 64) at 3x the cost |
| **Computer Use** | Claude Opus 5.5, Gemini 4 Hydrogen, GPT-6.3 Astra | OSWorld 2.1 full set (official, December 1): Opus 5 at max effort is the best single model at 44.33% binary. Offline partial scores from Anthropic's November table: Fable 5.2 89.3%, Opus 5.5 87.2%. Haiku 5.5's system card reports 24.4% prompt-injection success on GUI computer use and Fable 5.2's reports 9.2%, so isolate either one |
| **Voice Agents** | `gpt-live-1.1`, `gemini-4-live`, `gpt-realtime-2.1` | `gpt-live-1` retires June 1, 2027, so start on 1.1. Per-minute and per-token billing models differ; see [Realtime Voice Agents](../18-voice-and-audio-agents/01-realtime-voice-agents.md) |
| **Video / Multimodal** | Gemini 4 Hydrogen or Neon; GPT-6.3 Astra for audio and video on OpenAI's own API; GPT-6.2 Sol or Claude Opus 5.5 for image-heavy work | Gemini takes text, image, video, audio and PDF natively. GPT-6.3 Astra reads recordings up to 20 minutes, but only text and images on Bedrock and Google Cloud. GPT-6.2 Sol and current Claude models take text and images only |
| **Private Agent** | DeepSeek V4.1-Flash-1214, Ling-3.2-flash, GLM-5.3-Flash; Qwen4-35B-A3B on one GPU | No license gate on any of them |

### By Constraint

| Constraint | Approach |
|------------|----------|
| **Latency-critical** | Lower effort first: GPT-6.3 Astra at `medium` matches GPT-6.2 Sol at max in under a quarter of the time. Then speed tiers (OpenAI Fast 2x; Ultrafast 3x on GPT-6.2 through February 28, 2027, then 6x, and not offered on GPT-6.3 Astra; Anthropic fast mode 2x on Fable 5.2 and Opus 5.5), small models (GPT-6 Luna, Claude Haiku 5.5 at low effort, GPT-6.1 Terra at `none`), Amazon Ergo on Bedrock (333 tokens/s measured by AA), or self-hosted small models |
| **Long prompts (over 100K tokens)** | Claude Sonnet 5.5, Opus 5.5 or Fable 5.2 (flat to 1M), the Gemini 4 line or Gemini 3.8 Flash (no prompt-length tiers), Muse Ember 1.1 (flat). Avoid Claude Haiku 5.5 above 100K: the whole request bills at 5x, cached tokens included. OpenAI reprices the whole request above 272K and xAI at 200K, though GPT-6 Luna stays cheap even at its $0.20 / $0.75 long-context rate, below Haiku 5.5's $0.50 / $2.50. Llama 4 Scout's 10M window degrades fast past 32K |
| **Nobody is waiting** | Batch at half price for independent calls; OpenAI background windows (beta: 30% off for 2 hours, 40% off for 8) for multi-step agents that need tool results between calls. See [Long-Running and Async Agents](../07-agentic-systems/13-long-running-and-async-agents.md) |
| **Zero-data Leakage** | Self-hosted DeepSeek V4.1-Flash, GLM-5.3-Flash or Qwen4-35B-A3B inside your VPC, or ZDR-eligible APIs (Claude Opus 5.5 and Sonnet 5.5; Amazon Ergo on Bedrock by default). Fable 5.2 qualifies only through Enterprise Frontier Safeguards, a beta that covers the Messages API and excludes HIPAA workloads |
| **Complex Tool Use** | Claude Opus 5.5 or GPT-6.2 Sol (Responses API only for tools). Forced `tool_choice` returns 400 on Opus 5.5, Sonnet 5.5 and Fable 5.1 and 5.2, so use `auto` plus strict tool schemas there; Haiku 5.5 accepts a forced `tool_choice` but answers that turn without thinking |
| **Long-lived regulated workload** | Models with published floors: Opus 5.5 and Sonnet 5.5 not before September 2027, Haiku 5.5 not before October 7, Fable 5.2 not before November 9, GPT-6.3 Astra on Bedrock not before December 11, 2027. Floors are minimums, and dates move both ways: OpenAI pulled its fine-tuning cutoff forward by three weeks, to December 15, 2026. Gemini 4 Carbon, Neon and Hydrogen on Google Cloud have no dates yet, only a promise of at least 45 days' notice |

---

## Cost Analysis

<a id="cost-modeling-november-2026"></a>
### Cost Modeling (December 2026)

| Model | Input / 1M | Output / 1M | Notes |
|-------|------------|-------------|-------|
| **GPT-6.3 Astra / GPT-6.2 Astra** | $8.00 | $40.00 | $16 / $60 for the whole request above 272K; cache read $0.40 |
| **Claude Fable 5.2** | $8.00 | $40.00 | Flat to 1M; cache read $0.20 |
| **Claude Opus 5.5** | $4.00 | $20.00 | Anthropic's default; cache read $0.20 |
| **Gemini 4 Carbon** | $4.00 | $20.00 | Implicit caching only; cache read $0.20 |
| **Meta Muse Wonder** | $4.00 | $20.00 | Cache read $0.20; Muse Wonder Full has no API price |
| **Gemini 4 Neon** | $3.00 | $15.00 | Cache read $0.15 |
| **GPT-6.2 Sol** | $2.00 | $10.00 | $4 / $15 above 272K; cache read $0.10 |
| **Claude Sonnet 5.5** | $2.00 | $10.00 | Flat to 1M; cache read $0.10 |
| **Grok 4.7** | $2.00 | $6.00 | $4 / $12 for every token at or above a 200K prompt |
| **Gemini 4 Hydrogen** | $1.50 | $7.50 | Cache read $0.075 |
| **Qwen4-Max** | $1.50 | $4.50 | International price; cache read $0.075 |
| **Gemini 3.8 Flash** | $0.75 to Dec 31, then $1.50 | $3.75 to Dec 31, then $7.50 | Use the 2027 numbers for anything long-lived |
| **Muse Spark 1.3** | $1.25 | $4.25 | Watch tokens per task |
| **GPT-6.1 Terra** | $1.00 | $5.00 | $2 / $7.50 above 272K; cache read $0.05 |
| **Amazon Ergo 1.0** | $1.00 | $3.00 | Bedrock global; US profile 10% more; no batch discount |
| **DeepSeek V4.1-Flash** | $0.30 peak | $1.20 peak | Half price off-peak |
| **GPT-6 Luna** | $0.10 | $0.50 | Volume tier; $0.20 / $0.75 above 272K |
| **Claude Haiku 5.5** | $0.10 ($0.50 over a 100K prompt) | $0.50 ($2.50 over a 100K prompt) | The over-100K price applies to the whole request, cached tokens included |
| **Muse Ember 1.1** | $0.07 | $0.35 | Flat at any length; cache read $0.002 |

Full rate cards, cache terms and the retirement calendar are in [Pricing and Costs](03-pricing-and-costs.md).

### Cost Comparison Example

Assume 1K input tokens + 500 output tokens per query, Standard tier, no caching:

| Volume | GPT-6.3 Astra / Claude Fable 5.2 | Claude Opus 5.5 | Sonnet 5.5 / GPT-6.2 Sol | Gemini 4 Hydrogen | GPT-6.1 Terra | GPT-6 Luna / Claude Haiku 5.5 | Muse Ember 1.1 |
|--------|-------------|-----------------|------------------------|---------------|---------------|-------------------------------|------|
| 10K queries/mo | $280 | $140 | $70 | $52.50 | $35 | $3.50 | $2.45 |
| 1M queries/mo | $28,000 | $14,000 | $7,000 | $5,250 | $3,500 | $350 | $245 |

*Insight: this table assumes every model spends the same tokens, and they do not. GPT-6.2 Sol and Claude Sonnet 5.5 share a $2 / $10 price, yet at max effort Artificial Analysis measured $1.01 and $10.02 per index task (v5.0.2, December 16, 2026), for scores of 57 and 55. GPT-6.2 Sol and GPT-6.3 Astra sit 4x apart on list price, yet Astra at `medium` effort also costs $1.01 per task at the same score. Price the task at the effort you will ship, not the token.*

---

## Operational Considerations

### Rate Limits and Quotas

| Provider | Tier | Example Limits | Notes |
|----------|------|----------------|-------|
| Anthropic | Start / Build / Scale | Monthly spend caps $500 / $1,000 / $200,000. Scale: 10,000 RPM, 10M ITPM, 2M OTPM for Opus 5.5 and Sonnet 5.5; 4,000 RPM, 4M ITPM, 800K OTPM for Fable 5.x | A spend cap returns 429 `enforced_spend_limit_reached` with no `retry-after` until 00:00 UTC on the 1st. Cache reads do not count toward ITPM |
| OpenAI | Build / Launch / Grow | Per model and tier. OpenAI cut its usage tiers from five to three on October 6, so limits tuned to the old tier numbers need rechecking | Since September 2, traffic that ramps too fast gets 429 `slow_down`; overload returns 503, both with optional `Retry-After` |
| Amazon Bedrock | Service quotas | Output tokens burn TPM quota at 10x on Claude Fable 5.2, Opus 5.5, Sonnet 5.5, Haiku 5.5 and GPT-6 Astra. This throttles you; it does not change the bill | Models in Legacy block new customers, and existing customers can lose access after 15 days idle |
| Meta Model API | Per model | Muse Ember 1.1 was capped at 150 RPM and 3M TPM during its free window, which ended December 15; later limits are not stated | Your maximum output tokens are reserved against the per-minute limit when a request starts, so an unset or high cap causes early 429s |

Check your organization's limits page for exact numbers; they change with tier and model.

### Reliability Patterns

```python
class ReliableModelClient:
    def __init__(self):
        self.providers = {
            "primary": AnthropicClient(model="claude-sonnet-5-5"),
            "fallback1": OpenAIClient(model="gpt-6.2-sol"),
            "fallback2": GoogleClient(model="gemini-4-hydrogen"),
        }

    async def generate(self, prompt: str) -> str:
        for name, client in self.providers.items():
            try:
                return await client.generate(prompt)
            except RateLimitError as e:
                if e.code == "enforced_spend_limit_reached":
                    alert_finops(name)      # hard monthly cap: retrying will not help
                elif e.code == "slow_down":
                    await ramp_down(name)   # traffic grew too fast; back off this provider
                continue
            except ServiceError:            # includes 503 overload
                continue

        raise AllProvidersUnavailable()
```

**Fallbacks must cross vendors.** Anthropic had at least 12 major or critical incidents between August 16 and September 29, 2026, and OpenAI had an outage of about 5 hours 20 minutes across the API, ChatGPT and Codex on September 29. A same-vendor fallback shares the failure. Ramp the fallback rather than shifting all traffic at once: OpenAI, xAI (since December 14) and Meta all return 429s when traffic climbs too fast, even below your nominal quota.

**Failing over mid-conversation needs care, because reasoning is bound to its producer.** Moving up to Claude Fable 5.2 works: on the Claude API it reads thinking blocks from Opus 5.5, Sonnet 5.5, Haiku 5.5 and Fable 5.1. Stepping down does not: no other model reads Fable 5.2's blocks except Mythos 5.2, Haiku 5.5 drops blocks from the larger models, and the API drops them without an error. Rewriting anything before a thinking block returns a 400 on Fable 5.2 for every account (opt out with `prefix_mismatch_behavior: "drop_block"`), and on the earlier Claude 5.5 and 5.1 models for accounts created on or after August 31, 2026. GPT-6.2 and later do not fail; they drop the affected reasoning items and report it in `input_transformations`. Replay history append-only; do not edit it on the way to the fallback.

### Abstraction Layer

```python
class LLMClient:
    """Unified interface for multiple providers."""
    
    def __init__(self, config: dict):
        self.default_model = config["default_model"]
        self.clients = self._init_clients(config)
    
    async def generate(
        self,
        messages: list[dict],
        model: str = None,
        **kwargs
    ) -> str:
        model = model or self.default_model
        client = self._get_client(model)
        
        # Normalize request format
        normalized = self._normalize_request(model, messages, kwargs)
        
        # Call provider
        response = await client.generate(**normalized)
        
        # Normalize response
        return self._normalize_response(response)
    
    def _normalize_request(self, model: str, messages: list[dict], kwargs: dict) -> dict:
        # Handle differences between providers and model generations:
        # - Claude API version 2026-10-21 (the default in current Anthropic SDK majors)
        #   rejects temperature/top_p/top_k on every model; GPT-6.2 and later must omit them
        #   too, and Gemini 4 Carbon ignores them: drop them everywhere
        # - Claude Haiku 5.5 rejects assistant prefill and budget_tokens
        # - Claude Fable 5.2 / Opus 5.5 / Sonnet 5.5 return 400 on forced tool_choice
        #   ("any" or "tool"): send "auto" plus strict tool schemas instead.
        #   Haiku 5.5 accepts a forced tool_choice but returns no thinking block
        # - GPT-6.2 and GPT-6.3 tool calling requires the Responses API; send stable rules as
        #   the first developer message, because top-level instructions bill uncached
        # - Set reasoning effort explicitly: defaults change between versions, GPT-6.2 and later
        #   reject "none", and Gemini 4 on Vertex AI rejects thinking_budget and MINIMAL
        # - Gemini 4: from January 12, 2027 send cache_control {"mode": "off"} on single-use prompts
        # - Count prompt tokens (cached ones included) with the target tokenizer before
        #   choosing a model: Haiku 5.5 reprices above 100K, OpenAI above 272K
        pass
```

---

## Multi-Model Strategies

### Model Routing

```python
class ModelRouter:
    def __init__(self):
        self.classifier = QueryClassifier()
        self.models = {
            "simple": "claude-haiku-5-5",     # $0.10 / $0.50, but only under 100K
            "medium": "gpt-6.1-terra",        # $1 / $5; only at efforts where it beats Sol per task
            "complex": "claude-sonnet-5-5",
            "code": "claude-opus-5-5",
            "long_context": "claude-sonnet-5-5",  # flat price to 1M
            "reasoning": "gpt-6.2-sol"
        }
        # Prompt size (cached tokens included) above which each model
        # bills the WHOLE request at a higher rate
        self.cliffs = {"claude-haiku-5-5": 100_000, "gpt-6.1-terra": 272_000,
                       "gpt-6.2-sol": 272_000}
    
    async def route(self, query: str, context_length: int) -> str:
        # Classify query complexity
        query_type = await self.classifier.classify(query)
        model = self.models[query_type]
        
        # Override for long context: avoid whole-request repricing
        # (5x on Haiku 5.5 above 100K; 2x / 1.5x on OpenAI above 272K)
        if context_length > self.cliffs.get(model, float("inf")):
            return self.models["long_context"]
        
        return model
```

### Cascade Pattern

**The Logic**: Never use a 70B model for a task a 1B model can do. Use a "Router" to score confidence.

```python
class ModelCascade:
    """The 'Efficiency First' Pattern."""
    
    async def generate_optimized(self, query: str):
        # 1. Draft check (SLM / Classifier)
        if is_simple_intent(query):
            return await gpt_6_luna.generate(query)
            
        # 2. Main Generation (Efficient model)
        response = await claude_sonnet_5_5.generate(query)
        
        # 3. Validation / Escalate
        if needs_verification(response):
            return await claude_opus_5_5.generate(
                f"Verify this: {response}", effort="high"
            )
            
        return response
```

**Principal-level Tip:** Implement "Semantic Fallback" where you don't just retry the same model on error, but immediately jump to a larger model or a different provider (OpenAI -> Anthropic) to avoid correlated failures.

---

## Interview Questions

### Q: How do you choose between OpenAI, Anthropic, and Google models for a production application?

**Strong answer:**

"My selection depends on specific requirements:

**For most production workloads**, I start with GPT-6.2 Sol or Claude Sonnet 5.5 at $2 / $10, or Gemini 4 Hydrogen at $1.50 / $7.50 on the Google stack, and compare them at the effort I will actually serve. For agentic coding on the Claude stack I test Claude Opus 5.5 at $4 / $20, which Anthropic recommends as the starting point. I route to GPT-6.3 Astra or Claude Fable 5.2 ($8 / $40) only for tasks my evals show need the ceiling, and I try Astra first because Fable costs over 4x as much per task on the Artificial Analysis index for one more point.

**For long-context applications**, pricing matters as much as window size. Claude Sonnet, Opus and Fable bill flat to 1M, but Claude Haiku 5.5 bills the whole request at 5x once the prompt passes 100K tokens, OpenAI reprices the whole request above 272K, and xAI at 200K. The cliff matters less on some cheap models: GPT-6 Luna at its long-context rate ($0.20 / $0.75) is still cheaper than Haiku 5.5 above its cliff ($0.50 / $2.50). Gemini 4 has no length tiers. I check recall at depth on my own documents before trusting either.

**For cost-sensitive high volume**, GPT-6 Luna or Claude Haiku 5.5 ($0.10 / $0.50, Haiku only for short prompts), with Muse Ember 1.1 ($0.07 / $0.35) as a trial, compared on cost per task rather than per token. If the output is only a label or a score, I test a decision model first, because it charges nothing for output.

**My practical approach:**
1. Prototype with a mid-tier model to validate the use case
2. Evaluate on MY specific task, at the effort level I will ship
3. Build an abstraction layer with cross-vendor fallback so I can switch easily
4. Optimize costs by routing simpler requests to cheaper models
5. Track retirement dates per (model, platform) pair

I never rely solely on benchmark scores. A vendor's headline number reflects its best harness and effort setting; a model that ranks lower on a leaderboard might excel on my domain."

### Q: When would you self-host vs use API providers?

**Strong answer:**

"It is a tradeoff of control vs operational burden.

**Use APIs when:**
- Traffic cannot keep a GPU node busy around the clock (an 8x H100 node runs $19K-27K a month; against GPT-6 Luna it takes tens of millions of requests a month to break even)
- Need latest models immediately
- Team lacks GPU infrastructure expertise
- Variable workload hard to capacity plan
- Time-to-market is critical

**Self-host when:**
- Data cannot leave infrastructure (compliance) and no ZDR or residency option fits
- Sustained volume saturates nodes, priced against a routed API bill rather than frontier list prices
- Need latency under 100ms P99
- Need custom model weights or fine-tuning (OpenAI ended self-serve fine-tuning on December 15, 2026)
- Full control over model behavior and version, with no silent swaps or forced retirements

**Check the license first:** MIT and Apache 2.0 options (DeepSeek V4.1-Flash, Ling-3.2-flash, GLM-5.3-Flash, MiMo-V2.6, Inkling 2, Qwen4-35B-A3B) are clean; Mistral Large 4 needs a separate license for any MaaS business, and Kimi K3 and K3.1 Pro, Amazon Ergo, Tencent Hy4, Muse Spark Open, Step 5 Preview, MiniMax-M3.1-Flash, GLM-5.3, the Qwen community licenses and Mistral Medium 3.5 carry other commercial gates.

**Hybrid often works best:**
- Self-host for high-volume predictable workloads
- API for spikes and specialized models
- API as fallback when self-hosted fails

Hidden costs of self-hosting: GPU procurement, engineering time, model updates, monitoring. Factor in 1-2 dedicated engineers for infrastructure."

### Q: Model versions now ship weekly. How do you keep model selection current without breaking production?

**Strong answer:**

"OpenAI shipped GPT-6.2 Astra on November 17, 2026 and replaced it with GPT-6.3 Astra 24 days later, and Gemini 4 Argon went from GA to rerouted in about two months. I treat model upgrades as a standing pipeline, not a project:

1. **Pin exact model IDs, then verify what is served.** Pinning is necessary but not sufficient: `deepseek-flash` changed builds on October 17 and again on December 14, Google routes `gemini-2.5-pro` to 3.8 Flash since December 1 and `gemini-4-argon` to Carbon from December 15, xAI's retired Grok slugs bill at grok-4.3 rates, and Azure Foundry auto-upgrades even the dated gpt-4o 2024-05-13 to gpt-5.1 on January 14, 2027. Leaving a model unset is worse: Codex CLI's default moved from a $2 / $10 model to the $8 / $40 GPT-6.3 Astra in a December point release. I log the model each response reports and alert when it changes.
2. **Diff the API contract, not just quality.** GPT-6.2 rejects effort `none` and sampling parameters, needs the Responses API for tools, and bills top-level `instructions` at the uncached rate, so an unmoved system prompt quietly becomes full-price input. Fable 5.2 returns 400 on edited history for every account and on the old `computer_20251124` tool outside Bedrock. Opus 5.5, Sonnet 5.5 and Fable 5.2 reject forced `tool_choice`. Haiku 5.5 rejects assistant prefill and bills 5x above 100K tokens. Gemini 4 starts charging for cache writes on January 12, 2027. Each of these breaks code or shifts latency without any quality regression showing up in a benchmark.
3. **Gate every change on my own eval suite at production effort**, including provider-side fixes under an unchanged ID. OpenAI fixed GPT-6 Sol's image understanding on September 25 without a new model name and told customers to rerun image evals.
4. **Shadow, then canary**, comparing cost per task, latency, refusal rate (some Anthropic refusals are billed) and escalation rate, not just a quality score.
5. **Keep a registry of retirement dates per (model, platform)** with alerts at 90, 60 and 30 days. Stated notice periods range from 60 days (Anthropic) and 6 months (OpenAI GA) down to 2 weeks for previews, and real ones can be shorter: about 3 months for OpenAI's GA GPT-4o and GPT-4.1 snapshots and 20 days for `gpt-5.4-cyber`. OpenAI's docs now suggest a CI check that reads `shutdown_date` from the retrieve-model endpoint for both the current model and its replacement.

The cost is a small permanent eval-and-migrate budget. The alternative is discovering the change from an incident."

---

## References

- OpenAI API: https://developers.openai.com/api/docs
- Anthropic API: https://platform.claude.com/docs
- Anthropic models overview: https://platform.claude.com/docs/en/models/overview
- Google AI: https://ai.google.dev/
- Artificial Analysis: https://artificialanalysis.ai/
- Arena (formerly LMArena): https://arena.ai/
- Terminal-Bench 4.1 leaderboard: https://www.tbench.ai/leaderboard/terminal-bench/4.1

---

*Previous: [Pricing and Costs](03-pricing-and-costs.md) | Next: [Decision Models and Decision APIs](05-decision-models-and-decision-apis.md)*
