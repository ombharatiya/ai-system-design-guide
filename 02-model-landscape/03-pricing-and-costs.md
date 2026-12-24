# Pricing and Costs

Understanding the cost structure of LLM systems is essential for production planning. This chapter covers pricing models, cost optimization strategies, and total cost of ownership analysis.

## Table of Contents

- [Pricing Models](#pricing-models)
- [Current API Pricing](#current-api-pricing)
- [Cost Calculation](#cost-calculation)
- [Cost Optimization Strategies](#cost-optimization-strategies)
- [Context Caching Economics](#context-caching-economics)
- [Self-Hosting & GPU Cloud Arbitrage](#self-hosting--gpu-cloud-arbitrage)
- [Total Cost of Ownership](#total-cost-of-ownership)
- [Interview Questions](#interview-questions)
- [References](#references)

---

## Pricing Models

### Token-Based Pricing

Most LLM APIs charge per token:

```
Cost = (input_tokens × input_rate) + (output_tokens × output_rate)
```

**Key observations:**
- Output tokens usually cost 2-8x more than input tokens (5x on the current Claude, GPT-6 and Gemini 4 models and on Muse Ember; 3x on Grok 4.7 and Amazon Ergo; 6x on GPT-5.6; about 8x on Gemini 3.5 Flash-Lite; 2x on hosted MiMo-V2.6), and some open-weight hosts charge the same for both (Together AI's Llama 3.3 70B at $1.04 / $1.04), so output-heavy workloads should be priced on the output column first
- Reasoning tokens bill as output, and on the newest Claude models thinking can no longer be fully switched off
- The rate card is only the base: long-context cliffs, cache terms, speed tiers, residency and promotions multiply it

<a id="the-multipliers-on-top-of-the-rate-card-november-2026"></a>
### The Multipliers on Top of the Rate Card (December 2026)

Two requests with the same token counts on the same model can differ in price by more than 10x. These are the dimensions to model explicitly:

| Dimension | How it bills | Current examples |
|-----------|--------------|------------------|
| **Long-context cliff** | The **whole request** moves to a higher rate once the prompt crosses a threshold, not just the excess | Claude Haiku 5.5 above a 100K-token prompt: 5x on every token type, with cache reads and writes counted toward the threshold. OpenAI above 272K input: 2x input and cache, 1.5x output (discounted and Fast tiers too). xAI Grok 4.6/4.7 at or above 200K: all tokens doubled. Gemini 3.1 Pro Preview above 200K. Flat or untiered: other Claude 4.6-and-later models to 1M, the Gemini 4 line, Qwen4-Max, Muse Ember 1.1 |
| **Cache write / read** | Premium to write a prefix, discount to reread it within the TTL | OpenAI GPT-5.6 and later: write 1.25x (30-minute TTL) or 2.5x (12-hour TTL, Responses API only); read 0.1x, or 0.05x on GPT-6.1 and later. Anthropic: write 1.25x (5 min) or 2x (1 h); read 0.1x, 0.05x on Opus 5.5 and Sonnet 5.5, 0.025x on Fable 5.1 and 5.2. Gemini 4: implicit caching only, read 0.05x, and **writes bill 1.25x from January 12, 2027, on by default**. Gemini 3.x: read 0.1x plus hourly storage |
| **Service tier** | Pay less to wait, more to go first or faster | Batch 0.5x at OpenAI, Anthropic and Google, only 20% off at xAI, and no discount on Amazon Ergo. OpenAI background windows [beta]: 0.7x for a 2-hour target, 0.6x for 8 hours, tool-calling runs included. Flex 0.5x is winding down at OpenAI (not offered on GPT-6.2 or later) but current on the Gemini API; Google Cloud adds a Deferred tier at 0.5x with a 24-hour target. OpenAI Fast 2x (2.5x on GPT-5.5). Ultrafast 3x on GPT-6.2 through February 28, 2027, then 6x; 6x on GPT-6 Astra and GPT-6.1 Sol; not offered on GPT-6.3 Astra. Gemini Priority 1.8x, Bedrock Priority 1.75x, Anthropic fast mode 2x |
| **Data residency** | Region-pinned processing costs about 10% more | Anthropic `inference_geo: "us"` 1.1x on all token types (Claude 4.6+, stacking on Haiku 5.5's over-100K prices). OpenAI residency endpoints for models released since March 5, 2026. GPT-6.3 Astra on Bedrock costs $8.80 / $44 In-Region or Geo, against $8 / $40 on the global profile. Bedrock and Google Cloud regional Claude, Gemini 4 on non-global Vertex AI endpoints, Amazon Ergo's US profile, Mistral EU inference |
| **Promotional window** | Temporary rate with an end date, or only a floor date | Gemini 3.6/3.7/3.8 Flash at half price through December 31, 2026. GPT-6.2 Ultrafast at 3x through February 28, 2027. GPT-6 Rosalind at $10 / $50 "at least through" December 31, with no later price stated. MAI Code 2 in GitHub Copilot until May 17, 2027 |
| **Time of day** | Off-peak discount | DeepSeek off-peak is 50% of peak; peak is 01:00-04:00 and 06:00-10:00 UTC on weekdays only, excluding Chinese public holidays |
| **Per-minute** | Session or audio time instead of tokens | `gpt-live-1.1` $0.05/min active and $0.02/min on standby, plus backend tokens; `gpt-transcribe` $0.0045/min |
| **Billed refusals** | Safety stops that cost money | Anthropic bills pre-output refusals in the `bio`, `frontier_llm` and `reasoning_extraction` categories since September 24, 2026; other categories stay unbilled |
| **Data for discount** | Cheaper if the vendor may use your traffic | Google's invite-only Contributor Tier is 50% off Standard on Gemini 4 Carbon and Neon. Meta removed its `-contributor` IDs from pay-as-you-go on December 16, so Muse Spark 1.3 traffic on that ID moves from $0.10 / $0.20 to $1.25 / $4.25 |
| **Input-only billing** | Typed answers instead of text, with output free | OpenAI Decisions API (`gpt-6-luna`) and Gemini Decision 2 at $0.10 per 1M input; Microsoft-Decision-1.1 and TypeSafe Jev at $0.042. Caching differs: see [below](#decision-models-input-only-billing) |
| **Runtime meters** | Session or sandbox time on top of tokens | Claude Managed Agents $0.08 per running session-hour (idle free; not charged in the Bedrock preview). OpenAI containers $0.03 (1 GB), $0.12 (4 GB), $0.48 (16 GB) or $1.92 (64 GB) per 20 minutes, with a 5-minute minimum |
| **Failed long outputs** | Tokens you can still retrieve are billed | On Google Cloud, a Gemini 4 completion past 32K output tokens bills even if the request then times out. Use background execution for long outputs |

A request's effective price is therefore:

```
effective_cost = residency_mult × tier_mult × (
      uncached_in × in_rate(prompt_size)
    + cache_write × write_rate(prompt_size)
    + cache_read  × read_rate(prompt_size)
    + (visible_output + reasoning_tokens) × out_rate(prompt_size)
)
# rate(prompt_size) jumps for the WHOLE request past the vendor's long-context threshold
```

### Volume and Commitment Pricing

Public list prices carry no automatic volume discount. Discounts come from negotiated commitments, and the figures below are illustrative of enterprise deals, not public terms:

| Tier | Monthly Spend | Typical negotiated discount |
|------|---------------|-----------------------------|
| Standard | $0 - $5K | 0% |
| Growth | $5K - $50K | 10-20% |
| Enterprise | $50K+ | Custom negotiation |

```
Standard: $2.50 / 1M input tokens
Committed (1-year): $2.00 / 1M input tokens (20% savings)
```

**Capacity is now bought separately from price.** Anthropic no longer sells Priority Tier commitments (existing contracts run to term, and Claude Haiku 5.5 is not supported on Priority Tier, so a Haiku 4.5 commitment does not carry over to it), so guaranteed capacity comes from custom agreements or cloud reservations such as Bedrock Reserved (1- or 3-month terms). Anthropic's self-serve tiers (Start, Build, Scale) carry hard monthly spend caps of $500, $1,000 and $200,000; hitting one returns HTTP 429 with `enforced_spend_limit_reached` and no `retry-after` until 00:00 UTC on the 1st of the next month. A budget cap is now an availability risk, so alert well before it.

---

## Current API Pricing

<a id="november-2026-pricing"></a>
### December 2026 Pricing

> **Last verified: December 16, 2026.** Prices change frequently. Always re-check: [OpenAI](https://developers.openai.com/api/docs/pricing), [Anthropic](https://platform.claude.com/docs/en/about-claude/pricing), [Google](https://ai.google.dev/gemini-api/docs/pricing), [Meta](https://dev.meta.ai/docs/pricing-rate-limits), [xAI](https://docs.x.ai/developers/pricing), [DeepSeek](https://api-docs.deepseek.com/quick_start/pricing), [Mistral](https://mistral.ai/pricing/api). OpenAI's GPT-5.4 and later rows, and every row launched or repriced since November 6, were checked against vendor pages for this date. Other rows reflect the November 6 check; rows marked "carried over" reflect August 15, 2026. Third-party host prices (OpenRouter, Together AI, Fireworks) are each host's own list price and vary by provider.
>
> **What changed between November 6 and December 16, 2026:**
> - **The ceiling fell 20%.** Claude Fable 5.2 (November 9), GPT-6.2 Astra (November 17) and GPT-6.3 Astra (December 11) all list at $8 / $40, down from $10 / $50. Cached input fell further on Astra: $0.40 against $1.00.
> - **Google filled out Gemini 4.** Carbon $4 / $20 (its $2 / $10 launch price ended November 30), Neon $3 / $15, Hydrogen $1.50 / $7.50. Gemini 4 Argon doubled to $4 / $20 on December 1 as scheduled.
> - **Two new cheap agent options.** Meta's closed Muse Ember 1.1 at $0.07 / $0.35, flat at any length, undercuts GPT-6 Luna and Haiku 5.5. Amazon Ergo 1.0 (open weights) is $1 / $3 on Bedrock.
> - **Promotions ended.** GPT-5.6 Sol is back at $5 / $30, 2.5x the input and 3x the output price of GPT-6.2 Sol. Meta's contributor discount left pay-as-you-go on December 16.
> - **Waiting got a new price.** OpenAI's 2-hour and 8-hour background windows (30% and 40% off, beta) cover multi-step agents; Flex does not exist on GPT-6.2 or later, so Batch is the only 50% discount there.
> - **A charge to plan for:** Gemini 4 cache writes bill 1.25x input from January 12, 2027 unless you opt out per request.
> - **GPUs kept rising:** B300 rental is up 20% and B200 13% since November 5 on the Silicon Data index.

#### OpenAI (GPT-6 Generation)
| Model | Input / 1M | Output / 1M | Notes |
|-------|------------|-------------|-------|
| **GPT-6.3 Astra** | $8.00 | $40.00 | December 11, 2026. Cached $0.40 (0.05x), cache write $10 (30-minute) or $20 (12-hour). Above 272K input the whole request bills at $16 / $60 (cached $0.80). Batch $4 / $20; background 2h $5.60 / $28, 8h $4.80 / $24; Fast $16 / $80. **No Flex, Ultrafast or Pro mode.** 1.05M context, 128K output. Effort `low` to `max`; the default is not documented, so set it. Audio input bills at the text rate, about $0.0096 per minute (derived). On Bedrock at the same global price, 10% more for In-Region and Geo; not on the Foundry model list as of December 16. |
| **GPT-6.2 Astra** | $8.00 | $40.00 | November 17, 2026. Same card as 6.3 Astra, plus Ultrafast at $24 / $120 (3x) through February 28, 2027, then 6x. |
| **GPT-6.2 Sol** | $2.00 | $10.00 | November 17, 2026; OpenAI's newest Sol (there is no 6.3 Sol). Cached $0.10, cache write $2.50 or $5.00; above 272K $4 / $15. Batch $1 / $5; background 2h $1.40 / $7, 8h $1.20 / $6; Fast $4 / $20; Ultrafast $6 / $30 through February 28, 2027, then $12 / $60. No `none` effort, sampling parameters or Flex; tools need the Responses API. |
| **GPT-6.1 Terra** | $1.00 | $5.00 | October 26, 2026. Cached $0.05 (0.05x), cache write $1.25 or $2.50; above 272K the whole request bills $2 / $7.50. Batch and Flex $0.50 / $2.50; background 2h $0.70 / $3.50, 8h $0.60 / $3; Fast $2 / $10; no Ultrafast. Effort `none` to `max`, default `medium`. |
| **GPT-6 Luna** | $0.10 | $0.50 | September 22, 2026. Cached $0.01, cache write $0.125 or $0.25; above 272K $0.20 / $0.75; Batch and Flex $0.05 / $0.25; background 2h $0.07 / $0.35, 8h $0.06 / $0.30. Also the only model behind the Decisions API. |
| **GPT-6 Astra** | $10.00 | $50.00 | September 2026. Superseded at a lower price: pinned code overpays by 25%, and by 2.5x on cached input ($1.00 against $0.40). Above 272K $20 / $75. Batch and Flex $5 / $25; Fast $20 / $100; Ultrafast $60 / $300. |
| **GPT-6.1 Sol** | $2.00 | $10.00 | September 29, 2026. Same Standard card as GPT-6.2 Sol. Still has Flex ($1 / $5); Ultrafast is $12 / $60, twice the GPT-6.2 promotion. |
| **GPT-6 Sol** | $2.00 | $10.00 | September 22, 2026. Cached $0.20, twice the 6.1 and 6.2 rate; above 272K $4 / $15. |
| **GPT-6 Rosalind** (`gpt-6-rosalind`) | $10.00 promo | $50.00 promo | Trusted access only. Cut from $15 / $75; the promotion runs at least through December 31, 2026, with no later price stated. Cached $1.00; above 272K $20 / $75. |
| **GPT-6-Cyber** (`gpt-6-cyber`) | $20.00 | $100.00 | November 5, 2026, Daybreak Red plus a separate model approval and IP allowlisting. Cached $2; cache write $25 or $50; above 272K $40 / $150 (cached $4). No Batch, Flex or Fast rates. |
| **GPT-5.6 Sol** | $5.00 | $30.00 | Back at list since its $4 / $20 promotion ended on November 30. Cached $0.50, cache write $6.25; above 272K $10 / $45. Superseded: GPT-6.2 Sol is $2 / $10. |
| **GPT-5.6 Terra** | $2.00 | $12.00 | Above 272K $4 / $18. Superseded by GPT-6.1 Terra at half the input price and well under half the output price. |
| **GPT-5.6 Luna** | $0.20 | $1.20 | Above 272K $0.40 / $1.80. Superseded by GPT-6 Luna at half the input price and well under half the output price. |
| **GPT-5.6-Cyber** | $12.50 | $75.00 | August 10, 2026. Cached $1.25. Daybreak Red tier only. `gpt-5.5-cyber-preview` bills the same and shuts down February 1, 2027. |
| **GPT-Rosalind** (`gpt-rosalind-research`) | $5.00 | $25.00 | Life-sciences reasoning model, September 8, 2026, trusted access. Cached $0.50. |
| **GPT-5.5** | $5.00 | $30.00 | April 23, 2026. Cached $0.50; above 272K $10 / $45. Fast is 2.5x on this model. |
| **GPT-5.5 Pro / GPT-5.4 Pro** | $30.00 | $180.00 | No cached-input discount; above 272K $60 / $270. The current route to Pro is `reasoning.mode: "pro"` on `gpt-6.2-sol`, which OpenAI names as the replacement for `gpt-5-pro` and `o3-pro`. |
| **GPT-5.4** | $2.50 | $15.00 | Cached $0.25 (0.1x). Above 272K $5 / $22.50. |
| **GPT-5.4-mini** | $0.75 | $4.50 | Cached $0.075. |
| **GPT-5.4-nano** | $0.20 | $1.25 | Cached $0.02. Shuts down April 1, 2027 (to GPT-6 Luna). |
| **GPT-4.1** | $2.00 | $8.00 | Cached $0.50. `gpt-4.1-2025-04-14`, `gpt-4.1-mini-2025-04-14` and fine-tunes of them shut down January 14, 2027 (to `gpt-6-luna`, which cannot be fine-tuned). |
| **GPT-4o** | $2.50 | $10.00 | Cached $1.25. The original `gpt-4o-2024-05-13` snapshot shut down on the OpenAI API October 23, 2026; `gpt-4o-2024-08-06`, `gpt-4o-2024-11-20` and their fine-tunes shut down January 14, 2027 (to `gpt-6-luna`), on about three months' notice. On Azure Foundry, gpt-4o 2024-05-13 retires January 14, 2027, and its Global Standard and Data Zone Standard deployments auto-upgrade to gpt-5.1 (2025-11-13). |
| **GPT-4o-mini** | $0.15 | $0.60 | Cached $0.075. `gpt-4o-mini-2024-07-18` and its fine-tunes shut down January 14, 2027 (to `gpt-6-luna`). |

#### Anthropic (Claude 5.x Generation)
| Model | Input / 1M | Output / 1M | Context | Notes |
|-------|------------|-------------|---------|-------|
| **Claude Opus 5.5** | $4.00 | $20.00 | 1M | September 22, 2026 (`claude-opus-5-5`) on Claude API, Bedrock, Google Cloud, Microsoft Foundry and Claude Platform on AWS. Anthropic's "start here" default. Cache write $5 (5 min) / $8 (1 h); cache read $0.20 (0.05x); Batch $2 / $10; fast mode $8 / $40, out of research preview since October 15, on the Claude API, Claude Models on Google Cloud (Anthropic managed) and Foundry's Azure-hosted deployments. 128K output (300K on Batch with a beta header). Default effort `medium` (Opus 5 defaulted to `high`); thinking cannot be disabled. ZDR available. Retirement not before September 22, 2027. |
| **Claude Sonnet 5.5** | $2.00 | $10.00 | 1M | September 28, 2026 (`claude-sonnet-5-5`), same five platforms, price unchanged from Sonnet 5. Cache write $2.50 / $4.00; cache read $0.10 (0.05x, cut from $0.20 on October 7); Batch $1 / $5. 128K output. API default effort `high` (medium in Claude Code and the Claude apps). `thinking: {type: "disabled"}` returns 400; the lowest setting is `between_tools`. ZDR available. Retirement not before September 28, 2027. |
| **Claude Fable 5.2** | $8.00 | $40.00 | 1M | November 9, 2026 (`claude-fable-5-2`), GA on all five platforms. Cache read $0.20 (0.025x), the same dollar rate as Opus 5.5; cache write $10 (5 min) / $16 (1 h); Batch $4 / $20; fast mode $16 / $80, with no Batch. 128K output. Default effort `high` on the API, `medium` in Claude Code and the Claude apps; thinking always on. 30-day data retention unless Enterprise Frontier Safeguards covers you (beta since November 23: Messages API only, not HIPAA eligible, not available to organizations with a BAA; your cloud bills the storage). Retirement not before November 9, 2027. |
| **Claude Mythos 5.2** | $8.00 | $40.00 | 1M | Same model as Fable 5.2 with different safeguards, for organizations in Anthropic's verification programs only. |
| **Claude Fable 5.1** | $10.00 | $50.00 | 1M | September 1, 2026. Previous generation: 5.2 is 20% cheaper. Cache read $0.25 (0.025x); cache write $12.50 / $20.00; Batch $5 / $25. Retirement not before September 1, 2027. |
| **Claude Haiku 5.5** | $0.10 (prompt up to 100K) / $0.50 (over 100K) | $0.50 / $2.50 | 1M | October 7, 2026 (`claude-haiku-5-5`). Up to a 100K-token prompt: cache write $0.125 (5 min) / $0.20 (1 h), cache read $0.01, Batch $0.05 / $0.25. Over 100K: cache write $0.625 / $1.00, cache read $0.05, Batch $0.25 / $1.25. The higher prices apply to the **whole request**, and prompt length counts cache reads and writes, so a cache hit does not keep a long prompt in the cheap tier. 128K output. About 30% more tokens than Haiku 4.5 for the same text, and the high-resolution image tier bills a 2000x1500 image at about 2.5x Haiku 4.5's visual tokens. Not supported on Priority Tier. Retirement not before October 7, 2027. |
| **Claude Haiku 4.5** | $1.00 | $5.00 | 200K | Superseded by Haiku 5.5, which costs a tenth as much below 100K tokens. Still Active on the Claude API with no deprecation notice as of December 16; under Anthropic's 60-day policy the earliest it could retire there is mid-February 2027 (derived). Foundry moved its date from November 15 to February 22, 2027. |
| **Claude Opus 5** | $5.00 | $25.00 | 1M | July 24, 2026. Legacy, still available. Fast mode $10 / $50. |
| **Claude Sonnet 5** | $2.00 | $10.00 | 1M | June 30, 2026. Legacy, still available. Its introductory price was made permanent on August 10, 2026. |
| **Claude Fable 5** | $10.00 | $50.00 | 1M | June 9, 2026. Legacy, still available. Cache read $1.00 (0.1x), four times the Fable 5.1 rate. |
| **Claude Opus 4.8** | $5.00 | $25.00 | 1M | May 28, 2026. Legacy. Fast mode was removed November 30, 2026: `speed: "fast"` now errors, including when Opus 4.8 is a fallback target. |
| **Claude Opus 4.7 / 4.6** | $5.00 | $25.00 | 1M | Legacy. Fast mode is no longer offered (4.7 errors; 4.6 runs at standard speed and rates). |
| **Claude Sonnet 4.6** | $3.00 | $15.00 | 1M | Legacy; Sonnet 5.5 is newer and cheaper. |
| **Claude Sonnet 4.5** | $3.00 | $15.00 | 200K | Retired on the Claude API November 30, 2026; requests error. Bedrock: public extended access (higher provider-set pricing) from January 8, 2027, end of life April 8, 2027 (GovCloud: January 27 and April 27). |
| **Claude Opus 4.5** | $5.00 | $25.00 | 200K | Deprecated November 23, 2026; retires January 22, 2027 on the Claude API (to `claude-opus-5-5`). Bedrock: extended access February 23, end of life May 23, 2027. Foundry lists February 22, but Anthropic says its own date applies there too: plan for January 22. |

> [!NOTE]
> **Anthropic billing rules worth memorizing (December 2026):**
> - **Flat long context, with one exception.** Claude 4.6 and later bill the full 1M window at standard rates, with fast-mode premiums flat across it too. The exception is Claude Haiku 5.5: a prompt over 100,000 tokens (cache reads and writes included) moves the whole request to 5x.
> - **Cache reads differ by model:** 0.1x on most models (including Haiku 5.5), 0.05x on Opus 5.5 and Sonnet 5.5, 0.025x on Fable 5.1 and 5.2. In dollars, Fable 5.2 and Opus 5.5 both reread at $0.20 per 1M. Batch is 50% and stacks with caching.
> - **Fast mode** runs on Fable 5.2 ($16 / $80), Opus 5.5 ($8 / $40) and, in research preview, Opus 5 ($10 / $50). Opus 4.8 lost it on November 30, 2026. It stacks with caching and residency multipliers but is not available on the Batch API.
> - **Residency:** `inference_geo: "us"` costs 1.1x on input, output, cache writes and cache reads for Claude 4.6 and later, including Haiku 5.5's over-100K prices; older models return 400 if the parameter is set.
> - **Refusals:** since September 24, 2026, pre-output refusals with `stop_details.category` of `bio`, `frontier_llm` or `reasoning_extraction` are billed; other categories are not. Break refusal spend out by category on cost dashboards.
> - **Breaking changes that touch cost code:** API version `2026-10-21`, which the current SDK majors send by default, returns 400 on `temperature`, `top_p` and `top_k` at any value on every model. Fable 5.1 and 5.2, Opus 5.5 and Sonnet 5.5 return 400 on `tool_choice` of `any` or `tool`. On Fable 5.2, editing history before a thinking block returns 400 for every account, and no other generally available model reads its thinking blocks, so a step down loses that reasoning.
> - **Retirement dates differ by platform.** Bedrock and Google Cloud (Google managed) set their own schedules. Anthropic says its dates apply to the Claude API, Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed) and Foundry, but Microsoft's table disagrees in both directions: later for Opus 4.5 (February 22 against January 22, 2027), and earlier for `claude-opus-4-6` (February 2) and `claude-sonnet-4-6` (February 10), for which Anthropic has issued no notice. Plan for the earlier date and confirm with both vendors.

#### Google (Gemini 3.x and 4)
| Model | Input / 1M | Output / 1M | Context | Notes |
|-------|------------|-------------|---------|-------|
| **Gemini 4 Carbon** (`gemini-4-carbon`) | $4.00 | $20.00 | 1M shared by input, thinking and output | GA November 10, 2026, paid tier only. Cached $0.20; Batch and Flex $2 / $10; Priority $7.20 / $36. Synchronous output stops at 65,536 tokens; longer needs background execution or long-decode continuation. |
| **Gemini 4 Neon** (`gemini-4-neon`) | $3.00 | $15.00 | 1M shared | GA November 18, 2026, paid tier only. Cached $0.15; Batch and Flex $1.50 / $7.50; Priority $5.40 / $27. |
| **Gemini 4 Hydrogen** (`gemini-4-hydrogen`) | $1.50 | $7.50 | 1M shared | GA November 12, 2026; has a free tier. Cached $0.075; Batch and Flex $0.75 / $3.75; Priority $2.70 / $13.50. The same list price Gemini 3.8 Flash reaches on January 1. |
| **Gemini 4 Argon** (`gemini-4-argon`) | $4.00 | $20.00 | 1M shared | Deprecated December 1, 2026. Per Google's notice, Gemini API requests route to Carbon from December 15 at the same list price; Carbon can spend more thinking tokens, so check `thinking_level`, output caps and timeouts. Google Cloud still lists Argon with no routing notice. |
| **Gemini 3.8 Flash** | $0.75 intro ($1.50 from Jan 1, 2027) | $3.75 intro ($7.50 from Jan 1, 2027) | 1M (65K out) | GA September 2, 2026. Output price includes thinking tokens. Batch and Flex half of Standard; Priority $1.35 / $6.75 intro ($2.70 / $13.50 from January 1); cache read $0.075 intro ($0.15) plus storage $0.50 per 1M tokens per hour intro ($1.00). Keeps explicit caching, which the Gemini 4 line lacks. |
| **Gemini 3.7 Flash / 3.6 Flash** | $0.75 intro | $3.75 intro | 1M | Same introductory price and January 1, 2027 doubling. Since October 8, `gemini-3.7-flash` requests are served by 3.8 Flash. On Vertex AI both retire January 28, 2027 (to `gemini-4-hydrogen`). |
| **Gemini 3.1 Pro Preview** | $2.00 | $12.00 | 1M | Above 200K: $4.00 / $18.00. Still a preview with no shutdown date; Google's upgrade table points it to Gemini 4 Neon. |
| **Gemini 3.5 Flash** | $1.50 | $9.00 | 1M | Requests route to `gemini-3.6-flash` since October 8; Google has not said how rerouted requests bill. Move off the ID rather than guess. |
| **Gemini 3.5 Flash-Lite** | $0.30 | $2.50 | 1M | Google's recommended target for new projects that would have used 2.5 Flash-Lite. |
| **Gemini 3.1 Flash-Lite** | $0.25 | $1.50 | 1M | Shutdown May 7, 2027 (to 3.5 Flash-Lite). |
| **Gemini 3 Flash Preview** | $0.50 | $3.00 | 1M | Preview. |
| **Gemini 2.5 Flash-Lite** | $0.10 | $0.40 | 1M | Restricted to existing users; not deprecated. |

Google Search grounding: 5,000 free requests per month shared across Gemini 3 and newer models, then $14 per 1,000. New paid Gemini API projects have stored requests by default (`store=true`) since October 26; older projects keep their setting.

> [!WARNING]
> **Two silent repricings on the Gemini API.** Since December 1, 2026, `gemini-2.5-pro` requests route to and bill at Gemini 3.8 Flash rates ($0.75 / $3.75, doubling January 1, 2027), and `gemini-2.5-flash` requests at Gemini 3.5 Flash-Lite rates ($0.30 / $2.50). Pinned code keeps returning 200s, so the bill and the model's behavior change together. `gemini-2.5-flash-lite` is not deprecated. For the breaking changes on the routed targets and the Vertex AI status, see [Model Taxonomy](01-model-taxonomy.md#gemini-31-pro-preview-google---february-2026).
>
> **From January 12, 2027, Gemini 4 cache writes bill 1.25x input, on by default.** Reads stay at 0.05x, the minimum cacheable prefix is 4,096 tokens, and the default minimum TTL becomes 5 minutes. A workload of unique prompts (RAG, extraction, classification) pays up to 25% more for input with no code change. Send `cache_control: {"mode": "off"}` on every single-use request; the field is already accepted. Batch is exempt for now. One reuse pays for the write: 1.25x plus 0.05x is 1.30x against 2.0x uncached. On Google Cloud the published write prices cover Neon ($3.75) and Hydrogen ($1.875), not Carbon or Argon.

#### xAI (Grok)
| Model | Input / 1M | Output / 1M | Context | Notes |
|-------|------------|-------------|---------|-------|
| **Grok 4.7** | $2.00 | $6.00 | 500K | September 21, 2026. Cached $0.50. At or above a 200K prompt the rate becomes $4 / $12 (cached $1) **for every token in the request**. Batch is only 20% off; Priority 2x; US endpoint 1.1x. AA Index v5.0.2: 35 (`xhigh`) at $12.43 per task. Still xAI's newest text model as of December 16. xAI's docs now carry the SpaceXSI brand. `grok-build-0.1` reached end of life on November 19. |
| **Grok 4.6** | $2.00 | $6.00 | 500K | August 12, 2026. Superseded by 4.7 at the same price and long-prompt rule. |
| **grok-4.3** | $1.25 | $2.50 | - | Redirect target for the text slugs xAI retired on May 15, 2026 (`grok-4-0709`, `grok-4-fast`, `grok-4-1-fast`, `grok-3`). Old slugs still resolve but bill at grok-4.3 rates and behavior. Azure Foundry still lists `grok-4` and `grok-4-1-fast` as GA. |

#### Open-Weight, Challenger, and Value-Tier Models via API
| Model | Input / 1M | Output / 1M | Context | Provider and License Notes |
|-------|------------|-------------|---------|----------------------------|
| **DeepSeek V4.1-Flash** (`deepseek-flash`) | $0.30 peak / $0.15 off-peak | $1.20 peak / $0.60 off-peak | 1M (384K out) | Served by the V4.1-Flash-1214 build (MIT) since December 14, which replaced 1017 in place at the same prices. AA Index v5.0.2: 41 at max, $0.86 per task, the best score without a license gate. Cache-hit input $0.006 / $0.003. Concurrency limit 2,500. Since November 18, search and fetch calls the server makes inside a chat request are not billed per call (results bill as tokens); direct Search and Fetch API calls stay $0.75 per 1,000 each. Legacy `deepseek-v4-flash` names route here. |
| **DeepSeek V4-Pro** (`deepseek-v4-pro`, build 0813) | $1.32 peak / $0.66 off-peak | $3.96 peak / $1.98 off-peak | 1M | Unchanged since the August 16 repricing. Cache-hit input $0.044 / $0.022. AA Index v5.0.2: 23, well behind the cheaper Flash. V4.1-Pro has not launched. Concurrency limit 500, which caps fan-out. |
| **Amazon Ergo 1.0** (`amazon.ergo-1.0`) | $1.00 | $3.00 | 1M (128K out) | December 1, 2026, Bedrock global profile; US profile 10% more. Cache read $0.03, write $1.25 (30 min). **Flex and Batch cost the same as Standard.** Text only, 1.1T / 55B active. Open weights under the Amazon Ergo license (separate agreement for MaaS above US$20M revenue). One fixed reasoning level. AA Index v5.0.2: 38 at $1.67 per task, the top US-origin open score. |
| **Ling-3.2-flash** | $0.075 | $0.22 | 1M | Ant Group, December 7, 2026, MIT, 560B / 25B active. Price as listed by AA. AA Index v5.0.2: 33 at $0.76 per task. |
| **Inkling 2 Small** | $0.30 | $1.00 | 1M | Thinking Machines, November 12, 2026, Apache 2.0, 594B / 17B active. Price as listed by AA. AA Index v5.0.2: 31. |
| **Xiaomi MiMo-V2.6-Pro** | $0.435 | $0.87 | 1M | September 21, 2026, MIT, 1.02T total / 42B active. OpenRouter price. AA Index v5.0.2: 30. |
| **Xiaomi MiMo-V2.6-Flash** | $0.14 | $0.28 | 1M | 309B / 15B active, MIT. OpenRouter price. AA Index v5.0.2: 27. |
| **Z.ai GLM-5.4** | $1.40 | $4.40 | 1M (128K out) | Announced November 23, 2026. Cached $0.26 ($0.14 on Mistral, which hosts it since December 2). API only: Z.ai plans to open the weights, with no date. AA Index v5.0.2: 42 at max, but $5.08 per task. |
| **Z.ai GLM-5.3** | $1.40 | $4.40 | 1M | Cached $0.26. Weights under MIT plus a Z.ai security-review clause for Model-as-a-Service operators above US$10B revenue over 12 months. Also on Mistral and Amazon Bedrock. AA Index v5.0.2: 32 at max. |
| **Z.ai GLM-5.3-Flash** | $0.15 | $0.50 | 1M | August 26, 2026, plain MIT, 320B / 18B active. Cached $0.03. AA Index v5.0.2: 28. |
| **MiniMax-M4** | $0.80 | $3.10 | 1M | December 3, 2026. Cached $0.05; Highspeed $1.60 / $6.20. API only: MiniMax says weights will come "soon", and there is no license to read. AA Index v5.0.2: 47 at max for $1.74 per task, and 40 to 42 at every lower effort. |
| **Moonshot Kimi K3** | $3.00 | $15.00 | 1M | Cached $0.30 (Fireworks lists the same). Superseded by K3.1 Pro at a lower price. Custom license: a separate agreement is required for MaaS operators above US$20M revenue over 12 months. On Amazon Bedrock since September 18 with explicit prompt caching; the global cross-Region profile is about 10% cheaper than the US one. |
| **Moonshot Kimi K3.1 Pro** | $2.00 | $10.00 | 1M | API October 23, 2026; weights November 4 under the custom Kimi K3.1-Pro License (separate agreement for MaaS above US$20M revenue over 12 months; display clause above 100M monthly users or US$20M revenue). `kimi-k3.1-pro-highspeed` $4 / $20 for 2-3x speed (Moonshot); batch at 60% of standard. AA Index v5.0.2: 47, the top downloadable score, at $3.68 and 39 minutes per task. That is GPT-6.2 Sol's list price for 10 fewer points and over 3x the task cost, with weights you can take elsewhere. |
| **Qwen4-Max** (`qwen4-max`) | $1.50 | $4.50 | 1M | November 16, 2026, API only, no weights. International (Singapore) and US price; $1.413 / $4.24 in Beijing and Global. Cache read $0.075; write $1.875 (5 min) / $3.00 (1 h). No input-length tiers. AA Index v5.0.2: 43 at $3.27 per task. |
| **Qwen4-35B-A3B** | $0.06 | $0.36 | 1M | Weights December 3 to 4, 2026, Apache 2.0, 35B / 3B active plus a 20B n-gram table. Alibaba Cloud price as listed by AA. AA Index v5.0.2: 25 at `xhigh`, $0.55 per task (205K output tokens, over twice its class median). |
| **Qwen3.8-Max / -0902** | $2.00 | $6.00 | 1M | Superseded by the cheaper Qwen4-Max. The open 2.4T / 95B-active checkpoint is still the August 12 build and has a MaaS and assistant-product gate above US$50M revenue over 12 months. |
| **Qwen3.8-Flash** (hosted Flash-Next) | $0.15 | $0.47 | 1M | Qwen Cloud. Open weights (Qwen3.8-Flash-Next) use Qwen Community License 1.0, which requires a separate license for any MaaS or coding/office-assistant business regardless of revenue. AA Index v5.0.2: 28. |
| **Tencent Hy4 preview** | $0.834 | $2.501 | 1M | August 28, 2026, Apache 2.0, 770B / 49B active. Tencent TokenHub list (cache hit $0.042); third-party OpenRouter hosts match. |
| **Tencent Hy4** (full, `tencent/hy4`) | $0.417 | $1.25 | 1M | November 4, 2026; weights since November 20 under the Tencent Hy License (separate license for MaaS above US$50M revenue or products above 100M monthly users), not the preview's Apache 2.0. OpenRouter price; AA lists $0.83 / $2.50. AA Index v5.0.2: 35. Hy4-flash (220B / 12B active, same license) is $0.07 / $0.28 and scores 24. |
| **Meta Muse Ember 1.1** (closed, `muse-ember-1.1`) | $0.07 | $0.35 | 1M (524K out) | December 8, 2026, Meta Model API; free until December 15, so list price applies now. Cached $0.002, flat at any length. Effort defaults to `max`. AA Index v5.0.2: 41 at $0.077 per task. Post-promotion rate limits are not stated. Muse Ember 1.0 is $0.10 / $0.50 and triples above 200K input. |
| **Meta Muse Wonder** (closed, `muse-wonder-1.0`) | $4.00 | $20.00 | 1M | October 12, 2026, labeled preview by Meta. Cached $0.20. Opus 5.5's list price at a lower AA Index v5.0.2 score (44 vs 59, both max effort). Muse Wonder Full has no API price: it is available only through Muse Code subscriptions. |
| **Meta Muse Spark 1.3** (closed) | $1.25 | $4.25 | 1M | September 2, 2026, Meta Model API and Muse Code. Cached $0.15. Requests to `muse-spark-1.3-contributor` ($0.10 / $0.20) fail on pay-as-you-go from 8am PT on December 16; the standard ID costs 12.5x the input and about 21x the output. AA Index v5.0.2: 37 at $2.39 per task. |
| **StepFun Step 5 / Step 5 Preview** | $1.00 | $2.70 | 1M | Step 5 is API only: AA Index v5.0.2 40 at $1.48 per task. Only the Preview (600B / 27B active) has weights, under StepFun Model License 1.0 (separate agreement for MaaS above US$20M revenue and for any branded device). |
| **Mistral Large 4** | $0.70 | $2.10 | 1M | Cached $0.07. Listed as GA on Mistral's model page. Open weights since October 29 (about 1T total, 49B active) under the Mistral Ecosystem Open-Weight License, which requires a separate commercial license for any MaaS business, with no revenue threshold. Reasoning modes Low, Medium and High, with **High as the default**, so unset effort spends more tokens. AA Index v5.0.2: 26 at High, $2.06 per task. Named replacement for Medium 3.5 and Large 3. |
| **Mistral Medium 3.5** | $1.50 | $7.50 | 256K | Deprecated October 31, 2026; retires April 30, 2027 (to Large 4). Weights under a modified MIT license that withdraws all rights from organizations above US$20M monthly revenue. EU regional inference +10%. |
| **Mistral Large 3** | $0.50 | $1.50 | 256K | Mistral API, AWS Bedrock. Deprecated on the Mistral API October 31, 2026; retires there April 30, 2027. Large 4 costs 40% more. |
| **Microsoft MAI-Thinking-1** | From $2.00 | From $8.00 | 256K total (64K max output) | August 12, 2026, Foundry public preview; price in Microsoft's Foundry blog (updated August 12). About 1T total / 35B active. Global Standard only, no PTU; default quota 0 TPM and 0 RPM, so request capacity first. |
| **MAI-Code-1.1-Flash** | $0.20 | $1.20 | check latest | Microsoft, August 11, 2026. Still listed. |
| **MAI Code 2 / Code 2 Flash** | $0.50 / $0.05 | $2.50 / $0.25 | - | GitHub Copilot prices until May 17, 2027, then double. Cached $0.025 / $0.005. Not a Foundry price: there, Flash is limited-access preview and Code 2 is "coming soon". |
| **Inception Mercury 2.5** (diffusion) | $0.20 | $0.75 | 260K | **API shuts down after December 28, 2026; do not start on it.** Cached $0.02. 1,107 tokens/s (vendor-reported). |
| **Llama 3.3 70B** | $1.04 | $1.04 | 128K | Together AI list. Groq shut down `llama-3.3-70b-versatile` for free and developer tiers on August 16, 2026. |
| **Llama 4 Scout / Maverick** | check latest | check latest | 10M / 1M | Groq retired Scout for free and developer tiers on July 17, 2026, and fast-inference hosts now center on gpt-oss, Qwen, GLM and DeepSeek. Scout's effective context degrades fast past 32K. |
| **Gemma 4 / Qwen3.8-27B** | self-host | self-host | 256K / - | Apache 2.0. Qwen4-35B-A3B scores 5 AA points above Qwen3.8-27B if you have the host RAM. |
| **Meta Muse Spark Open** | $1.25 (Fireworks) or self-host | $4.25 (Fireworks) or self-host | 1M (1,040K on Fireworks) | October 15, 2026, 816B / 42B active. Fireworks cached $0.15. The same price as the closed Muse Spark 1.3, so choose on license and data terms. Muse Model License: "Built with Muse Spark Open" attribution, and a separate Meta agreement for MaaS operators above US$20M revenue. AA Index v5.0.2: 25. |
| **MiniMax-M3.1-Flash** | $0.15 or self-host | $0.60 or self-host | 1M | MiniMax API price, cached $0.015. About 428B / 23B active. MiniMax Community License: commercial use only under conditions (notice to MiniMax, prior written authorization above US$20M yearly revenue, "Built with MiniMax M3.1-Flash" display). AA Index v5.0.2: 29. |

OpenRouter added a Batch API on September 22, 2026: generally 50% off on 70+ models, median batch completion 7 minutes in beta. That brings the batch discount to providers that do not offer one directly.

#### Decision Models (Input-Only Billing)
| Option | Input / 1M | Notes |
|--------|------------|-------|
| **Perplexity `pplx-decider-v1.3` / `-flash-v1.3`** | $0.02 / $0.01 | Also Apache 2.0 weights |
| **Microsoft-Decision-1.1** | $0.042 | GA in Foundry |
| **TypeSafe Jev 1.14** | $0.042 | Self-serve |
| **OpenAI Decisions API** (`gpt-6-luna`) | $0.10 | GA. Cached reads $0.01, cache writes $0.125; above 272K $0.20 |
| **Gemini Decision 2** | $0.10 | December 15, 2026, beta API. Text, image, audio, video and PDF; no caching or Batch |
| **Cloudflare Clef 2** | $0.24 | December 11, 2026, Workers AI; also Apache 2.0 weights |

Output is free on all of them, and shared input is billed once per request with question text billed on top, so asking many short questions over one long input costs little more than asking one. One trap on OpenAI: shared input of 1,024 tokens or more is cached by default, so a prompt you never reuse likely bills at the $0.125 write rate (derived) unless you set `prompt_cache_options.mode` to `explicit` with no breakpoint. For contracts, accuracy and when not to use them, see [Decision Models and Decision APIs](05-decision-models-and-decision-apis.md).

#### Voice and Transcription (Per-Minute Billing)

Voice moved off pure token billing in 2026. A voice agent's cost is now **minutes × session rate + backend model tokens**, so call duration and idle time matter as much as tokens. On OpenAI, WebRTC sessions can drop to a $0.02 per minute standby rate, but only if you set both `session.wake_policy.type: "speech"` and `session.idle_timeout_s`. SIP and WebSocket sessions still bill silence at $0.05, so close idle ones.

| Model | Price | Notes |
|-------|-------|-------|
| **`gpt-live-1.1`** | $0.05 per active minute, $0.02 per standby minute (WebRTC only, opt-in), plus backend model and tool tokens | November 19, 2026. Full duplex; delegates reasoning and tools to a Responses model or your own backend. Creating a WebRTC session bills 15 seconds up front, credited once the session runs. `gpt-live-1` has the same prices and retires June 1, 2027. |
| **`gpt-realtime-2.1`** | Audio $32 in / $0.40 cached / $64 out per 1M; text $4 / $0.40 / $24 | About $0.019 per minute of caller audio and $0.077 per minute of agent audio before context growth (derived). The whole conversation is re-sent on every response, so long calls get more expensive per minute. `gpt-realtime-2` retires June 1, 2027. |
| **`gpt-realtime-2.1-mini`** | Audio $10 / $0.30 / $20 per 1M; text $0.60 / $0.06 / $2.40 | Replacement for `gpt-realtime-mini`. |
| **`gpt-realtime-translate`** | $0.034/min | One session per target language. |
| **`gpt-transcribe`** | $0.0045/min | Files and committed turns. Replaces `whisper-1` and the `gpt-4o-*-transcribe` models, which shut down February 26, 2027. |
| **`gpt-live-transcribe`** | $0.017/min | Streaming, about 3.8x the batch rate and the most expensive streaming option in this table. |
| **ElevenLabs Scribe v3 Live** | $0.22 per hour (about $0.0037/min) | November 2026, down from $0.39. Batch Scribe is $0.20 per hour. |
| **Gemini 4 Live** | Audio $3 in / $12 out per 1M (about $0.005 / $0.018 per min); text $0.75 / $4.50 | Released December 2, 2026, at 3.8 Live's token prices. Same price is not same cost: Artificial Analysis measured $4.15 per hour of input audio at High thinking against $0.84 for 3.8 Live. |
| **Gemini 3.8 Flash TTS** | $0.50 in / $9 out per 1M promotional through December 31; $1 / $18 from January 1, 2027 | GA September 22, 2026. Flash-Lite TTS is $6 per 1M audio tokens, also doubling January 1. |
| **Gemini Transcribe Live 1 / Transcribe 1** | About $0.0064/min streaming; $0.0032/min for files | Released December 10, 2026. Live sessions run up to 10 minutes, so plan reconnects. |
| **Microsoft MAI-Transcribe-2** | $0.10 per audio hour (about $0.0017/min), limited-time | Launched September 3, 2026. Budget for a higher rate once the offer ends. |
| **OpenAI TTS** (`gpt-4o-mini-tts`) | $12 per 1M audio tokens | `gpt-4o-mini-tts`, `tts-1` and `tts-1-hd` all shut down January 6, 2027; the named replacement is `gpt-realtime-2.1-mini`. |
| **xAI Grok voice** | $0.08/min plus $0.004 per text input | Flat per-minute speech-to-speech; the `grok-voice-latest` alias moved from `grok-voice-2.0` to `grok-voice-3.0` in October at the same price. xAI speech-to-text is $0.10 per hour (REST) or $0.20 per hour (streaming); TTS is $15 per 1M characters. |
| **Mistral Voxtral 3** (public preview, October 20) | TTS 3 $13 per 1M characters; Mini Transcribe 3 $0.0035/min; Mini Transcribe Realtime 3 $0.008/min; Small Transcribe 3 $0.004/min | Cached input at 10% of each rate. Realtime transcription at about half `gpt-live-transcribe`'s price. Voxtral TTS 26.03 and the 2602 transcription models retire on the Mistral API April 30, 2027. |
| **Bundled voice-agent platforms** | About $0.04-0.14/min plus telephony | Mistral Voice Agents $0.04 with Mistral Small 4 and $0.08 with larger models (October 20, the cheapest bundled rate here), Telnyx about $0.06 (vendor-reported), Deepgram Voice Agent $0.075 ($0.05 with your own LLM and TTS), ElevenLabs Agents $0.08 ($0.16 burst), Vapi $0.05 plus providers at cost (about $0.08-0.13 in total), Retell about $0.13 in a worked example, Bland $0.12-0.14. ElevenLabs' Eleven Realtime models (rolled out to every workspace by November 2) are not flat: connected audio is $0.080 per additional minute ($0.160 burst above the concurrency limit) plus tokens at $0.20 / $6.00 per 1M for Mini and $1.80 / $9.00 for Max. Cartesia stops hosting Line SDK agents on January 1, 2027, and AssemblyAI closes its Voice Agent API on February 1. This is the bar a self-assembled pipeline has to beat. |

For architecture tradeoffs between these options, see [Realtime Voice Agents](../18-voice-and-audio-agents/01-realtime-voice-agents.md).

#### Embedding Models
| Model | Cost / 1M tokens | Notes |
|-------|------------------|-------|
| **Cohere embed-v5.0-pro / -fast** | $0.12 / $0.08 | September 30, 2026. Shared embedding space across both, 128K input. |
| **voyage-4-large / voyage-4 / voyage-4-lite** | $0.12 / $0.06 / $0.02 | January 15, 2026. Shared space, 32K input. |
| **voyage-context-4, voyage-code-4** | $0.12 | voyage-code-4 reports +27.54% over voyage-code-3 (vendor-reported). |
| **text-embedding-3-large** | $0.13 | 3072 dims, 8,192-token input. Unchanged. |
| **text-embedding-3-small** | $0.02 | 1536 dims. Carried over. |
| **gemini-embedding-2** | $0.20 (text; Batch $0.10) | Multimodal, stable since April 2026; image $0.45, audio $6.50, video $12.00 per 1M (Google pricing page). Four older Vertex AI embedding models retire April 1, 2027, which forces a re-index. |
| **Cohere Embed 4** | $0.10 | Previous Cohere generation; Matryoshka dims 256 / 512 / 1024 / 1536. Carried over. |

Rerankers: Voyage rerank-3 at $0.05 and rerank-3-lite at $0.02 per 1M tokens (September 30, 2026, 32K context); Cohere Rerank 5 GA October 21, 2026 at $0.05 (Pro) and $0.02 (Fast) per 1M tokens.

> [!IMPORTANT]
> **Reasoning tokens are output tokens.** On models with always-on or adaptive thinking (Claude Fable 5.2, Opus 5.5 and Sonnet 5.5; GPT-6.2 and GPT-6.3, which have no `none` effort), you pay the output rate for thinking that never appears in the response. This can increase total request cost by 2x-10x on logic-heavy tasks. The cost control is the **effort** setting plus an output cap, not a thinking toggle. Effort is also the biggest lever on quality per dollar: on AA Index v5.0.2, GPT-6.3 Astra costs $1.01 per task at `medium` (score 57), $1.95 at `high` (61), $2.74 at `xhigh` (62) and $6.13 at `max` (64). Defaults vary by model and change between versions, and OpenAI does not document GPT-6.3 Astra's, so set effort explicitly on every request.

<a id="retirement-and-price-change-calendar-november-2026-to-mid-2027"></a>
### Retirement and Price-Change Calendar: December 2026 to Mid-2027

Lifecycle is now tracked per **(model, platform)** pair: the same model can retire months apart on the vendor API, Bedrock, Google Cloud and Foundry. Minimum notice differs too, and the stated minimums are not guarantees:

- **OpenAI** states 6 months for GA models, 3 months for specialized variants and as little as 2 weeks for previews, yet gave about 3 months for the GA GPT-4o and GPT-4.1 snapshots.
- **Anthropic** gives 60 days.
- **Bedrock** promises at least 6 months of Legacy for older models but gave several Claude 3.x regions about a month. Models launched from September 7, 2026 carry a 6-month or 45-day Legacy period, and existing customers can lose access to a Legacy model after 15 days of inactivity.
- **Google Cloud** gives its "shorter availability" models, including Gemini 4 Carbon, Neon and Hydrogen, at least 45 days.
- **Mistral** states 6 months for GA models but gave Codestral 25.08 one month.
- **Foundry** gives Fireworks per-token models 15 days.

**Executed between November 6 and December 16, 2026:**
- **OpenAI:** Evals, Agent Builder and Reusable Prompts shut down November 30, the day GPT-5.6 Sol's promotion ended. `gpt-image-1.5`, `gpt-image-1-mini` and `chatgpt-image-latest` went December 1 (to the GPT Image 2.6 pair, which has Batch at half price). On December 11 `gpt-5` and `o3` went to `gpt-6.2-sol`, `gpt-5-mini` to `gpt-6.1-terra`, `gpt-5-nano` to `gpt-6-luna`, and `gpt-5-pro` and `o3-pro` to `gpt-6.2-sol` with `reasoning.mode: "pro"`.
- **Anthropic:** Claude Sonnet 4.5 and Opus 4.8 fast mode, both November 30.
- **Google:** Argon's price doubled and Gemini 2.5 Pro and 2.5 Flash began routing on December 1. Argon routes to Carbon on the Gemini API from December 15, per the notice. `lyria-realtime-exp` shut down December 15 on one week's notice.
- **Others:** Lambda's price rise (November 16); Meta's `-contributor` IDs (December 16).

**Moved earlier:** OpenAI ended new self-serve fine-tuning jobs on December 15, 2026, not January 6, 2027 as first published. Job history went the same day. Existing tuned models serve until their base model retires.

**Moved later:** Foundry `claude-haiku-4-5` and `claude-opus-4-5` to February 22, 2027 (from November), Foundry tts to January 20 and whisper to February 26, Vertex AI `gemini-3.6-flash` to January 28 and `gemini-live-2.5-flash-native-audio` to March 31, Cartesia Line hosting to January 1. Google's November 17 speech-preview shutdown did not happen: three TTS previews now show December 18 at the earliest, one native-audio preview March 31, and `gemini-3.1-flash-live-preview` has no date.

**Date passed, removal not confirmed:** Bedrock Claude 3.x (November 13 and 27) and Jamba 1.5 (November 26); Foundry codex-mini (November 17) and the o1, o3 and o4-mini family (November 19); Vertex AI `gemini-2.5-pro`, `-flash` and `-flash-lite` (October 20); Mistral's GLM 5.2, OCR 4.0 and Leanstral 1.5. Treat any of these still in your code as broken until you have tested them.

| Date | Kind | Platform | What changes | Move to |
|------|------|----------|--------------|---------|
| Dec 18, 2026 (earliest) | Retirement | Gemini API | `gemini-2.5-flash-preview-tts`, `gemini-2.5-pro-preview-tts`, `gemini-3.1-flash-tts-preview` | `gemini-3.8-flash-tts` or `gemini-3.8-flash-lite-tts` |
| Dec 22, 2026 | Hosting | Chroma Cloud | Reads stop (writes were due to stop December 7) | Export now |
| Dec 23, 2026 | Auto-switch | Codex only, not the API | Threads on GPT-5.6 Sol and Terra switch | GPT-6.2 Sol, GPT-6.1 Terra |
| End of Dec 2026 | Retirement | Moonshot | All Kimi K2 series models (planned, no exact day) | Kimi K3.1 Pro |
| Dec 31, 2026 | Retirement | Mistral | `codestral-2508`, `codestral-latest` (no replacement named) | Google Cloud still lists `codestral-2` |
| Dec 31, 2026 | Price | OpenAI | GPT-6 Rosalind's $10 / $50 is guaranteed only through this date | Ask for the next price |
| Jan 1, 2027 | Price | Gemini API, Google Cloud | Gemini 3.6 / 3.7 / 3.8 Flash and 3.8 Flash TTS double | Compare Gemini 4 Hydrogen at the same $1.50 / $7.50 |
| Jan 1, 2027 | Hosting | Cartesia | Line SDK agent hosting ends | Self-host the agents |
| Jan 6, 2027 | Retirement | OpenAI | `tts-1`, `tts-1-hd`, `gpt-4o-mini-tts` (alias included) | `gpt-realtime-2.1-mini` |
| Jan 8, 2027 | Retirement / price | Bedrock | Claude Opus 4.1 end of life; Claude Sonnet 4.5 enters public extended access at higher provider-set pricing | Opus 5.5, Sonnet 5.5 |
| Jan 12, 2027 | Price | Gemini API, Google Cloud | Gemini 4 cache writes bill 1.25x input, on by default (Batch exempt for now) | `cache_control: {"mode": "off"}` on single-use prompts |
| Jan 14, 2027 | Retirement | OpenAI | `gpt-4o-2024-08-06`, `gpt-4o-2024-11-20`, `gpt-4o-mini-2024-07-18`, `gpt-4.1-2025-04-14`, `gpt-4.1-mini-2025-04-14`, and fine-tunes of them | `gpt-6-luna`, which cannot be fine-tuned |
| Jan 14, 2027 | Auto-upgrade | Foundry | gpt-4o 2024-05-13 retires; Global Standard and Data Zone Standard deployments move to gpt-5.1 (2025-11-13); Provisioned deployments do not | gpt-5.1 (latency, cost and style change with no code change) |
| Jan 15, 2027 | Retirement | Foundry | `claude-opus-5-5-fast` hosted on Azure (Microsoft's date only; no Anthropic notice found) | Confirm with Microsoft |
| Jan 20, 2027 | Retirement | OpenAI, Foundry | OpenAI `gpt-realtime`, `gpt-audio`, `gpt-4o-realtime`, `gpt-4o-audio` families; Foundry tts, tts-hd | `gpt-realtime-2.1`, `-2.1-mini`, `gpt-audio-1.5` |
| Jan 22, 2027 | Retirement | Claude API | `claude-opus-4-5` (Anthropic says Foundry follows; Microsoft lists February 22) | Opus 5.5 |
| Jan 28, 2027 | Retirement | Vertex AI | `gemini-3.6-flash`, `gemini-3.7-flash` | `gemini-4-hydrogen` |
| Feb 1, 2027 | Retirement | OpenAI, AssemblyAI | `gpt-5.5-cyber-preview`; AssemblyAI Voice Agent API and Universal-3.5 Pro Realtime | `gpt-5.6-cyber`; AssemblyAI's 3.7 realtime models |
| Feb 2, 2027 | Retirement | Foundry | `claude-opus-4-6` (Microsoft only; no Anthropic notice) | Opus 5.5 |
| Feb 10, 2027 | Retirement | Foundry, OpenAI | Foundry `claude-sonnet-4-6` (Microsoft only); OpenAI `gpt-image-2` | Sonnet 5.5; `gpt-image-2.6-sunburst` or `-flare` |
| Feb 22, 2027 | Retirement | Foundry | `claude-haiku-4-5` | Haiku 5.5 |
| Feb 23, 2027 | Price | Bedrock | Claude Opus 4.5 enters public extended access (end of life May 23) | Opus 5.5 |
| Feb 26, 2027 | Retirement | OpenAI, Foundry | `whisper-1`, `gpt-4o-transcribe`, `gpt-4o-mini-transcribe`, `gpt-4o-transcribe-diarize`, `/v1/audio/translations`; Foundry whisper | `gpt-transcribe`, `gpt-live-transcribe`, `/v1/realtime/translations` |
| Mar 1, 2027 | Price | OpenAI | Ultrafast on GPT-6.2 goes from 3x to 6x | Fast at 2x, or GPT-6.3 Astra at lower effort |
| Mar 15, 2027 | Retirement | Gemini API | `gemini-2.5-flash-image` | `gemini-3.1-flash-lite-image` |
| Mar 30, 2027 | Retirement | Bedrock | Legacy batch: Llama 3.x, Llama 4 Scout and Maverick, DeepSeek-R1 and V3.1, Gemma 3, Qwen3-Coder, GLM 4.7, MiniMax M2 and M2.1, Kimi K2 Thinking, Devstral 2, Voxtral, Nemotron Nano | A current Bedrock model or self-host |
| Mar 31, 2027 | Retirement | Gemini API, Vertex AI | `gemini-2.5-flash-native-audio-preview-12-2025`; Vertex `gemini-live-2.5-flash-native-audio` | `gemini-4-live`; on Vertex, `gemini-3.8-live` |
| Apr 1, 2027 | Retirement | OpenAI | `gpt-5.1`, `gpt-5.3-codex`; `gpt-5.4-nano` | `gpt-6.2-sol`; `gpt-6-luna` |
| Apr 1, 2027 | Retirement | Vertex AI | `text-embedding-004`, `text-embedding-005`, `text-multilingual-embedding-002`, `multimodalembedding@001` | No replacement named on Google's page; plan a full re-index |
| Apr 8, 2027 | Retirement | Bedrock | Claude Sonnet 4.5 end of life (April 27 in GovCloud) | Sonnet 5.5 |
| Apr 14, 2027 | Retirement | Foundry | gpt-4o (2024-08-06, 2024-11-20), gpt-4o-mini, gpt-4.1, gpt-4.1-mini, gpt-4.1-nano | A current OpenAI model on Foundry |
| Apr 30, 2027 | Retirement | Mistral | Mistral Medium 3.5, Mistral Large 3, Voxtral TTS 26.03, `voxtral-mini-2602`, `voxtral-mini-transcribe-realtime-2602` | Mistral Large 4 (+40% for Large 3 users); Voxtral 3 |
| May 7, 2027 | Retirement | Gemini API | `gemini-3.1-flash-lite` | Gemini 3.5 Flash-Lite |
| May 17, 2027 | Price | GitHub Copilot | MAI Code 2 and Code 2 Flash double | Budget at $1 / $5 and $0.10 / $0.50 |
| Jun 1, 2027 | Retirement | OpenAI | `gpt-live-1`, `gpt-realtime-2` | `gpt-live-1.1`, `gpt-realtime-2.1` |

**Same model, different dates:** Claude Sonnet 4.5 is gone from the Claude API but runs on Bedrock until April 8, 2027 (at higher extended-access prices from January 8) and in GovCloud until April 27. Claude Opus 4.5 retires on the Claude API on January 22, 2027, on Foundry by Microsoft's table on February 22, and on Bedrock on May 23. `gpt-4o-2024-08-06` shuts down on the OpenAI API January 14, 2027, while Foundry keeps the base model until April 14 and fine-tuned deployments until October 1, 2027. A multi-cloud failover chain can quietly land on a model already retired on your primary, so the model registry needs a date per (model, platform, region), re-read from the vendor page on a schedule because dates move both ways.

### Earlier 2026 Price History

Kept for context; these explain how current prices were reached.

- **October and early November 2026.** The fast tier fell to $0.10 / $0.50 at Anthropic too (Haiku 5.5, with a 100K-token cliff). GPT-6.1 Terra restored a $1 / $5 middle tier. Gemini 4 Argon and Muse Wonder arrived as $4 / $20-class closed models. Sonnet 5.5 cache reads halved to $0.10, OpenAI added the 12-hour cache TTL, and its Decisions API introduced input-only billing.
- **September 2026.** The ceiling held at $10 / $50 (Claude Fable 5.1, GPT-6 Astra), the mid tier converged on $2 / $10 (Sonnet 5.5, GPT-6 Sol, GPT-6.1 Sol), Opus fell to $4 / $20 with Opus 5.5, GPT-6 Luna set a $0.10 / $0.50 floor, cache reads split into 0.1x, 0.05x and 0.025x by model, and DeepSeek V4.1-Flash cut Flash to $0.30 / $1.20 at peak.

- **Anthropic.** Claude Fable 5 launched June 9 at $10 / $50 (Mythos-class with safeguards; Claude Mythos 5, the same model with safeguards lifted, shared the price for Glasswing partners). Claude Opus 4.8 launched May 28 at $5 / $25 with a $10 / $50 fast mode (the Opus 4.7 fast tier had been $30 / $150). Claude Sonnet 5's introductory $2 / $10 became permanent on August 10, and the scheduled September 1 rise to $3 / $15 was canceled. Claude Sonnet 4 and Opus 4 retired June 15 and Opus 4.1 retired August 5 on the Claude API.
- **OpenAI.** GPT-5.5 launched April 23 at $5 / $30. GPT-5.6 Sol, Terra and Luna went GA July 9; on July 30 Terra was cut to $2 / $12 and Luna to $0.20 / $1.20, and Priority was renamed Fast. GPT-5.6-Cyber launched August 10. GPT-4o, GPT-4.1, GPT-4.1-mini and o4-mini left ChatGPT February 13; the Realtime API Beta was removed May 12; the Sora app shut down April 26.
- **DeepSeek.** The 75% V4 Pro discount was made permanent on May 22 ($0.435 / $0.87 from June 1), and cache-hit input was cut to 1/10 of launch price on April 26. On August 16 DeepSeek moved to peak and off-peak billing and raised V4 prices 3x to 12x depending on token type, ending its run as the unambiguous cheap option.
- **Google.** Vertex retired `gemini-3-pro-preview` on March 26; Project Mariner shut down May 4. Gemini 3.7 Flash launched August 13 at the half-price introductory rate.

---

## Cost Calculation

### Basic Cost Formula

The function below models the two things a naive `tokens × rate` calculation misses: cache splits and the whole-request long-context cliff, which now exists at Anthropic (Haiku 5.5) as well as OpenAI and xAI.

```python
# USD per 1M tokens, Standard tier, list prices as of December 16, 2026.
# lc_at = smallest prompt size that moves the WHOLE request to long-context rates.
PRICING = {
    "gpt-6.3-astra":     {"in": 8.00, "cached": 0.40, "out": 40.00,
                          "lc_at": 272_001, "lc_in": 16.00, "lc_cached": 0.80, "lc_out": 60.00},
    "gpt-6.2-sol":       {"in": 2.00, "cached": 0.10, "out": 10.00,
                          "lc_at": 272_001, "lc_in": 4.00, "lc_cached": 0.20, "lc_out": 15.00},
    "gpt-6.1-terra":     {"in": 1.00, "cached": 0.05, "out": 5.00,
                          "lc_at": 272_001, "lc_in": 2.00, "lc_cached": 0.10, "lc_out": 7.50},
    "gpt-6-luna":        {"in": 0.10, "cached": 0.01, "out": 0.50,
                          "lc_at": 272_001, "lc_in": 0.20, "lc_cached": 0.02, "lc_out": 0.75},
    "grok-4.7":          {"in": 2.00, "cached": 0.50, "out": 6.00,
                          "lc_at": 200_000, "lc_in": 4.00, "lc_cached": 1.00, "lc_out": 12.00},
    # Haiku 5.5: 5x on every token type once the prompt (cache reads and writes included)
    # passes 100,000 tokens.
    "claude-haiku-5-5":  {"in": 0.10, "cached": 0.01, "out": 0.50,
                          "lc_at": 100_001, "lc_in": 0.50, "lc_cached": 0.05, "lc_out": 2.50},
    "claude-sonnet-5-5": {"in": 2.00, "cached": 0.10, "out": 10.00},  # flat to 1M
    "claude-opus-5-5":   {"in": 4.00, "cached": 0.20, "out": 20.00},  # flat to 1M
    "claude-fable-5-2":  {"in": 8.00, "cached": 0.20, "out": 40.00},  # flat to 1M
    # Gemini 4: implicit caching only. Writes carry no surcharge until January 12, 2027, then 1.25x,
    # so pass write_mult=1.0 for earlier dates and 1.25 for any 2027 budget.
    "gemini-4-hydrogen": {"in": 1.50, "cached": 0.075, "out": 7.50},
    # Gemini 3.8 Flash: budget on the January 1, 2027 list price, not the $0.75/$3.75 intro.
    # Hourly cache storage is not modeled here.
    "gemini-3.8-flash":  {"in": 1.50, "cached": 0.15, "out": 7.50},
    "muse-ember-1.1":    {"in": 0.07, "cached": 0.002, "out": 0.35},  # flat at any length
}

def request_cost(
    model: str,
    uncached_in: int,
    output_tokens: int,          # visible output + reasoning tokens
    cached_in: int = 0,
    cache_write: int = 0,
    write_mult: float = 1.25,    # OpenAI 1.25x (30 min) or 2.5x (12 h); Anthropic 1.25x (5 min) or 2x (1 h)
    tier_mult: float = 1.0,      # 0.5 Batch, 0.6/0.7 OpenAI 8h/2h background, 2.0 Fast,
                                 # 3.0 Ultrafast on GPT-6.2 to Feb 28, 2027, then 6.0
    residency_mult: float = 1.0, # 1.1 for region-pinned processing
) -> float:
    p = PRICING[model]
    prompt = uncached_in + cached_in + cache_write
    long_ctx = "lc_at" in p and prompt >= p["lc_at"]

    def rate(key: str) -> float:
        return p[f"lc_{key}"] if long_ctx else p[key]

    cost = (
        uncached_in * rate("in")
        + cache_write * rate("in") * write_mult
        + cached_in * rate("cached")
        + output_tokens * rate("out")
    ) / 1_000_000
    return cost * tier_mult * residency_mult
```

**The cliff in numbers (GPT-6.2 Sol, 2K output):** a 270K-token prompt costs (270,000 × $2 + 2,000 × $10) / 1M = **$0.56**. A 275K-token prompt costs (275,000 × $4 + 2,000 × $15) / 1M = **$1.13**. Five thousand extra tokens doubled the bill. Claude Haiku 5.5's line is lower and steeper: a 99K-token prompt with 2K output costs (99,000 × $0.10 + 2,000 × $0.50) / 1M = **$0.0109**, and a 101K-token prompt costs (101,000 × $0.50 + 2,000 × $2.50) / 1M = **$0.0555**, about 5x for 2K more tokens. Because cached tokens count toward Haiku's threshold, caching a long prefix does not avoid the jump. At the top, Claude Fable 5.2 and GPT-6.3 Astra share an $8 / $40 list price, but a 900K-token prompt bills at $8 per 1M on Fable and $16 on Astra. Long-context RAG decisions are now partly pricing decisions.

### Example Cost Calculations

**Scenario 1: RAG Chatbot**
```
Per request:
- System prompt: 500 tokens
- Retrieved context: 2,000 tokens
- User message: 100 tokens
- Response: 300 tokens

Input: 2,600 tokens, Output: 300 tokens

GPT-6.2 Sol or Claude Sonnet 5.5: (2600 × $2 + 300 × $10) / 1M = $0.0082 per request
GPT-6 Luna:                       (2600 × $0.10 + 300 × $0.50) / 1M = $0.00041 per request

At 10,000 requests/day on GPT-6.2 Sol:
Daily: $82
Monthly: $2,460
(GPT-6 Luna: $4.10/day, $123/month, if quality holds on your evals)
```

**Scenario 2: Document Summarization**
```
Per document:
- Document: 8,000 tokens
- Summary: 500 tokens

GPT-6.2 Sol cost: (8000 × $2 + 500 × $10) / 1M = $0.021

1,000 documents: $21
10,000 documents: $210 (Batch API: $105)
```

### Monthly Cost Projection

```python
def project_monthly_cost(
    requests_per_day: int,
    avg_input_tokens: int,  # Uncached input per request. Pass cache reads and writes separately.
    avg_output_tokens: int,
    model: str,
    **kwargs,
) -> dict:
    per_request = request_cost(
        model, avg_input_tokens, avg_output_tokens, **kwargs
    )

    daily = per_request * requests_per_day
    monthly = daily * 30
    yearly = monthly * 12

    return {
        "per_request": per_request,
        "daily": daily,
        "monthly": monthly,
        "yearly": yearly
    }

# Example
costs = project_monthly_cost(
    requests_per_day=50000,
    avg_input_tokens=2000,
    avg_output_tokens=400,
    model="gpt-6.2-sol"
)
# Output: $0.008/request, $400/day, ~$12,000/month
```

If a usage report shows 2,000 total input tokens per request, including 1,000 cache reads, pass `avg_input_tokens=1000` and `cached_in=1000`. With the same 400 output tokens, 50,000 requests per day, and no cache writes, the December 16 rates above give `(1000 * $2 + 1000 * $0.10 + 400 * $10) / 1M = $0.0061` per request, or **$9,150** over 30 days. Passing all 2,000 as uncached alongside 1,000 reads counts 3,000 input tokens and projects $12,150.

---

## Cost Optimization Strategies

### Strategy 1: Model Routing

Route requests to appropriate model tiers:

```python
class ModelRouter:
    def __init__(self):
        self.classifier = load_complexity_classifier()

    def route(self, query: str, context: str) -> str:
        complexity = self.classifier.predict(query)

        if complexity < 0.3:
            return "gpt-6-luna"     # Simple queries: $0.10 / $0.50
        elif complexity < 0.7:
            return "gpt-6.1-terra"  # Medium: $1 / $5, at low or medium effort
        else:
            return "gpt-6.2-sol"    # Complex queries: $2 / $10

    def route_with_fallback(self, query: str, context: str) -> str:
        # Try cheap model first
        response = self.try_model("gpt-6-luna", query, context)

        if self.is_quality_sufficient(response):
            return response

        # Fallback to expensive model
        return self.try_model("gpt-6.2-sol", query, context)
```

**Potential savings:** 50-70% with minimal quality impact. The tier spread is 20x on both input and output between GPT-6 Luna and GPT-6.2 Sol. The middle rung is the one to verify: at max effort, Artificial Analysis measured GPT-6.1 Terra at $0.96 per index task (score 51) against $1.01 for GPT-6.2 Sol (57), and Sonnet 5.5 at $10.02 against $10.04 for Opus 5.5 (v5.0.2, December 16, 2026). Half the list price saved almost nothing, so route to a middle tier only at an effort setting where it passes your evals and costs less per task. The classifier itself can be a [decision model](05-decision-models-and-decision-apis.md), which charges nothing for output.

### Strategy 2: Prompt Optimization

Reduce token count without losing quality:

```python
# Before: 2,500 tokens
system_prompt = """
You are a helpful customer support assistant for Acme Corp.
You have access to our product documentation and should answer
questions accurately and helpfully. Always be polite and professional.
If you don't know something, say so rather than making things up.
Format your responses clearly with bullet points when listing items.
[... more verbose instructions ...]
"""

# After: 800 tokens
system_prompt = """
You are Acme Corp's support assistant.
Rules:
- Answer from provided context only
- Admit uncertainty
- Use bullet points for lists
- Be concise
"""

# Savings on GPT-6.2 Sol: 1,700 tokens × $2/1M = $0.0034 per request
# At 10K requests/day: $34/day = $1,020/month (before caching, which shrinks this further)
```

### Strategy 3: Caching

Cache responses for repeated or similar queries:

```python
class ResponseCache:
    def __init__(self, ttl_seconds: int = 3600):
        self.exact_cache = TTLCache(maxsize=10000, ttl=ttl_seconds)
        self.semantic_cache = SemanticCache(threshold=0.95)

    def get_or_generate(self, query: str, context: str) -> tuple[str, bool]:
        # Check exact cache
        cache_key = self.make_key(query, context)
        if cache_key in self.exact_cache:
            return self.exact_cache[cache_key], True  # Cache hit

        # Check semantic cache
        similar = self.semantic_cache.find_similar(query)
        if similar:
            return similar.response, True  # Semantic hit

        # Generate new response
        response = self.generate(query, context)
        self.exact_cache[cache_key] = response
        self.semantic_cache.add(query, response)

        return response, False  # Cache miss

# With 30% cache hit rate:
# Baseline: $3,000/month
# With caching: $2,100/month
# Savings: $900/month
```

### Strategy 4: Batch Processing and Service Tiers

Anything no human is waiting on belongs in a cheaper tier:

```python
# Real-time: pay full price
for query in queries:
    response = model.generate(query)

# Batch API (50% off at OpenAI, Anthropic, Google, and via OpenRouter on 70+ models):
batch_responses = model.batch_generate(queries)
# Cost: 50% of real-time pricing, results within 24 hours

# Flex tiers (Gemini, Bedrock, OpenAI models before GPT-6.2): 0.5x on the regular API,
# in exchange for slower, lower-priority processing

# Multi-step agents on GPT-6.1 Terra, GPT-6 Luna, GPT-6.2 or GPT-6.3 Astra (beta):
response = client.responses.create(
    model="gpt-6.2-sol",
    input=messages,
    background=True,
    background_options={"completion_window": "8h"},  # 40% off; "2h" is 30% off
)
```

Batch suits independent one-shot calls. The background windows suit agents that need tool results between calls, because follow-up requests keep the discount; [Long-Running and Async Agents](../07-agentic-systems/13-long-running-and-async-agents.md) covers the mechanics. The ladder now runs from 0.5x (Batch, Flex) through 0.6x and 0.7x (OpenAI 8-hour and 2-hour windows) and Standard to 2x (OpenAI Fast, Anthropic fast mode), then 3x (Ultrafast on GPT-6.2 until March 1, 2027) and 6x. A latency SLO is a cost decision: map each workload class (interactive, agent inner loop, offline) to a tier and report the blended rate.

### Strategy 5: Output Length Control

Limit response length appropriately:

```python
# Reduce unnecessary output
response = model.generate(
    prompt=prompt,
    max_tokens=300,  # Limit output (on reasoning models this budget includes thinking)
    stop=["\n\n"]    # Stop at natural break
)

# Cost impact on GPT-6.2 Sol:
# Before: avg 500 output tokens = $0.005 per request
# After: avg 250 output tokens = $0.0025 per request
# Savings: 50% on output costs
```

### Strategy 6: Prompt-Length Routing

Keep Claude Haiku 5.5 prompts at or under 100K (cached tokens count), OpenAI prompts at or under 272K and xAI prompts under 200K, or route long prompts to a flat-priced model (Claude Sonnet 5.5, Opus 5.5 or Fable 5.2, a Gemini 4 model, or Muse Ember 1.1). Trimming retrieved context by a few thousand tokens near the threshold halves the request cost on OpenAI and cuts it by 80% on Haiku 5.5; above the line, compaction, RAG, or a different model usually beats paying 2x to 5x on every token. Measure prompt length with the target model's tokenizer: Haiku 5.5 counts about 30% more tokens than Haiku 4.5 for the same text.

### Cost Optimization Summary

| Strategy | Effort | Potential Savings |
|----------|--------|-------------------|
| Model routing | Medium | 50-70% |
| **Context Caching** | Low | **90-97.5% (cached input)** |
| Prompt optimization | Low | 20-40% |
| Response caching | Medium | 20-40% |
| Batch / Flex tiers | Low | 50% (OpenAI, Anthropic, Google, OpenRouter); 30-40% on OpenAI background windows |
| Prompt-length routing | Low | Up to 50% on requests near OpenAI's or xAI's threshold, up to 80% near Haiku 5.5's |
| Off-peak scheduling | Low | 50% (DeepSeek) |

---

## Context Caching Economics

**The rule still holds:** if a stable prefix (system prompt, tool definitions, a shared corpus) is more than a few thousand tokens and gets reused within the TTL, cache it. What changed in 2026 is that cache terms differ by model, so the math must be done per model.

**Break-even:** caching costs a write premium of `(write_mult - 1)` once and saves `(1 - read_mult)` on every reread, so

`break-even rereads = (write_mult - 1) / (1 - read_mult)`

| Model | Input | Cache write | Cache read | TTL | Break-even rereads |
|-------|-------|-------------|------------|-----|--------------------|
| Claude Fable 5.2 | $8.00 | $10.00 (5 min) / $16.00 (1 h) | $0.20 (0.025x) | 5 min or 1 h | 0.26 / 1.03 |
| Claude Opus 5.5 | $4.00 | $5.00 / $8.00 | $0.20 (0.05x) | 5 min or 1 h | 0.26 / 1.05 |
| Claude Sonnet 5.5 | $2.00 | $2.50 / $4.00 | $0.10 (0.05x) | 5 min or 1 h | 0.26 / 1.05 |
| Claude Haiku 5.5 (prompt up to 100K) | $0.10 | $0.125 / $0.20 | $0.01 (0.1x) | 5 min or 1 h | 0.28 / 1.11 |
| GPT-6.3 Astra / GPT-6.2 Astra | $8.00 | $10.00 (30 min) / $20.00 (12 h) | $0.40 (0.05x) | 30 min or 12 h | 0.26 / 1.58 |
| GPT-6.2 Sol | $2.00 | $2.50 / $5.00 | $0.10 (0.05x) | 30 min or 12 h | 0.26 / 1.58 |
| GPT-6.1 Terra | $1.00 | $1.25 / $2.50 | $0.05 (0.05x) | 30 min or 12 h | 0.26 / 1.58 |
| GPT-6 Luna | $0.10 | $0.125 / $0.25 | $0.01 (0.1x) | 30 min or 12 h | 0.28 / 1.67 |
| Gemini 4 Carbon | $4.00 | $4.00 (no surcharge) until January 12, 2027, then $5.00 | $0.20 (0.05x) | Implicit; 5-minute default minimum from January 12 | 0 now, 0.26 after |
| Gemini 4 Hydrogen | $1.50 | $1.50 (no surcharge) until January 12, 2027, then $1.875 | $0.075 (0.05x) | Same | 0 now, 0.26 after |
| Gemini 3.8 Flash | $0.75 intro | - | $0.075 intro ($0.15 from Jan 1, 2027) + $0.50 per 1M tokens per hour of storage intro ($1.00 from Jan 1, 2027) | Explicit caches billed per hour stored | Depends on storage time |

A break-even below 1 means **one reuse inside the TTL pays for the write**. Anthropic's 1-hour write and OpenAI's 12-hour write both need at least two rereads, so buy the long TTL only for prefixes reused across idle gaps longer than the short one.

**Where caching now changes model choice.** Take a 50-turn agent loop with a 100K-token stable prefix (tool definitions plus repository context) on a 5-minute or 30-minute TTL, counting only the prefix:

| Model | Prefix cost uncached (50 turns) | Prefix cost cached (1 write + 49 reads) |
|-------|---------------------------------|-----------------------------------------|
| GPT-6.3 Astra | $40.00 | $1.00 + 49 × $0.04 = $2.96 |
| Claude Fable 5.2 | $40.00 | $1.00 + 49 × $0.02 = $1.98 |
| Claude Opus 5.5 | $20.00 | $0.50 + 49 × $0.02 = $1.48 |
| Claude Sonnet 5.5 | $10.00 | $0.25 + 49 × $0.01 = $0.74 |
| GPT-6.2 Sol | $10.00 | $0.25 + 49 × $0.01 = $0.74 |
| Gemini 4 Hydrogen (from January 12, 2027) | $7.50 | $0.1875 + 49 × $0.0075 = $0.56 |
| GPT-6.1 Terra | $5.00 | $0.125 + 49 × $0.005 = $0.37 |
| Claude Haiku 5.5 (every turn over 100K) | $2.50 | $0.0625 + 49 × $0.005 = $0.31 |

Three lessons. First, with caching the prefix stops being the cost driver: cached Fable 5.2 costs 50 cents more than cached Opus 5.5 over 50 turns, though it lists at twice the price, so the real difference between them is output and reasoning tokens. Second, identical list prices hide different cached costs: Fable 5.2 and GPT-6.3 Astra both list at $8 input, but Astra's 0.05x read makes the same cached prefix about 1.5x as expensive. Third, Haiku 5.5's cliff interacts with caching: a 100K prefix plus any user turn crosses the line, so every turn bills at the high rate even when it is almost all cache hits. Trim the same prefix to 95K and keep turns small, and the cached cost falls to about $0.06; let an agent's history grow past 100K, and Haiku stops being the cheap tier.

**Caveats that bite in production:**
- **OpenAI** (GPT-5.6 and later): minimum cacheable prompt 1,024 tokens; `prompt_cache_options.ttl` accepts `"30m"` (the default) or `"12h"` (Responses API only), and reads cost the same for both. The 272K long-context rate applies to cached tokens too. Entries written by 2-hour or 8-hour background requests cannot be reused by ordinary Standard requests.
- **OpenAI GPT-6.2 and later bill top-level `instructions` uncached.** They are appended after `input`, so they cost the full input rate even on a cache hit. Moving from GPT-6.1 without changing anything turns a cached system prompt into full-price input: put stable rules in a first `developer` message instead. Editing earlier items now also drops reasoning, not just cache hits, so append (see [Context Engineering](../05-prompting-and-context/05-context-engineering.md)).
- **Anthropic**: The minimum cacheable prompt on Fable 5.2 and the 5.5 models is 512 tokens. Thinking blocks are bound to the conversation prefix: editing the system prompt, tools or earlier messages returns a 400 on Fable 5.2 for every account, and on Fable 5.1, Opus 5.5 and Sonnet 5.5 for accounts created on or after August 31, 2026 (others lose the block). Treat history as append-only, the same discipline that keeps caches warm.
- **Gemini 4** caches implicitly only, so explicit-cache code written for earlier Gemini models does nothing there. Changing `thinking_level` invalidates the whole cache, so per-request effort routing quietly destroys hits. On the Gemini API, evicted prefixes can persist for up to 12 hours with no storage fee, best effort. On Gemini 3.x, explicit caches accrue storage per hour, so one that is written and then idles can cost more than it saves.
- **Anthropic Haiku 5.5**: cache reads and writes count toward the 100K-token threshold, so caching lowers the per-token rate but never keeps a long prompt in the cheap tier.
- **Observe it.** OpenAI's Prompt Cache Diagnostics went GA on September 8, 2026 and Anthropic's cache diagnostics on September 23. Track hit rate as an SLO; prompt rewrites and model bumps silently zero it.

Batch discounts (50%) stack with caching at both OpenAI and Anthropic. For how these discounts map to KV reuse inside the serving stack, see [KV Cache and Context Caching](../04-inference-optimization/02-kv-cache-and-context-caching.md).

---

## Self-Hosting & GPU Cloud Arbitrage

**The Reserved vs. Serverless Tradeoff:**

| Model Size | Serverless (RunPod/Together) | Reserved (Lambda/AWS) |
|------------|-----------------------------|-----------------------|
| **Burst Capacity** | Infinite (cold starts) | Fixed |
| **Utilization** | Pay only for compute time | 24/7 fixed cost |
| **TCO Break-even**| **Cost-effective < 40% util** | **Cost-effective > 40% util** |

**Principal-level Nuance:**
"GPU Cloud Arbitrage" involves moving production workloads between providers based on **spot instance availability**. Tools like **Skypilot** automate this, saving up to 60% on self-hosting costs by following "low-demand" regions globally. MoE models cut the active compute per token, but not the memory needed to hold the weights: Llama 4 Scout (109B total) fits one H100 at INT4, Maverick (about 400B total) needs an 8x H100 node, and Xiaomi says MiMo-V2.6-Flash (309B / 15B active) fits one 8-GPU node.

**GPU prices moved the other way from API prices in 2026, and are still rising.** The Silicon Data rental index on December 15 put B300 at $9.06 per GPU-hour (from $7.56 on November 5, up 20%), B200 at $7.55 (from $6.70, up 13%), H200 at $3.75 (up 7%) and H100 at $3.20 (up 8%). Read the daily table: the page labels an 18.4% rise as "7D" that its own table shows took a month. On-demand list prices: Lambda's November 16 increase took effect, so 8x HGX H100 is $4.59 and 8x HGX B200 $7.69 per GPU-hour, with single H100 SXM at $4.89 and B200 at $7.99. RunPod Secure Cloud lists H100 SXM $4.39, H200 $5.29, B200 $8.99 and B300 $9.29.

**Vera Rubin now has public hyperscaler prices.** AWS Capacity Blocks list P7-VeraRubin at $28.93 per GPU-hour (72-GPU UltraServer) and the 8-GPU P7-Rubin at $25.83, against $16.15 for P6-B300 and $14.21 for P6-B200 on the same page. AWS schedules its next rate update for January 2027. P7-Rubin is 1.6x the B300 price for a vendor-claimed 2.6x the dense FP4 compute, so it is cheaper only if your workload can use that compute.

### When Self-Hosting Makes Sense

```
API cost at scale (1M requests/month, 2,000 input + 500 output tokens each):
- Claude Opus 5.5:                $8,000 + $10,000 = $18,000/month
- Claude Sonnet 5.5 / GPT-6.2 Sol: $4,000 + $5,000 =  $9,000/month
- GPT-6.1 Terra:                  $2,000 +  $2,500 =  $4,500/month
- DeepSeek V4.1-Flash (peak):       $600 +    $600 =  $1,200/month (half off-peak)
- GPT-6 Luna or Claude Haiku 5.5:   $200 +    $250 =    $450/month (Haiku only while prompts stay under 100K)
- MiMo-V2.6-Flash (OpenRouter):     $280 +    $140 =    $420/month
- Muse Ember 1.1:                   $140 +    $175 =    $315/month

Self-hosted MiMo-V2.6-Flash (309B / 15B active, MIT) on one 8x H100 node:
- GPU: 8 × $3.20/GPU-hr (December 15 index) × 730 = $18,688/month
       (8 × $4.59 Lambda on-demand = $26,806/month)
- Engineering time: $5,000/month (0.5 FTE)
- Ops overhead: $2,000/month
- Total: ~$25,700 to $33,800/month, before N+1 redundancy
```

At this volume self-hosting loses to **every** API row, including Opus. The old rule of thumb ("self-host above roughly 500K requests per month") assumed frontier-only APIs; it does not survive a $0.10 / $0.50 closed tier and hosted open weights at $0.14 / $0.28. Break-even is now about utilization: the node has to displace roughly $26K of API spend per month (about $34K at Lambda's on-demand rate). At this request shape that is about 2.9M requests per month against Sonnet 5.5 or GPT-6.2 Sol, about 5.7M against GPT-6.1 Terra, but about 57M requests (roughly 143B tokens, or about 54K tokens per second around the clock) against GPT-6 Luna. Measure your own throughput on the target model before believing either number.

### Self-Hosting Cost Components

| Component | Monthly Cost | Notes |
|-----------|--------------|-------|
| GPU compute | $5K-50K | One 8x H100 node is $19K-27K; HA doubles it |
| Storage | $200-500 | Model weights, logs |
| Networking | $100-500 | Egress, load balancing |
| Engineering | $5K-15K | Partial FTE for ops |
| Monitoring | $100-500 | Observability tools |

### GPU Requirements by Model Size

| Model Size | GPU Config | Estimated Cost/Month |
|------------|------------|---------------------|
| 7B (INT4) | 1x A10G | $500-800 |
| 7B (FP16) | 1x A100 40GB | $1,500-2,500 |
| 70B (INT4) | 2x A100 80GB | $5,000-8,000 |
| 70B (FP16) | 4x A100 80GB | $10,000-15,000 |
| ~35B MoE, ~3B active (Qwen4-35B-A3B, FP8) | 1x H100 80GB, plus 20.5 GB of host RAM for the n-gram table | $2,300-3,600 |
| 405B dense (INT4), e.g. Llama 3.1 405B | 8x H100 | $19,000-27,000 |
| ~300B MoE, ~15B active (MiMo-V2.6-Flash) | 1x 8-GPU node | $19,000-27,000 (H100) |
| ~1T MoE, ~42B active (MiMo-V2.6-Pro) | 2x 8-GPU nodes (16-way tensor parallel in Xiaomi's SGLang recipe) | $37,000-54,000 (H100) |

H100 node rows assume $3.20-4.59 per GPU-hour (Silicon Data index on December 15 to Lambda's 8-GPU on-demand rate); the single-GPU row tops out at Lambda's $4.89. Extreme quantization changes the small end: Ternary Bonsai 2 27B packs a Qwen3.8-27B base into 5.95 GB at 1.72 bits per weight (Apache 2.0), but needs PrismML's inference forks.

### Decision Framework

```
Choose API when:
- Volume cannot keep a GPU node busy around the clock
- No ML ops expertise
- Need highest quality (frontier models)
- Fast iteration needed

Choose self-hosting when:
- Sustained volume saturates nodes (price it against a ROUTED API bill)
- Have ML infrastructure team
- Data privacy or residency requirements an API cannot meet
- Predictable, stable workload
- Custom fine-tuning needed (OpenAI ended self-serve fine-tuning on Dec 15, 2026)

Before either, check the license:
- MIT / Apache 2.0: DeepSeek V4.1-Flash-1214, Ling-3.2-flash, MiMo-V2.6, GLM-5.3-Flash,
  Inkling 2 Small and Mini, Qwen4-35B-A3B, Qwen3.8-27B, Bienenelfe 1.1 (EU origin),
  Beam 1.0, Hy4 preview (preview checkpoint only)
- Gated: Mistral Large 4 (separate license for any MaaS business), Qwen Community 1.0
  (any MaaS or coding/office-assistant business), Muse Spark Open, Kimi K3 and
  Kimi K3.1 Pro, Amazon Ergo (deal for MaaS above US$20M revenue), Tencent Hy4 (MaaS
  above US$50M, or products above 100M monthly users), MiniMax-M3.1-Flash (notice for
  any commercial use, written authorization above US$20M yearly revenue), Step 5 Preview (MaaS above US$20M, plus any branded device),
  Qwen3.8-Max (MaaS/assistant above US$50M), GLM-5.3 (security review for MaaS above
  US$10B revenue), Mistral Medium 3.5 (no rights above US$20M monthly revenue)
- Nothing to read yet, despite "open" announcements: MiniMax-M4, GLM-5.4
```

---

## Total Cost of Ownership

### TCO Components

```python
def calculate_tco(scenario: dict) -> dict:
    # Direct costs
    api_or_compute = scenario["monthly_api_cost"]

    # Engineering costs
    development = scenario["dev_hours"] * scenario["engineer_rate"]
    maintenance = scenario["maintenance_hours"] * scenario["engineer_rate"]

    # Infrastructure
    vector_db = scenario["vector_db_cost"]
    monitoring = scenario["monitoring_cost"]

    # Indirect costs
    downtime_risk = scenario["expected_downtime_hours"] * scenario["revenue_per_hour"]

    monthly_tco = (
        api_or_compute +
        development / 12 +  # Amortized over year
        maintenance +
        vector_db +
        monitoring +
        downtime_risk
    )

    return {
        "monthly_tco": monthly_tco,
        "yearly_tco": monthly_tco * 12,
        "breakdown": {
            "llm": api_or_compute,
            "engineering": development / 12 + maintenance,
            "infrastructure": vector_db + monitoring,
            "risk": downtime_risk
        }
    }
```

### Example TCO Comparison

**Scenario: Customer Support Bot (50K requests/month, 3,000 input + 400 output tokens on Claude Sonnet 5.5)**

| Cost Component | API-Based | Self-Hosted |
|----------------|-----------|-------------|
| LLM costs | $500 | $2,300 (one H100) |
| Vector DB | $70 | $200 |
| Engineering (monthly) | $500 | $3,000 |
| Monitoring | $100 | $200 |
| **Monthly Total** | **$1,170** | **$5,700** |

*At this scale, API is cheaper by a wide margin.*

**Scenario: Large-Scale RAG (2M requests/month, 4,000 input + 500 output tokens)**

| Cost Component | API (all mid-tier) | API (routed: 70% GPT-6 Luna, 30% GPT-6.2 Sol) | Self-Hosted (one 8x H100 node) |
|----------------|--------------------|---------------------------------------------|--------------------------------|
| LLM costs | $26,000 | $8,710 | $18,700 |
| Vector DB | $500 | $500 | $1,000 |
| Engineering (monthly) | $1,000 | $1,500 | $8,000 |
| Monitoring | $200 | $200 | $500 |
| **Monthly Total** | **$27,700** | **$10,910** | **$28,200** |

*At December GPU prices, one self-hosted node no longer beats even the naive all-mid-tier API bill, and that is before you add a second node for redundancy. A routed API bill beats it by more than 2x. At 2M requests per month, self-host for control, residency, licensing or fine-tuned weights, not for cost.*

---

## Interview Questions

### Q: How would you optimize costs for a high-volume RAG application?

**Strong answer:**
I would approach cost optimization in layers:

**1. Architecture optimization:**
- Model routing: Use cheap model for simple queries
- Caching: provider prefix caching on the stable prefix, plus exact and semantic response caching (30-40% of queries may be cacheable)
- Prompt compression: Minimize system prompt tokens, and keep prompts under long-context thresholds (272K on OpenAI, 100K on Claude Haiku 5.5)

**2. Model selection:**
```
Request shape: 2,600 input + 300 output tokens
Simple queries (60%): GPT-6 Luna at $0.00041/request
Complex queries (40%): GPT-6.2 Sol at $0.0082/request
Weighted avg: $0.0035/request (vs $0.0082 all GPT-6.2 Sol)
Savings: 57%
```

**3. Infrastructure:**
- Batch for embedding refreshes and offline evals (50% cheaper)
- Right-size vector DB
- Use spot instances where possible

**4. Monitoring:**
- Track cost per query type and per task, not just per token
- Track cache hit rate as an SLO
- Alert on anomalies and on spend caps before they hard-stop traffic

### Q: When would you recommend self-hosting vs using APIs?

**Strong answer:**
Decision depends on multiple factors:

**Utilization, not request count:**
- A GPU node costs $19K-27K a month whether it is busy or not, so the question is whether my sustained traffic would displace that much API spend
- Against a mid-tier API ($2 / $10) that happens at a few million requests a month; against GPT-6 Luna ($0.10 / $0.50) it takes tens of millions
- I compare against a routed API bill, never against the frontier list price

**Team capabilities:**
- No ML ops: API regardless of scale
- Strong infra team: Consider self-hosting earlier

**Quality and license:**
- Need absolute best: APIs (frontier models)
- Good enough works: Self-hosted open models, after checking the license (Kimi K3.1 Pro, Amazon Ergo, Tencent Hy4, Mistral Large 4, Muse Spark Open, MiniMax-M3.1-Flash, GLM-5.3 and Qwen's larger models all carry commercial gates)

**Other factors:**
- Data privacy: May force self-hosting, though ZDR-eligible APIs (Opus 5.5, Sonnet 5.5) cover many cases
- Latency control: Self-hosting gives more control
- Fine-tuning needs: OpenAI ended self-serve fine-tuning on December 15, 2026, three weeks earlier than first announced, which pushes customization toward open weights

**My recommendation process:**
1. Start with APIs for fastest iteration
2. Build abstraction layer for model switching
3. Evaluate self-hosting when one stable workload's API spend approaches the cost of two nodes (one plus redundancy)
4. Pilot with shadow deployment before committing

### Q: Your cost model for next year uses today's per-token prices. What will it get wrong?

**Strong answer:**
Per-token list prices are the least stable input in the model. I would check eight things:

1. **Promotions expire.** Gemini 3.8 Flash doubles to $1.50 / $7.50 on January 1, 2027, and Ultrafast on GPT-6.2 goes from 3x to 6x on March 1. GPT-5.6 Sol already went from $4 / $20 back to $5 / $30 when its promotion ended on November 30, 2026. I budget on list prices and treat promos as upside.
2. **Long-context cliffs.** On OpenAI, a prompt one token over 272K bills the entire request at roughly 2x input and 1.5x output. On xAI the line is 200K. On Claude Haiku 5.5 it is 100K and the jump is 5x on every token, cache reads included. I model the prompt-size distribution, not the mean.
3. **Cache multipliers differ by model, and change.** Reads are 0.1x, 0.05x or 0.025x depending on the model, and OpenAI's writes cost 1.25x for 30 minutes or 2.5x for 12 hours. Gemini 4 writes go from no surcharge to 1.25x on January 12, 2027, by default, which raises input cost by up to 25% on single-use prompts. A model swap changes cached cost even at the same list price.
4. **Speed tiers.** If product wants lower latency, Fast is 2x and Ultrafast 3x to 6x, and the newest model may not offer the tier at all. Each workload class gets an explicit tier.
5. **Residency.** Region-pinned processing is about 1.1x at Anthropic, OpenAI, Bedrock, Google Cloud and Mistral. I apply it only to tenants that need it.
6. **Tokens per task, not tokens per call.** GPT-6.2 Sol and Claude Sonnet 5.5 share a $2 / $10 list price, yet at max effort Artificial Analysis measured $1.01 and $10.02 per index task (v5.0.2, December 2026). Thinking tokens bill as output, so effort belongs in the model too.
7. **Non-token meters.** Per-minute voice billing, managed-agent session hours, sandbox minutes, and billed refusals in some Anthropic safety categories.
8. **Forced migrations.** Retirements move traffic to new models with new prices and defaults (GPT-4o and GPT-4.1 and their fine-tunes on January 14, 2027 on about three months' notice, Claude Opus 4.5 on January 22, OpenAI's older audio stack through February), and auto-upgrades such as Foundry's gpt-4o 2024-05-13 to gpt-5.1 change cost with no code change. The dates themselves move: OpenAI pulled its fine-tuning cutoff forward by three weeks.

The deliverable is a model with a price schedule per (model, platform) and a scenario for each date in the calendar, not a single blended rate.

---

## References

- OpenAI Pricing: https://developers.openai.com/api/docs/pricing
- OpenAI Deprecations: https://developers.openai.com/api/docs/deprecations
- OpenAI Prompt Caching: https://developers.openai.com/api/docs/guides/prompt-caching
- Anthropic Pricing: https://platform.claude.com/docs/en/about-claude/pricing
- Anthropic Model Deprecations: https://platform.claude.com/docs/en/about-claude/model-deprecations
- Google AI Pricing: https://ai.google.dev/gemini-api/docs/pricing
- xAI Pricing: https://docs.x.ai/developers/pricing
- Meta Model API Pricing: https://dev.meta.ai/docs/pricing-rate-limits
- DeepSeek Pricing: https://api-docs.deepseek.com/quick_start/pricing
- Mistral Pricing: https://mistral.ai/pricing/api
- Amazon Bedrock Model Lifecycle: https://docs.aws.amazon.com/bedrock/latest/userguide/model-lifecycle.html
- Microsoft Foundry Model Retirement Schedule: https://learn.microsoft.com/en-us/azure/foundry/concepts/model-lifecycle-retirement
- AWS Capacity Blocks Pricing: https://aws.amazon.com/ec2/capacityblocks/pricing/
- Silicon Data GPU Index: https://www.silicondata.com/products/silicon-index/h100
- Lambda GPU Pricing: https://lambda.ai/instances
- RunPod Pricing: https://www.runpod.io/pricing
- LLM Pricing Comparison: https://pricepertoken.com/

---

*Previous: [Capability Assessment](02-capability-assessment.md) | Next: [Model Selection Guide](04-model-selection-guide.md)*
