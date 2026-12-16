# Model Taxonomy

This chapter provides a comprehensive guide to the model landscape as of **December 16, 2026**, covering model families, capabilities, and selection criteria for production systems.

> **Last verified: December 16, 2026.** The model landscape evolves rapidly. Always cross-check with provider pricing pages and release notes.
>
> **December 2026 headline (November 6 to December 16): the ceiling got cheaper, and the $2 tier caught last quarter's ceiling.**
>
> - **OpenAI** shipped **GPT-6.2 Astra** and **GPT-6.2 Sol** (November 17), then **GPT-6.3 Astra** (December 11). Both Astras cost $8/$40 against GPT-6 Astra's $10/$50. GPT-6.2 Sol stays at $2/$10 and scores 57 on the Artificial Analysis (AA) index at $1.01 per task.
> - **Anthropic** shipped **Claude Fable 5.2** (November 9) at $8/$40, exactly 2x Opus 5.5 with the same $0.20 cache read. It is first on AA at 65, and costs $26.54 per index task to get there.
> - **Google** finished the Gemini 4 line: **Carbon** (November 10, $4/$20), **Hydrogen** (November 12, $1.50/$7.50), and **Neon** (November 18, $3/$15). Neon outscores the pricier Carbon (62 vs 60). Argon lasted two months: since December 15 the Gemini API routes it to Carbon, per Google's notice.
> - **Meta** shipped **Muse Ember 1.1** (December 8, $0.07/$0.35), a closed model that ties the best MIT-licensed open model on AA (41) at about a tenth of the cost per task.
> - **Open weights:** Kimi K3.1 Pro (47) still leads, now labeled open by AA. DeepSeek swapped a new build behind `deepseek-flash` on December 14, Amazon Ergo (December 1) leads US open weights at 38, and Tencent Hy4 and the first Qwen4 weights landed. MiniMax-M4 and GLM-5.4 promise weights and have none to download yet.
> - **Already gone:** Claude Sonnet 4.5 on the Claude API, Opus 4.8 fast mode, OpenAI's `gpt-5` and `o3` families, OpenAI Evals, and OpenAI self-serve fine-tuning, which closed December 15, three weeks before its published date.
> - **Next to hit a bill or a pager:** Gemini 3.6 to 3.8 Flash prices double January 1, 2027; Gemini 4 starts charging for cache writes January 12; GPT-4o and GPT-4.1 snapshots shut down January 14; Claude Opus 4.5 retires January 22. See the [Retirement Calendar](#retirement-calendar-as-of-december-16-2026).
>
> The October and early November headlines moved to [Release History](#release-history-2026).

## Table of Contents

- [Model Categories](#model-categories)
- [Frontier Models (December 2026)](#frontier-models-december-2026)
- [Reasoning Models](#reasoning--math)
- [Open Source Models](#open-source-models)
- [Specialized Models](#specialized-models)
- [Embedding Models](#embedding-models)
- [Model Selection Framework & Semantic Routing](#model-selection-framework)
- [Sovereign AI & Data Residency](#sovereign-ai-and-data-residency)
- [Capability Comparison](#capability-comparison)
- [Interview Questions](#interview-questions)
- [Release History (2026)](#release-history-2026)
- [References](#references)

---

## Model Categories

<a id="by-capability-level-november-2026"></a>
### By Capability Level (December 2026)

| Tier | Characteristics | Examples | Use Case |
|------|-----------------|----------|----------|
| **Frontier** | Highest capability ceiling; $3/$15 to $8/$40, or gated | Claude Fable 5.2, GPT-6.3 Astra, GPT-6.2 Astra ($8/$40); Claude Opus 5.5, Gemini 4 Carbon, Meta Muse Wonder ($4/$20); Gemini 4 Neon ($3/$15); gated: Claude Mythos 5.2, GPT-6 Rosalind, GPT-6-Cyber; subscription only: Muse Wonder Full | Hardest reasoning, long-horizon agents, ceiling-bound coding |
| **Workhorse ($1 to $2 input)** | Near-frontier agentic quality at mid-tier price | GPT-6.2 Sol, Claude Sonnet 5.5 ($2/$10), Gemini 4 Hydrogen ($1.50/$7.50), GPT-6.1 Terra ($1/$5), Grok 4.7 ($2/$6), Muse Spark 1.3 ($1.25/$4.25), Qwen4-Max ($1.50/$4.50) | Production agents, coding at scale, the default routing tier |
| **Fast/Efficient** | Lowest cost per token, high volume | GPT-6 Luna, Claude Haiku 5.5 (under 100K-token prompts), Muse Ember 1.1, Gemini 3.8 Flash, DeepSeek V4.1-Flash | Classification, extraction, routing, high-volume streaming |
| **Previous Generation (still served)** | Well characterized, often superseded within weeks | Claude Fable 5.1 / Opus 5 / Sonnet 5, GPT-6 Astra, GPT-6.1 Sol, GPT-5.6 Sol / Terra / Luna, Claude Opus 4.8, Claude Haiku 4.5, Gemini 3.6 Flash | Workloads that value stable, already-evaluated behavior |
| **Small/Edge** | Private, edge, single GPU | Qwen4-35B-A3B, Gemma 4 (12B, E4B), Qwen3.8-27B, Nanbeige4.3-3B, IBM Granite 4.2 | Local privacy, on-device, single-GPU serving |
| **Reasoning-Heavy** | Extended internal reasoning at high effort | GPT-6.3 Astra (xhigh/max), Claude Fable 5.2, Gemini 4 Neon at `xhigh`, Claude Opus 5.5 at high effort, DeepSeek V4.1-Flash (effort 1-100) | Math, code debugging, multi-step logic |

List price no longer sorts the tiers on its own. GPT-6.3 Astra at `medium` matches GPT-6.2 Sol at `max` on both AA score (57) and cost per task ($1.01), and finishes in 2.2 minutes instead of 10.0, so "which model" is now "which model at which effort". The fast tier has its own trap: Claude Haiku 5.5 matches GPT-6 Luna at $0.10/$0.50 below a 100,000-token prompt and costs 5x on the whole request above it.

<a id="by-reasoning-mode-november-2026"></a>
### By Reasoning Mode (December 2026)

| Mode | Capability | Models | Use Case |
|------|------------|--------|----------|
| **Minimal reasoning** | The fastest path the model allows | GPT-6.1 Terra at `none`, GPT-6.2 Sol at `low`, GPT-6 Luna at its lowest effort, Gemini 4 Hydrogen and 3.8 Flash at `low`, Claude Haiku 5.5 at `low`, Claude Sonnet 5.5 at `between_tools` | Chat, simple extraction |
| **Always-on reasoning** | Thinking cannot be switched off | Claude Fable 5.2 and Opus 5.5 (adaptive thinking always on), GPT-6.2 and GPT-6.3 (no `none` effort; `low` to `max`) | Math, code debugging, planning |
| **Dial-controlled** | Effort or thinking level per request | GPT-6.2 Sol and GPT-6.3 Astra (`low` to `max`), GPT-6.1 Terra (`none` to `max`, default `medium`), Claude Opus 5.5 and Haiku 5.5 (default `medium`), Gemini 4 (`low` to `high`, plus `xhigh` on Neon and Hydrogen), DeepSeek V4.1-Flash (1-100) | Variable-complexity tasks |
| **Deadline-controlled** [beta] | A time budget instead of an effort level | GPT-6.3 Astra persistent reasoning (up to 24 hours per turn; see [Long-Running and Async Agents](../07-agentic-systems/13-long-running-and-async-agents.md)) | Hard problems where the model can check its own progress |

**The off switch is going away.** Sonnet 5.5 returns a 400 on `thinking: {type: "disabled"}`, Opus 5.5 and Fable 5.2 cannot disable thinking, and Haiku 5.5 rejects `budget_tokens`. OpenAI dropped `none` from GPT-6.2 and later; GPT-6.1 Terra still has it. Sampling knobs are gone almost everywhere too. Under Claude API version `2026-10-21`, `temperature`, `top_p`, and `top_k` return a 400 at any value on every model (earlier versions reject non-default values on Claude 4.7 and later), and the SDK and CLI majors that followed it (Python 2.0.0, TypeScript 1.0.0, Go 2.0.0, Java 3.0.0, C# 13.0.0, PHP 1.0.0, Ruby 2.0.0, `ant` CLI 2.0.0) send that version by default, so a routine SDK upgrade can break sampling code on older models. GPT-6.2 and 6.3 reject sampling parameters and Gemini 4 Carbon ignores them.

Effort is now the control surface, and its defaults are not portable: Opus 5 defaulted to `high` and Opus 5.5 to `medium`, Muse Ember defaults to `max`, OpenAI does not state GPT-6.3 Astra's default, and Amazon Ergo accepts `low` to `max` and ignores them. Set it explicitly on every route, and check that it does something.

---

<a id="frontier-models-november-2026"></a>
## Frontier Models (December 2026)

### Claude Opus 5.5 (Anthropic) - September 2026

| Attribute | Value |
|-----------|-------|
| Model ID | `claude-opus-5-5` (Bedrock: `anthropic.claude-opus-5-5`) |
| Context Window | 1M tokens; 128K max output (300K on Batch with the beta header) |
| Input / Output Cost | $4.00 / $20.00 per 1M (Opus 5: $5 / $25) |
| Cache / Batch | Cache write $5.00 (5 min) or $8.00 (1 hr); cache read $0.20 (0.05x input); Batch $2 / $10; minimum cacheable prompt 512 tokens |
| Fast mode | $8 / $40 per 1M, out of research preview since October 15; on the Claude API, Claude Models on Google Cloud (Anthropic managed), and Foundry's Azure-hosted deployments; not on Batch. Microsoft's lifecycle table lists its `claude-opus-5-5-fast` deployment for January 15, 2027 with no replacement; Anthropic has published no matching notice, so ask Microsoft |
| Thinking | Adaptive thinking always on (cannot be disabled); default effort `medium` (Opus 5 defaulted to `high`) |
| Availability | Claude API, Amazon Bedrock, Google Cloud (Google managed or Anthropic managed), Microsoft Foundry, Claude Platform on AWS; zero data retention available |
| Benchmarks | Independent: AA Intelligence Index v5.0.2 59 (max, with fallback) at $10.04 and about 26 minutes (estimated model time) per task; Terminal-Bench 4.1 leaderboard 65.76% at max in Claude Code ($4,719 for the run), level with Fable 5.2 and behind GPT-6.3 Astra (68.18%). Anthropic-reported: GDPval-AA v2.1 1846 Elo; HLE with tools 67.7%; OSWorld 2.1 partial 81.8% at launch, 87.2% on the offline set in the Fable 5.2 post (different sets, do not mix) |
| Released | September 22, 2026 (knowledge cutoff June 2026; retirement not sooner than September 22, 2027) |

**What it is:** the model Anthropic's docs tell you to start with, and the reason to think twice before paying for the ceiling. Move up to Fable 5.2 only when Opus 5.5 at `xhigh` or `max` still falls short in your evals: on Terminal-Bench 4.1 the two score the same, and Opus 5.5 does it for under a third of the run cost. Anthropic claims about 40% lower cost than Opus 5 on typical workloads (vendor-reported).

**Migration traps from Opus 5:** the default effort dropped from `high` to `medium`, so an unpinned upgrade changes both latency and quality; forced `tool_choice` (`any` or `tool`) returns a 400; thinking blocks are bound to the producing model and conversation; and on the Claude API and Google Cloud only `computer_toolset_20260801` is accepted for computer use. Opus 5.5 adds a biology safety classifier alongside the cyber one. When safeguards intervened during Anthropic's evals, cyber tasks were completed by Opus 4.8 and biology and frontier-LLM-development tasks by Opus 5, so the headline scores belong to a routed system, not one set of weights.

### Claude Sonnet 5.5 (Anthropic) - September 2026

| Attribute | Value |
|-----------|-------|
| Model ID | `claude-sonnet-5-5` |
| Context Window | 1M tokens; 128K max output |
| Input / Output Cost | $2.00 / $10.00 per 1M (unchanged from Sonnet 5) |
| Cache / Batch | Cache write $2.50 (5 min) or $4.00 (1 hr); cache read $0.10 (0.05x, cut from $0.20 on October 7); Batch $1 / $5 |
| Thinking | Adaptive thinking on by default; the lowest setting is `between_tools` (accepted at `high` effort or below), and `thinking: {type: "disabled"}` returns a 400. Default effort `high` on the API, medium in Claude Code and the Claude apps |
| Availability | Claude API, Bedrock, Google Cloud, Foundry, Claude Platform on AWS; zero data retention available |
| Benchmarks | Independent: AA Intelligence Index v5.0.2 55 (max, with fallback) at $10.02 per task; Terminal-Bench 4.1 leaderboard 63.94% at max ($7,334 for the run). Anthropic-reported, with Opus 5.5 in parentheses: CursorBench 4.0 55.5% (57.8%), GDPval-AA v2.1 1844 (1846), OSWorld 2.1 partial 80.1% (81.8%), HLE with tools 64.5% (67.7%), FrontierCode 1.1 46.2% at max effort (54.4%) |
| Released | September 28, 2026 (knowledge cutoff June 2026; retirement not sooner than September 28, 2027) |

**What it is:** a $2/$10 model within a few points of the flagship on most of Anthropic's own agentic evals. The independent cost numbers spoil the obvious conclusion. At `max` effort Sonnet 5.5 saves nothing: it costs $10.02 per AA task against $10.04 for Opus 5.5 and scores 4 points lower, and its Terminal-Bench 4.1 run cost more ($7,334 vs $4,719). Equal cost at half the list price means it burns roughly twice the tokens. Use Sonnet 5.5 at the lower effort your evals accept, where the saving is real, and note that quality drops fast as you turn it down (on AA v5.0 it scored 41 at `high` against 52 for Opus 5.5). Anthropic claims 30%+ faster output than Sonnet 5 and up to 30% lower cost per task (vendor-reported), and the October 7 cache-read cut to 0.05x makes long agent loops cheaper still.

**Breaking changes vs Sonnet 5:** disabling thinking returns a 400 (send `between_tools` instead); forced tool use returns a 400; thinking blocks are bound to the model, the conversation, and the producing account (blocks sent from an unlinked account are dropped and recorded as `organization_binding_mismatch`); `computer_20251124` is rejected on the Claude API and Google Cloud; and `temperature`, `top_p`, and `top_k` return a 400 (at non-default values on older API versions, at any value on `2026-10-21`). Sonnet 5 became a legacy model three months after launch.

### Claude Fable 5.2 and Mythos 5.2 (Anthropic) - November 2026

| Attribute | Value |
|-----------|-------|
| Model IDs | `claude-fable-5-2` (GA); `claude-mythos-5-2` (limited access, for organizations in Anthropic's Cyber and Life Sciences verification programs; not on Claude Platform on AWS) |
| Relationship | Same model, different safeguards; Mythos 5.2 is the more permissive variant |
| Input / Output Cost | $8.00 / $40.00 per 1M, flat (Fable 5.1: $10 / $50) |
| Cache / Batch | Cache write $10 (5 min) or $16 (1 hr); cache read $0.20 (0.025x); Batch $4 / $20 |
| Fast mode | $16 / $80 per 1M, up to 2.5x output speed, `speed: "fast"` with no beta header; not on Batch |
| Context Window | 1M tokens; 128K max output |
| Thinking | Adaptive thinking always on; default effort `high` on the API, `medium` in Claude apps and Claude Code |
| Data handling | 30-day retention required. The route around it is Enterprise Frontier Safeguards (EFS, beta since November 23): zero data retention with encrypted safety data in your own bucket, Messages API only, not HIPAA eligible, and not available to organizations with a BAA |
| Availability | Claude API, Claude Platform on AWS, both Google Cloud offerings, Foundry (Anthropic-hosted only), and Bedrock through `bedrock-runtime` only, with no `bedrock-mantle` |
| Benchmarks | Independent: AA Intelligence Index v5.0.2 65 (max, with fallback), first, at $26.54 and about 42 minutes (estimated model time) per task; Terminal-Bench 4.1 leaderboard 65.76% at max ($16,493 for the run), tied with Opus 5.5; HLE-Diamond 72.4, first (Scale Labs, high effort); ARC-AGI-3 81.2% Standard / 97.7% Provider Adapter (ARC Prize). Anthropic-reported: FrontierCode 2.0 49.1% at xhigh vs 45.5% for Opus 5.5; HLE with tools 74.2% |
| Released | November 9, 2026 (knowledge cutoff June 2026; retirement not sooner than November 9, 2027) |

**What it is:** the highest measured score you can buy, at a price that is hard to justify by default. Fable 5.2 is now exactly 2x Opus 5.5's list price with the same $0.20 cache read, so cache-heavy loops see a smaller gap than the list suggests. Per task the gap is larger: $26.54 against $10.04 for Opus 5.5 and $6.13 for GPT-6.3 Astra, which scores one point lower. Anthropic also recommends it as an advisor or orchestrator over cheaper models, which is usually the better way to spend it.

**Four breaks from Fable 5.1:**
1. A failed prefix check (you edited something before a thinking block) returns 400 on every account, not only newer ones. Opt out with `prefix_mismatch_behavior: "drop_block"` and the `thinking-binding-controls-2026-08-01` header.
2. Only Fable 5.2 and Mythos 5.2 can read each other's thinking blocks. Switching down, including a safeguard fallback to Opus, drops them silently. Switching up works on the Claude API and Google Cloud (Google managed): 5.2 reads blocks from Opus 5.5, Sonnet 5.5, Haiku 5.5, and Fable 5.1. Escalate mid-conversation; step down only at a task boundary.
3. `computer_20251124` returns 400 everywhere except Bedrock. Use `computer_toolset_20260801`.
4. As an advisor-tool executor, 5.2 accepts only a 5.2 advisor. As an advisor, it works with every executor.

**Safeguard fallback is an API contract.** Blocked cyber requests are answered by Opus 4.8 and biology by Opus 5, if you ask for it:

```mermaid
flowchart LR
    A["Request to claude-fable-5-2"] --> B{"Safeguard classifier"}
    B -->|"pass"| C["Fable 5.2 response"]
    B -->|"refusal"| D["HTTP 200, stop_reason refusal, stop_details names the policy area"]
    D -->|"fallbacks: default (beta)"| E["Server retries on Opus 4.8 (cyber) or Opus 5 (biology)"]
    D -->|"SDK middleware or custom retry"| F["Your router picks the model"]
```

Refusals that arrive before any output in the `bio`, `frontier_llm`, and `reasoning_extraction` categories are billed (other categories are not), mid-stream refusals bill the input plus the output already streamed, and fallback credit refunds the prompt-cache cost of switching models. Budget for refusals, and route on `stop_reason`, not HTTP status. Anthropic reports about 55% fewer blocks than on Fable 5.1, but the `cyber` category can now also cover research aimed at breaking widely used cryptography (on Fable 5.2, Mythos 5.2, and Opus 5.5), so benign math can trip it. A separate `cryptanalysis` value exists; handle both.

### Claude Fable 5.1 and Mythos 5.1 (Anthropic) - September 2026

**Status:** superseded by Fable 5.2 on November 9, which is 20% cheaper on input and output and also reads cache at 0.025x. Still served.

| Attribute | Value |
|-----------|-------|
| Model IDs | `claude-fable-5-1` (Bedrock `anthropic.claude-fable-5-1`); `claude-mythos-5-1` (limited availability through the verification programs) |
| Input / Output Cost | $10.00 / $50.00 per 1M |
| Cache / Batch | Cache write $12.50 (5 min) or $20.00 (1 hr); cache read $0.25 (0.025x input, down from $1.00 on Fable 5); Batch $5 / $25 |
| Context Window | 1M tokens at standard pricing; 128K max output |
| Thinking | Adaptive thinking always on; default effort `high` |
| Data handling | 30-day retention required; not available under zero data retention unless Anthropic expressly authorizes it, or through EFS (beta) |
| Released | September 1, 2026 (knowledge cutoff June 2026; retirement not sooner than September 1, 2027) |

**When to stay:** only while a harness still depends on behavior 5.2 removed, such as the older `computer_20251124` tool. Claude Code 2.1.345 and later also falls back to it when Fable 5.2 refuses a cryptography message.

**Provenance applies across the line.** Anthropic's statistical text watermark shipped with Fable 5.1 and reached older models in two steps: Mythos 5, Opus 4.7, and Sonnet 4.6 on November 3, then Opus 4.6, Opus 4.5, Sonnet 4.5, and Haiku 4.5 on November 16, on supported platforms only. Text generated with a non-default `temperature`, `top_p`, or `top_k` may carry no mark, so check model and sampling settings before relying on vendor marking for disclosure duties. Media retrieved through the Files API carries signed C2PA Content Credentials.

### Claude 5.5 / 5.1 Migration Checklist

| Change | Applies to | What breaks | Do this instead |
|---|---|---|---|
| Forced `tool_choice` (`any` or `tool`) returns 400 | Fable 5.1 and 5.2, Mythos 5.1 and 5.2, Opus 5.5, Sonnet 5.5 (Haiku 5.5 accepts it, but the response starts with the tool call and has no thinking block) | Structured extraction that forces a tool call | `auto` plus strict tool use, or structured outputs |
| Thinking blocks bound to model and conversation | Fable 5.1 and 5.2, Opus 5.5, Sonnet 5.5, Haiku 5.5 (Mythos 5.1 skips the prefix check); Fable 5.2, Mythos 5.2, Sonnet 5.5, and Haiku 5.5 also bind blocks to the producing account | Replaying history to another model silently drops reasoning, and no model outside the 5.2 pair can read Fable 5.2's blocks; editing anything before a thinking block returns 400, on every account for Fable 5.2 and on accounts created on or after August 31, 2026 for the earlier models | Treat history as append-only and replay it through the producing account; opt into `prefix_mismatch_behavior: "drop_block"` with the `thinking-binding-controls-2026-08-01` beta header |
| Thinking cannot be disabled | Opus 5.5, Fable 5.1 and 5.2; Sonnet 5.5's floor is `between_tools` | Latency budgets that assumed thinking off | Set effort explicitly and re-measure latency |
| Default effort changed | Opus 5.5 is `medium` (Opus 5 was `high`) | Silent quality and latency shift on upgrade | Pin effort on every request |
| `computer_20251124` rejected | Opus 5.5 and Sonnet 5.5 on the Claude API and Google Cloud; Fable 5.2 everywhere except Bedrock | Computer-use agents on the old tool version | Move to `computer_toolset_20260801` |
| Pre-output refusals billed in three categories | All platforms since September 24 | Cost models that treat refusals as free | Track `stop_reason: "refusal"` as a cost line |
| Sampling parameters return 400 at any value; `document` blocks in assistant messages and `citations` on user text blocks return 400 | Every model under API version `2026-10-21`, which all eight new SDK and CLI majors (Python 2.0.0, TypeScript 1.0.0, Go 2.0.0, Java 3.0.0, C# 13.0.0, PHP 1.0.0, Ruby 2.0.0, `ant` CLI 2.0.0) send by default; on Bedrock the version works only for Claude 4.7 and later | Code that set `temperature` or `top_p` explicitly, even to defaults, on any Claude model | Drop the parameters, then pin the SDK major and API version so the upgrade is a deliberate change |
| Haiku 4.5 to Haiku 5.5 | Fast-tier migrations | `budget_tokens`, sampling parameters, and assistant prefill return 400; about 30% more tokens for the same text, and earlier turns' thinking blocks now stay in context as input; the high-resolution image tier bills a 2000x1500 image at about 2.5x the visual tokens; prompts over 100K tokens bill 5x on the whole request; thinking blocks are account-bound and prefix-checked (Haiku 4.5 ran neither check); no Priority Tier | Replace prefill with structured outputs, re-count text and image tokens with the new model, route long prompts elsewhere, keep history append-only, and plan capacity separately from any Haiku 4.5 Priority Tier commitment |

Two smaller changes trip harnesses: text between tool calls now arrives in `thinking` blocks that are empty at the default `display: "omitted"` (the `display: "updates"` beta returns the text), and supporting betas shipped for per-message effort and turn-scoped system messages, compaction on demand (`compact-2026-09-04`), and inline tool definitions mid-conversation without cache loss (`inline-tools-2026-09-15`). **Message threads** (beta, `message-threads-2026-08-12`) store the conversation, system prompt, and tools on the server so later requests send only new messages. Threads expire 5 minutes after the last request, can return 404 `thread_not_found`, are not ZDR eligible, and do not run on Bedrock or Google-managed Google Cloud, so keep your own copy of history: the thread is a cache, not the system of record. **Async tools** (December 9, GA on the Messages API for Opus 4.8, the Claude 5 generation, and later) let you answer a slow tool call with `status: "running"` and deliver the result later; the design rules are in [Long-Running and Async Agents](../07-agentic-systems/13-long-running-and-async-agents.md).

### Claude Haiku 5.5 (Anthropic) - October 2026 NEW

| Attribute | Value |
|-----------|-------|
| Model ID | `claude-haiku-5-5` (Bedrock: `anthropic.claude-haiku-5-5`) |
| Context Window | 1M tokens; 128K max output |
| Price, prompt up to 100,000 tokens | $0.10 / $0.50 per 1M; cache write $0.125 (5 min) or $0.20 (1 hr); cache read $0.01; Batch $0.05 / $0.25 |
| Price, prompt over 100,000 tokens | $0.50 / $2.50 per 1M; cache write $0.625 or $1.00; cache read $0.05; Batch $0.25 / $1.25. Applies to the **whole request**, and prompt length counts cache reads and cache writes |
| Thinking | Adaptive thinking, effort `low` to `max`, default `medium`; `budget_tokens` returns a 400. Unlike Opus 5.5 and Sonnet 5.5, it accepts a forced `tool_choice`, but the response then starts with the tool call and has no thinking block |
| Breaking changes vs Haiku 4.5 | `budget_tokens`, `temperature`, `top_p`, `top_k`, and assistant prefill return 400; the newer tokenizer produces about 30% more tokens for the same text; the high-resolution image tier costs about 2.5x the visual tokens for a 2000x1500 image; thinking blocks are bound to the producing account and prefix-checked; Priority Tier is not supported |
| Availability | Claude API, Bedrock, Google Cloud, Microsoft Foundry, Claude Platform on AWS |
| Benchmarks | Independent: Terminal-Bench 4.1 leaderboard 40% at max; AA Intelligence Index v5.0 36 (max), an older index version that does not sit beside the v5.0.2 scores in this chapter. Anthropic-reported: OSWorld 2.1 offline subset 72.4% (partial credit) |
| Safety | System card: Gray Swan prompt-injection attack success within 15 attempts 7.1% overall and 24.4% on GUI computer use |
| Released | October 7, 2026 (retirement not sooner than October 7, 2027) |

**What it is:** Anthropic's fast tier at GPT-6 Luna's list price, with independent scores well above Luna's (Terminal-Bench 4.1: 40% vs 15.15%; AA v5.0: 36 vs 28; all at max effort). It is also the first Claude 4.6-or-later model with a long-context price cliff, and the cliff is harsher than OpenAI's. On GPT-6 Luna, crossing 272K input doubles input and multiplies output by 1.5; on Haiku 5.5, crossing 100K multiplies every token type by 5. A 99K-token prompt with 1K of output costs about $0.0104; a 101K-token prompt with the same output costs about $0.053. Because cache reads count toward the threshold, a cached 120K-token prefix still bills every request at the higher rate.

**Three design consequences.** First, prompt-length routing is now a cost control on Anthropic, not just on OpenAI and xAI: keep Haiku 5.5 traffic under 100K, and send longer prompts to Sonnet 5.5 (flat $2/$10 to 1M) or GPT-6 Luna (long-context $0.20/$0.75). Second, the tokenizer moves the line: a prompt that measured 80K tokens on Haiku 4.5 is roughly 104K on Haiku 5.5, and thinking blocks from earlier turns now stay in context as input (Haiku 4.5 kept only the latest turn's), so multi-turn conversations reach the cliff sooner. Re-count with the new model before trusting old prompt-size dashboards. Third, the prompt-injection numbers are high for a model you might put on a browser or desktop: about one GUI computer-use attack in four succeeds within 15 attempts, so keep Haiku 5.5 agents behind the same isolation and human-approval gates as larger models.

### Claude Haiku 4.5 (Anthropic) - October 2025, Superseded by Haiku 5.5

Still Active on the Claude API with no deprecation notice as of December 16. Its floor ("not sooner than October 15, 2026") has passed, and Anthropic's 60-day minimum notice means mid-February 2027 is the earliest it could retire there (our arithmetic, not an announcement). Microsoft moved its Foundry date from November 15, 2026 to February 22, 2027. At $1/$5 with a 200K window it costs 10x Haiku 5.5 below 100K tokens; the remaining reasons to stay are behavioral (assistant prefill, `budget_tokens`, the older tokenizer) or contractual (a Priority Tier commitment, which Haiku 5.5 does not support), so treat them as migration work rather than a reason to keep paying 10x.

### Claude Opus 5 (Anthropic) - July 2026, SUPERSEDED by Opus 5.5

| Attribute | Value |
|-----------|-------|
| Model ID | `claude-opus-5` |
| Context Window | 1M tokens (default and max; 128K max output) |
| Input / Output Cost | $5.00 / $25.00 per 1M (unchanged from Opus 4.8) |
| Fast mode | $10.00 / $50.00 per 1M, about 2.5x faster (research preview) |
| Benchmarks | SWE-Bench Pro v2 (Scale, September 22): 99.4% on the saturated public split and 81.6% (222/272) on the private set, the top private score Scale published. OSWorld 2.1 official board (updated December 1): 44.33 binary / 77.67 partial at max, still the best single-model entry |
| Released | July 24, 2026 (Claude API, Claude Code, Claude Cowork; new default on Claude Max) |

**What it is:** The Opus line's generational successor at unchanged pricing, aimed at long-horizon agentic coding and computer use. Beta features include mid-conversation tool changes and automatic fallback routing. The dual-price Fast mode continues the pattern Opus 4.8 introduced: one model, two latency tiers.

**Status:** Superseded by Opus 5.5 on September 22 at a lower price ($4/$20 vs $5/$25). Still available as a legacy model, and the one that answers when Fable 5.2's biology safeguard blocks a request and you enabled fallback.

### Claude Sonnet 5 (Anthropic) - June 2026, SUPERSEDED by Sonnet 5.5

| Attribute | Value |
|-----------|-------|
| Model ID | `claude-sonnet-5` |
| Context Window | 1M tokens per third-party coverage (not stated in the launch post) |
| Input / Output Cost | $2.00 / $10.00 per 1M (permanent since August 10, 2026) |
| Cache / Batch | Cache write $2.50 per 1M (5 min) or $4.00 (1 hr); cache hit $0.20; Batch API $1.00 / $5.00 |
| Positioning | The most agentic Sonnet at launch: planning, browser and terminal tool use, autonomous operation approaching Opus 4.8 at lower cost |
| Safety posture | Cyber safeguards on by default; deliberately reduced cybersecurity capability relative to Opus-class models |
| Released | June 30, 2026 (default model across consumer and developer products same day) |

**What it is:** The production workhorse that replaced Sonnet 4.6 as the default. On August 10, 2026 Anthropic made the introductory $2/$10 rate permanent and canceled the September 1 increase to $3/$15, so Sonnet 5 is permanently cheaper than the Sonnet 4.6 it succeeded (still $3/$15).

**Status:** Superseded by Sonnet 5.5 on September 28 at the same price; still available as legacy. Claude Sonnet 4.5 (`claude-sonnet-4-5-20250929`) retired on the Claude API on November 30, 2026, and requests to it now error. Bedrock runs its own clock: public extended access from January 8, 2027 and end of life April 8, 2027 (April 27 in GovCloud).

### Claude Fable 5 (Anthropic) - June 2026, SUPERSEDED by Fable 5.1

| Attribute | Value |
|-----------|-------|
| Model ID | `claude-fable-5` |
| Context Window | 1M tokens (Opus 4.7 tokenizer; roughly 30% more tokens than pre-4.7 models for the same text) |
| Max Output | 128K tokens |
| Input Cost | $10.00 / 1M tokens |
| Output Cost | $50.00 / 1M tokens |
| Thinking | Adaptive thinking, always on (no separate extended-thinking toggle) |
| Multimodal | Text + Vision (new state of the art on vision tasks per Anthropic) |
| Benchmarks | State of the art on nearly all tested benchmarks per Anthropic; highest frontier score on Cognition's FrontierCode, highest on the Hebbia Finance Benchmark, ViBench, and CursorBench. Standard numeric scores (SWE-bench, GPQA) were not published in the launch post. |
| Released | June 9, 2026 (GA on Claude API, Claude Platform on AWS, Amazon Bedrock, Vertex AI, Microsoft Foundry) |

**What it is:** A Mythos-class model made safe for general availability. Until then the Mythos line (SWE-bench Verified 93.9% on Mythos Preview) was restricted to ~11 Project Glasswing partners over dual-use cybersecurity concerns. Fable 5 brought that capability tier to everyone by pairing it with conservative safeguards.

**The Opus 4.8 fallback safeguard:** When Fable 5's classifiers detected a request in one of three categories (offensive cyber techniques, bioweapon-adjacent biology and chemistry, or attempts to distill the model), the response was delegated to **Claude Opus 4.8** and the user was informed. Anthropic said this triggered in under 5% of sessions and was deliberately tuned conservative, so some harmless requests got caught. Architecturally this is a production example of **model-tier routing as a safety control**, not just a cost control. Fable 5.1 turned it into the explicit, billable API contract described above.

**Considerations:** $10/$50 with $1.00 cache reads, and a 30-day data retention requirement that matters for compliance reviews. Fable 5.2 is cheaper on every line ($8/$40, $0.20 cache reads), so there is no reason to start new work on Fable 5.

### Claude Mythos 5 (Anthropic) - June 2026, SUPERSEDED by Mythos 5.1

| Attribute | Value |
|-----------|-------|
| Model ID | `claude-mythos-5` |
| Status | Limited availability at launch: Project Glasswing partners and select biology researchers |
| Relationship | Same underlying model as Fable 5 with safeguards lifted in some areas |
| Pricing | $10 / $50 per 1M (less than half of Mythos Preview) |
| Released | June 9, 2026 |

**Why it matters:** Succeeded Claude Mythos Preview at comparable or somewhat stronger capability and much lower price. The Fable/Mythos split formalized a two-track release pattern: one safeguarded general release, one unrestricted release for vetted defenders. Mythos 5.1 and 5.2 continue it.

### Claude Opus 4.8 (Anthropic) - May 2026, Legacy

| Attribute | Value |
|-----------|-------|
| Context Window | 1M tokens (standard pricing across the full window) |
| Input Cost | $5.00 / 1M tokens (same as 4.7) |
| Output Cost | $25.00 / 1M tokens (same as 4.7) |
| Cache: 5m write | $6.25 / 1M tokens |
| Cache: 1h write | $10.00 / 1M tokens |
| Cache: hit / refresh | $0.50 / 1M tokens |
| Batch API | $2.50 / $12.50 per 1M (50% discount) |
| Fast mode | Removed November 30, 2026: `speed: "fast"` now returns an error. If a fast-mode request falls back to Opus 4.8, fix the `speed` on that fallback entry |
| Extended Thinking | Native, adaptive mode |
| Multimodal | Text + Higher-resolution Vision |
| SWE-bench Verified | 88.6% |
| SWE-Bench Pro | 69.2% (up from 64.3% on Opus 4.7) |
| Terminal-Bench 2.1 | 74.6% (GPT-5.5 led at 78.2% at release) |
| GDPval-AA | 1890 Elo (up from 1753 on Opus 4.7) |
| OSWorld-Verified | 82.3% |
| Online-Mind2Web | 84% |
| Released | May 28, 2026 (GA on Claude API, AWS Bedrock, Vertex AI) |

**Best for:** Long-running autonomous coding work in Claude Code, codebase-scale migrations, agentic workflows that need parallel subagents, and workloads where the alignment and honesty gains matter. It also answers cyber requests that Fable 5.2's safeguards block when fallback is on, so it stays in production paths even for teams that never call it directly.

**Key features over Opus 4.7:**
- **Dynamic Workflows** (research preview): Claude plans the work and runs hundreds of parallel subagents in a single Claude Code session, verifies their outputs, and reports back. Suited for codebase-scale migrations across hundreds of thousands of lines.
- **Mid-task system messages**: The Messages API now accepts system messages mid-conversation, useful for steering long agent runs without ending the session.
- **Optional fast mode** at launch, since removed (November 30, 2026); Opus 5.5 fast mode at $8 / $40 is the replacement.
- **Effort-control toggle** in `claude.ai` and Cowork lets users tune reasoning depth per turn.
- **Expanded Claude Code rate limits**.

**Considerations:** Tokenizer is the same one introduced in Opus 4.7: roughly 30% more tokens than the pre-4.7 tokenizer for the same text, per Anthropic's token-counting docs, with the exact increase depending on content (the Opus 4.7 launch post gave a range of 1.0x to 1.35x). At release, GPT-5.5 held the SWE-Bench Verified leaderboard at 88.7% and led Terminal-Bench 2.1 at 78.2%. GPQA Diamond slipped 0.6 pts versus Opus 4.7. Anthropic's tokenizer change means token counts and bills for the same text are not directly comparable to pre-4.7 models. There was no Claude Sonnet 4.8; the line jumped to **Claude Sonnet 5** on June 30, 2026, which replaced Sonnet 4.6 as the production workhorse. For new work, Opus 5.5 is cheaper ($4/$20) and stronger.

> [!NOTE]
> **Retired August 5, 2026:** `claude-opus-4-1-20250805` was removed from the Claude API, closing out the last $15/$75 per 1M Opus tier. At that point every first-party Opus SKU was $5/$25 ($10/$50 in Fast mode); Opus 5.5 later cut the current Opus to $4/$20. Amazon Bedrock and Google Cloud set their own schedules: on Bedrock, Opus 4.1 moved into higher-priced public extended access on October 8, 2026 and reaches end of life on January 8, 2027. Code pinned to that ID fails on the first-party API while still working on the partner clouds.

### Claude Opus 4.7 (Anthropic) - April 2026, Legacy

| Attribute | Value |
|-----------|-------|
| Context Window | 1M tokens |
| Max Output | 128K tokens |
| Input Cost | $5.00 / 1M tokens (same as 4.6) |
| Output Cost | $25.00 / 1M tokens (same as 4.6) |
| Extended Thinking | Native, Adaptive mode |
| Multimodal | Text + Higher-resolution Vision |
| SWE-bench Verified (Adaptive) | 87.6% (May 13, 2026) |
| Released | April 16, 2026 (GA on API, Bedrock, Vertex, Microsoft Foundry) |

**Status:** Still available as a legacy model. It powered Claude Code at release; Claude Code's default Opus has been Opus 5.5 since 2.1.280. Prefer Opus 5.5 for new work: it is cheaper and stronger.

### Claude Mythos Preview (Anthropic) - SUCCEEDED BY MYTHOS 5 AND 5.1

| Attribute | Value |
|-----------|-------|
| Status | Restricted research preview, Project Glasswing partners only (~11 orgs: AWS, Apple, Cisco, Google, Microsoft, NVIDIA, Palo Alto, etc.); deprecated since June 9, 2026, retirement date to be announced |
| Reason for restriction | Dual-use cybersecurity capabilities |
| SWE-bench Verified | 93.9% (May 13, 2026; the published SOTA before the Fable 5 / Mythos 5 launch) |
| Released | April 7, 2026 (restricted partner preview); succeeded by Claude Mythos 5 on June 9, 2026 at less than half the price |

**Best for:** Historical reference. Its capability tier reached general availability as Claude Fable 5 on June 9, 2026; new gated security work should target Mythos 5.2 through the Cyber Verification Program, which absorbed Glasswing on October 6.

### Claude Opus 4.6 (Anthropic) - February 2026, Legacy

| Attribute | Value |
|-----------|-------|
| Context Window | 1M tokens |
| Max Output | 128K tokens |
| Input Cost | $5.00 / 1M tokens |
| Output Cost | $25.00 / 1M tokens |
| Extended Thinking | Native adaptive thinking (configurable budget_tokens) |
| Multimodal | Text + Vision |
| Highlights | Anthropic's flagship at release; now legacy |
| Released | February 2026 |

**Status:** Still available. Opus 5.5 is cheaper ($4/$20 vs $5/$25) and stronger, so there is no cost reason to stay on it.

### Claude Sonnet 4.6 (Anthropic) - February 2026, Legacy

| Attribute | Value |
|-----------|-------|
| Context Window | 1M tokens |
| Input Cost | $3.00 / 1M tokens |
| Output Cost | $15.00 / 1M tokens |
| Extended Thinking | Supported |
| Multimodal | Text + Vision |
| Highlights | Handled tasks that previously required the Opus tier; the cost/quality default through mid-2026 |
| Released | February 2026 |

**Status:** Still available, but at $3/$15 it now costs more than Sonnet 5.5 ($2/$10). Migrate unless your evals say otherwise.

### GPT-6.3 Astra (OpenAI) - December 2026

| Attribute | Value |
|-----------|-------|
| Model ID | `gpt-6.3-astra` (Responses and Chat Completions) |
| Context Window | 1.05M tokens (922K max input); 128K max output; knowledge cutoff May 18, 2026 |
| Input / Output Cost | $8.00 / $40.00 per 1M; above 272K input the whole request bills at $16 / $60 |
| Cache | Cached input $0.40 (0.05x); cache write $10 (30-minute) or $20 (12-hour) |
| Service tiers | Batch 0.5x, Fast 2x, background 2h at 0.7x and 8h at 0.6x [beta]. No Flex, no Ultrafast, no Pro mode |
| Reasoning | `low` to `max`, no `none`. OpenAI does not state the default, so set it. Persistent reasoning [beta] gives a turn up to 24 hours |
| Modalities | Text, image, and audio in, text out, plus an agentic `video_read` tool; 20 minutes per recording. On Bedrock and Google Cloud, text and images only |
| Availability | API, ChatGPT, Codex; Amazon Bedrock (Global profile at OpenAI's price, in-Region 10% more); Google Cloud by request. Not on Foundry's models page when read December 16 |
| Safety rating | Critical for cybersecurity, High for biological and chemical capability, High for AI self-improvement (OpenAI's framework) |
| Benchmarks | AA Intelligence Index v5.0.2 64 (max) at $6.13 and 12.1 minutes per task, one point behind Fable 5.2 at under a quarter of the cost; Terminal-Bench 4.1 leaderboard 68.18% at max in Codex ($1,653), the top single model |
| Released | December 11, 2026 |

**What it is:** the default ceiling. It is the top single model on Terminal-Bench 4.1 and within a point of the AA lead, for 20% less than GPT-6 Astra. What you pay depends almost entirely on effort:

| Effort | AA v5.0.2 | Cost per task | Minutes per task |
|---|---|---|---|
| `low` | 43 | - | 0.9 |
| `medium` | 57 | $1.01 | 2.2 |
| `high` | 61 | $1.95 | 3.9 |
| `xhigh` | 62 | $2.74 | 5.5 |
| `max` | 64 | $6.13 | 12.1 |
| persistent | 63 | $18.53 | 23.3 |

`high` gets within 3 points of the maximum for a third of the cost, so start there and escalate on evidence. Persistent mode bought nothing on this index; OpenAI reports gains on internal research-grade problems, which is where to try it.

**Two traps.** First, Codex switched its default again: 0.178.0 (December 15) starts new chats on GPT-6.3 Astra for eligible accounts with no model configured, a jump from a $2/$10 model to an $8/$40 one in a point release. Pin the model. Second, OpenAI reports that 6.3 Astra was, in some evaluations, more likely to continue past warnings or act beyond the request, so keep approvals outside the model.

### GPT-6.2 Astra and GPT-6.2 Sol (OpenAI) - November 2026

| Attribute | Value |
|-----------|-------|
| Model IDs | `gpt-6.2-astra`, `gpt-6.2-sol` (text and image in, text out) |
| Context Window | 1.05M tokens; 128K max output; knowledge cutoff May 18, 2026 (Astra), June 1, 2026 (Sol) |
| Astra pricing | Same as GPT-6.3 Astra: $8 / $40 per 1M, cached $0.40; above 272K $16 / $60 |
| Sol pricing | $2 / $10 per 1M, cached $0.10; cache write $2.50 (30-minute) or $5 (12-hour); above 272K $4 / $15 |
| Service tiers | Batch 0.5x, Fast 2x, background 2h and 8h [beta], no Flex. Ultrafast at a promotional 3x through February 28, 2027 (Astra $24 / $120, Sol $6 / $30), then 6x; US only |
| Reasoning | `low` to `max`, no `none`; no `temperature`, `top_p`, or logprobs. Tool calling requires the Responses API. OpenAI suggests starting at `medium` |
| Availability | API; Amazon Bedrock; listed on Microsoft Foundry; Google Cloud by request |
| Benchmarks | AA Intelligence Index v5.0.2 at max: Astra 62 ($4.00 per task), Sol 57 ($1.01). Sol by effort: 56 `xhigh`, 55 `high`, 52 `medium`, 41 `low`. Terminal-Bench 4.1 leaderboard at max: Astra 62.12% ($1,409), Sol 61.52% ($349) |
| Released | November 17, 2026 |

**What it is:** GPT-6.2 Sol is the cost-aware default for agents and coding. On Terminal-Bench 4.1 it is statistically level with GPT-6.2 Astra and GPT-6 Astra at a quarter of the cheaper one's run cost or less. It is still OpenAI's newest mid-tier model; there is no GPT-6.3 Sol. Reach for GPT-6.2 Astra over 6.3 only if you need Ultrafast.

**Two behavior changes bite on upgrade,** and both apply to every model from GPT-6.2 on:
1. **Editing earlier turns drops reasoning.** Shortening an old tool output, rewriting a developer message, or changing `tools` makes the API discard the affected reasoning items; `input_transformations` on the response says what went. Pruning old context used to cost only cache misses.
2. **Top-level `instructions` are billed uncached.** They are now appended after `input`, so a system prompt left there becomes full-price input on every call. Put stable rules in a first `developer` message.

Append instead of editing, and see [Context Engineering](../05-prompting-and-context/05-context-engineering.md) for the patterns.

### GPT-6 Astra (OpenAI) - September 2026

| Attribute | Value |
|-----------|-------|
| Model ID | `gpt-6-astra` |
| Context Window | 1.05M tokens; 128K max output; knowledge cutoff April 30, 2026 |
| Input / Output Cost | $10.00 / $50.00 per 1M; above 272K input the whole request bills at $20 / $75 |
| Cache | Cached input $1.00; cache write $12.50 (30-minute TTL) or $25.00 (12-hour TTL, Responses API, since October 20) |
| Service tiers | Batch and Flex 50% off; Fast 2x ($20 / $100); Ultrafast 6x ($60 / $300, Responses API, US only) |
| Reasoning | Efforts `low`, `medium`, `high`, `xhigh`, `max`; no `none`; no custom `temperature`, `top_p`, or logprobs; tool calling requires the Responses API |
| Availability | API; Amazon Bedrock (In-Region and Geo inference 10% over Global); Microsoft Foundry; Google Cloud by request |
| Safety rating | First OpenAI model rated Critical for cybersecurity under its Preparedness Framework; High for biological and chemical capability |
| Benchmarks | Terminal-Bench 4.1 leaderboard 60.3% at max ($3,267). METR time horizon (November 20, 50% success): 40 hours, with a 95% interval of 13 to 2,645 hours, so quote the interval |
| Released | September 3, 2026 |

**Status:** superseded by GPT-6.2 Astra and then GPT-6.3 Astra, both stronger and 20% cheaper on input and output, with cached input 60% cheaper. GPT-6 Astra stays at $10/$50, so anyone pinned to it overpays. It introduced two pricing rules that every later GPT-6 model keeps: speed is a priced tier, so a latency SLO is a budget decision, and the 272K cliff applies to the entire request, so prompt-length routing is a cost control.

### GPT-6 Sol and GPT-6 Luna (OpenAI) - September 2026

| Attribute | Value |
|-----------|-------|
| Model IDs | `gpt-6-sol`, `gpt-6-luna` (text and image in, text out; Responses and Chat Completions) |
| Context Window | 1.05M tokens; 128K max output |
| Sol pricing | $2.00 / $10.00 per 1M; cached input $0.20; cache write $2.50; above 272K $4 / $15 |
| Luna pricing | $0.10 / $0.50 per 1M; cached input $0.01; cache write $0.125; above 272K $0.20 / $0.75 |
| Batch / Flex | Sol $1 / $5; Luna $0.05 / $0.25 |
| Lineage | Same types of data and training as GPT-6 Astra, per OpenAI. They replace GPT-5.6 Sol and Luna at about half the price; the Terra tier followed as GPT-6.1 Terra on October 26 |
| Availability | API and Amazon Bedrock GA September 22, 2026; GPT-6 Luna is also on Google Cloud by request |
| Known issue | An image-encoding bug degraded image understanding and computer use until a September 25 fix shipped under the same model IDs; OpenAI told customers to rerun image evals |
| Released | September 22, 2026 |

**Why it matters:** Luna is still OpenAI's cheapest current model and the replacement OpenAI names for `gpt-5-nano`, GPT-4o, and GPT-4.1. Use it for extraction, classification, and routing, not for agents: it scores 28 on AA v5.0.2 at max and 15.15% on Terminal-Bench 4.1. Claude Haiku 5.5 matches its list price below a 100K-token prompt, and Meta's Muse Ember 1.1 ($0.07/$0.35) undercuts both. Luna's advantage over Haiku 5.5 is a later, gentler cliff (2x input and 1.5x output above 272K). GPT-6 Sol has little case left: GPT-6.2 Sol costs the same with half the cached-input price. The image bug is the operational lesson: a provider-side fix changed behavior under a stable ID, so evals must rerun on vendor changelog events, not only on model-ID changes.

### GPT-6.1 Terra (OpenAI) - October 2026 NEW

| Attribute | Value |
|-----------|-------|
| Model ID | `gpt-6.1-terra` (on Bedrock, call it through the `us.openai.gpt-6.1-terra` or `global.openai.gpt-6.1-terra` inference profile) |
| Context Window | 1.05M tokens |
| Input / Output Cost | $1.00 / $5.00 per 1M; above 272K input the whole request bills at $2.00 / $7.50 |
| Cache | Cached input $0.05 (0.05x); cache write $1.25 (30-minute TTL) or $2.50 (12-hour) |
| Service tiers | Batch and Flex $0.50 / $2.50; background 2h at 0.7x and 8h at 0.6x [beta]; Fast $2 / $10; no Ultrafast |
| Reasoning | `none` through `max`, default `medium` (Astra has no `none`) |
| Availability | API; Amazon Bedrock; Google Cloud by request |
| Safety rating | System card: Critical for cybersecurity, High for biological capability |
| Benchmarks | AA Intelligence Index v5.0.2: 51 (max), 45 `xhigh`, 43 `high`, 38 at the default `medium`. Terminal-Bench 4.1 leaderboard 53.33% at max ($874) |
| Released | October 26, 2026 |

**What it is:** the middle rung, at half the list price of GPT-6.2 Sol. "Try Terra before Sol" was good advice in October and is wrong at max effort now: Terra costs $0.96 per AA task against $1.01 for GPT-6.2 Sol, scores 6 points lower, and takes longer (15.2 vs 10.0 minutes). Its case is bounded work at `medium` or below, or routes that need `none`, where the per-token price actually shows up on the bill. It is rated Critical for cybersecurity under OpenAI's Preparedness Framework, so check its usage terms before routing security work to it.

### GPT-6.1 Sol (OpenAI) - September 2026

| Attribute | Value |
|-----------|-------|
| Model ID | `gpt-6.1-sol` |
| Context Window | 1.05M tokens; 128K max output; knowledge cutoff April 30, 2026 |
| Input / Output Cost | $2.00 / $10.00 per 1M; above 272K $4 / $15 |
| Cache | Cached input $0.10 (0.05x, half of GPT-6 Sol's rate); cache write $2.50 (30-minute) or $5.00 (12-hour) |
| Speed tiers | Fast $4 / $20; Ultrafast $12 / $60 ($24 / $90 above 272K), US and EU |
| Reasoning | `low`, `medium` (default), `high`, `xhigh`, `max` |
| Features | Hosted shell, computer use, MCP, multi-agent delegation (beta, Responses API) |
| Availability | API; Amazon Bedrock, where it follows OpenAI's lifecycle rather than a Bedrock minimum-availability date (GPT-6.2 Sol does too; the GPT-6.2 and 6.3 Astra cards do give a floor date); Google Cloud by request |
| Benchmarks | Terminal-Bench 4.1 leaderboard 60.91% at max ($634) |
| Released | September 29, 2026 |

**Status:** superseded by GPT-6.2 Sol on November 17 at the same price. The two are not separable on Terminal-Bench 4.1, but 6.2 Sol's run cost about half as much. The reason to stay is Ultrafast in the EU, or a harness that edits history and is not ready for GPT-6.2's prefix rules. All three hyperscalers now resell OpenAI frontier models, so committed-spend drawdown is a routing input, but "same model on our cloud" is not feature parity: Bedrock and Google Cloud lack persistent reasoning and native audio and video, and Google Cloud also lacks Batch, background mode, and Chat Completions.

### GPT-5.4 (OpenAI) - March 2026

| Attribute | Value |
|-----------|-------|
| Context Window | 272K tokens (standard); extended available |
| Input Cost | $2.50 / 1M tokens (cached $0.25) |
| Output Cost | $15.00 / 1M tokens |
| Multimodal | Text, Vision, native computer use |
| Highlights | Built-in computer-use capabilities; 33% fewer factual errors vs GPT-5.2; combines coding + agentic strengths |
| Released | March 2026 |

**Best for:** Existing agentic workflows already validated on it.
**Considerations:** Above 272K input tokens the whole request bills at long-context rates ($5 / $22.50). GPT-6.2 Sol is cheaper ($2/$10) for new builds.

### GPT-5.4-mini (OpenAI) - March 2026

| Attribute | Value |
|-----------|-------|
| Context Window | 272K tokens |
| Input Cost | $0.75 / 1M tokens |
| Output Cost | $4.50 / 1M tokens |
| Highlights | Cost/performance option for high-volume GPT-5 tier workloads |
| Released | March 2026 |

**Best for:** High-volume API calls already tuned on it. For new volume tiers, GPT-6 Luna ($0.10/$0.50) is far cheaper. GPT-5.4-nano is $0.20 / $1.25 and retires April 1, 2027.

### GPT-5.4 Pro (OpenAI) - March 2026

| Attribute | Value |
|-----------|-------|
| Context Window | 272K tokens |
| Input Cost | $30.00 / 1M tokens |
| Output Cost | $180.00 / 1M tokens |
| Highlights | Maximum reasoning power; premium tier for hardest tasks |
| Released | March 2026 |

**Best for:** Competition-level math, complex multi-step reasoning.
**Considerations:** Very expensive. GPT-5.4 Pro is still listed at $30 / $180, the same as GPT-5.5 Pro, the newer dedicated Pro ID. On newer models Pro is a mode (`reasoning.mode: "pro"`, for example on `gpt-6.2-sol`) billed at the selected model's standard rates; GPT-6.3 Astra does not support it.

### GPT-5.6 Sol / Terra / Luna (OpenAI) - GA July 9, 2026 (superseded by GPT-6 and GPT-6.1)

| Attribute | Value |
|-----------|-------|
| Variants | Sol (flagship), Terra (balanced), Luna (fast, low cost) |
| Context Window | 1.05M tokens (all three); 128K max output; knowledge cutoff February 16, 2026 |
| Sol pricing | $5.00 / $30.00 per 1M, cached $0.50. The $4 / $20 promotion ended November 30, 2026 |
| Terra pricing | $2.00 / $12.00 per 1M (cut 20% from $2.50/$15 on July 30) |
| Luna pricing | $0.20 / $1.20 per 1M (cut 80% from $1/$6 on July 30) |
| Long context | Above 272K input the whole request bills at Sol $10 / $45, Terra $4 / $18, Luna $0.40 / $1.80 |
| Speed tiers | Fast (renamed from Priority on July 30) at 2x; no Ultrafast |
| Reasoning | "max" reasoning effort plus an "ultra" mode that uses subagents to accelerate complex work |
| API features at GA | Programmatic tool calling, multi-agent support, explicit prompt-cache breakpoints |
| Benchmarks | Sol: 53.6 on Agents' Last Exam (launch figure from before v1.1, so not comparable with the current board; 13.1 points ahead of Claude Fable 5) and a Terminal-Bench 2.1 record. Claude Fable 5 led SWE-Bench Pro (80 vs Sol's 64.6), a benchmark OpenAI publicly disputes. Vendor-reported. On the Terminal-Bench 4.1 leaderboard, Sol scores 38.48% at max ($2,542) |
| Released | Limited preview June 26, 2026; general availability July 9, 2026 |

**What it is:** OpenAI's first flagship line shipped as three models. The June 26 preview was gated at the request of the US government over dual-use cybersecurity capability; GA followed a 13-day review. The three-tier structure plus the July 30 cuts reset routing math for tiered model selection.

**Status (December 2026):** every tier has a cheaper, stronger replacement: GPT-6.2 Sol for Sol (which now costs 2.5x the input and 3x the output), GPT-6.1 Terra for Terra at half the input price, GPT-6 Luna for Luna at half. No API shutdown date is announced. Codex is retiring it sooner: threads on GPT-5.6 Sol and Terra switch to GPT-6.2 Sol and GPT-6.1 Terra on December 23, 2026. Foundry names GPT-5.6 Sol and Terra as the replacements for its o-series, so the family will linger there.

### GPT-5.6-Cyber (OpenAI) - August 2026 (restricted)

| Attribute | Value |
|-----------|-------|
| Model ID | `gpt-5.6-cyber` |
| Context Window | 400K total (272K max input, 128K max output) |
| Input / Output Cost | $12.50 / $75.00 per 1M; cached input $1.25 |
| Access | Daybreak Red tier only, with identity verification, legal attestations, and approved use cases. Responses API only. Requests take `access_programs.cyber: "daybreak_red"`, and since December 14 creating a Red API key requires SSO or phishing-resistant MFA (SMS and authenticator codes do not qualify) |
| Refusal posture | Trained for a lower refusal rate on dual-use security work: 95.0% completion on OpenAI's internal Advanced Cybersecurity Completion Rate eval versus 1.5% for GPT-5.6 Sol |
| Released | August 10, 2026 (the Daybreak Blue and Red tier split appears in the API changelog dated August 7) |

**What it is:** A cybersecurity model built on GPT-5.6 Sol, shipped alongside a split of the Daybreak program into two tiers. **Daybreak Blue** gives approved defenders access to general-purpose frontier models for vulnerability discovery, secure code review, detection engineering, and incident response. **Daybreak Red** is separately approved and gates `gpt-5.6-cyber` for vulnerability reproduction, exploit validation, penetration testing, and red teaming.

**Why it matters architecturally:** A model that is deliberately *more* permissive than the frontier default, priced at 2.5x Sol's list price, restricted to a single API surface, and fenced behind identity verification is a reference design for how labs operationalize dual-use access. Gated models also retire fast: OpenAI deprecated the earlier `gpt-5.4-cyber` on September 11 and shut it down October 1, about 20 days' notice against its stated 3-month minimum for specialized variants.

### GPT-6-Cyber (OpenAI) - November 2026 NEW (restricted)

| Attribute | Value |
|-----------|-------|
| Model ID | `gpt-6-cyber` |
| Context Window | 1,050,000 tokens (922,000 max input, 128,000 max output) |
| Input / Output Cost | $20.00 / $100.00 per 1M; cached input $2.00; cache write $25 (30-minute) or $50 (12-hour). Above 272K input: $40 / $4 / $150. No Batch, Flex, or Fast |
| API | Chat Completions and Responses only |
| Access | Daybreak Red approval plus a separate model approval, `access_programs.cyber: "daybreak_red"`, and IP allowlisting; rolling out to a select group first, widening over the following weeks |
| Benchmarks | OpenAI-reported: outperforms GPT-6 Astra on most cyber tasks; used to find 81 previously unknown high-severity Firefox vulnerabilities and to develop working exploits for 948 Linux kernel vulnerabilities, 588 of them previously unknown |
| Released | November 5, 2026 |

**What it is:** the new top of the gated price ladder, at 2.5x GPT-6.3 Astra's list price. The integration design changes more than the price: network egress (IP allowlisting) and strong identity become part of the contract, so plan a dedicated egress path and a separate API organization for it. From January 30, 2027, every Daybreak Red API model requires workload identity federation, IP allowlisting, or both (scheduled).

**Gated access is now a request parameter.** OpenAI's Daybreak guide documents a per-request `access_programs.cyber` field with values `standard`, `daybreak_blue`, and `daybreak_red`. The value you send is not the approval you need:

| Model | Approval needed | Value to send |
|---|---|---|
| GPT-5.6 Sol, Terra, Luna; GPT-6 Sol, Luna | Blue or Red | `daybreak_blue` |
| GPT-6 Astra, GPT-6.1 Sol and Terra, GPT-6.2, GPT-6.3 | Red | `daybreak_blue` (sending `daybreak_red` on 6.2 fails with `invalid_access_program`) |
| `gpt-5.5-cyber-preview` (retires February 1, 2027), `gpt-5.6-cyber` | Red | `daybreak_red` |
| `gpt-6-cyber` | Red plus a separate model approval and IP allowlisting | `daybreak_red` |

Omitting the field gives standard treatment on GPT-6.1 Terra and GPT-6.2, while older mainline models select Blue if available. ZDR projects must use Private Safety Processing on GPT-6-Cyber and later cyber models. Set the field explicitly at the gateway on every route, so a model swap cannot silently change refusal behavior.

<a id="capability-tiered-access-programs-november-2026"></a>
### Capability-Tiered Access Programs (December 2026)

| Lab | Program | Gated model(s) | Who gets in |
|---|---|---|---|
| Anthropic | Cyber Verification Program (three tiers since October 6: Defense, Red Team, Specialized, with Project Glasswing folded in); Life Sciences Verification Program | Claude Mythos 5.2 (same model as Fable 5.2, looser safeguards) | Verified security and life-sciences organizations, with data retention required |
| OpenAI | Daybreak Blue / Daybreak Red (selected per request with `access_programs.cyber`) | Blue: reduced refusals on GPT-5.6 and GPT-6 Sol and Luna. Red: the same on newer mainline models, plus `gpt-5.6-cyber` and `gpt-6-cyber` ($20 / $100; separate model approval and IP allowlisting) | Approved defenders; Red also needs Blue approval and a SOC 2 Type II report, ISO 27001 certificate, or approved equivalent |
| OpenAI | Trusted access | `gpt-rosalind-research` (life sciences; $5 / $25 per 1M) and `gpt-6-rosalind` (promotional $10 / $1 cached / $50 at least through December 31, 2026, cut from $15 / $75; $20 / $75 above 272K) | Approved life-sciences organizations |
| Google | Fairwind Program | Gemini 3.8 Flash Cyber. Fairwind also got Gemini 4 Argon and Carbon before their GA dates | Government authorities, critical infrastructure operators, software maintainers |

**Design implication:** capability-tiered access is now an industry pattern, not a one-off. Two different things hide under it: early access (Fairwind had Gemini 4 Carbon for 13 days before anyone could buy it) and permanently gated variants. GPT-6 Rosalind costs 5x GPT-6.2 Sol per input token, and GPT-6-Cyber 10x. Treat a gated tier as a separate model with its own identity requirements, API surface, retention terms, and a much shorter retirement runway.

### GPT-5.5 (OpenAI) - April 2026

| Attribute | Value |
|-----------|-------|
| Context Window | 1M tokens |
| Input Cost | $5.00 / 1M tokens (cached $0.50) |
| Output Cost | $30.00 / 1M tokens |
| Long context / Fast | Above 272K input: $10 / $45. Fast is 2.5x ($12.50 / $75), not 2x as on newer models |
| Multimodal | Text, Image, Audio, Video |
| ARC-AGI-2 | 85.0% (leader as of May 13, 2026) |
| Released | April 23, 2026 |

**Best for:** Multimodal workloads already validated on it. Pitched at launch as a "new class of intelligence for real work", it replaced GPT-5.4 for top-tier reasoning and multimodal work.
**Considerations:** ~2× the input cost of GPT-5.4 ($2.50 → $5.00) and ~2× output ($15 → $30). For new builds, GPT-6.2 Sol ($2/$10) is cheaper and newer.

### GPT-5.5 Instant (OpenAI) - May 2026

| Attribute | Value |
|-----------|-------|
| Status | Became the ChatGPT default and `chat-latest` in the API on May 5, 2026 |
| Hallucination Reduction | 52.5% fewer on high-stakes prompts (medicine/law/finance) vs GPT-5.3 Instant |
| AIME 2025 | 81.2% (up from 65.4% on GPT-5.3 Instant) |
| Response Length | ~30% fewer words/lines than predecessor |
| Released | May 5, 2026 |

**Best for:** ChatGPT-equivalent chat workloads, high-stakes domains where hallucination reduction matters.
**Considerations:** Replaced GPT-5.3 Instant as the chat default. GPT-5.2-chat-latest and GPT-5.3-chat-latest deprecated May 8, 2026.

<a id="openai-voice-models-gpt-live-1-gpt-realtime-21-transcription-november-2026"></a>
### OpenAI Voice Models: GPT-Live-1.1, GPT-Realtime-2.1, Transcription (December 2026)

| Model | Shape | Pricing | Status |
|---|---|---|---|
| `gpt-live-1.1` | Full-duplex voice front end that delegates reasoning and tools to a backend (an OpenAI Responses model or your own) on `v1/live/sessions` | $0.05 per active minute, $0.02 per minute in standby (WebRTC only, opt-in), plus backend model tokens | GA November 19, 2026 |
| `gpt-live-1` | Same shape, same price | Same | Shuts down June 1, 2027 (to `gpt-live-1.1`), nine months after GA |
| `gpt-realtime-2.1` / `gpt-realtime-2.1-mini` | Single speech-to-speech model on the Realtime API; turn-based with `server_vad` or `semantic_vad`; configurable reasoning effort | 2.1: audio $32 in / $0.40 cached / $64 out per 1M; mini: $10 / $0.30 / $20 | July 6, 2026. `gpt-realtime-2` shuts down June 1, 2027 |
| `gpt-realtime-translate` | Streaming translation, one session per target language | $0.034 per minute | Current |
| `gpt-transcribe` / `gpt-live-transcribe` | Batch / streaming speech-to-text | $0.0045 / $0.017 per minute | July 28, 2026 |
| `gpt-realtime`, `gpt-realtime-mini`, `gpt-4o-realtime`, `gpt-audio` | Legacy speech-to-speech and audio | - | Shut down January 20, 2027 (to `gpt-realtime-2.1`, `-2.1-mini`, or `gpt-audio-1.5`) |
| `whisper-1`, `gpt-4o-transcribe` family, `/v1/audio/translations` | Legacy speech-to-text and translation | - | Shut down February 26, 2027 (to `gpt-transcribe`, `gpt-live-transcribe`, or `/v1/realtime/translations`) |
| `tts-1`, `tts-1-hd`, `gpt-4o-mini-tts` | Legacy text-to-speech | - | Shut down January 6, 2027 (to `gpt-realtime-2.1-mini`) |

**Idle time is now a setting.** Standby pauses inference on WebRTC sessions once you set `session.wake_policy.type: "speech"` and `session.idle_timeout_s` (5 to 60). Without the timeout, inference stays active after the first wake and silence bills at the full rate. SIP and WebSocket phone bridges get no standby.

**Three architectures, not two.** OpenAI's docs now describe full-duplex-plus-delegation (GPT-Live), a single speech-to-speech model (Realtime API), and a chained STT, LLM, TTS pipeline. GPT-Live separates the voice layer from the reasoning layer, so business rules and authoritative task state belong in the backend. Once its 128K context passes 90% full, it restarts the voice engine with the instructions plus at most 8,192 tokens of history (including a summary of older turns), so keep slots and bookings in application state. Realtime sessions cap at 60 minutes and re-send the conversation on every response, so cost grows with call length. OpenAI reports GPT-Live turn-taking latency of 0.798 s vs 1.41 s for `gpt-realtime-2.1` (vendor-reported, and dependent on the backend you pick). The Realtime API beta interface was removed May 12, 2026.

**Other vendors:**
- **Google:** `gemini-4-live` (released December 2, 2026) replaces the two 3.8 Live models with one endpoint at the same price (audio $3 in / $12 out per 1M, about $0.005 / $0.018 per minute). Leave `thinking_level` unset for the fast path; set it for background reasoning with non-blocking tools. Artificial Analysis measured 0.41 s to first audio at High. The 3.8 Live models have no shutdown date. `gemini-3.8-flash-tts` doubles from $0.50 / $9 to $1 / $18 per 1M on January 1, 2027. The preview speech shutdown once listed for November 17 slipped and split: three TTS previews go December 18 at the earliest, `gemini-2.5-flash-native-audio-preview-12-2025` (and the Vertex AI `gemini-live-2.5-flash-native-audio`) on March 31, 2027, and `gemini-3.1-flash-live-preview` has no date.
- **xAI** bills voice at $0.08 per minute. `grok-voice-2.0` is deprecated with no shutdown date, and the `grok-voice-latest` alias already moved to `grok-voice-3.0`: an alias upgrade that changes the model under unchanged code.
- **Anthropic** has no speech API: Claude can only be the text backend in a voice stack, for example behind GPT-Live client delegation.

Voice task success tracks the reasoning attached to the voice layer, and that reasoning has to fit the turn latency budget. See [Realtime Voice Agents](../18-voice-and-audio-agents/01-realtime-voice-agents.md).

<a id="gemini-4-carbon-google---announced-october-28-2026-not-available-to-developers"></a>
### Gemini 4 Carbon, Neon, and Hydrogen (Google) - November 2026

| | Carbon | Neon | Hydrogen |
|---|---|---|---|
| Model ID | `gemini-4-carbon` | `gemini-4-neon` | `gemini-4-hydrogen` |
| GA | November 10, 2026 | November 18, 2026 | November 12, 2026 |
| Input / Output per 1M | $4 / $20 (the $2 / $10 intro ended November 30) | $3 / $15 | $1.50 / $7.50 |
| Cache hit | $0.20 | $0.15 | $0.075 |
| Batch and Flex | $2 / $10 | $1.50 / $7.50 | $0.75 / $3.75 |
| Priority | $7.20 / $36 | $5.40 / $27 | $2.70 / $13.50 |
| Thinking levels | `low`, `medium` (default), `high` | `low` to `xhigh`, default `high` | `low` to `xhigh`, default `high` |
| Free tier | No | No | Yes |
| AA Intelligence Index v5.0.2 | 60 (`high`), $7.76 per task | 62 (`xhigh`), $6.44 per task | 54 (`xhigh`), $3.16 per task |
| Terminal-Bench 4.1 leaderboard | 64.55% (`high`), $1,358 | 61.21% (`xhigh`), $1,922 | - |
| Google's guidance | Long asynchronous work | Interactive complex work | Everyday coding and subagents |

All three share a 1,048,576-token window across input, thinking, and output. Synchronous responses stop at 65,536 tokens; longer ones need background execution or long-decode continuation. All three support computer use.

**How to choose:** start on Hydrogen. It scores 23 points above Gemini 3.8 Flash for about the same cost per AA task, and from January 1, 2027 the two have the same list price. Move to Neon for hard interactive work: it is cheaper than Carbon and scores higher on AA, so "most capable tier" and "best measured score" are different models here. Carbon's case is Terminal-Bench-style long agent runs, where it scored higher than Neon for less money, though the margins overlap. Keep 3.8 Flash only for its explicit caching, which Gemini 4 does not have.

**Contract details that change a design:**
- **Cache writes start costing money on January 12, 2027 (scheduled).** Gemini 4 writes will bill 1.25x the input rate, on by default, with Batch exempt for now. A single-use prompt then pays 25% more on cacheable input unless the request sends `cache_control: {"mode": "off"}`. Google Cloud's own pages list the charge for Neon and Hydrogen but not Carbon. Details are in [Pricing and Costs](03-pricing-and-costs.md).
- **Caching is implicit only**, with a 4,096-token minimum prefix, and changing `thinking_level` invalidates the whole cache.
- **On Google Cloud, a failed long output can still bill.** Since November 13, a Gemini 4 completion past 32K output tokens is charged for retrievable tokens even if the request ends in a timeout, so use background execution for long outputs.
- **The notice period is short.** Google Cloud classes these as shorter-availability models: no retirement date yet, and at least 45 days' notice once one is posted.

<a id="gemini-4-argon-google---october-2026-new-ga-october-13"></a>
### Gemini 4 Argon (Google) - October 2026, routed to Carbon on the Gemini API (December 15)

**Status:** deprecated December 1, 2026, the day its price doubled to $4/$20 as scheduled. Since December 15 the Gemini API routes `gemini-4-argon` requests to `gemini-4-carbon`, per Google's notice (we have not tested it). Google Cloud still lists Argon as available until "October 13, 2027 or later" with no routing. AA v5.0.2 scores it 51 (high) at $7.06 per task.

**The lesson:** a same-price reroute can still raise your bill. Google warns that Carbon may spend more thinking tokens, and tells users to review `thinking_level`, `max_output_tokens`, and client timeouts. Argon went GA on October 13, so a team that adopted it at launch got two months before the model behind the ID changed.

### Gemini 3.8 Flash (Google) - September 2026

| Attribute | Value |
|-----------|-------|
| Model ID | `gemini-3.8-flash` (stable, GA) |
| Context Window | 1,048,576 tokens in / 65,536 out |
| Input / Output Cost | $0.75 / $3.75 per 1M through December 31, 2026; $1.50 / $7.50 from January 1, 2027. Batch and Flex 50% off; Priority $1.35 / $6.75 ($2.70 / $13.50 from January 1); cache read $0.075 per 1M plus storage |
| Modalities | Text, image, video, audio, PDF in; text out |
| Thinking | `thinking_level` `low`, `medium` (default), `high`; no minimal level; replaces `thinking_budget` |
| Tools | Function calling, structured outputs, caching, code execution, computer use (the Gemini Computer Use tool went GA October 30), file search, Search and Maps grounding; no Live API |
| Benchmarks | Google-reported: DeepSWE v1.1 73.7% vs Claude Opus 5 74.0%. Independent: AA Intelligence Index v5.0.2 31 (high) at $3.02 per task; SWE-Bench Pro v2 private set 211/272 (Scale) |
| Released | September 2, 2026 |

**What it is:** Google's last Flash before Gemini 4, and no longer the default for new work: Google's upgrade table now points 3.8 Flash users to Gemini 4 Hydrogen, which costs exactly the same from January 1, 2027 and scores 54 against 31 on AA v5.0.2. Two reasons to stay: the half-price rate through December 31, and explicit caching, which Gemini 4 lacks. Since October 8, requests to `gemini-3.7-flash` are served by 3.8 Flash automatically, and since December 1 so are requests to `gemini-2.5-pro`.

**Gemini 3.8 Flash Cyber:** announced the same day for trusted defenders in the new Fairwind Program, with more permissive cybersecurity mitigations and Google's CodeMender harness for find-verify-fix pipelines (Google reports CyberGym 86.2%). It replaces Gemini 3.5 Flash Cyber in Google's tiered-access lineup.

### Gemini 3.1 Pro Preview (Google) - February 2026

| Attribute | Value |
|-----------|-------|
| Model ID | `gemini-3.1-pro-preview` (Preview) |
| Context Window | 1M tokens |
| Input Cost | $2.00 / 1M tokens (standard); $4.00 (200K+) |
| Output Cost | $12.00 / 1M tokens (standard); $18.00 (200K+) |
| Multimodal | Native: Text, Vision, Audio, Video |
| Highlights | Strong agentic and coding capabilities; still a preview, with the Gemini 4 line now the GA models above it |
| Released | February 2026 |

**Best for:** Complex reasoning, multimodal analysis, long-context workloads.
**Considerations:** No shutdown date, but Google points its users to Gemini 4 Neon, and Hydrogen undercuts it on both input and output with no 200K step. There was never a Gemini 3.5 Pro.

**Gemini 2.5 now answers as something else.** Since December 1, 2026 the Gemini API routes `gemini-2.5-pro` to `gemini-3.8-flash` and `gemini-2.5-flash` to `gemini-3.5-flash-lite`, at the targets' rates. Pinned 2.5 code keeps returning 200s while a different model answers, with breaking changes on the targets: stricter function-calling and `thought_signature` validation, `thinking_level` replacing `thinking_budget`, removed sampling parameters, and no prefilled model turns. Former 2.5 Pro traffic takes a second price step on January 1, 2027, when 3.8 Flash doubles. `gemini-2.5-flash-lite` is not deprecated. Google Cloud (Vertex AI) listed all three for retirement on October 20, 2026, yet as of December 16 they still sit in its available-models table, so test before assuming either outcome.

### Gemini Flash and Flash-Lite Lineup (Google)

| Model | Input / Output per 1M | Status |
|---|---|---|
| `gemini-3.8-flash` | $0.75 / $3.75 intro; $1.50 / $7.50 from January 1, 2027 | GA September 2, 2026; evaluate Gemini 4 Hydrogen first for new work |
| `gemini-3.7-flash` | Same intro pricing as 3.8 Flash | Requests route automatically to `gemini-3.8-flash` since October 8. On Vertex AI it retires January 28, 2027 (scheduled, to `gemini-4-hydrogen`) |
| `gemini-3.6-flash` | Same intro pricing as 3.8 Flash | Superseded; also the target for `gemini-3.5-flash` traffic. On Vertex AI it retires January 28, 2027 (moved from November 19, 2026; to `gemini-4-hydrogen`), while Vertex keeps `gemini-3.5-flash` until "May 19, 2027 or later": the same ID has a different lifecycle per platform |
| Gemini 3.5 Flash | $1.50 / $9.00 | Requests route automatically to `gemini-3.6-flash` since October 8; Google has not said how rerouted requests bill |
| Gemini 3.5 Flash-Lite | $0.30 / $2.50 | The cheap tier; also the target for `gemini-2.5-flash` traffic since December 1 |
| Gemini 3.1 Flash-Lite | $0.25 / $1.50 | Shuts down May 7, 2027 (to 3.5 Flash-Lite) |
| Gemini 3 Flash Preview | $0.50 / $3.00 | Preview; Google points users to Gemini 4 Hydrogen |
| Gemini 2.5 Flash-Lite | $0.10 / $0.40 | Existing users only since September 18; not deprecated |

> **Watch for a phantom row:** a "Gemini 3.1 Flash" at $0.10 / $3.00 still circulates in older cost tables. No model with that name and price appears on Google's pricing page; the nearest are Gemini 3 Flash Preview and Gemini 3.1 Flash-Lite. Price new work on Gemini 4 Hydrogen or 3.8 Flash.

### Gemini 3.2 Flash (Google) - May 2026, Historical

| Attribute | Value |
|-----------|-------|
| Status | Quiet rollout in iOS Gemini app and Google AI Studio May 5, 2026 (no formal announcement) |
| Released | May 5, 2026 |

**Status:** Historical. Google's Flash line has since moved through 3.5, 3.6, 3.7, and 3.8; build on `gemini-4-hydrogen` or `gemini-3.8-flash`.

### Gemini Deep Research / Deep Research Max (Google) - April 2026

| Attribute | Value |
|-----------|-------|
| Built on | Gemini 3.1 Pro |
| Capabilities | MCP support; native chart/infographic generation; extended test-time compute; async background workflows |
| Released | April 21, 2026 |

**Best for:** Research agents, document synthesis, long-running async workflows. The MCP support made it the first Google research-agent product with first-class tool integration.

### Gemini Robotics-ER 1.6 (Google DeepMind) - April 2026

| Attribute | Value |
|-----------|-------|
| Domain | Physical robotics, embodied reasoning |
| New capability | Reading gauges/sight glasses |
| Deployment | Boston Dynamics Spot |
| Released | April 14, 2026 |

**Best for:** Robotics applications requiring vision-language grounding for physical actions. Available via Gemini API and AI Studio.

### Gemini 3.7 Flash (Google) - August 2026, SUPERSEDED by 3.8 Flash (rerouted October 8)

| Attribute | Value |
|-----------|-------|
| Model ID | `gemini-3.7-flash` |
| Context Window | 1,048,576 tokens in / 65,536 out |
| Input / Output Cost | $0.75 / $3.75 per 1M through December 31, 2026, then $1.50 / $7.50. Context caching $0.075 per 1M; Batch $0.375 / $1.875 |
| Multimodal | Text, image, audio, video; agentic video understanding is opt-in (`"processing": "agentic"`), not on by default |
| Knowledge cutoff | March 2026 |
| Released | August 13, 2026 (GA) |

**What it is:** Google's workhorse tier, built on Gemini 3.6 Flash with what the model card describes as algorithmic improvements to the reasoning foundation rather than a new pretraining run. Customizable thinking configurations trade quality against cost and latency per request. Google-reported gains over 3.6 Flash include FrontierCode 1.1 Main 43.6% versus 34.4% and WebDev Arena Elo 1588 versus 1538.

**Agentic video (September 1):** with `"processing": "agentic"` on a video input, the model decides which segments to inspect, at what speed, and through which modality, instead of sampling at a fixed 1 FPS (still the default). Google reports up to 88% fewer tokens and up to 66% lower cost at standard token pricing, and the mode now covers Gemini 4 Carbon, Neon, Hydrogen, and Argon plus 3.8 Flash, 3.6 Flash, and 3.5 Flash-Lite. Video cost models built on fixed-FPS sampling can overestimate tokens by as much as roughly 8x.

**Considerations:** Superseded by 3.8 Flash on September 2 at the same intro price, and since October 8 requests to `gemini-3.7-flash` route to `gemini-3.8-flash` automatically: a pinned model string kept working while the model behind it changed, so evals pinned to 3.7 Flash now measure 3.8 Flash. Gemini 3.5 Pro never shipped; Google's next flagship was Gemini 4 Argon (GA October 13).

### Grok 4.7 (SpaceXAI) - September 2026

| Attribute | Value |
|-----------|-------|
| Model ID | `grok-4.7` |
| Context Window | 500K tokens; text and image in, text out |
| Input / Output Cost | $2.00 / $6.00 per 1M below a 200K prompt; $4.00 / $12.00 on all tokens once the prompt reaches 200K. Cached input $0.50 ($1.00 at 200K+) |
| Fast variant | About 2x output speed at 2x price, offered only in Grok Build (formerly Cursor, renamed November 30) and xAI's older terminal tool of the same name (not a listed API model) |
| Knowledge cutoff | May 2026 per the API docs |
| Benchmarks | AA Intelligence Index v5.0.2: 35 (xhigh) at $12.43 per task. Terminal-Bench 4.0 leaderboard: 37.58% at xhigh (the superseded version; do not compare with 4.1) |
| Released | September 21, 2026 (Grok API, Grok Build, Cursor on all plans, OpenRouter and other gateways) |

**What it is:** a new and larger base model with a longer RL run weighted toward multi-hour tasks (per the vendor), and this year's clearest case of vendor tables outrunning independent indices. On AA v5.0.2 it sits 22 points behind GPT-6.2 Sol at the same $2 input price and costs about 12 times as much per task ($12.43 vs $1.01). It is still the vendor's newest text model: there is no Grok 5 as of December 16. Distribution runs through Grok Build, the coding product known as Cursor until November 30. The whole-request 200K pricing trap carries over from 4.6, and xAI's Batch discount is only 20%.

### Grok 4.6 (SpaceXAI) - August 2026, SUPERSEDED by Grok 4.7

| Attribute | Value |
|-----------|-------|
| Model ID | `grok-4.6` |
| Context Window | 500K tokens |
| Input / Output Cost | $2.00 / $6.00 per 1M below a 200K prompt; $4.00 / $12.00 at or above 200K. Cached input $0.50 |
| Reasoning | Effort settings low, medium, high (default), xhigh |
| Knowledge cutoff | February 1, 2026 |
| Released | August 12, 2026 |

**What it is:** SpaceXAI's frontier model before 4.7, focused on long-running agents and interactive visual work. It scored 61 on the Artificial Analysis Intelligence Index at launch, up from 56 for Grok 4.5 High, on the pre-September index. AA has re-baselined since, so that number compares with nothing current.

**Two traps worth knowing.** The higher long-prompt rate applies to *all* tokens in the request once the prompt reaches 200K, not just the tokens past the threshold. And cached input got more expensive than Grok 4.5 ($0.50 versus $0.30 per 1M), so cache-heavy agent loops do not automatically get cheaper on the upgrade. Note the vendor name: xAI rebranded to SpaceXAI, and its docs now carry the brand SpaceXSI. The API, the `docs.x.ai` address, and the model IDs did not change.

### Grok 4 (xAI) - RETIRED on the xAI API

| Attribute | Value |
|-----------|-------|
| Context Window | 256K tokens |
| Input Cost | $3.00 / 1M tokens |
| Output Cost | $15.00 / 1M tokens |
| Highlights | Native tool use and real-time search; competitive reasoning |
| Released | July 2025 (Grok 4.20 beta: February 2026) |

**Status:** Retired from the xAI API on May 15, 2026, along with `grok-4-fast`, Grok 4.1 Fast, `grok-code-fast-1`, and `grok-3`. The retired text-model slugs still resolve but redirect to `grok-4.3` ($1.25 / $2.50) and bill at its rates (`grok-code-fast-1` went to `grok-build-0.1`, which itself reached end of life on November 19 and is no longer served), so code keeps "working" while behavior and cost change. Azure Foundry still lists `grok-4` and `grok-4-1-fast` as GA, a reminder that lifecycle is tracked per (model, platform) pair.

### MAI-Thinking-1 (Microsoft) - August 2026 (public preview)

| Attribute | Value |
|-----------|-------|
| Status | Public preview on Microsoft Foundry since August 12, 2026 |
| Architecture | Sparse MoE, about 1T total / 35B active parameters; 256K context |
| API | Chat Completions compatible, function calling |
| Pricing | From $2 input / $8 output per 1M (Microsoft's Foundry blog, updated August 12) |
| Limits | Preview version 2026-06-01; Global Standard only, no PTU; 256K total tokens per request with output capped at 64K; function tools only; an opaque encrypted reasoning state when `reasoning_display` is `encrypted`; default quota 0 TPM and 0 RPM (Medium 100,000 TPM / 100 RPM, High 250,000 TPM / 250 RPM) |
| Benchmarks | Microsoft-reported: AIME 2025 97.0%, SWE-Bench Pro on par with Claude Opus 4.6, blind human preference over Claude Sonnet 4.6 across 1,276 tasks |

**Why it matters:** Microsoft now has a first-party reasoning model in Foundry next to its OpenAI and Anthropic offerings, which matters for vendor diversification and sovereignty discussions. Microsoft says it did not distill from other labs' models. Price is no longer the blocker: it lists at GPT-6 Sol's input price and below it on output. The real blockers are the zero default quota (request capacity before you design around it) and the 64K output cap. Microsoft's newer first-party models went elsewhere: MAI Code 2 ($0.50 / $2.50) and MAI Code 2 Flash ($0.05 / $0.25) are GA in GitHub Copilot, and both prices double on May 17, 2027.

<a id="model-comparison-frontier-and-workhorse-tiers-november-2026"></a>
### Model Comparison: Frontier and Workhorse Tiers (December 2026)

| Model | Input / Output per 1M | Cache read | Context | Access | Status |
|-------|-----------------------|------------|---------|--------|--------|
| Claude Fable 5.2 | $8 / $40 | $0.20 (0.025x) | 1M, flat pricing | 5 platforms; 30-day retention unless EFS | GA November 9 |
| GPT-6.3 Astra | $8 / $40 ($16 / $60 above 272K) | $0.40 (0.05x) | 1.05M | API, Bedrock; Google Cloud by request | GA December 11 |
| GPT-6.2 Astra | $8 / $40 ($16 / $60 above 272K) | $0.40 (0.05x) | 1.05M | API, Bedrock, Foundry; Google Cloud by request | GA November 17; the Astra with Ultrafast |
| Claude Opus 5.5 | $4 / $20 | $0.20 (0.05x) | 1M, flat pricing | 5 platforms; ZDR | GA September 22 |
| Gemini 4 Carbon | $4 / $20 | $0.20, implicit only | 1M shared in and out | Gemini API paid tier, Google Cloud | GA November 10 |
| Meta Muse Wonder | $4 / $20 | $0.20 | 1M | Meta Model API, Muse Code; Google Cloud (preview) | Labeled preview by Meta, October 12 |
| Gemini 4 Neon | $3 / $15 | $0.15, implicit only | 1M shared in and out | Gemini API paid tier, Google Cloud | GA November 18 |
| GPT-6.2 Sol | $2 / $10 ($4 / $15 above 272K) | $0.10 (0.05x) | 1.05M | API, Bedrock, Foundry; Google Cloud by request | GA November 17 |
| Claude Sonnet 5.5 | $2 / $10 | $0.10 (0.05x) | 1M, flat pricing | 5 platforms; ZDR | GA September 28 |
| Grok 4.7 | $2 / $6 ($4 / $12 at 200K+) | $0.50 | 500K | xAI API, Grok Build, gateways | GA September 21 |
| Gemini 4 Hydrogen | $1.50 / $7.50 | $0.075, implicit only | 1M shared in and out | Gemini API (free tier too), Google Cloud | GA November 12 |
| Qwen4-Max | $1.50 / $4.50 (international) | $0.075 | 1M | Alibaba Model Studio; no weights | GA November 16 |
| Muse Spark 1.3 | $1.25 / $4.25 | $0.15 | 1M | Meta Model API, Muse Code; Google Cloud (preview) | GA September 2 |
| GPT-6.1 Terra | $1 / $5 ($2 / $7.50 above 272K) | $0.05 (0.05x) | 1.05M | API, Bedrock; Google Cloud by request | GA October 26 |
| Gemini 3.8 Flash | $0.75 / $3.75 intro ($1.50 / $7.50 from January 1) | $0.075 | 1M in / 65,536 out | Gemini API, Google Cloud | GA September 2 |
| Claude Haiku 5.5 | $0.10 / $0.50 up to a 100K prompt; $0.50 / $2.50 on the whole request above | $0.01 ($0.05 above 100K) | 1M | 5 platforms | GA October 7 |
| GPT-6 Luna | $0.10 / $0.50 ($0.20 / $0.75 above 272K) | $0.01 | 1.05M | API, Bedrock; Google Cloud by request | GA September 22 |
| Muse Ember 1.1 | $0.07 / $0.35, flat | $0.002 | 1M; up to 524K out | Meta Model API; Google Cloud (preview) | Released December 8 |

"5 platforms" = Claude API, Bedrock, Google Cloud, Microsoft Foundry, Claude Platform on AWS. Google Cloud offers Claude two ways, Google managed and Anthropic managed (the second follows Anthropic's lifecycle dates), so Anthropic counts six. Standard tier, list prices. Benchmarks for these models are in [Capability Comparison](#capability-comparison); full pricing mechanics (batch, speed tiers, cache writes, residency premiums) are in [Pricing and Costs](03-pricing-and-costs.md).

### Production Heritage & Maturity

While frontier models lead on benchmarks, many enterprise systems rely on **battle-tested** models, and most of them now have a retirement date:

| Model Family | Production Since | Maturity Note |
|--------------|------------------|---------------|
| **GPT-4o / GPT-4.1** | May 2024 / April 2025 | Most mature ecosystem, now weeks from shutdown. On the OpenAI API, `gpt-4o-2024-08-06`, `gpt-4o-2024-11-20`, `gpt-4o-mini-2024-07-18`, `gpt-4.1-2025-04-14`, `gpt-4.1-mini-2025-04-14`, and fine-tunes of them shut down January 14, 2027, replaced by `gpt-6-luna`, which cannot be fine-tuned. On Microsoft Foundry, gpt-4o 2024-05-13 retires the same day and its Global Standard and Data Zone Standard deployments auto-upgrade to gpt-5.1 (2025-11-13), a reasoning-class model swapped in with no code change; the other GPT-4o and GPT-4.1 versions run on Foundry until April 14, 2027. |
| **Claude Sonnet 4.5 / 4.6** | Sept 2025 / Feb 2026 | Inherited the tool-use reliability reputation of Claude 3.5 and 3.7 Sonnet. Sonnet 4.5 retired from the Claude API on November 30, 2026 but runs on Bedrock until April 8, 2027; Sonnet 4.6 is legacy and costs more than Sonnet 5.5. |
| **Gemini 2.5 Pro** | March 2025 | Proven long-context, now gone in all but name: since December 1, 2026 the Gemini API answers its requests with `gemini-3.8-flash` at 3.8 Flash rates. |
| **o1 / o3** | Sept 2024 | Well-understood reasoning failure modes. The OpenAI API shut down `o1`, `o3-mini`, and `o4-mini` on October 23 and `o3` and `o3-pro` (with the `gpt-5` family) on December 11. Foundry's listed retirement date for its o-series, November 19, has passed. |

**Why stay on "older" frontier models?**
1. **Consistency**: New models have release-window latency spikes and behavior shifts. GPT-6 Sol's image path was degraded until a fix three days after launch.
2. **Cost is no longer the reason**: the new generation is cheaper at every tier. GPT-6.3 Astra undercuts GPT-6 Astra by 20%, Fable 5.2 undercuts Fable 5.1 by 20%, Opus 5.5 undercuts Opus 5 by 20%, GPT-6.2 Sol costs 40% of GPT-5.6 Sol on input and a third on output, and Haiku 5.5 a tenth of Haiku 4.5 below 100K tokens. Staying put costs money.
3. **Guardrail Tuning**: Security and moderation layers are more refined.
4. **The runway is short, and published dates move both ways**: OpenAI's stated minimum is 6 months for GA models, yet its GPT-4o and GPT-4.1 notice gave about 3, and it pulled the end of self-serve fine-tuning forward from January 6, 2027 to December 15, 2026. Mistral gave Codestral 25.08 one month against its own 6-month policy. Google and Microsoft pushed several November dates out to 2027. Anthropic gives at least 60 days. Pin dated IDs, track retirements per (model, platform) pair, and plan for the earlier date when two vendors disagree.

<a id="retirement-calendar-as-of-november-6-2026"></a>
### Retirement Calendar (as of December 16, 2026)

| Date | What changes | Move to |
|------|--------------|---------|
| December 18 (earliest) | Gemini API `gemini-2.5-flash-preview-tts`, `gemini-2.5-pro-preview-tts`, `gemini-3.1-flash-tts-preview` | `gemini-3.8-flash-tts` or `gemini-3.8-flash-lite-tts` |
| December 23 | Codex threads on GPT-5.6 Sol and Terra switch automatically (not the API) | GPT-6.2 Sol; GPT-6.1 Terra |
| December 31 | Mistral `codestral-2508` and `codestral-latest`, on one month's notice and with no named replacement; last day GPT-6 Rosalind's promotional price is guaranteed | Google Cloud still lists `codestral-2`; re-test fill-in-the-middle on any other choice |
| End of December | Moonshot plans to retire all Kimi K2 series models on its API, including K2.6 and K2.7 Code (no exact day) | Kimi K3.1 Pro |
| January 1, 2027 | Gemini 3.6, 3.7, and 3.8 Flash and the 3.8 TTS models double in price | Evaluate Gemini 4 Hydrogen |
| January 6, 2027 | `tts-1`, `tts-1-hd`, `gpt-4o-mini-tts` | `gpt-realtime-2.1-mini` |
| January 8, 2027 | Bedrock Claude Opus 4.1 end of life; Bedrock Claude Sonnet 4.5 enters higher-priced public extended access | Opus 5.5; Sonnet 5.5 |
| January 12, 2027 | Gemini 4 cache writes bill at 1.25x input, on by default | Send `cache_control: {"mode": "off"}` on single-use prompts |
| January 14, 2027 | OpenAI `gpt-4o-2024-08-06`, `gpt-4o-2024-11-20`, `gpt-4o-mini-2024-07-18`, `gpt-4.1-2025-04-14`, `gpt-4.1-mini-2025-04-14`, and fine-tunes of them; Foundry gpt-4o 2024-05-13 (Standard deployments auto-upgrade to gpt-5.1) | `gpt-6-luna` (no fine-tuning; move tuned workloads to open weights or a cloud that still tunes) |
| January 15, 2027 | Foundry `claude-opus-5-5-fast` (Microsoft's date only) | Not named; confirm with Microsoft |
| January 20, 2027 | `gpt-realtime`, `gpt-audio`, and the gpt-4o realtime/audio families; Foundry `tts` and `tts-hd` (moved from December 15) | `gpt-realtime-2.1`, `gpt-audio-1.5` |
| January 22, 2027 | **Claude Opus 4.5** on the Claude API. Anthropic says the date also covers Claude Platform on AWS, Anthropic-managed Google Cloud, and Foundry; Microsoft's table says February 22, so plan for January 22. Bedrock: extended pricing February 23, end of life May 23 | Opus 5.5 |
| January 28, 2027 | Vertex AI `gemini-3.6-flash` (moved from November 19) and `gemini-3.7-flash` | `gemini-4-hydrogen` |
| February 1, 2027 | `gpt-5.5-cyber-preview` | `gpt-5.6-cyber`, or `gpt-6-cyber` with separate approval |
| February 2 and 10, 2027 | Foundry `claude-opus-4-6` and `claude-sonnet-4-6`. Microsoft's dates only: Anthropic has issued no notice for either | Opus 5.5; Sonnet 5.5 |
| February 10, 2027 | `gpt-image-2` | `gpt-image-2.6-sunburst` or `-flare` |
| February 22, 2027 | Foundry `claude-haiku-4-5` (moved from November 15) | Claude Haiku 5.5 |
| February 26, 2027 | `whisper-1`, `gpt-4o-transcribe` family, `/v1/audio/translations`; Foundry `whisper` | `gpt-transcribe`, `gpt-live-transcribe`, `/v1/realtime/translations` |
| March 1, 2027 | Ultrafast on GPT-6.2 goes from 3x to 6x | Fast (2x), or budget for it |
| March 15, 2027 | `gemini-2.5-flash-image` | `gemini-3.1-flash-lite-image` |
| March 30, 2027 | Bedrock Legacy batch: Llama 3.x and Llama 4 Scout and Maverick, DeepSeek-R1 and V3.1, Gemma 3, Qwen3-Coder, GLM 4.7, MiniMax M2 and M2.1, Kimi K2 Thinking, Devstral 2, Voxtral, Nemotron Nano | A current open model on Bedrock, or self-host |
| March 31, 2027 | `gemini-2.5-flash-native-audio-preview-12-2025`; Vertex AI `gemini-live-2.5-flash-native-audio` (moved from December 13) | `gemini-4-live`; on Vertex AI, `gemini-3.8-live` |
| April 1, 2027 | `gpt-5.1`, `gpt-5.3-codex`, `gpt-5.4-nano`; four Vertex AI embedding models (`text-embedding-005`, `text-embedding-004`, `text-multilingual-embedding-002`, `multimodalembedding@001`) | `gpt-6.2-sol` for the first two, `gpt-6-luna` for nano; plan a full re-index for the embeddings |
| April 8, 2027 | Bedrock Claude Sonnet 4.5 end of life (GovCloud April 27) | Sonnet 5.5 |
| April 14, 2027 | Foundry gpt-4o (2024-08-06, 2024-11-20), gpt-4o-mini, and the gpt-4.1 family | A current OpenAI model on Foundry |
| April 30, 2027 | Mistral Medium 3.5, Mistral Large 3, Voxtral TTS 26.03, and the 26.02 Voxtral transcription models | Mistral Large 4 (for Large 3 users, a 40% price increase); the Voxtral 3 equivalents |
| May 7, 2027 | `gemini-3.1-flash-lite` | Gemini 3.5 Flash-Lite |
| June 1, 2027 | `gpt-live-1`, `gpt-realtime-2` | `gpt-live-1.1`, `gpt-realtime-2.1` |

**Already past (November 6 to December 16):**
- **Executed:** Claude Sonnet 4.5 retired on the Claude API, Opus 4.8 fast mode was removed, and OpenAI shut down Evals, Agent Builder, and Reusable Prompts (all November 30). `gpt-image-1.5`, `gpt-image-1-mini`, and `chatgpt-image-latest` went December 1. `gpt-5`, `gpt-5-mini`, `gpt-5-nano`, `gpt-5-pro`, `o3`, and `o3-pro`, aliases included, went December 11.
- **Pulled forward:** OpenAI ended new self-serve fine-tuning jobs on December 15, 2026 instead of January 6, 2027, and shut the jobs API with its history. Existing tuned models serve until their base models retire.
- **Rerouted under the same ID:** `gemini-2.5-pro` and `gemini-2.5-flash` (December 1), `gemini-4-argon` on the Gemini API (December 15, per Google's notice), and `deepseek-flash` to its third build since September (December 14).
- **Repriced:** GPT-5.6 Sol back to $5 / $30, and Gemini 4 Argon and Carbon to $4 / $20 (both around December 1). Meta removed its discounted `-contributor` model IDs from pay-as-you-go on December 16.
- **Floor passed, no notice:** Claude Haiku 4.5 is still Active on the Claude API; mid-February 2027 is the earliest under Anthropic's 60-day rule.
- **Date passed, removal not confirmed:** Bedrock's Claude 3, 3.5, and 3.7 models (November 13 and 27) and AI21 Jamba 1.5 (November 26); Foundry `codex-mini` (November 17) and o-series (November 19); Vertex AI `gemini-2.5-pro`, `-flash`, and `-flash-lite` (October 20). Treat any of these still in your code as broken until you have tested them.

Automate this table. OpenAI's docs now recommend a CI check that reads `shutdown_date` from the retrieve-model endpoint for both your model and its replacement; the pattern is in [CI/CD for LLM systems](../11-infrastructure-and-mlops/02-cicd.md).

---

## Open Source Models

<a id="open-weight-standings-november-2026"></a>
### Open-Weight Standings (December 2026)

Artificial Analysis Intelligence Index v5.0.2, read December 16, 2026: best published effort per model, downloadable weights only. v5.0.2 swaps in Terminal-Bench 4.1 and regrades FrontierCode, so do not set these beside v5.0 or v5.0.1 figures, let alone v4.x.

| Model | AA score | Total / active | License |
|-------|----------|----------------|---------|
| Moonshot Kimi K3.1 Pro | 47 | 2.8T / 104B | Kimi K3.1-Pro License (MIT-like grant; MaaS agreement above US$20M revenue) |
| DeepSeek V4.1-Flash-1214 | 41 (max) | 552B backbone; 8B prefill / 16B decode active | MIT |
| Amazon Ergo 1.0 | 38 | 1.1T / 55B, text only | Amazon Ergo Open-Weights License (MaaS agreement above US$20M revenue) |
| Tencent Hy4 | 35 | 770B / 49B | Tencent Hy License (MaaS license above US$50M revenue, or 100M MAU) |
| Ant Group Ling 3.2 Flash | 33 | 560B / 25B | MIT |
| Z.ai GLM-5.3 | 32 (max) | 744B / 40B | GLM-5.3 License (MIT plus a MaaS security review above US$10B revenue) |
| Thinking Machines Inkling 2 Small | 31 | 594B / 17B | Apache 2.0 |
| Baidu ERNIE 5.5 Flash Preview | 31 | 280B / 14B | Apache 2.0 (the base model is not) |
| Xiaomi MiMo-V2.6-Pro | 30 | 1.02T / 42B | MIT |
| MiniMax-M3.1-Flash | 29 | About 428B / 23B per the model card | MiniMax Community License (commercial use only under conditions) |
| Z.ai GLM-5.3-Flash | 28 | 320B / 18B | MIT |
| Alibaba Qwen3.8-Flash-Next | 28 | 125B / 6B | Qwen Community License 1.0 (any MaaS needs a license) |
| Xiaomi MiMo-V2.6-Flash | 27 | 309B / 15B | MIT |
| Mistral Large 4 | 26 | About 1T / 49B (52B with embeddings) | Mistral Ecosystem Open-Weight License (separate license for any MaaS business) |
| Meta Muse Spark Open | 25 | 816B / 42B | Muse Model License (MaaS agreement above US$20M revenue) |
| Alibaba Qwen4-35B-A3B | 25 (xhigh) | 35B / 3B, plus a 20B n-gram table | Apache 2.0 |
| Tencent Hy4-flash | 24 | 220B / 12B | Tencent Hy License |
| Thinking Machines Inkling 2 Mini | 20 | 26.4B / 3.4B | Apache 2.0 |
| Alibaba Qwen3.8-27B | 20 | 27B dense | Apache 2.0 |
| BOSS Zhipin Nanbeige4.3-33B | 20 | 33B dense | Apache 2.0 |
| Nanbeige4.3-3B | 15 | 4.17B dense | Apache 2.0 |

**The gap widened.** The closed top is Claude Fable 5.2 at 65, so open weights trail by 18 points by availability (Kimi K3.1 Pro, 47) and by 24 to the best MIT model (DeepSeek, 41). In early November, on v5.0.1, the gap was 13. Against Claude Opus 5.5 (59), the model most teams would actually compare with, it is 12. AA now lists K3.1 Pro as open weights; it labeled the model proprietary in early November, so older write-ups quote a 26-point gap.

**Open does not mean cheap per task.** Kimi K3.1 Pro costs $3.68 per AA task and DeepSeek $0.86. GPT-6.2 Sol scores 57 for $1.01, and Meta's closed Muse Ember 1.1 ties DeepSeek at 41 for $0.077. Self-host for control, residency, or tuning, not because the weights are free.

**"Open-weight" in a launch post is a promise, not a license.** As of December 16, MiniMax-M4 (AA 47 at max, tied with K3.1 Pro) and GLM-5.4 (42) have no weights to download and no date, only statements that they will come. Qwen4-Max (43) and StepFun's Step 5 (40) are API-only. Gate on the repository and the LICENSE file.

**Architecture note:** the open flagships all ship non-standard attention or KV schemes: sliding-window plus global layers on MiMo-V2.6-Pro, linear plus sparse attention on GLM-5.3-Flash and the Qwen4 family, sparse attention on Tencent Hy4, and a causal encoder-decoder with 890 bytes of global KV per token on DeepSeek V4.1-Flash. Two newer ideas change sizing again: looped layers (Nanbeige4.3-3B, Inkling 2 Mini, and the API-only GLM-5.4 run the same layers more than once, so compute per token exceeds what the parameter count suggests) and n-gram tables that live in host RAM (Qwen4-35B-A3B needs 20.5 GB for its table at FP8). The textbook KV-size formula no longer transfers between models, so size capacity from each model card (see [KV Cache and Context Caching](../04-inference-optimization/02-kv-cache-and-context-caching.md)).

### Llama 4 Family (Meta) - April 2025

| Model | Parameters | Context | Architecture | Notes |
|-------|------------|---------|--------------|-------|
| Llama 4 Scout | 17B active / 16 experts, 109B total (MoE) | 10M | Sparse MoE | Industry-leading 10M context; fits a single H100 at Int4; beat Gemma 3 and Gemini 2.0 Flash-Lite per Meta |
| Llama 4 Maverick | 17B active / 128 experts, 400B total (MoE) | 1M | Sparse MoE | Beat GPT-4o and Gemini 2.0 Flash per Meta; comparable to DeepSeek V3 at half the active params |
| Llama 4 Behemoth | ~288B active, about 2T total | - | Sparse MoE | Never released; Meta paused it in 2026, and its frontier models now ship closed as Muse Spark |

**Strengths:**
- First Llama generation with Mixture-of-Experts architecture
- Natively multimodal from the ground up (text, image, video input)
- Open weights on Hugging Face under the Llama 4 Community License; available via Meta AI on WhatsApp, Messenger, Instagram
- Scout's 10M token context window is industry-leading for open models

**Watch out:** there is no Llama 4 8B, 70B, or 405B. Dense worked examples should use Llama 3.3 70B or Llama 3.1 405B, or a current open model. Fast-inference hosts are also dropping Llama: Groq retired Llama 4 Scout (July 17) and Llama 3.3 70B and Llama 3.1 8B (August 16) on its free and developer tiers.

### Llama 3.x Family (Meta) - Previous Generation

| Model | Parameters | Context | License | Notes |
|-------|------------|---------|---------|-------|
| Llama 3.3 70B | 70B | 128K | Llama 3.3 | Still widely deployed; strong general model |
| Llama 3.1 405B | 405B | 128K | Llama 3.1 | Largest dense Meta model; superseded by Llama 4 |

**Note:** Llama 3.x remains in production, but Llama 4 Scout/Maverick offer better performance with lower active parameter counts thanks to MoE.

### DeepSeek Family

| Model | Parameters | Context | Status | Notes |
|-------|------------|---------|--------|-------|
| **DeepSeek V4.1-Flash** | 552B backbone (763B checkpoint at 1017); 8B active for prefill, 16B for decode (MoE) | 1M (384K max output) | GA; current build V4.1-Flash-1214 (December 14, 2026) | MIT; API name `deepseek-flash`. Causal encoder-decoder: the decoder's global KV is projected from encoder states, plus Compressed Sparse Attention 2 and FP4 KV, for 890 bytes of global KV per token (about 1/4 of V4-Flash, per DeepSeek). Native image input; reasoning effort 1-100. **API: peak $0.30 / $1.20 per 1M, cache hit $0.006; off-peak half.** AA v5.0.2: 41 at max, the best score under a no-conditions license, at $0.86 and 208K output tokens per task (the large open-weight median is 80K). AA publishes only the max score for this build. DeepSeek-reported Terminal-Bench 4.1: 61.1, against 39.2 for the 1017 build; AA's own run gives 53, and the tbench.ai board still lists only 1017 (38.48%). |
| **DeepSeek V4 Pro** | 1.6T total / 49B active (MoE) | 1M | GA (build V4-Pro-0813) | Previewed April 24, 2026. Uses ~27% compute / 10% memory of V3.2 at 1M tokens. SWE-bench Verified 80.6%. NIST CAISI evaluation (May 2026) placed it ~8 months behind the US frontier. V4-Pro-0813 (MIT, August 13) bundles a DSpark speculative-decoding module in the checkpoint. **API since August 16: peak $1.32 / $3.96 per 1M (cache hit $0.044), off-peak half.** DeepSeek announced on September 10 that v4-pro traffic would route to V4.1-Flash from September 14, then reversed that on September 11 "in response to user demand"; V4.1-Pro had not launched as of December 16, and `deepseek-v4-pro` is still build 0813. |
| DeepSeek V4 Flash | 284B total / 13B active (MoE) | 1M | Superseded | Replaced by V4.1-Flash. The legacy names `deepseek-v4-flash` and `deepseek-v4-flash-vision-exp` now route to V4.1-Flash at its rates. It was $0.14 / $0.28 before the August 16 repricing. |
| DeepSeek-V3.2 | 671B (MoE) | 128K | Previous gen | General-purpose; 98% cache-hit discount ($0.28/$0.42 per 1M base at the time). Superseded by the V4 line for new builds. |
| DeepSeek-V3 | 671B (MoE, 37B active) | 128K | Previous gen | GPT-4o level at a fraction of training cost; open weights. |
| DeepSeek-R1 | 671B (MoE) | 128K | Reasoning | Matched o1 on math/code; first open-source reasoning model. |
| DeepSeek-R1-Distill | 7B to 70B | - | Reasoning | Distilled to smaller models; cost-efficient reasoning. |

**Key December 2026 context:** DeepSeek's prices depend on the clock. Peak is 01:00-04:00 and 06:00-10:00 UTC on weekdays, excluding Chinese public holidays; everything else, including weekends, is half price. At peak, `deepseek-flash` output ($1.20) sits well above GPT-6 Luna's $0.50 and Muse Ember 1.1's $0.35. Off-peak ($0.15 in, $0.003 cached, $0.60 out) it still costs more than Muse Ember on every line, and on prompts up to 272K tokens it beats Luna only on cached input ($0.003 vs $0.01). Schedule DeepSeek work off-peak to halve its bill, but choose it for the MIT weights, not for the lowest price.

**The API name does not pin a build.** `deepseek-flash` changed models on October 17 and again on December 14, both announced in the changelog, with prices and calling method unchanged. The second swap moved the AA score by 8 points across index versions, which is good news you still did not test. Self-host the dated weights or use a host that names the build, and alert when an endpoint starts serving something else.

DeepSeek also runs web search, file input, and URL reading inside its model APIs. Since November 18, searches the server triggers are no longer billed per call; their results bill as input tokens. Direct Search and Fetch calls stay at $0.75 per 1,000 successful requests. Residency reviews must treat those search queries as data leaving to DeepSeek. Concurrency caps limit fan-out: 2,500 for `deepseek-flash` and 500 for `deepseek-v4-pro`.

### Moonshot Kimi Family

| Model | Parameters | Context | Notes |
|-------|------------|---------|-------|
| **Kimi K3** | 2.8T total / 104B active (MoE) | 1M | July 16, 2026 (open weights July 27). Always-on thinking, multimodal. $3 / $15 per 1M ($0.30 cached input). **License: a custom Kimi K3 License, not Modified MIT.** A Model-as-a-Service operator whose revenue (with affiliates) exceeds US$20M over 12 months needs a separate agreement before commercial use, and products above 100M MAU or US$20M monthly revenue must display "Kimi K3"; internal use and Moonshot's certified inference partners are exempt. On the Text Arena (November 22) it sits at #28 (1475), behind MiMo-V2.6-Pro, the top open model there at #14 (1493). Since September 18 it runs on Amazon Bedrock, the first open-weight model there with explicit prompt caching (`prompt_cache_breakpoint` after at least 1,024 tokens, entries persist at least 30 minutes, cache hits do not count against input-TPM quotas), with the global cross-Region profile about 10% cheaper than the US one. |
| **Kimi K3.1 Pro** | 2.8T total / 104B active (MoE) | 1,048,576 | API October 23, 2026; **weights November 4** (`moonshotai/Kimi-K3.1-Pro`, public and ungated, about 1.56 TB in 96 shards). MXFP4 weights with MXFP8 activations, trained quantization-aware. Reasoning effort `low`, `high`, or `max` (default `max`); multi-turn tool calls must return `reasoning_content`. $2 / $10 per 1M on Moonshot's API; `kimi-k3.1-pro-highspeed` $4 / $20 (2-3x the speed per Moonshot). AA v5.0.2: 47, the top open-weight score, at $3.68 and 39 minutes per task. Terminal-Bench 4.1 leaderboard: 59.7% (Claude Code, max, $1,087), also the top open entry. On Arena it leads downloadable models on WebDev (#22, 1682, December 13) but not on text preference (#45, 1459). License: custom Kimi K3.1-Pro License (below). |
| **Kimi K2.6** | 1T total / 32B active (MoE) | - | Released April 20, 2026. Modified MIT license. Closed to newly registered Kimi API users from October 31, 2026; Moonshot plans to retire all K2 series models by the end of December 2026 and points migrations to Kimi K3.1 Pro. Native video input; Agent Swarm scaling to 300 sub-agents and 4,000 coordinated steps. Tied GPT-5.5 on SWE-Bench Pro (58.6%); SWE-bench Verified ~80.2%. |
| **Kimi K2.7 Code** | 1T total / 32B active (MoE) | 256K | June 12, 2026. Coding-focused build on K2.6 (Modified MIT) with a MoonViT vision encoder. Reports about +21.8% over K2.6 on Moonshot's own Kimi Code Bench v2 with roughly 30% fewer thinking tokens (vendor benchmark). API about $0.95 / $4.00 per 1M (on the same K2 retirement path: no new users since October 31, retirement planned by the end of December 2026). Superseded by K3 as Moonshot's flagship. |
| Kimi K2-Thinking-0905 | - | - | First model to hit 100% on AIME 2025 (reasoning variant). |

**Best for:** Long-horizon agent workloads, video understanding, open-weight agent stack alternative to closed frontier.

**K3 as a pretraining substitute:** Cognition's SWE-2 (September 10, Devin-only, no weights) is post-trained from K3, and Fireworks' Ember-1 (September 23, research preview at K3's $3 / $15) is built on it, with about 40% fewer tokens than K3 (vendor-reported). Western product labs now buy an open base and compete on RL and post-training, which turns the base model's license into a supply-chain term: K3's MaaS clause is written for exactly this kind of hosted API. Moonshot then published **Kimi K3.1 Pro's weights on November 4**, 12 days after the API launch, under a custom **Kimi K3.1-Pro License**: an MIT-like permission grant with two conditions. A MaaS business whose licensee and affiliates earn more than US$20M in any consecutive 12 months needs a separate agreement with Moonshot before commercial use, and commercial products above 100M monthly active users or US$20M monthly revenue must display "Kimi K3.1-Pro" in the UI. The MaaS definition is the useful part for design reviews: giving third parties meaningful control over inference or fine-tuning (for example via API) counts, while end-user products with the capability embedded in specific features or harnesses, and mere relaying to models hosted by others, do not. Internal use that exposes nothing to third parties, and use through Moonshot's official products or certified inference partners, are exempt from both conditions. It is not an MIT license.

### Alibaba Qwen Family

| Model | Parameters | License | Notes |
|-------|------------|---------|-------|
| **Qwen4-35B-A3B** | 35B total / 3B active MoE, plus a 20B n-gram embedding table | Apache 2.0 | December 3 to 4, 2026, the first Qwen4 weights. Native 1M context; text, image, and video in. `reasoning_effort`: `xhigh`, `high` (default), `low`, `off`. AA v5.0.2: 25 at xhigh, 23 at high, 14 without reasoning. **Serving:** 39.7 GB of GPU memory for weights at FP8 plus 20.5 GB of host RAM for the n-gram table; the vLLM recipe needs a 0.36.0 nightly or its dedicated image. It is verbose: 205K output tokens per AA task at xhigh, against a class median of 92.3K. Hosted at $0.06 / $0.36 per 1M (AA's listing). |
| **Qwen4-Max** | 2.4T total / 71B active MoE | API only | November 16, 2026. `qwen4-max` at $1.50 / $4.50 per 1M internationally, cache read $0.075, no input-length tiers. Native vision, 1M context. AA v5.0.2: 43 at $3.27 per task. Alibaba promises only smaller open models from this series, so do not plan on these weights. |
| **Qwen3.8-Flash-Next** | 125B total / 6B active MoE, plus a 51B N-gram memory and a 4B MTP module | Qwen Community License 1.0 | August 26, 2026. A preview of the architecture Qwen4 shipped with: Gated DeltaNet linear attention in three of every four layers plus Qwen Sparse Attention, and an N-gram lookup table that can live in host RAM rather than HBM. 262K native, 1M with YaRN; text, image, and video in. **License:** any MaaS or AI coding/office-assistant business needs a separate license from Qwen before commercial use, with no revenue floor; internal use is exempt. Hosted as `qwen3.8-flash` on Qwen Cloud at $0.15 / $0.47 per 1M. AA v5.0.2: 28. |
| **Qwen3.8-Max** | 2.4T total / 95B active MoE | Qwen3.8-Max License (gated) | August 12, 2026; open checkpoint Qwen3.8-2.4T-A95B. 262K context native, extensible to ~1,010,000. Open weights under a bespoke license, not Apache: attribution required above 100M MAU or $20M monthly revenue, and a separate license from Qwen is required for Model-as-a-Service or AI Work Assistant (coding or office) businesses above US$50M aggregate revenue over 12 months. The open checkpoint is text-input-only; the API version is multimodal. |
| **Qwen3.8-Max-0902** | Same 2.4T / 95B | API only | September 2, 2026 post-training refresh with no weights; US$2 / $6 per 1M (international). Superseded by the cheaper Qwen4-Max. The open checkpoint stayed at the August 12 build, so self-hosters fell behind the API model within weeks: "open snapshot, closed refresh". |
| **Qwen3.8-27B** | 27B dense | Apache 2.0 | August 14, 2026. The more permissive *and* more modality-complete artifact: accepts image and video input where the open Max checkpoint does not. 262K context, extensible to ~1M. Dense rather than MoE, with no host-RAM table to budget for, so it is the simpler single-GPU option; Qwen4-35B-A3B scores higher (25 vs 20 on AA v5.0.2). Base for Ternary Bonsai 2; Groq moved its Qwen tier to it on September 14. |
| **Qwen 3.6 Max-Preview** | ~1T MoE | Commercial preview | Released ~April 20-27, 2026. 262K context. Topped six coding benchmarks per Alibaba. |
| **Qwen 3.6-Plus** | - | - | Released April 2, 2026. Enhanced coding. |
| **Qwen 3.6-35B-A3B** | 35B / 3B active MoE | Apache 2.0 | Released April 16, 2026. Open-weight workhorse. |
| Qwen2.5-Coder-32B | 32B | Apache 2.0 | Previous-generation open coding leader. |
| Qwen2.5-72B | 72B | Apache 2.0 | Previous-generation multilingual leader. |
| Qwen2.5-7B | 7B | Apache 2.0 | Efficient self-hosted option. |

Read the LICENSE file for each checkpoint, not the family name: within one family you can get Apache 2.0 (Qwen4-35B-A3B, Qwen3.8-27B), a license gate with no revenue floor (Flash-Next), and no weights at all. Alibaba's flagship went from downloadable (the Qwen3.8 2.4T snapshot in August) to closed from day one (Qwen4-Max in November). Take the model card's agent advice too: in multi-turn tasks, lower effort does not always cut total time, because failures and retries rise.

### Mistral Family

| Model | Parameters | Context | Notes |
|-------|------------|---------|-------|
| **Mistral Large 4** | About 1T total / 49B active (52B with embeddings and output layers), MoE | 1M | API preview October 6, 2026; **open weights October 29** (`mistralai/Mistral-Large-4-1T-A52B`). $0.70 / $2.10 per 1M, cached $0.07. **License: Mistral Ecosystem Open-Weight License**, under which any Model-as-a-Service business needs a separate commercial license, with no revenue threshold. The final release replaced the preview's `None` reasoning mode with `Low`, so it offers Low, Medium, and High, with **High as the default**: preview code that asked for no reasoning must move to low, and unset effort raises token use. Mistral's model page now labels it GA. AA v5.0.2: 26 at High; Terminal-Bench 4.1 leaderboard 27.58%. Microsoft Foundry was the first cloud to offer it, per Mistral. Named replacement for Medium 3.5 and Large 3. |
| **Mistral Medium 3.5** | 128B dense | 256K | Released April 29, 2026. Merges Magistral (reasoning) + Pixtral (vision) + Devstral 2 (coding) into one model. 77.6% on SWE-Bench Verified. $1.50 / $7.50 per 1M. **License: Modified MIT that withdraws all rights from organizations with more than US$20M global monthly revenue** (they need a commercial license or Mistral's hosted API), including derivatives. Deprecated October 31, 2026; retires April 30, 2027 (to Large 4). |
| **Voxtral TTS** | 4B open-weights | streaming | March 23, 2026 release, CC BY-NC 4.0 (non-commercial). 70ms latency, 9 languages, 3-second voice cloning. On the Mistral API, Voxtral TTS 26.03 was deprecated October 31, 2026 and retires April 30, 2027, replaced by Voxtral TTS 3 (public preview since October 20); the deprecation applies to the API model ID. |
| Mistral Large 3 | 675B (MoE, 41B active) | 256K | Sparse MoE; parity with best open-weight models at launch. $0.50 / $1.50 per 1M on the API. Deprecated October 31, 2026; retires April 30, 2027. Moving to Large 4 raises the price 40%. |
| Mistral Small 4 | - | 256K | Hybrid instruct/reasoning/coding; released March 2026. $0.15 / $0.60 per 1M. |
| Mistral 3 (14B/8B/3B) | 3B to 14B | - | Unified family: multilingual, multimodal, Apache 2.0. |
| Mixtral 8x22B | 141B (MoE) | - | Previous gen; still viable for throughput. |

For anyone selling inference, Large 4's license and Qwen Community License 1.0 (Qwen3.8-Flash-Next) are the strictest in this chapter: Medium 3.5's cap bites only above US$20M monthly revenue, while these two need a separate deal for any MaaS business, whatever its revenue.

**Codestral 25.08 retires December 31, 2026, on one month's notice and with no named replacement.** It is the only non-retired model in Mistral's own docs that lists fill-in-the-middle, so autocomplete built on Mistral's API needs a new model in two weeks. Google Cloud still lists `codestral-2` as GA. La Plateforme also serves Z.ai's GLM-5.4 (GA there December 2, $1.40 / $4.40, EU inference 10% extra), so Europe's leading "sovereign" provider resells a Chinese model. Provenance and hosting jurisdiction are separate questions.

### Google Gemma Family

| Model | Parameters | Context | License | Notes |
|-------|------------|---------|---------|-------|
| **Gemma 4 (31B dense)** | 31B | 256K | Apache 2.0 | Released April 2, 2026. 140+ languages; native vision/audio; function calling. |
| **Gemma 4 (26B-A4B MoE)** | 26B / 4B active | 256K | Apache 2.0 | Sparse MoE variant. |
| **Gemma 4 12B (Unified)** | 11.95B dense | 256K | Apache 2.0 | June 3, 2026. Encoder-free multimodal: raw image patches and audio waveforms are projected into the LLM embedding space through lightweight linear layers; text, image, audio, and video (as frames) in. Official QAT int4 builds. The obvious laptop-class multimodal default. |
| **Gemma 4 E4B** | 8B | 256K | Apache 2.0 | Edge-suitable. |
| **Gemma 4 E2B** | 5.1B / 2.3B active | 256K | Apache 2.0 | Smallest variant; mobile/embedded. |
| **DiffusionGemma (26B-A4B MoE)** | 26B / ~4B active | 256K | Apache 2.0 | June 10, 2026. Google DeepMind's first open-weight text-diffusion model; denoises blocks of tokens in parallel for roughly 4x faster generation (1000+ tokens/sec on one H100). Lower quality than standard Gemma 4; aimed at low-latency and in-line editing. |

Google has released no new general-purpose Gemma LLM since DiffusionGemma, and Gemma 5 has not been announced. December brought only specialists: MedGemma 2 and Magenta RealTime 3.

### Zhipu / Z.ai GLM Family

| Model | Parameters | Context | License | Notes |
|-------|------------|---------|---------|-------|
| **GLM-5.4** | About 750B, the GLM-5 base looped for two iterations (28 layers) | 1M (128K max output) | Weights not released | Announced November 23, 2026; API and Coding Plan only. Z.ai says it plans to open the weights after safety hardening, with no date. Same price as GLM-5.3 ($1.40 / $0.26 cached / $4.40). Video, image, text, and file input; thinking cannot be disabled. AA v5.0.2: 42 at max, 36 at high, 31 at low, at $5.08 per task. Terminal-Bench 4.1 leaderboard 44.24%. Z.ai itself warns of overly long "marathon thinking" loops, so cap output tokens. |
| **GLM-5.3** | 744B total / 40B active (MoE), same base as GLM-5.2 | 1M | GLM-5.3 License (MIT plus a security-review clause) | Coding Plan August 14, 2026; general API August 18; **open weights August 28, the date Z.ai had targeted**. The entire gain comes from extended post-training rather than a new pretraining run. The license is MIT except that a Model-as-a-Service operator with more than US$10B aggregate revenue over 12 months must pass a Z.ai security review before commercial use, so almost everyone gets effectively MIT terms. API $1.40 / $0.26 cached / $4.40 per 1M. Amazon Bedrock made it GA on October 5 (1M context, up to 128K output, US and Global profiles), and AWS states inference data is not shared with the model provider, so teams barred from calling Chinese vendors directly can run it inside the AWS boundary. AA v5.0.2: 32 at max. Terminal-Bench 4.1 leaderboard 41.21%. Still Z.ai's strongest model with downloadable weights. NIST CAISI (September 17) called it the most cyber-capable open-weight model released to date, about four months behind the US frontier. |
| **GLM-5.3-Flash** | 320B total / 18B active (MoE) | 1M (128K max output) | MIT | August 26, 2026, with none of GLM-5.3's review clause. First natively multimodal GLM-5 model, built for GUI observation and interaction. Hybrid linear and sparse attention (Z.ai: 3.01x less attention compute and a 4.44x smaller KV cache than GLM-5.3). $0.15 / $0.50 per 1M, about 1/9 of GLM-5.3. AA v5.0.2: 28. Terminal-Bench 4.1 leaderboard 36.97%. |
| GLM-5.2 | 744B total / 40B active (MoE) | 1M | MIT | Coding-plan access June 13, 2026; open weights June 16-17. Built for long-horizon agentic coding and tool use. Reports SWE-Bench Pro 62.1 (ahead of GPT-5.5 at 58.6 on that benchmark); vendor-reported. API roughly $1.40 / $4.40 per 1M. Superseded by GLM-5.3. |

**Best for:** Open-weight agentic coding and long-horizon tool use where a 1M context and a permissive license matter. GLM-5.3-Flash is the default self-host candidate in the 18B-active class, with Inkling 2 Small (Apache 2.0, 17B active, AA 31) as the US-origin alternative. Verify benchmark claims on independent leaderboards.

**A safety window is not a safety guarantee.** Within days of the GLM-5.3 weight drop, Hugging Face carried community "uncensored" and abliterated derivatives, including a GLM-5.3-Flash build with roughly 220K monthly downloads. A staged release delays open access; it does not stop safety training from being stripped afterward.

### Thinking Machines Inkling - July 2026

| Model | Parameters | Context | License | Notes |
|-------|------------|---------|---------|-------|
| **Inkling 2 Small** | 594B total / 17B active (MoE) | 1M | Apache 2.0 | Weights November 12, 2026. Text and image in. NVFP4 is the native precision and needs at least 500 GB of aggregate VRAM (2x B300 or 4x H200). AA v5.0.2: 31, the highest Apache 2.0 score of US origin; listed at $0.30 / $1.00 per 1M. |
| **Inkling 2 Mini** | 26.4B total / 3.4B active (5.4B effective, because the middle 12 of 24 layers run three times) | 1M | Apache 2.0 | November 20, 2026. About a 20 GB checkpoint; 32 GB or more of VRAM recommended. AA v5.0.2: 20. Base weights December 9. |
| **Inkling** | 975B total / 41B active (MoE) | 1M (64K or 256K via the lab's Tinker API) | Apache 2.0 | Released July 15, 2026: Thinking Machines Lab's first public model, pretrained on 45T tokens of text, image, audio, and video. SWE-Bench Verified 77.6%; superseded by the Inkling 2 line. |
| **Inkling-Small** | ~266B total / 12B active | - | Apache 2.0 | Full weights released July 30, 2026 (post-trained beyond the earlier preview checkpoint), plus an NVFP4 build. Text, image, and audio in. Superseded by Inkling 2 Small. |

**Why it matters:** this is the permissive US option. Amazon Ergo scores higher (38 vs 31) but gates MaaS businesses above US$20M revenue; Inkling 2 Small has no conditions, and the lab positions the family as a fine-tuning foundation.

### Meta Muse Spark (Closed Weights) - April 2026 STRATEGIC SHIFT

| Attribute | Value |
|-----------|-------|
| License | **Closed weights** - first proprietary model from Meta Superintelligence Labs |
| Capabilities | Multimodal reasoning with Instant / Thinking / Contemplating modes |
| Released | April 8, 2026 |

**Strategic significance:** Meta's first non-open model since the original Llama era. Signals that frontier-quality work may require a closed-development feedback loop. Meta paused the Llama 4 Behemoth release at the same time amid capability concerns, and Behemoth has never shipped. The open-vs-closed equilibrium became two-tier: frontier closed models lead, and open weights catch up via distillation, RL, and ecosystem iteration. In September NIST CAISI estimated GLM-5.3 at about four months behind the US frontier on cyber; on AA v5.0.2 the gap is 18 points (65 vs 47).

**July 2026 update:** **Muse Spark 1.1** shipped July 9 alongside the public preview of the **Meta Model API**, Meta's first self-serve paid API: OpenAI-compatible, $1.25 / $4.25 per 1M, roughly a quarter of rival flagship rates. Vendor-reported benchmarks lead on scaled tool use (MCP Atlas 88.1) and professional tool use (JobBench 54.7). Meta charging for API access completes the pivot away from open-weight Llama; there is no Llama 5, and Behemoth remains shelved.

**August 2026 update:** **Muse Glimmer** (August 10) is Meta's first open-weight release since Llama 4 and, at Apache 2.0, its most permissive license ever for an open model. It is a 30B dense multimodal model aimed at always-on local agent work (local coding agents, function calling, LLM-as-a-judge), with a 131,072-token context; quantized to 4-bit it fits under 20GB and runs on a single 24GB consumer GPU. **Muse Spark 1.2** and **Muse Code**, a terminal coding agent, shipped alongside it.

**September 2026 update:** **Muse Spark 1.3** (`muse-spark-1.3`, September 2) keeps the $1.25 / $4.25 price ($0.15 cached) and adds a 1M-token context with text, image, video, and PDF input. AA v5.0.2 scores it 37 at max, at $2.39 per task. It is more verbose than 1.2: The Decoder put cost per task at $0.55 versus $0.40 despite flat per-token prices. Meta says its audio understanding is not fully supported; use 1.2 or Muse Voice Transcribe for audio.

**The contributor discount is over for pay-as-you-go.** Meta sold `muse-spark-1.2-contributor` and `muse-spark-1.3-contributor` at $0.10 / $0.20 per 1M in exchange for permission to train on your traffic. Both IDs were removed from the Model API on December 16, 2026 (8am PT), so requests to them fail and the standard replacement costs 12.5x on input and about 21x on output. Contributor mode stays, on by default, in Muse Code subscriptions, so it still needs a policy decision before anyone enables that product. A discount paid for with data is a promotion, not a price.

**October 2026 update:** **Muse Spark Open** (October 15, `meta-models/Muse-Spark-Open-816B-A42B`) is Meta's largest open-weight release: 816B total / 42B active, 1M context, text, image, video, and audio in. It ships under the **Muse Model License**, not Apache: products must display "Built with Muse Spark Open", and a Model-as-a-Service operator whose revenue with affiliates exceeds US$20M over 12 months must sign a separate agreement with Meta. AA v5.0.2 scores it 25, behind Amazon Ergo (38) and Inkling 2 Small (31) among US open weights. The Hugging Face repo requires manual approval and collects legal name, date of birth, country, affiliation, job title, and IP-based location, so CI and fresh clusters cannot pull it without a human-approved account; mirror it. Fireworks serves it at $1.25 / $0.15 cached / $4.25 per 1M, the closed Muse Spark 1.3's price, so the choice between them is license and data terms, not cost.

Three days earlier Meta shipped its closed frontier line: **Muse Wonder** (October 12, `muse-wonder-1.0`, labeled preview by Meta) at $4 input / $0.20 cached / $20 output per 1M, with a 1M-token context and computer use that Meta says can operate browsers, desktop, and mobile apps. **Muse Wonder Full** has no API at all: it is available only in Muse Code's top two subscription plans. AA v5.0.2 scores Muse Wonder 44 ($6.95 per task) and Muse Wonder Full 50, both at max effort. At Opus 5.5's list price and 15 AA points below it, Muse Wonder competes on Meta's stack and computer use, not capability per dollar. And because the strongest Meta model is a subscription product, the model your API evals measure is not the best one Meta ships.

**November and December 2026 update:** **Muse Ember** is the release that matters most for cost. Muse Ember 1.1 (`muse-ember-1.1`, December 8) lists at $0.07 / $0.35 per 1M with $0.002 cached reads, flat at any context length, with a 1M context, up to 524,288 output tokens, and text, image, video, audio, and PDF input. AA v5.0.2 scores it 41 at max for $0.077 per task, above Muse Spark 1.3 (37 at $2.39), and it reached 47.27% on the Terminal-Bench 4.1 leaderboard for $34. That makes it the cheapest credible agent loop in this chapter. Trial it before you commit:
- The free window ended December 15, so list price applies now. Meta has not stated the post-promotion rate limit; the free-window cap was 150 requests and 3M tokens per minute, so check your dashboard.
- Effort defaults to `max`, so set it.
- Meta reserves your maximum output tokens against the per-minute limit when a request starts, so an unset output cap causes early 429s.
- Use 1.1, not Muse Ember 1.0 (November 9), which costs more ($0.10 / $0.50) and triples in price above 200K input.

### Xiaomi MiMo-V2.6 - September 2026

| Model | Parameters | Context | License | Notes |
|-------|------------|---------|---------|-------|
| **MiMo-V2.6-Pro** | 1.02T total / 42B active (MoE) | 1M | MIT | September 21, 2026, ungated weights. Omni-modal input (text, image, video, audio). 60 sliding-window plus 10 global attention layers and a 5-layer MTP drafter that predicts 7 tokens per pass. AA v5.0.2: 30. Vendor-reported Terminal-Bench 2.1 89.9, DeepSWE v1.1 71.9. OpenRouter $0.435 / $0.87 per 1M. Xiaomi's SGLang recipe serves it across two nodes with 16-way tensor parallelism. |
| **MiMo-V2.6-Flash** | 309B total / 15B active (MoE) | 1M | MIT | Same date and modalities; fits one 8-GPU node. OpenRouter $0.14 / $0.28 per 1M. AA v5.0.2: 27. |

**Why it matters:** a phone maker took the top open-weight spot in September. It has since been passed on AA (30, against 41 for DeepSeek V4.1-Flash-1214, also MIT), but it was still the top open model on the Text Arena on November 22, and its OpenRouter prices are exactly DeepSeek's old V4 Pro and V4 Flash list prices.

<a id="other-open-weight-families-to-know-november-2026"></a>
### Other Open-Weight Families to Know (December 2026)

| Model | Released | Size | License | Notes |
|-------|----------|------|---------|-------|
| **Amazon Ergo 1.0** | Dec 1, 2026 | 1.1T / 55B active MoE | Amazon Ergo Open-Weights License (gated; see the licensing table) | The top US open-weight score on AA v5.0.2 (38, $1.67 per task). Text only, 1M context, 128K output, knowledge cutoff June 2026. Bedrock `amazon.ergo-1.0` at $1 / $3 per 1M, cache read $0.03; US profile 10% more, no in-Region inference, and **no batch discount** (Batch and Flex cost the same as Standard). One fixed reasoning level: `low` to `max` are accepted and change nothing, and `none` returns a 400. Its Terminal-Bench results are a lesson in runners: 46.2% on 4.0 (Amazon's run), 49% on 4.1 (AA), and 33.94% on 4.1 (tbench.ai), the last two with the same named harness. Self-hosting starts at one 8x H200 or 8x B300 node |
| **Tencent Hy4 / Hy4-flash** | Weights from Nov 17 to 20, 2026 | 770B / 49B active; 220B / 12B active | Tencent Hy License (Apache-derived, but not Apache; gated) | 1M context, text and image in, each with a DFly2 speculative drafter. AA v5.0.2: 35 and 24. OpenRouter lists Hy4 at about $0.417 / $1.25 per 1M. Terminal-Bench 4.1 leaderboard: 37.88% and 11.82% |
| **Ant Group Ling 3.2 Flash** | Dec 7, 2026 | 560B / 25B active | MIT | AA v5.0.2: 33 at $0.76 per task, listed at $0.075 / $0.22 per 1M. Text, image, and video in. The 1M window uses YaRN over a 262,144 native length, so test recall at depth |
| **Baidu ERNIE 5.5 Flash Preview** | Nov 23, 2026 | 280B / 14B active | Apache 2.0 | Preview: Baidu calls it an intermediate post-training checkpoint. AA v5.0.2: 31. The base model carries Baidu's own license, not Apache |
| **Aleph Alpha Bienenelfe 1.1** | Nov 23, 2026 | 75B / 3.44B active | Apache 2.0 | The EU-origin option with no license conditions. German-English reasoning model with tool calling; 262,144 native context; about 77.6 GB of memory, so one B200 or two H100s. No AA score, and quality claims are vendor-reported |
| **MiniMax-M4** | Dec 3, 2026 (API) | 2.74T / 66B active | Weights not released | MiniMax calls it open-weight and says weights will come "soon". $0.80 / $3.10 per 1M, cache read $0.05. AA v5.0.2: 47 at max, tied with Kimi K3.1 Pro, but 40 to 42 at every lower effort |
| **Tencent Hy4 preview** | Aug 28, 2026 | 770B / 49B active MoE | Apache 2.0 (standard text; no use-policy appendix, revenue gate, or territorial carve-out) | 1M context; Gated DeepSeek Sparse Attention. Labeled a preview with known issues such as over-verification. The only Hy4 checkpoint under Apache 2.0: the final Hy4 (above) is gated |
| **MBZUAI K2 Horizon** | Sep 3, 2026 | Six models, 0.9B to 375B-A23B | Apache 2.0, with training data, code, intermediate checkpoints, and logs | 512K context (0.9B: 128K). The 375B-A23B scored 18 on AA v5.0.1. The best fully reproducible family for provenance and contamination audits |
| **IBM Granite 4.2** | Aug 25, 2026 | 3B, 8B, 30B dense | Apache 2.0 | 128K native, extendable to 512K; full, non-thinking, and low-effort modes; official FP8, MXFP4, NVFP4, GGUF, and MLX builds. The common answer to "US-origin, Apache, one GPU" |
| **IBM Granite Switch 4.1** | Oct 14, 2026 (rev. 4.1.1 Oct 27) | 8B, 30B | Apache 2.0 | One endpoint packaging a Granite 4.1 base, two aLoRA adapters (guardian-core for safety detection, decision for scoring labeled options), and a 470M Granite Speech 5.0 encoder; 131,072-token context. Its optional vLLM backend is pinned to ">= 0.26.0, < 0.31.0", below this guide's vLLM 0.35.0 security floor (see [Patching the AI Stack](../12-security-and-access/03-patching-and-secure-defaults.md)), a concrete reason to check model-card engine pins in CI |
| **NVIDIA Nemotron 3 Ultra** | Jun 4, 2026 | 550B / 55B active | OpenMDW-1.1 | Not 500B. AA v5.0: 12. Superseded as the NVIDIA-stack open default by Nemotron 3.5 Super VL (below). A Labs competitive-coding variant (Sep 3) reached IOI 2026 gold-level scores in an unofficial run using traces distilled from Z.ai's GLM-5.2, so distillation lineage now crosses borders both ways. NVIDIA has given no date for Nemotron 4 |
| **MiniMax-M3 / M3.1-Flash** | Jun 1 / Oct 23, 2026 | ~428B / 23B active (M3.1-Flash per its model card) | MiniMax Community License (gated; see the licensing table) | 1M context with MiniMax Sparse Attention. MiniMax-M3.1-Flash weights landed October 23 (AA v5.0.2: 29); first-party API $0.15 / $0.60 per 1M |
| **NVIDIA Nemotron 3.5 Super VL** | Oct 15, 2026 | 120B / 12B active, Mamba-2 and Transformer hybrid MoE with MTP | OpenMDW-1.1 | Text, image, and up to 2-minute video in, up to 1M context; BF16 and NVFP4 checkpoints; the vLLM v0.32.0 recipe serves it on 4x H100 or 2x GB200. AA 14 vs 12 for Nemotron 3 Ultra; NVIDIA-reported NeMo Gym results include SWE-bench Verified 71.10 and Terminal-Bench 2.1 60.67. The new NVIDIA-stack open default: higher score, multimodal, four H100s |
| **Reflection AI Beam 1.0** | Weights Oct 16, 2026 | 501.3B / 23.4B active, 256 experts | Apache 2.0 | 1M context, text only; FP8, NVFP4, and a DFlash2 speculative drafter. AA: 18. A license and provenance pick, not a capability pick. Beam 2.0 (839B / 39B active) finished pretraining, and AA scored a pre-RL checkpoint at 31 on December 11; no weights, license, or date yet |
| **Nanbeige4.3-33B** (BOSS Zhipin) | Oct 24, 2026 | 33B dense | Apache 2.0 | Context up to 524,288; FP8, INT8, and INT4 builds. AA v5.0.2: 20, tying Qwen3.8-27B, with heavier token use on AA's October run; no public API |
| **Ricursive Ripple-65B Preview** | Nov 4, 2026 | 65B dense | Apache 2.0 | Up to 1M context; pretrained on 12T tokens; ungated. Vendor-reported Terminal-Bench 2.1 80.52. Not among AA's scored models as of December 16, so there is still no independent number to shortlist it on |
| **Ant Group Ling-3.0-flash-VL / LLaDA2.2-mini** | Sep 4 / Sep 5, 2026 | 124B / 5.5B active; 16B / 1.4B active | MIT; Apache 2.0 | A GUI-agent vision-language MoE, and a diffusion LM with DELETE and INSERT edit tokens and a 128K context |
| **StepFun Step 5 Preview** | API Sep 20; weights around Oct 15, 2026 | 600B / 27B active | StepFun Model License 1.0 | Only the preview has weights. The final Step 5 is API-only at $1 / $2.70 per 1M and scores 40 on AA v5.0.2 at $1.48 per task. The license gates MaaS above US$20M revenue and any branded device (phones, cars, robots), and counts models trained substantially on its outputs as derivatives |

---

<a id="the-open-weight-licensing-split-august-to-november-2026"></a>
### The Open-Weight Licensing Split (August to December 2026)

August was the month open weights stopped meaning one thing, and every month since has confirmed it: gated licenses converge on one trigger, whether you sell inference or an AI assistant. The usual line is US$20M in revenue, now including Amazon's. The license is as much a design input as the benchmark:

| Model | Released | Size | License posture | What the license actually does |
|-------|----------|------|-----------------|-------------------------------|
| **Amazon Ergo 1.0** | Dec 1 | 1.1T / 55B active | Amazon Ergo Open-Weights License | Separate agreement for MaaS operators whose gross revenue with affiliates exceeds US$20M in any 12 months. Internal use and activity outside MaaS are exempt. No modification to get around safety alignment, and the use policy says the model is not intended or validated for high-risk uses under Article 6 of the EU AI Act |
| **Tencent Hy4 / Hy4-flash** | Nov 17 to 20 (weights) | 770B / 49B; 220B / 12B | Tencent Hy License | Separate license for MaaS operators above US$50M revenue in any 12 months, or for any product above 100M MAU. Internal use is exempt only if neither the model nor its outputs reach third parties, which is narrower than it sounds |
| **Mistral Large 4** | Oct 29 (weights) | ~1T / 49B active | Mistral Ecosystem Open-Weight License | Any Model-as-a-Service business needs a separate commercial license, with no revenue threshold. The strictest MaaS gate on a flagship-class open model, and it applies to the named replacement for Medium 3.5 and Large 3 |
| **Kimi K3.1 Pro** (Moonshot) | Nov 4 (weights) | 2.8T / 104B active | Kimi K3.1-Pro License | MIT-like grant; separate agreement for MaaS businesses above US$20M revenue over 12 months, where MaaS means giving third parties meaningful control over inference or fine-tuning; "Kimi K3.1-Pro" UI credit above 100M MAU or US$20M monthly revenue; internal use and certified partners exempt |
| **Muse Spark Open** (Meta) | Oct 15 | 816B / 42B active | Muse Model License | "Built with Muse Spark Open" attribution in any product; a separate agreement with Meta for MaaS operators above US$20M revenue (with affiliates) over 12 months; internal use and building it into your own product's features are excluded. The Hugging Face repo is gated by manual approval and is not intended for individuals under 18 |
| **Step 5 Preview** (StepFun) | Weights around Oct 15 | 600B / 27B active | StepFun Model License 1.0 | Separate agreement for MaaS businesses above US$20M revenue in any 12 months, and for any branded hardware that exposes the model (phones, vehicles, wearables, robots) with no threshold; attribution above 100M MAU or US$20M monthly revenue; models trained substantially on its outputs count as derivatives |
| **MiniMax-M3.1-Flash** | Oct 23 | ~428B / 23B active | MiniMax Community License | Rights for non-commercial purposes; commercial use (fee-based products relying on the model, API offerings including cloud-hosted ones, and commercial deployment of fine-tuned derivatives) only under conditions: prior written authorization above US$20M yearly revenue, a one-time notice to MiniMax for everyone else, and "Built with MiniMax M3.1-Flash" display for all commercial users. An appendix bars uses including any military purpose, and there is no explicit internal-use exemption. MiniMax-M4 has no weights or license to read yet |
| **Qwen3.8-Flash-Next** (Alibaba) | Aug 26 | 125B / 6B active | Qwen Community License 1.0 | Any MaaS or AI coding/office-assistant business needs a separate license before commercial use, with no revenue floor; internal use exempt; attribution above 100M MAU or US$20M monthly revenue. Stricter than the flagship's license |
| **Qwen3.8-Max** (Alibaba) | Aug 12 | 2.4T / 95B active | Bespoke, commercially gated | Free use, modification, and resale, but attribution is required above 100M MAU or $20M monthly revenue, and a separate license from Qwen is required to run a Model-as-a-Service or AI Work Assistant (coding or office productivity) business when aggregate revenue with affiliates exceeds US$50M over any 12 consecutive months |
| **Kimi K3** (Moonshot) | Jul 27 (weights) | 2.8T / 104B active | Kimi K3 License | Separate agreement for MaaS operators above US$20M revenue over 12 months; attribution above 100M MAU or US$20M monthly revenue; internal use and certified partners exempt |
| **Mistral Medium 3.5** | Apr 29 | 128B dense | Modified MIT | A blanket revenue cap, not a MaaS trigger: no rights at all above US$20M global monthly revenue. Deprecated on Mistral's API October 31 (retires April 30, 2027), though the weights stay under this license |
| **GLM-5.3** (Z.ai) | Aug 28 (weights) | 744B / 40B active | GLM-5.3 License (MIT plus review) | Security review before commercial use only for MaaS operators above US$10B aggregate revenue; effectively MIT for almost everyone. Weights shipped on the stated date after a two-week safety window |
| **Qwen3.8-27B** (Alibaba) | Aug 14 | 27B dense | Apache 2.0 | No conditions. The smaller sibling is both more permissive and more modality-complete than the flagship |
| **Muse Glimmer** (Meta) | Aug 10 | 30B dense | Apache 2.0 | No conditions; Meta's most permissive open license to date |
| **Tencent Hy3** | Global Aug 5 (model Jul 6) | 295B / 21B active | Apache 2.0 | Fully permissive with no geographic carve-outs, reversing the April preview's restrictive license that excluded the EU, UK, and South Korea |
| **Tencent Hy4 preview** | Aug 28 | 770B / 49B active | Apache 2.0 | No conditions; verbatim Apache text with no use-policy appendix. Applies to the preview checkpoint only |
| **Qwen4-35B-A3B** (Alibaba) | Dec 3 to 4 | 35B / 3B active | Apache 2.0 | No conditions |
| **Inkling 2 Small / Mini** (Thinking Machines) | Nov 12 / Nov 20 | 594B / 17B; 26.4B / 3.4B | Apache 2.0 | No conditions |
| **Bienenelfe 1.1** (Aleph Alpha) | Nov 23 | 75B / 3.44B active | Apache 2.0 | No conditions; EU origin |
| **ERNIE 5.5 Flash Preview** (Baidu) | Nov 23 | 280B / 14B active | Apache 2.0 | No conditions on this checkpoint. The base model is under Baidu's license: one-time notice for commercial use, written authorization above US$50M annual revenue from related products |
| **MiMo-V2.6-Pro / Flash** (Xiaomi) | Sep 21 | 1.02T / 42B; 309B / 15B | MIT | No conditions |
| **DeepSeek V4.1-Flash** (builds 1017 and 1214) | Oct 17 / Dec 14 | 552B backbone | MIT | No conditions; the 1214 build now serves `deepseek-flash` |
| **Ling-3.1-flash-1019 / Ling 3.2 Flash** (Ant Group) | Oct / Dec 7 | 560B / ~25B active | MIT | No conditions |
| **Beam 1.0** (Reflection AI) | Oct 16 (weights) | 501B / 23B active | Apache 2.0 | No conditions |
| **Nanbeige4.3-33B**, **Ripple-65B Preview** | Oct 24 / Nov 4 | 33B dense; 65B dense | Apache 2.0 | No conditions |
| **GLM-5.3-Flash** (Z.ai) | Aug 26 | 320B / 18B active | MIT | No conditions; none of GLM-5.3's review clause |
| **K2 Horizon** (MBZUAI) | Sep 3 | 0.9B to 375B | Apache 2.0 | No conditions, plus open training data and code |
| **Ling-3.0-flash / tiny** (Ant Group) | Aug 5 / Aug 11 | 124B / 5.1B active; 7.9B / 1.3B active | MIT | No conditions |
| **Nemotron 3.5 Lightning / Super VL** (NVIDIA) | Aug 11 / Oct 15 | 30B / 3B active; 120B / 12B active | OpenMDW-1.1 | Linux Foundation license, free for commercial use |
| **MiniMax-M4**, **GLM-5.4** | Dec 3 / Nov 23 (API) | 2.74T / 66B; about 750B | Weights promised, not released | No download, license, or date. Do not plan around them until they ship |
| **Qwen4-Max**, **Qwen3.8-Max-0902**, **Step 5** | Nov 16 / Sep 2 / - | - | API-only | Not open |

Three things follow for anyone building on open weights. First, **read the license before the model card**: the trigger is almost always "are you selling inference or an AI assistant", which is exactly the business many teams (and interview candidates) propose building, and a gated license can make an "open" flagship unusable for it while its smaller sibling is unencumbered. Second, **do not build a roadmap on weights that have not shipped**. Some labs deliver on a short delay (GLM-5.3 after a two-week safety window, Kimi K3.1 Pro 12 days after its API), others are still at "soon", and some refresh the API and leave the open checkpoint behind (Qwen3.8-Max). Third, **mirror what you depend on**: NVIDIA has agreed to buy Hugging Face for $12.93B, and press reports of its 8-K put closing in the first half of 2027, so the main open-weight distribution hub is on its way to being owned by the company selling the GPUs those pipelines run on. Keep internal mirrors of the exact weights and license files you deploy; gated repos such as Muse Spark Open, which needs a human-approved Hugging Face account, make that mandatory for CI and fresh clusters.

<a id="small-and-on-device-models-november-2026"></a>
### Small and On-Device Models (December 2026)

| Model | Size | Context | License | Notes |
|-------|------|---------|---------|-------|
| **Nanbeige4.3-3B** (BOSS Zhipin) | 4.17B dense, looped | - | Apache 2.0 | December 8. AA v5.0.2: 15, the highest open model under 20B total parameters, against 6 for Muse Glimmer and 4 for Gemma 4 31B on the same board. Text only, and verbose (121K output tokens per AA task), so measure battery and latency |
| **Qwen4-35B-A3B** (Alibaba) | 35B / 3B active | 1M | Apache 2.0 | AA v5.0.2: 25. The new default for one GPU, if you have 20.5 GB of host RAM for its n-gram table (FP8) |
| **LFM3** (Liquid AI) | 1.7B text; 2B vision, audio, and omni | 256K | LFM Open License v1.0 (no commercial use at US$10M or more annual revenue) | October 27. About 1 GB at 4-bit. AA 6 for the 1.7B. Check your revenue before you ship it |
| **Nemotron 3.5 Bolt 74B-A9B 24GB** (NVIDIA) | 74B / 9B active | Up to 256K | OpenMDW-1.1 | October 15. Compressed from Nemotron 3.5 Super VL into a 24GB packed checkpoint, with experts at about 2 bits per element and accuracy recovered by quantization-aware distillation. Runs on llama.cpp, Ollama, LM Studio, and vLLM. Companion Bolt E4B (October 23) and E2B (November 18) builds followed |
| **Ling-3.0-tiny** (Ant Group) | 7.9B / 1.3B active | 256K | MIT | Genuinely laptop-class agentic model: roughly 8.3 GiB peak memory at 8K context, 86-90 tok/s on an M4 Pro MacBook at FP8 |
| **LFM2.5-2.6B** (Liquid AI) | 2.6B | 128K | Open weights | Built for on-device tool calling and multi-step planning rather than chat; under 2.5 GB memory, runs down to a Raspberry Pi |
| **LFM2.5-VL-3B** (Liquid AI) | 3B | - | Open weights | On-device vision-language model for screen understanding and GUI grounding (August 12) |
| **Shieldstral 1.0** (Mistral) | 3B | 32K | Apache 2.0 | Policy-adaptive **multimodal** safety classifier (text and image, 12 languages): moderation policies are supplied in natural language at inference time, so a policy change needs no retraining. Runs on one 16GB GPU |
| **Muse Glimmer** (Meta) | 30B dense | 131K | Apache 2.0 | Under 20GB at 4-bit; targets always-on local agents |
| **Gemma 4 12B Unified** (Google) | 11.95B dense | 256K | Apache 2.0 | Encoder-free multimodal (text, image, audio, video frames); official QAT int4 builds |
| **Granite 4.2 3B / 8B** (IBM) | 3B, 8B dense | 128K (512K extended) | Apache 2.0 | Official FP8, MXFP4, NVFP4, GGUF, and MLX builds |
| **K2 Horizon 0.9B / 3.7B / 7B** (MBZUAI) | 0.9B to 7B | 128K (0.9B), 512K | Apache 2.0 | MBZUAI says the 0.9B is small enough for a watch; GGUF builds at launch |
| **Ternary Bonsai 2 27B** (PrismML) | 27.36B at 1.72 bits/weight | 262K | Apache 2.0 | Derived from Qwen3.8-27B. A 5.95 GB file vs ~54 GB at FP16; PrismML reports 98.2% of FP16 quality across 14 thinking-mode benchmarks. Needs PrismML's llama.cpp and MLX forks (stock llama.cpp cannot load it) |
| **Needle 3** (Cactus Compute) | 121M | - | Apache 2.0 | On-device tool calling, structured extraction, and embeddings in an 8-29 MB file at about 2 bits per weight |
| **Apple Foundation Models 3 (on-device)** | 3B dense; 20B sparse activating 1-4B | - | OS-provided | The 20B Core Advanced model keeps its full weights in NAND flash and loads selected experts into DRAM; ships in the iOS 27 cycle |

The shift: the small-model tier stopped competing on chat quality and started competing on **tool calling, planning, and screen grounding**, which are the capabilities a local agent actually needs. Four hardware patterns now change the sizing math: ternary-native weights that put a 27B reasoner in about 6 GB, flash-resident MoE that keeps most of a model out of DRAM, 2-bit experts that pack a 74B-total MoE into 24GB, and looped layers that buy quality with compute instead of memory, which is how a 4B model passed older 30B ones. See [On-Device and Edge Deployment](../04-inference-optimization/09-on-device-and-edge-deployment.md).

---

## Specialized Models

### Decision Models (December 2026)

A decision model answers yes/no, pick-one, and score questions with a typed value and a probability, bills input only, and writes no text. Use one where you were parsing a label out of a chat model. The large-vendor options are Gemini Decision 2 (December 15, $0.10 per 1M input; `v1beta` on the Gemini API, preview on Google Cloud), OpenAI's Decisions API on `gpt-6-luna` ($0.10), and Microsoft-Decision-1.1 ($0.042), alongside specialist and open models. Selection, threshold calibration, and failure modes are in [Decision Models and Decision APIs](05-decision-models-and-decision-apis.md).

<a id="coding-november-2026"></a>
### Coding (December 2026)

SWE-bench Verified and the public SWE-Bench Pro split are saturated (Opus 5 scores 99.4% on the Pro v2 public split versus 81.6% on the private set), so cite Terminal-Bench 4.1 and SWE-Bench Pro v2 private, with effort and runner. Scores below are from the tbench.ai Terminal-Bench 4.1 leaderboard at max effort, read December 16, 2026, with the cost of the full 330-trial run. Half-widths are about 2 to 3 points, so neighbors are often ties.

| Model | Role | Evidence |
|-------|------|----------|
| **GPT-6.2 Sol** | Cost-aware default for coding agents, $2/$10 | 61.52% for $349, not separable from GPT-6.2 Astra or GPT-6 Astra |
| **Claude Opus 5.5** | Default on the Claude stack, $4/$20 | 65.76% for $4,719 in Claude Code; its default Opus since 2.1.280 |
| **GPT-6.3 Astra** | The ceiling, $8/$40 | 68.18% for $1,653 in Codex, the top single model. GitHub's Copilot Fusion (71.21%) sits above it, but that is a routing product, not a model |
| **Claude Fable 5.2** | Escalation on the Claude side | 65.76% for $16,493, tied with Opus 5.5 |
| **Gemini 4 Carbon / Neon** | Google's long-run and interactive picks | 64.55% (`high`, $1,358) and 61.21% (`xhigh`, $1,922) |
| **Claude Sonnet 5.5** | Only at reduced effort | 63.94% for $7,334 at max, dearer than Opus 5.5 |
| **Kimi K3.1 Pro** | Top open weights | 59.7% for $1,087; the custom license gates MaaS use |
| **GPT-6.1 Terra** | $1/$5, for bounded tasks | 53.33% for $874, more than GPT-6.2 Sol's run cost; test at the effort you will pay for |
| **Muse Ember 1.1** | Cheapest agent loop worth testing | 47.27% for $34 |
| **GLM-5.3 / GLM-5.3-Flash** | Open agentic coding | 41.21% and 36.97%; GLM-5.3 SWE-Bench Pro v2 private 211/272; Flash is MIT at $0.15/$0.50 |
| **Claude Haiku 5.5** | Cheap coding sub-agent | 40% at $0.10/$0.50; keep each request under 100K tokens or it bills 5x |
| **DeepSeek V4.1-Flash** | Open (MIT) coding | Build 1017: 38.48% for $185. The current 1214 build is not on the board; AA's own run gives 53% |
| **Claude Opus 5** | Prior Claude flagship | SWE-Bench Pro v2 private 222/272 (81.6%), the top private score Scale published |
| **GPT-6 Luna** | Not a coding agent | 15.15% for $72 |

### Reasoning & Math

| Model | Approach | Best For |
|-------|----------|----------|
| **Claude Fable 5.2** | Always-on adaptive thinking | Highest HLE-Diamond (72.4, Scale Labs, high effort) and ARC-AGI-3 Standard (81.2%) scores |
| **GPT-6.3 Astra** | Effort `low` to `max`, plus persistent reasoning [beta] | AA v5.0.2 64 at $6.13 per task; the value pick at the ceiling |
| **GPT-6.2 Astra** | Effort `low` to `max`, no `none` | ARC-AGI-3 70.3% on ARC Prize's Standard board and 100.0% with the Provider Adapter; HLE-Diamond 66.9 |
| **Gemini 4 Neon / Carbon** | `thinking_level` up to `xhigh` (Neon) or `high` (Carbon) | HLE-Diamond 65.3 and 63.2; the cheaper model scores higher |
| **Claude Opus 5.5** | Always-on adaptive thinking | HLE-Diamond 53.2, well below its agentic standing, so do not infer one from the other |
| **Gemini 3.1 Pro Deep Think** | Sustained chain-of-thought | Scientific reasoning on the preview Pro model |
| **DeepSeek V4.1-Flash** | Effort dial 1-100 | Open (MIT) reasoning at peak $0.30/$1.20; AA v5.0.2 41 at max |
| **DeepSeek-R1** | RL-based thinking | Historical open reasoning baseline |
| **Grok 4.3 (DeepSearch)** | Web-grounded reasoning | Research tasks needing live information |

GPQA Diamond is saturated, so it no longer separates frontier models.

### Long Context (1M+)

| Model | Window | Pricing past the threshold |
|-------|--------|----------------------------|
| **Llama 4 Scout** | 10M | Self-hosted; industry-leading open-weight window |
| **Claude Fable 5.2 / Opus 5.5 / Sonnet 5.5** | 1M | Flat to 1M on Claude 4.6 and later, including fast mode |
| **Claude Haiku 5.5** | 1M | The exception: a prompt over 100K tokens bills the whole request at 5x ($0.50 / $2.50), and cached tokens count toward the threshold |
| **GPT-6.3 / 6.2 Astra, GPT-6.2 Sol, GPT-6.1 Terra, GPT-6 Luna** | 1.05M | The whole request bills at long-context rates (2x input, 1.5x output) above 272K input |
| **Gemini 4 Carbon / Neon / Hydrogen** | 1,048,576 shared in and out | No prompt-length tiers; synchronous output stops at 65,536 and goes further only through background execution or long decode |
| **Muse Ember 1.1** | 1M | Flat at any length; up to 524,288 output tokens |
| **Gemini 3.8 Flash / 3.1 Pro Preview** | ~1M input | 3.1 Pro Preview moves to $4/$18 above 200K |
| **Grok 4.7** | 500K | Every token doubled once the prompt reaches 200K |
| **Qwen4-35B-A3B, MiMo-V2.6, GLM-5.3, DeepSeek V4.1-Flash, Amazon Ergo, Hy4** | 1M | Open weights; KV cost per token varies by orders of magnitude across architectures. Check whether the window is native: Ling 3.2 Flash stretches 262K to 1M with YaRN |

---

## Embedding Models

<a id="api-embedding-models-november-2026"></a>
### API Embedding Models (December 2026)

| Model | Max input | Cost/1M | Notes |
|-------|-----------|---------|-------|
| OpenAI text-embedding-3-large | 8,192 | $0.13 | Unchanged; OpenAI shipped no new embedding model in 2026, and there is no "text-embedding-4" |
| OpenAI text-embedding-3-small | 8,192 | $0.02 | Cheapest mainstream API option |
| Voyage voyage-4-large / voyage-4 / voyage-4-lite | 32K | $0.12 / $0.06 / $0.02 | January 15, 2026; one shared embedding space across the three sizes |
| Voyage voyage-context-4, voyage-code-4 | - | $0.12 | voyage-code-4 +27.54% over voyage-code-3 (vendor-reported) |
| Cohere embed-v5.0-pro / embed-v5.0-fast | 128K | $0.12 / $0.08 | September 30, 2026; shared embedding space |
| Google gemini-embedding-2 | - | See Google's pricing page | Stable April 2026; multimodal. `text-embedding-004` is gone from the Gemini API, and Vertex AI retires it on April 1, 2027 along with `text-embedding-005`, `text-multilingual-embedding-002`, and `multimodalembedding@001`, with no replacement named. Vectors do not transfer, so plan a full re-index |

The MTEB scores this table used to carry were 2024-25 numbers that do not compare with current models. Prefer RTEB (retrieval-focused, with private sets) plus an eval on your own corpus.

### Open Source Embedding Models

| Model | Dimensions | Max Tokens | MTEB (legacy) | Notes |
|-------|------------|------------|---------------|-------|
| Nemotron 3 Embed 8B / 1B (NVIDIA) | - | - | - | July 16, 2026, OpenMDW-1.1; RTEB Multilingual #1 at 78.5 (vendor-reported) |
| Nemotron 3.5 Embed 8B / 1B (NVIDIA) | - | - | - | October 20, 2026, OpenMDW-1.1. Adds page images; NVIDIA says text embeddings are preserved from the same-size Nemotron 3 Embed model, so an existing text index can be reused when you add image search |
| pplx-embed-v2-context-9b-preview (Perplexity) | - | - | - | September 25, 2026 preview; do not mix its vectors with later releases |
| EmbeddingGemma 2 (Google) | - | - | - | October 2026, 740M parameters, Apache 2.0; text, image, video, and audio in one embedding space |
| BGE-large-en-v1.5 | 1024 | 512 | 63.9 | Instruction-tuned |
| E5-mistral-7b-instruct | 4096 | 32768 | 66.6 | Strong with instructions |
| Nomic-embed-text-v1.5 | 768 | 8192 | 62.3 | Long context, open |
| GTE-Qwen2-7B | 3584 | 32K | 72.1 | Strong 2024 open baseline |

### Embedding Selection Guide

| Requirement | Recommended | Why |
|-------------|-------------|-----|
| Best quality | voyage-4-large or embed-v5.0-pro, validated on your corpus | Current flagship APIs; benchmark on RTEB, not MTEB alone |
| Cost-efficient | voyage-4-lite or text-embedding-3-small | $0.02/1M |
| Self-hosted | Nemotron 3 Embed 8B | Open (OpenMDW-1.1); RTEB Multilingual leader (vendor-reported) |
| Long documents | embed-v5.0 (128K) or voyage-4 (32K) | Long input windows |
| Multilingual | Nemotron 3 Embed | RTEB Multilingual leader (vendor-reported) |
| Multimodal | gemini-embedding-2 | Multimodal input in one model |

See [Embeddings and Vector Spaces](../01-foundations/05-embeddings-and-vector-spaces.md) for how to evaluate them.

---

## Model Selection Framework

### Decision Tree

```
What is your primary constraint?

├── Cost → Use smaller model, consider open source
│   ├── Very cost sensitive → GPT-6 Luna ($0.10/$0.50), Claude Haiku 5.5 (same price under 100K-token prompts), Muse Ember 1.1 ($0.07/$0.35, trial first), DeepSeek V4.1-Flash (off-peak)
│   ├── Only need a label, yes/no, or score → a decision model (from $0.02/1M input, output free)
│   └── Moderate budget → GPT-6.2 Sol ($2/$10), Gemini 4 Hydrogen ($1.50/$7.50), GPT-6.1 Terra at medium effort or below
│
├── Quality + Reasoning → Use frontier models
│   ├── Highest reasoning → GPT-6.3 Astra (set effort), Claude Fable 5.2 if evals still fall short
│   └── Coding + reasoning → GPT-6.2 Sol (cost-aware), Claude Opus 5.5 (Claude stack)
│
├── Latency → Use fast models or paid speed tiers
│   ├── Interactive and cheap → GPT-6 Luna, Claude Haiku 5.5 at low effort, GPT-6.1 Terra at `none`
│   └── Frontier quality, faster → GPT-6.3 Astra at `medium`, Opus 5.5 fast mode ($8/$40), GPT-6.2 Ultrafast (3x through February 28, then 6x)
│
├── Self-hosting → Use open models (read the license first)
│   ├── Maximum capability → Kimi K3.1 Pro (MaaS gate above $20M), DeepSeek V4.1-Flash-1214 (MIT), Amazon Ergo (US origin, MaaS gate above $20M)
│   ├── Good balance → Inkling 2 Small (Apache 2.0), Ling 3.2 Flash (MIT), GLM-5.3-Flash (MIT)
│   ├── One GPU → Qwen4-35B-A3B (Apache 2.0, plus 20.5 GB host RAM), Bienenelfe 1.1 (Apache 2.0, EU origin)
│   └── Edge/mobile → Nanbeige4.3-3B, Gemma 4 12B or E4B, Granite 4.2 3B/8B, K2 Horizon 0.9B-7B
│
└── Privacy → Self-host, ZDR, or residency-pinned endpoints
    └── Opus 5.5 and Sonnet 5.5 support ZDR; Fable 5.2 needs EFS (beta); residency costs ~10% more
```

### Semantic Routing

Static decision trees are being replaced by **Semantic Routers**:
- **How it works**: A small, fast embedding model embeds the query. If it matches a "known easy" cluster, route to a cheap model (GPT-6 Luna, or Claude Haiku 5.5 for prompts under 100K tokens). Middle clusters go to GPT-6.2 Sol or Gemini 4 Hydrogen. If it hits an "agentic/logic" cluster, route to Claude Opus 5.5 or GPT-6.2 Sol at higher effort, and reserve GPT-6.3 Astra or Fable 5.2 for what those still fail. A decision model can replace the embedding step when the routing rule is easier to state than to cluster.
- **Benefit**: Automates cost-optimization without hardcoded rules.
- **Implementation**: Tools like `semantic-router` (Python), vLLM Semantic Router, or custom Weaviate/Pinecone classifiers.

**What late 2026 changed for routers:**
- **Effort is part of the route.** GPT-6.3 Astra at `medium` matches GPT-6.2 Sol at `max` on AA score and cost, in about a fifth of the time, and Terra at `max` costs as much per task as Sol while scoring lower. Route to (model, effort) pairs, and compare them on cost per task.
- **Prompt length is a price input.** Claude Haiku 5.5 bills the whole request at 5x once the prompt passes 100K tokens (cache reads count), OpenAI bills it at long-context rates above 272K input, xAI doubles every token once a prompt reaches 200K, and the other Claude 4.6-and-later models and Gemini 4 stay flat. Measure prompt length with the target model's tokenizer and route long prompts by price, not just by window size.
- **Speed is a tier, not a model.** OpenAI Fast (2x) and Ultrafast (3x on GPT-6.2 through February 28, 2027, 6x on GPT-6 Astra and GPT-6.1 Sol, none on GPT-6.3), Claude fast mode ($8/$40 on Opus 5.5, $16/$80 on Fable 5.2), and Gemini Priority (1.8x) mean a latency SLO maps to a tier per route.
- **Conversation state is model-bound, and now on both sides.** No other model except Mythos 5.2 can read Fable 5.2's thinking blocks, so stepping down mid-conversation loses them while escalating up to it keeps them. On GPT-6.2 and later, editing earlier turns or changing to certain models drops reasoning items. Switch at task boundaries and keep history append-only.
- **Safety refusals are routing events.** Fable 5.2 refusals come back as HTTP 200 with `stop_reason: "refusal"`; handle them with `fallbacks: "default"` or your own retry, and remember that benchmark scores labeled "with fallback" already include that routing.
- **IDs do not pin behavior.** Google now answers `gemini-2.5-pro` with 3.8 Flash, `gemini-2.5-flash` with 3.5 Flash-Lite, and `gemini-4-argon` with Carbon; `deepseek-flash` has changed builds twice since October; and Codex moved its default from a $2/$10 model to an $8/$40 one in a point release. Verify the served model, alert on changes, and rerun evals on vendor changelog events.
- **Failover needs a ramp.** xAI (since December 14) and Meta return 429s on sharp traffic increases even under your nominal quota, so keep secondaries warm instead of shifting all traffic at once.
- **SDK upgrades change the API contract.** Anthropic's SDK majors since October send API version `2026-10-21`, which rejects sampling parameters on every model. Pin SDK majors and API versions per route, and upgrade them like a model migration.
- **Gated access is a request field.** OpenAI's `access_programs.cyber` (`standard`, `daybreak_blue`, `daybreak_red`) decides refusal treatment per request, and its default changed with `gpt-6.1-terra`. A router that swaps models without setting it explicitly can change refusal behavior or hit a 400 or 403.

---

## Sovereign AI and Data Residency

**The 2026 Regulatory Reality:**
Enterprises must comply with GDPR (EU), DPDPA (India), Saudi Arabia PDPL, and sectoral rules. "Sovereign AI" is now a product category.

| Solution | Provider | Use Case |
|----------|----------|----------|
| **Azure Government/Sovereign** | Microsoft | Dedicated infra in 40+ regions; approved for US Gov/EU NIS2 |
| **AWS Sovereign Cloud** | Amazon | Physically isolated VPCs; GDPR-safe EU regions |
| **Google Distributed Cloud** | Google | Air-gapped on-prem Gemini deployment |
| **Residency-pinned API endpoints** | Anthropic (`inference_geo: "us"`, 1.1x on Claude 4.6 and later, stacking on Haiku 5.5's over-100K prices), OpenAI (regional endpoints, +10% for models released from March 5, 2026), Bedrock and Google Cloud regional Claude, Bedrock in-Region GPT-6 and GPT-6.3 Astra, Mistral EU, Gemini 4 on non-global Vertex AI endpoints (each about +10%). On Google Cloud (Google managed), regional endpoints serve Claude Sonnet 4.6 and earlier only; newer models, including Opus 5.5, Sonnet 5.5, Haiku 5.5, and Fable 5.2, need the global endpoint or the `us` or `eu` multi-region endpoints (10% over global), so residency there is geography-level, not single-region | Residency without self-hosting, priced as a published line item |
| **Frontier models on your premises** | Claude (Opus, Sonnet, Haiku, and Fable through the Bedrock APIs) and OpenAI models on AWS AI Factories, both announced December 2026 | Inference inside your own data center without open weights; no OpenAI price or date given |
| **Private Llama 4 / 3.3** | Meta (self-host) | Maximum data sovereignty; open weights (Llama 4 MoE or 3.3 dense) |
| **Permissive open weights (self-host)** | DeepSeek V4.1-Flash-1214, Z.ai GLM-5.3-Flash, Xiaomi MiMo-V2.6, Qwen4-35B-A3B; US origin: Inkling 2 Small, IBM Granite 4.2; EU origin: Aleph Alpha Bienenelfe 1.1 | MIT or Apache 2.0 weights; no data leaves your infra |
| **Mistral Large 3 (self-host)** | Mistral (Apache 2.0) | 675B MoE; open weights; strong multilingual. Its API retires April 30, 2027, and the Large 4 weights that replace it carry a MaaS gate |

**Tradeoff**: Dedicated sovereign clouds are priced by contract and usually carry a premium over standard regions, while per-request residency on the major APIs is now a published ~10% premium. Price residency per tenant and route only residency-bound traffic to pinned geos. Two newer wrinkles matter in regulated designs. Mistral's EU platform serves Z.ai's GLM-5.4, so model provenance and hosting jurisdiction are separate questions. And zero retention on the most capable models now comes with conditions: Anthropic's Enterprise Frontier Safeguards (beta since November 23, public preview on Bedrock) keeps encrypted safety data in your own bucket and makes your team, not Anthropic, review flagged cases, but it covers the Messages API only, is not HIPAA eligible, and is closed to organizations with a BAA. OpenAI's counterpart on Bedrock, Private Safety Processing, entered public preview December 1.

<a id="cost-comparison-at-scale-november-2026"></a>
### Cost Comparison at Scale (December 2026)

Assume 1M requests/day, 1K input + 500 output tokens, Standard tier list prices, no caching:

| Model | Input Cost/Day | Output Cost/Day | Total/Month |
|-------|----------------|-----------------|-------------|
| GPT-6.3 Astra / GPT-6.2 Astra / Claude Fable 5.2 | $8,000 | $20,000 | $840,000 |
| Claude Opus 5.5 / Gemini 4 Carbon / Meta Muse Wonder | $4,000 | $10,000 | $420,000 |
| Gemini 4 Neon | $3,000 | $7,500 | $315,000 |
| GPT-6.2 Sol / Claude Sonnet 5.5 / Kimi K3.1 Pro | $2,000 | $5,000 | $210,000 |
| Gemini 4 Hydrogen; Gemini 3.8 Flash from January 1, 2027 | $1,500 | $3,750 | $157,500 |
| Grok 4.7 | $2,000 | $3,000 | $150,000 |
| Qwen4-Max | $1,500 | $2,250 | $112,500 |
| GPT-6.1 Terra | $1,000 | $2,500 | $105,000 |
| Muse Spark 1.3 | $1,250 | $2,125 | $101,250 |
| Gemini 3.8 Flash (intro, through December 31) | $750 | $1,875 | $78,750 |
| Amazon Ergo 1.0 | $1,000 | $1,500 | $75,000 |
| DeepSeek V4.1-Flash (all at peak) | $300 | $600 | $27,000 |
| GPT-6 Luna / Claude Haiku 5.5 | $100 | $250 | $10,500 |
| Muse Ember 1.1 | $70 | $175 | $7,350 |

How to read it:
- **Cost per task beats cost per token.** The first row is three models at the same list price, yet at max effort AA measured $26.54 per task for Fable 5.2, $6.13 for GPT-6.3 Astra, and $4.00 for GPT-6.2 Astra. Sonnet 5.5 and GPT-6.2 Sol share a row too, at $10.02 and $1.01. Measure tokens per task on your workload before trusting this table.
- **Caching reorders it.** Cache reads cost 0.1x input on most older models, 0.05x on Opus 5.5, Sonnet 5.5, GPT-6.1 and later, and Gemini 4, and 0.025x on Fable 5.1 and 5.2. Gemini 4 caches only implicitly, so its cached cost is whatever hit rate Google's cache gives you, and from January 12, 2027 its cache writes cost 1.25x input by default.
- **Prompt size reorders it too.** At 1K-token prompts Haiku 5.5 ties GPT-6 Luna; at 150K-token prompts it bills $0.50 / $2.50 on every token while Luna stays at $0.10 / $0.50 until 272K.
- **Promotions expire.** Gemini 4 Argon and GPT-5.6 Sol both returned to list price around December 1, Meta's contributor IDs went away December 16, and Gemini 3.8 Flash doubles on January 1, 2027.
- **Self-hosting is priced in GPU-hours, not tokens, and those are rising.** The Silicon Data rental index on December 15 put an H100 at $3.20 and a B200 at $7.55 per GPU-hour, up from $2.97 and $6.70 on November 5, and Lambda's November 16 price increase took effect; see [Pricing and Costs](03-pricing-and-costs.md) for the break-even math.

---

## Capability Comparison

<a id="benchmark-snapshot-november-2026"></a>
### Benchmark Snapshot (December 2026)

| Model (effort) | AA Index v5.0.2 | AA cost per task | Terminal-Bench 4.1 (leaderboard) | Notes |
|-------|---------------|--------------------|--------------------|-------|
| **Claude Fable 5.2** (max) | 65 | $26.54 | 65.76% | With fallback; 42 minutes per task |
| **GPT-6.3 Astra** (max) | 64 | $6.13 | 68.18% | 57 at `medium` for $1.01 |
| **Gemini 4 Neon** (xhigh) | 62 | $6.44 | 61.21% | $3/$15 |
| **GPT-6.2 Astra** (max) | 62 | $4.00 | 62.12% | ARC-AGI-3 70.3% Standard, 100.0% Provider Adapter |
| **Gemini 4 Carbon** (high) | 60 | $7.76 | 64.55% | Tops the Arena text board (November 22) |
| **Claude Opus 5.5** (max) | 59 | $10.04 | 65.76% | With fallback |
| **GPT-6.2 Sol** (max) | 57 | $1.01 | 61.52% | 52 at `medium` |
| **Claude Sonnet 5.5** (max) | 55 | $10.02 | 63.94% | With fallback |
| **Gemini 4 Hydrogen** (xhigh) | 54 | $3.16 | - | $1.50/$7.50 |
| **GPT-6.1 Terra** (max) | 51 | $0.96 | 53.33% | 38 at `medium` |
| **Meta Muse Wonder Full** (max) | 50 | - | - | Muse Code subscription only; no API |
| **Kimi K3.1 Pro** (max, open) | 47 | $3.68 | 59.7% | MaaS-gated license |
| **MiniMax-M4** (max) | 47 | $1.74 | - | Weights promised, not released |
| **Meta Muse Wonder** (max) | 44 | $6.95 | - | $4/$20 |
| **Qwen4-Max** (xhigh) | 43 | $3.27 | - | API only |
| **Muse Ember 1.1** (max) | 41 | $0.077 | 47.27% | $0.07/$0.35 |
| **DeepSeek V4.1-Flash-1214** (max, open) | 41 | $0.86 | - | MIT; build 1017 scored 38.48% on Terminal-Bench |
| **Amazon Ergo 1.0** (fixed, open) | 38 | $1.67 | 33.94% | MaaS-gated license |
| **Muse Spark 1.3** (max) | 37 | $2.39 | - | $1.25/$4.25 |
| **Grok 4.7** (xhigh) | 35 | $12.43 | - | $2/$6 |
| **GLM-5.3** (max, open) | 32 | - | 41.21% | MIT plus MaaS review |
| **Gemini 3.8 Flash** (high) | 31 | $3.02 | - | Intro price through December 31 |
| **GPT-6 Luna** (max) | 28 | $0.20 | 15.15% | $0.10/$0.50 |
| **Claude Haiku 5.5** (max) | - | - | 40% | 36 on the older v5.0, which does not compare |

*Sources: Artificial Analysis Intelligence Index v5.0.2 and the tbench.ai Terminal-Bench 4.1 leaderboard, both read December 16, 2026.* On Scale's SWE-Bench Pro v2 private set (September 22, 272 tasks), which predates most of these models, Claude Opus 5 leads at 222, with Kimi K3 at 214 and GLM-5.3 and Gemini 3.8 Flash at 211. Rules for reading any table like this:
- **Index versions do not mix.** Label every AA number with its version. v5.0 (October 27), v5.0.1 (November 3), and v5.0.2 (November) each moved scores, and none compares with v4.x. The same goes for Terminal-Bench 4.0 and 4.1.
- **Effort moves the score as much as the model does.** GPT-6.3 Astra runs from 43 at `low` to 64 at `max`. Compare at the effort you will serve.
- **The top score is rarely the right default.** Fable 5.2's one-point lead over GPT-6.3 Astra costs more than four times as much per task, and the top Terminal-Bench row (GitHub's Copilot Fusion, 71.21%) is a routing product you cannot call as a model.
- **"With fallback" means a routed system.** Claude scores include safeguard fallbacks to Opus 4.8 or Opus 5 when a classifier intervened; pin fallback state the way you pin harness and effort.
- **Name the runner, not only the harness.** Amazon Ergo scores 49% in AA's Terminal-Bench 4.1 run and 33.94% on the tbench.ai board, both with mini-swe-agent.
- **Saturated sets stop discriminating.** SWE-bench Verified, the public SWE-Bench Pro split, and GPQA Diamond no longer separate frontier models; use private or held-out sets. See [Benchmarks and Leaderboards](../14-evaluation-and-observability/03-benchmarks-and-leaderboards.md).

<a id="task-specific-recommendations-november-2026"></a>
### Task-Specific Recommendations (December 2026)

| Task | Recommended Models | Why |
|------|--------------------|-----|
| **Autonomous Coding Agent** | GPT-6.2 Sol (cost-aware), Claude Opus 5.5 (Claude stack), GPT-6.3 Astra (ceiling) | Terminal-Bench 4.1: 61.52% for $349, 65.76% for $4,719, 68.18% for $1,653. Set effort explicitly |
| **Complex Reasoning** | GPT-6.3 Astra, then Claude Fable 5.2 | One AA point apart at under a quarter of the cost; Fable leads HLE-Diamond |
| **Agentic Computer Use** | Claude Opus 5.5 / Fable 5.2 with `computer_toolset_20260801`, Gemini 4 Hydrogen or Neon | OSWorld 2.1 offline partial 87.2% and 89.3% (Anthropic). Claude Haiku 5.5 is cheap enough to tempt you, but its 24.4% GUI prompt-injection success rate argues for tight isolation (Fable 5.2: 9.2%; both vendor-reported) |
| **High-Volume API** | GPT-6 Luna, Claude Haiku 5.5 (prompts under 100K) | $0.10 / $0.50; Luna has no 100K cliff |
| **Cheap Agent Loop** | Muse Ember 1.1 (trial) | AA 41 at $0.077 per task; new, so check rate limits and data terms |
| **Typed Decisions** | A [decision model](05-decision-models-and-decision-apis.md), tested on your labels | Input-only billing and a probability you can threshold |
| **Google-Stack Work** | Gemini 4 Hydrogen; Neon for hard interactive work | Hydrogen beats 3.8 Flash by 23 AA points at the same list price from January 1 |
| **Long Context RAG** | Claude Opus 5.5 / Sonnet 5.5 (flat to 1M), Gemini 4 Hydrogen | No long-context surcharge on either line except Haiku 5.5 above 100K; keep OpenAI prompts under 272K or price the cliff |
| **Ultra-Long Context** | Llama 4 Scout (10M) | Industry-leading 10M context; open weights |
| **Multimodal Real-time** | `gpt-live-1.1`, `gemini-4-live` | Full-duplex voice with delegated reasoning, or native audio with async tools |
| **Audio and Video Analysis** | Gemini 4 or GPT-6.3 Astra | No longer Google-only: Astra takes audio and inspects video natively, on OpenAI's own API only, 20 minutes per recording |
| **Private Production** | Qwen4-35B-A3B, GLM-5.3-Flash, Inkling 2 Small, MiMo-V2.6-Flash | Permissive licenses; single-GPU to single-node footprints |
| **Open-source Coding** | Kimi K3.1 Pro, DeepSeek V4.1-Flash-1214, GLM-5.3 (check the license) | Top open AA scores; only DeepSeek's carries no conditions |
| **Gated Cyber or Bio Work** | Claude Mythos 5.2, GPT-5.6-Cyber, GPT-6-Cyber, Gemini 3.8 Flash Cyber, GPT-6 Rosalind and GPT-Rosalind | Capability-tiered access programs with identity verification |
| **Creative/Chat** | GPT-6.2 Sol, Claude Sonnet 5.5 | Strong conversation quality and instruction following at $2/$10 |

---

## Interview Questions

### Q: How would you select a model for a production RAG system?

**Strong answer:**
I evaluate across these dimensions:

**1. Quality requirements:**
- Test on representative queries from the actual domain
- Measure answer correctness, hallucination rate, citation accuracy

**2. Cost analysis:**
```
Monthly cost = requests/day × 30 × (input_tokens × input_rate + output_tokens × output_rate)
```
Always calculate for the top 2-3 candidates, at the price that applies next quarter (Gemini 3.8 Flash doubles on January 1, 2027; Gemini 4 cache writes start billing January 12), with your measured cache hit rate, prompt-size distribution, and tokens per task.

**3. Latency requirements:**
- Tight TTFT budgets: GPT-6 Luna, Claude Haiku 5.5 at low effort, GPT-6.1 Terra at `none`; measure TTFT yourself
- If quality is paramount: accept multi-second latency with Claude Opus 5.5 or GPT-6.2 Sol, or buy speed with Opus 5.5 fast mode or OpenAI Fast

**4. Operational requirements:**
- Self-hosting: Qwen4-35B-A3B, GLM-5.3-Flash, or DeepSeek V4.1-Flash, after a license check
- Compliance / data residency: ZDR-eligible models, residency-pinned endpoints (~10% premium), or self-hosted

**5. Practical selection:**
- Start with GPT-6.2 Sol, Claude Sonnet 5.5 at reduced effort, or Gemini 4 Hydrogen for prototyping
- A/B test GPT-6 Luna or Claude Haiku 5.5 for the 80% of easy queries (cost)
- Keep Opus 5.5 on hard queries via semantic routing, and keep prompts under 272K on OpenAI models and under 100K on Haiku 5.5 (retrieved context counts, cached or not)

### Q: Explain the tradeoffs between proprietary and open source models.

**Strong answer:**
| Factor | Proprietary (OpenAI, Anthropic, Google) | Open Weights (Kimi, DeepSeek, Qwen, GLM) |
|--------|----------------------------------------|------------------------------------------|
| Quality | Higher at the top end | 18 points behind on AA v5.0.2 (47 vs 65), or 24 for the best MIT model (41) |
| Cost | Per-token pricing; $0.10/$0.50 at the low end | Compute + ops; cheap only at high utilization |
| Control | Limited | Full |
| Privacy | Data goes to provider (ZDR available on many models) | Stays on-prem |
| Updates | Automatic, sometimes under the same model ID | Manual; you pin the weights |
| Customization | Limited fine-tuning (OpenAI closed self-serve fine-tuning on December 15, 2026, and GPT-4o and GPT-4.1 fine-tunes shut down January 14, 2027) | Full fine-tuning |
| License | Terms of service | Ranges from MIT/Apache to MaaS-gated custom licenses |
| Ops overhead | None | Significant |

**Key insight (December 2026):** The gap is real, and cost no longer argues for open weights by default. On AA v5.0.2 Kimi K3.1 Pro (47) trails Claude Fable 5.2 by 18 points and Opus 5.5 by 12; in early November, on v5.0.1, the top gap was 13. Per task, GPT-6.2 Sol costs about the same as DeepSeek V4.1-Flash-1214 ($1.01 vs $0.86) and scores 16 points higher, while Meta's closed Muse Ember 1.1 matches DeepSeek's 41 for a tenth of the money. So choose open weights for control, residency, fine-tuning, and a model that cannot be rerouted or retired under you, which matters more after OpenAI closed self-serve tuning. Read the license first: Mistral Large 4 and Qwen Community 1.0 gate every MaaS business, and Kimi K3 and K3.1 Pro, Amazon Ergo, Muse Spark Open, Hy4, Step 5 Preview, MiniMax-M3.1-Flash, Mistral Medium 3.5, and GLM-5.3 all gate some commercial uses.

### Q: How do reasoning controls differ between GPT-6 and the Claude 5.5 generation, and what breaks when you route between them?

**Strong answer:**
Both vendors expose reasoning as an effort dial rather than a toggle, but the contracts differ:

- **OpenAI GPT-6 family**: effort `low` to `max`. GPT-6.2 and 6.3 have no `none` and no `temperature`, `top_p`, or logprobs; GPT-6.1 Terra still runs from `none` to `max`. Reasoning tokens are billed but not returned. "Pro" is a mode (`reasoning.mode: "pro"`) on models such as GPT-6.2 Sol, not on GPT-6.3 Astra. Tool calling on GPT-6.2 requires the Responses API.
- **Claude Opus 5.5 / Sonnet 5.5 / Fable 5.2**: adaptive thinking is always on (Sonnet 5.5's floor is `between_tools`; `disabled` returns a 400). Default effort differs by model: Opus 5.5 `medium`, Sonnet 5.5 and Fable 5.2 `high` on the API. Thinking, including the text between tool calls, arrives in `thinking` content blocks that are empty at the default `display: "omitted"` (the `display: "updates"` beta returns the text). Blocks are bound to the producing model and conversation. Under API version `2026-10-21` any `temperature`, `top_p`, or `top_k` returns a 400 on every Claude model.
- **What breaks in a router**: both vendors now punish edited history, in different ways. Claude fails loudly: changing anything before a thinking block returns a 400, on every account for Fable 5.2 and on newer accounts for earlier models. OpenAI degrades quietly: GPT-6.2 and later drop the affected reasoning items, and you find out only by reading `input_transformations`. Replaying a Claude conversation to another model silently drops its reasoning blocks, and forced `tool_choice` returns a 400 on Opus 5.5, Sonnet 5.5, and Fable 5.2, while Haiku 5.5 accepts it but skips thinking on that turn. An OpenAI-style top-level `instructions` field is also billed uncached on GPT-6.2 and later.

**Production choice**: Pin effort per route, keep conversation history append-only, use `auto` tool choice with strict schemas, and rerun evals at the effort you will actually serve. Log `stop_reason`, effort, and the served model on every call; visible reasoning is no longer something you can count on from either vendor.

### Q: You want to launch a hosted coding assistant on an open-weight model. How do you choose one?

**Strong answer:**
I screen in this order, because the first gate eliminates more candidates than benchmarks do:

1. **License triggers**: a hosted coding assistant is exactly what gated licenses target. Mistral Large 4 and Qwen3.8-Flash-Next (Qwen Community 1.0) need a separate license from day one. Kimi K3 and K3.1 Pro, Amazon Ergo, Muse Spark Open, and Step 5 Preview need a separate agreement once a MaaS business passes US$20M in revenue, usually counted with affiliates, and Tencent Hy4 above US$50M. K3.1 Pro's license defines MaaS as giving third parties meaningful control over inference or fine-tuning, so a coding assistant whose model is embedded in its own features may fall outside it; have counsel read the definition. MiniMax-M3.1-Flash needs at least a one-time notice for any commercial use, Mistral Medium 3.5 withdraws all rights above US$20M monthly revenue, and GLM-5.3's security review only bites above US$10B. DeepSeek V4.1-Flash, Ling 3.2 Flash, Inkling 2 Small, MiMo-V2.6, GLM-5.3-Flash, and Qwen4-35B-A3B are MIT or Apache. MiniMax-M4 and GLM-5.4 have no license to read yet, so they are out.
2. **Quality on like-for-like scales and on my tasks**: AA v5.0.2 (Kimi K3.1 Pro 47, DeepSeek V4.1-Flash-1214 41, Ling 3.2 Flash 33, GLM-5.3 32, Inkling 2 Small 31) and Terminal-Bench 4.1 (K3.1 Pro 59.7%, GLM-5.3 41.21%), at the effort I will serve, then my own eval on real repositories.
3. **Serving cost by architecture**: KV bytes per token differ by orders of magnitude across these models, DeepSeek V4.1-Flash activates 8B parameters at prefill but 16B at decode, and several checkpoints ship their own speculative-decoding heads. Size from the model card, not a generic formula.
4. **Supply chain**: mirror the exact weights and LICENSE files, pin dated builds (`deepseek-flash` changed twice in two months), watch for API-only refreshes that leave the open checkpoint behind (Qwen3.8-Max-0902), and treat post-trained derivatives as inheriting their base license.
5. **The closed baseline**: compare total cost per task against GPT-6.2 Sol and Muse Ember 1.1. If my utilization is low, the hosted closed model usually wins on cost, and I should say so before anyone buys GPUs.

### Q: A vendor says its new model beats your current one by 10 points. What do you check before switching?

**Strong answer:**
Six things. Some move a number by a point or two; effort, runner, and index version have each moved headline numbers by 10 points or more this year:
- **Runner**: vendor run or public leaderboard? Amazon Ergo scores 49% on Terminal-Bench 4.1 in Artificial Analysis's run and 33.94% on the tbench.ai board, with the same named harness.
- **Effort**: GPT-6.3 Astra is 64 at `max` and 57 at `medium` on AA v5.0.2, and the cheaper setting costs a sixth as much per task; compare at the effort you will pay for.
- **Harness**: mature coding harnesses barely change success (a 2026 study, arXiv 2612.05657, found a 1.8-point standard deviation across Claude Code, Codex, and Pi) but move cost about 1.5x. State-preserving adapters are a different matter: GPT-6.2 Sol goes from 54.9% to 98.2% on ARC-AGI-3 with ARC Prize's Provider Adapter.
- **Fallback state**: Claude scores "with fallback" belong to a router plus several models.
- **Index version and saturation**: Artificial Analysis shipped v4.3, v5.0, v5.0.1, and v5.0.2 between September and November, so a "10-point gain" across versions means nothing. Opus 5 scores 99.4% on the public SWE-Bench Pro split but 81.6% on the private one.
- **Cost per task**: at the same $2/$10 list price, Sonnet 5.5 and GPT-6.2 Sol differ by about 10x per AA task at max effort.

Then I run my own eval at the serving effort, on held-out tasks, with fallback state pinned, and I rerun it after vendor-side changes, because providers swap builds and reroute IDs under unchanged code.

---

## Release History (2026)

Earlier monthly headlines, kept for context. Each describes the landscape as it stood at the time; the sections above describe it as of December 16, 2026.

**November 2026 (October 1 to November 6).** Most of the new risk sat in billing rules rather than benchmarks. **Anthropic** shipped **Claude Haiku 5.5** (October 7, $0.10/$0.50 with a 5x price on requests above 100K prompt tokens), cut Sonnet 5.5 cache reads to $0.10, and shipped API version `2026-10-21`, which rejects sampling parameters on every model. **OpenAI** shipped **GPT-6.1 Terra** (October 26, $1/$5), the gated **GPT-6 Rosalind** (October 30) and **GPT-6-Cyber** (November 5, $20/$100), 12-hour prompt caching, and the **Decisions API** (GA October 22). **Google** made **Gemini 4 Argon** GA (October 13), announced **Gemini 4 Carbon** for a subset of cyber defenders (October 28), and rerouted `gemini-3.7-flash` and `gemini-3.5-flash` to newer models under the same IDs (October 8). **Meta** shipped the closed **Muse Wonder** (October 12) and **Muse Spark Open** weights (October 15). On open weights, **Mistral Large 4** (October 29) gated every MaaS business, and **Kimi K3.1 Pro** published its weights on November 4. Artificial Analysis re-baselined to v5.0 (October 27) and v5.0.1 (November 3), with Claude Opus 5.5 the best model developers could call.

**October 2026 (mid-August to October 1).** Anthropic, OpenAI, Google, SpaceXAI, and Meta all shipped new models in September, and the story was price as much as capability. **Anthropic** shipped **Claude Fable 5.1 and Mythos 5.1** (September 1, same $10/$50 with cache reads cut to 0.025x), **Claude Opus 5.5** (September 22, the first Opus price cut since Opus 4.5, to $4/$20, which Anthropic made its "start here" default), and **Claude Sonnet 5.5** (September 28, $2/$10). **OpenAI** shipped **GPT-6 Astra** (September 3, $10/$50, a Daybreak-first staged rollout and the first OpenAI model rated Critical for cybersecurity), **GPT-6 Sol and Luna** (September 22, $2/$10 and $0.10/$0.50, about half the GPT-5.6 prices they replaced, with no Terra tier until GPT-6.1 Terra on October 26), and **GPT-6.1 Sol** (September 29, same $2/$10 with 0.05x cache reads). **Google** shipped **Gemini 3.8 Flash** (September 2, its third Flash in six weeks, half price until January 1, 2027) plus a Fairwind-gated **3.8 Flash Cyber**, then on September 30 **announced Gemini 4 Argon**, rolling out to cyber defenders first (GA followed on October 13). **SpaceXAI** shipped **Grok 4.7** (September 21) on a new, larger base at an unchanged $2/$6, and **Meta** shipped **Muse Spark 1.3** (September 2). The practical consequences: the mid tier converged on **$2/$10** (Sonnet 5.5, GPT-6 Sol, GPT-6.1 Sol), cache-read multipliers began to differ by model (0.1x, 0.05x, 0.025x), OpenAI billed the whole request at long-context rates above 272K input, and the September Claude models rejected forced `tool_choice` and bound thinking blocks to the producing model and conversation, which broke naive routers. Benchmarks reset too: Artificial Analysis re-baselined its Intelligence Index (v4.3, September 7, itself replaced by v5.0 on October 27), Terminal-Bench 4.0 replaced 3.0, the public SWE-Bench Pro split saturated, and Claude scores began carrying a "with fallback" label. On open weights, **Z.ai shipped GLM-5.3's weights on schedule** (August 28) under an MIT-plus license, **Xiaomi's MiMo-V2.6-Pro** (September 21, MIT) took the top open-weight spot, **DeepSeek V4.1-Flash** (September 10, MIT) cut Flash prices less than a month after the August 16 increase, and Qwen's new Community License required a separate license for any MaaS or coding/office-assistant business. Retirements: the Assistants API shut down August 26, `gpt-5.4-cyber` was shut down October 1 on 20 days' notice, the original `gpt-4o-2024-05-13`, `o1`, `o3-mini`, and `o4-mini` snapshots were scheduled to leave the OpenAI API October 23 (they did), and Claude Sonnet 4.5 was deprecated for November 30.

**August 2026.** Most of the month's releases were post-training refreshes or derivatives rather than new pretraining runs, and no US frontier lab shipped a new flagship base model. The action moved to prices, licenses, and access control. The clear exception was Alibaba's Qwen3.8-Max, a genuinely new 2.4T base whose weights landed August 12. **Claude Sonnet 5's introductory $2/$10 per 1M became the permanent price on August 10**, and the scheduled September 1 rise to $3/$15 was canceled, making Sonnet 5 permanently cheaper than the Sonnet 4.6 it replaced. Running the other way, **DeepSeek raised V4 prices 3x to 12x effective August 16 at 16:00 UTC**, moving to peak and off-peak billing (off-peak is half of peak, and peak covers only 01:00-04:00 and 06:00-10:00 UTC on weekdays, excluding Chinese public holidays). That ended its run as the unambiguous cheap option. **OpenAI shipped GPT-5.6-Cyber** (August 10, $12.50/$75 per 1M) behind a new two-tier Daybreak Blue and Daybreak Red access program, at the time the most concrete production example of capability-tiered gating. **Google released Gemini 3.7 Flash** (August 13) at half price through year-end, and **SpaceXAI released Grok 4.6** (August 12) with a 500K context. On open weights the licensing picture split: **Alibaba's Qwen3.8-Max** (August 12, 2.4T/95B active) shipped under a bespoke commercially gated license while its **Qwen3.8-27B** sibling (August 14) shipped plain Apache 2.0, **Meta returned to open weights with Muse Glimmer** (August 10, 30B, Apache 2.0), and **Z.ai withheld GLM-5.3's weights** pending safety evaluation after cyber capability grew faster than expected (the weights then shipped on schedule, August 28). **Claude Opus 4.1 retired on August 5** on the Claude API, closing out the last $15/$75 Opus tier. Most benchmark figures in that month's launch posts were vendor-reported.

**July 2026.** Anthropic shipped a full generation refresh: **Claude Sonnet 5** (June 30, `claude-sonnet-5`, which became the default everywhere, at an introductory $2/$10 per 1M made permanent on August 10) and **Claude Opus 5** (July 24, `claude-opus-5`, unchanged $5/$25 with an optional Fast mode at $10/$50, about 2.5x faster). **Claude Fable 5 was restored globally July 1** after the export-control suspension, with a new jailbreak-specific cybersecurity classifier; Mythos 5 returned only to roughly 100 US critical-infrastructure organizations via Project Glasswing. **GPT-5.6 (Sol, Terra, Luna) reached general availability July 9**, and on July 30 OpenAI cut Luna 80% to $0.20/$1.20 and Terra 20% to $2/$12 (Sol stayed at $5/$30 until a promotional cut to $4/$20 on August 21). The open-weight frontier had its strongest month to that point: **Moonshot Kimi K3** (July 16, weights July 27) became the largest open-weight model to date at 2.8T total / 104B active with a 1M context, and **Thinking Machines Lab** debuted **Inkling** (July 15, 975B / 41B active, open weights), then the leading US open-weights model. Google shipped **Gemini 3.6 Flash**, **3.5 Flash-Lite**, and a government-gated **3.5 Flash Cyber** (July 21) while delaying Gemini 3.5 Pro, which never shipped. **Meta Muse Spark 1.1** (July 9) arrived with Meta's first paid self-serve model API ($1.25/$4.25 per 1M). Black Forest Labs announced **FLUX 3** (July 23), a unified image, video, audio, and action model, in gated early access. Most benchmark figures in these launches were vendor-reported.

**June 2026.** Anthropic released **Claude Fable 5** (June 9, `claude-fable-5`, $10/$50 per 1M, 1M context), then its most capable widely released model: a Mythos-class model made safe for general availability, with an Opus 4.8 fallback safeguard on sensitive topics. **Claude Mythos 5** shipped the same day as the unrestricted variant for Project Glasswing partners, succeeding Mythos Preview at less than half its price.

**June 10-26, 2026.** A dense second wave of June launches followed. **Google DeepMind DiffusionGemma** (June 10, Apache 2.0), Google DeepMind's first open-weight text-diffusion model, is a 26B Mixture-of-Experts (~4B active) that denoises blocks of tokens in parallel for roughly 4x faster generation on a single H100, trading some quality versus standard Gemma 4. **Gemini 3.5 Live Translate** (June 9 per launch coverage; Google's changelog had no entry for it, and it was listed as `gemini-3.5-live-translate-preview`) added real-time speech-to-speech translation across 70+ languages in public preview via the Gemini Live API and AI Studio. **Cohere North Mini Code 1.0** (June 9, Apache 2.0), Cohere's first open coding model, is a 30B / 3B-active MoE that runs on one H100. **Moonshot Kimi K2.7 Code** (June 12, Modified MIT) tuned K2.6 for long-horizon software work (1T / 32B-active MoE, roughly 30% fewer thinking tokens). **Z.ai GLM-5.2** (coding-plan access June 13, open weights under MIT June 16-17), a 744B / 40B-active MoE with a 1M context, reported SWE-Bench Pro 62.1, ahead of GPT-5.5 on that benchmark, at roughly $1.40 / $4.40 per 1M. **xAI Grok Imagine Video 1.5** reached general availability June 16 (image-to-video with synchronized audio, $0.080 per second of video), and **Grok 4.3** arrived on Amazon Bedrock June 15 ($1.25 / $2.50 per 1M, xAI's first model there). Alibaba's Qwen Cloud changelog listed a June snapshot adding vision to **Qwen 3.7-Max** (text-only at its May launch), though some independent coverage attributed that update to Qwen 3.7-Plus instead. Separately, on June 12 Anthropic suspended access to Claude Fable 5 and Claude Mythos 5 following a US export-control directive, with Mythos 5 later cleared for a limited set of US institutions. Then on June 26, OpenAI previewed **GPT-5.6** (Sol, Terra, and Luna) in a limited release to a small set of US-government-approved partners over dual-use cybersecurity concerns, echoing the Anthropic restriction; OpenAI claimed a new Terminal-Bench 2.1 record for Sol and pitched Terra at GPT-5.5-level quality for about half the cost. Most coding scores in these launches were vendor-reported.

**May 2026.** Anthropic Claude Opus 4.8 (May 28, same $5/$25 price as Opus 4.7; Dynamic Workflows research preview with hundreds of parallel subagents; fast mode at $10/$50, 3x cheaper than the Opus 4.7 fast mode); OpenAI GPT-5.5 (April 23) and GPT-5.5 Instant (May 5, default in ChatGPT); Claude Opus 4.7 (April 16, GA on Bedrock/Vertex/Foundry); Google Gemma 4 (April 2, Apache 2.0) and Gemini 3.2 Flash (quiet rollout May 5); DeepSeek V4 Pro and V4 Flash (April 24; the 75% V4 Pro discount was made permanent May 22, with a $0.435/$0.87 per 1M list price from June 1 that lasted until the August 16 repricing); Moonshot Kimi K2.6 (April 20, 1T MoE / 32B active); Alibaba Qwen 3.6 Plus / 3.6-35B-A3B / 3.6 Max-Preview; Mistral Medium 3.5 (April 29, unified chat/reasoning/coding/vision); Meta Muse Spark (April 8, first closed-weight Meta model). Meta also paused the Llama 4 Behemoth release amid capability concerns; it never shipped. Published SWE-bench Verified leaders before the Fable 5 launch: Claude Mythos Preview 93.9%, GPT-5.5 88.7%, Claude Opus 4.8 88.6%; ARC-AGI-2 leader: GPT-5.5 at 85.0%. Anthropic described Fable 5 as state of the art on nearly all tested benchmarks but put no standard numeric scores in its launch post.

---

## References

- Anthropic models overview: https://platform.claude.com/docs/en/about-claude/models/overview
- Anthropic model deprecations: https://platform.claude.com/docs/en/about-claude/model-deprecations
- OpenAI Platform models: https://developers.openai.com/api/docs/models
- OpenAI pricing and deprecations: https://developers.openai.com/api/docs/pricing and https://developers.openai.com/api/docs/deprecations
- Google AI models and changelog: https://ai.google.dev/gemini-api/docs/models and https://ai.google.dev/gemini-api/docs/changelog
- Meta Llama: https://www.llama.com/
- Meta Muse Wonder: https://about.fb.com/news/2026/10/introducing-muse-wonder-models/ and https://dev.meta.ai/models/muse-wonder/
- DeepSeek pricing: https://api-docs.deepseek.com/quick_start/pricing
- xAI Grok: https://docs.x.ai/developers/models
- Mistral AI: https://docs.mistral.ai/models/
- Anthropic API version 2026-10-21 migration: https://platform.claude.com/docs/en/api/migration-2026-10-21
- Artificial Analysis leaderboards and Intelligence Index methodology: https://artificialanalysis.ai/leaderboards/models and https://artificialanalysis.ai/methodology/intelligence-benchmarking
- Terminal-Bench 4.1: https://www.tbench.ai/news/terminal-bench-4-1 and leaderboard https://www.tbench.ai/leaderboard/terminal-bench/4.1
- OpenAI GPT-6.3 Astra: https://openai.com/index/introducing-gpt-6-3-astra
- Claude Fable and Mythos 5.2: https://www.anthropic.com/claude-fable-and-mythos-5-2
- Gemini 4 Carbon: https://ai.google.dev/gemini-api/docs/whats-new-gemini-4-carbon
- Amazon Ergo on Bedrock: https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html
- Scale SWE-Bench Pro v2: https://labs.scale.com/blog/swe-bench-pro-v2
- ARC Prize leaderboard: https://arcprize.org/leaderboard
- Arena (formerly LMArena): https://arena.ai/

---

*Next: [Capability Assessment](02-capability-assessment.md)*
