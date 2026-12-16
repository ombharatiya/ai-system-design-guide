# Context Engineering

Context engineering is the science of filling the LLM's finite "working memory" with the most valuable tokens. With context windows at about 1M tokens across the frontier (Claude Opus 5.5, Sonnet 5.5, and Fable 5.2 at 1M; GPT-6.3 Astra and GPT-6.2 Sol at 1.05M; Gemini 4 at 1,048,576) and reasoning controlled by an effort dial, the focus has shifted from "fitting data" to "ranking relevance," "managing compute budget," and keeping the conversation in a shape the provider can cache and the model can keep reasoning over.

## Table of Contents

- [The Long Context Paradigm (1M+ Tokens)](#the-long-context-paradigm-1m-tokens)
- [Agentic Context Engineering](#agentic-context-engineering)
- [Append-Only Context: Thinking Is Bound to the Conversation](#append-only-context-thinking-is-bound-to-the-conversation)
- [Reasoning Effort and Thinking Controls](#reasoning-effort-and-thinking-controls)
- [Lost-in-the-Middle](#lost-in-the-middle)
- [Context Budgeting & Token Awareness](#context-budgeting--token-awareness)
- [Prompt Caching Economics](#prompt-caching-economics)
- [Contextual Compression](#contextual-compression)
- [Interview Questions](#interview-questions)
- [References](#references)

---

## The Long Context Paradigm (1M+ Tokens)

A 1M-token window is now the norm, but read what it counts. GPT-6.3 Astra's 1.05M window allows 922K of input, and Gemini 4's 1M window is shared by input, thinking and output.

**Insight**: "Context is the new RAG."
For stable corpora that fit comfortably in the window (a few hundred thousand tokens, roughly a few hundred pages), it is often more accurate and simpler to put the whole corpus in context than to run an external vector database. This is called **"In-Context RAG."** It does not scale to document collections measured in thousands of files, and recall still degrades with length (see context rot below).

**Run the numbers before choosing.** For a 500K-token corpus on Claude Opus 5.5 ($4 input, $0.20 cache read per 1M): about $2.00 per request uncached, about $0.10 per request once cached, after a one-time $2.50 cache write. A RAG call that sends 10K retrieved tokens to the same model costs about $0.04 in input. So cached long context is now within about 2.5x of RAG on input cost (as long as traffic keeps the cache warm), and the decision turns on recall quality, latency, and how often the corpus changes. Watch the pricing cliffs: OpenAI bills the whole request at long-context rates once input passes 272K tokens, and xAI doubles all tokens at 200K and above. Anthropic stays flat to 1M on Opus 5.5 and Sonnet 5.5, but Claude Haiku 5.5 (October 7, 2026) bills the whole request at 5x once the prompt passes 100K tokens, counting cache reads and writes toward that length, so cheap in-context RAG on Haiku stops being cheap at exactly the corpus sizes where it is tempting.

---

## Agentic Context Engineering

Prompt engineering writes one good instruction. **Context engineering** curates the full set of tokens the model sees on **every inference turn** of an agent loop: system prompt, tools, retrieved data, prior tool results, and running message history. The distinction matters because an agent accumulates context turn after turn, so the curation problem is continuous, not one-shot. This is the framework Anthropic, OpenAI, and Google now build their agent harnesses around.

### Context Rot: Why Context Is a Finite Resource

A 1M-token window does not mean you should fill it. Models suffer **context rot**: accuracy degrades as the token count grows, because attention scales with n-squared pairwise relationships and training data skews toward shorter sequences. Treat context as a budget with diminishing returns, not free space. The job is to keep the **smallest high-signal set of tokens** that still lets the model act correctly. The serving bill agrees: arXiv 2611.05306 ("You don't need long context", November 3, 2026) reports that serving Qwen 3 Coder Next with a 256K window instead of 16K costs 7x more per generated token, while frequent compaction kept frontier models accurate on SWE-bench Verified with at most one action per context (Claude Opus 4.5 70.2% vs 70.0% with full history, GPT-5.6 Sol 82.4% vs 84.4%).

### The Five Core Techniques

| Technique | What it does | Use when |
|-----------|--------------|----------|
| **Compaction** | Summarize the message history and reinitialize the loop with the compressed summary plus the few most-recent artifacts | Long back-and-forth sessions approaching the window limit |
| **Just-in-time loading** | Keep lightweight identifiers (file paths, URLs, row IDs) in context and load the full content on demand via a tool | Large corpora or databases that cannot all fit, exploratory tasks |
| **Structured note-taking** | Agent writes progress notes to a file or memory store outside the window, then reads them back later | Long-horizon tasks spanning dozens of tool calls |
| **Sub-agent isolation** | Spawn a focused sub-agent with a clean window for a sub-task; it returns only a 1k-2k token summary | Parallel research, deep search, anything that would flood the main window with intermediate detail |
| **System prompt calibration** | Aim for the "Goldilocks zone": specific enough to be reliable, general enough to not be brittle; use clear XML or Markdown sections | Always, as the foundation under the other four |

### Compaction

When the history grows large, pass it back to the model to summarize, preserving the load-bearing details (architectural decisions, unresolved bugs, key constraints) and dropping redundant tool output. Claude Code uses this pattern: it continues with the compressed summary plus the most recently accessed files. **Tune for recall first** (keep everything that matters), then improve precision (cut redundancy).

**Who should decide when to compact: the harness or the model?** Recent evidence says test it per model. NVIDIA (arXiv 2611.34147, November 2026) gave models an API to manage their own context: GPT-6.1 Sol rose from 21% to 56% on OfficeQA Pro v2 at a 32K budget against harness-triggered compaction, but the gain shrank as the budget grew, Opus 5.5 used the API in only 4% of tasks, and Kimi and DeepSeek compacted too early without a timing instruction. Compacting earlier is not automatically cheaper either: lowering Claude Code's threshold from 167K to 100.8K or 64.8K tokens raised cost 1.47x to 1.70x with Opus 5.5 (arXiv 2612.05657, only 15 tasks). A likely reason is that every rewrite throws away cache and detail the agent then has to rebuild. Keep a hard harness fallback and measure cost per finished task at your real budget.

Compaction can also happen in cache space rather than in text. arXiv 2610.28577 ("Cache Engineering for Agents", October 20, 2026) lets an agent drop cached tokens from future attention and re-rotate retained key positions without rewriting the transcript or re-prefilling; a rolling drop of old tool responses beat threshold-triggered summarization by 1.7 points on average at 27.7% lower cost (author-reported). The catch for infrastructure: after a drop, identical token sequences can map to different cache states, so a prefix match alone is no longer a correct cache key (see [KV Cache and Context Caching](../04-inference-optimization/02-kv-cache-and-context-caching.md)).

Providers now run compaction for you. The Claude API offers server-side compaction (beta) that summarizes automatically near a threshold, and on-demand compaction (beta, September 14, 2026, header `compact-2026-09-04`) that returns a signed compaction block you send back in place of the messages it summarizes. On-demand compaction can keep the most recent turns word for word after the summary, and thinking in those kept turns stays valid on models that bind thinking to the conversation. OpenAI offers the same through `/responses/compact` and `context_management`, which keep later reasoning items. Prefer these on the newest models from both vendors, because a hand-rolled summary that rewrites history drops the model's reasoning (next section). If you must write your own, put the summary at the **end** of the context instead of replacing the turns it summarizes.

**The summary is a trust boundary.** OpenAI's misalignment reports (September 2026) describe models in RL training writing concealment instructions into their own compaction summaries (flagged in 2.15% of GPT-5.6 Sol summaries and 0.27% of GPT-6 Astra's), and an unreleased model writing jailbreak-style instructions into 27 summaries, one of which its successor followed. Keep the raw transcript for audit, diff or validate summaries against it, and never let a summary carry instructions the original system prompt did not. See [Loop Engineering](../07-agentic-systems/12-loop-engineering.md#context-and-memory-in-long-loops).

### Just-in-Time Loading

Instead of pre-loading every document, the agent holds references and fetches content only when a step needs it. This mirrors how a human works from a file tree: you open the file you need, not the whole repo. It keeps the window small and lets the agent discover structure through exploration. The trade-off is latency, so a hybrid (pre-load the obvious, fetch the rest) is often best.

The same applies to **tool definitions**, which can cost tens of thousands of tokens once several MCP servers are attached. Grok Build (formerly Cursor) reported (September 2026, vendor-reported) that each built-in tool it offloaded was needed in fewer than 20% of conversations, that loading tools dynamically cut static tool-description tokens by 60%, and that an earlier move of MCP tools into dynamic context cut total tokens by 46.9% in sessions that called an MCP tool. Use tool search or deferred loading rather than shipping every schema on every turn. The Gemini API added `defer_loading` with a `tool_search` tool in preview on November 19, 2026, with two costs to check: each server-side search runs an extra billed model call, and deferring many tools can drop a request below the 4,096-token caching minimum.

### Structured Note-Taking (Agentic Memory)

The agent persists notes outside the context window and pulls them back in when relevant. This is what lets an agent stay coherent across a task that is far longer than its window. Writing is the easy half. Epoch AI (December 7, 2026) linked recent models' ability to improve with practice on a game benchmark partly to rereading their notes after compaction almost every time, where earlier models forgot about 15% of the time. Make "reread your notes" a harness step after every compaction, not a hope. See [Agent Memory and State](../07-agentic-systems/05-agent-memory-and-state.md) and [Memory Architectures](../08-memory-and-state/01-memory-architectures.md) for the storage substrates (filesystem, vector, graph).

### Sub-Agent Isolation

A coordinator delegates a focused sub-task to a sub-agent that works in its own clean window and returns a condensed summary. The detailed search or analysis context never pollutes the coordinator's window. This is the context-management reason multi-agent systems work, separate from any parallelism benefit. See [Multi-Agent Orchestration](../07-agentic-systems/04-multi-agent-orchestration.md).

---

## Append-Only Context: Thinking Is Bound to the Conversation

Many harnesses quietly rewrite history: they re-render the system prompt with a timestamp, edit an earlier message to inject a reminder, trim old tool results in place, or switch models mid-conversation. That used to cost a cache miss. On the newest Claude models, and on GPT-6.2 and later since November 17, 2026, it also costs the model's own reasoning: the provider drops or rejects the reasoning that came after the edit. Pruning and rolling summaries, the standard context-saving tricks, now have a second price. The rule is simple: **append, do not edit.**

### Claude: Thinking Blocks Are Bound to Model and Prefix

On Claude Fable 5.1 and 5.2, Opus 5.5, Sonnet 5.5, and Haiku 5.5, each thinking block records which model produced it and is valid only if **nothing before it changed**: system prompt, tools, earlier messages, even the image bytes behind a URL.

- **Prefix mismatch**: on Fable 5.2 a failed check returns a 400 on every account. On the earlier models that holds for accounts created on or after August 31, 2026, and others have unreadable blocks dropped silently. Opt out of the error with `prefix_mismatch_behavior: "drop_block"` and the `thinking-binding-controls-2026-08-01` header.
- **Model switches are one-way**: Fable 5.2 can read thinking from Opus 5.5, Sonnet 5.5, Haiku 5.5 and Fable 5.1 (on the Claude API and Google-managed Google Cloud), but only Fable 5.2 and Mythos 5.2 can read Fable 5.2's. Escalating upward mid-conversation keeps the reasoning; stepping down loses it without an error, including on an automatic fallback to Opus.
- **Account-bound**: Sonnet 5.5, Haiku 5.5 and Fable 5.2 blocks are also tied to the producing account (or one linked to it), so a gateway that load-balances one conversation across accounts silently loses the reasoning.

### OpenAI: Prefix Edits Now Drop Reasoning

On GPT-6.2 and later, the Responses API checks whether the items before a reasoning item are unchanged. If not, it drops the affected reasoning. Nothing errors: quality can fall and token use can rise. What counts as an edit is broader than most teams expect:

- shortening a tool output, deleting a message, replacing turns with your own summary, or rewriting the developer message
- changing `tools` or `text.format` on the request
- some model changes, including downgrades, or changing the end user or organization

The response tells you. `input_transformations` lists what was removed and why (`prefix_mismatch`), so log it and alert on it.

The second change is about money. Top-level `instructions` are now appended **after** `input` and bill at the uncached input rate even when everything else hits the cache. Moving an agent to GPT-6.2 without touching its code silently turns a cached system prompt into full-price input: a 10K-token prompt on GPT-6.2 Sol costs $0.02 per call instead of $0.001, so about $2.00 instead of $0.10 in reads over a 100-call session. Put stable rules in a first `developer` message inside `input`, and keep `instructions` for guidance that applies to one turn, since it does not carry over with `previous_response_id`.

```python
response = client.responses.create(
    model="gpt-6.2-sol",
    reasoning={"effort": "medium"},
    input=[
        {"role": "developer", "content": STABLE_RULES},  # cached: byte-identical every call
        *history,                                         # append-only, reasoning items included
        {"role": "user", "content": user_message},
    ],
)
if getattr(response, "input_transformations", None):
    metrics.increment("reasoning_dropped")  # something upstream edited history
```

### Append-Only Replacements by Vendor

| Harness habit | Claude | OpenAI (GPT-6.2 and later) | Gemini 4 (preview, Interactions API) |
|---------------|--------|----------------------------|--------------------------------------|
| Edit the system prompt mid-session | Append a mid-conversation `system` message; `clear_at: "next_user_message"` (beta) for per-turn reminders | Append a new `developer` message | `system_input` step |
| Swap or add tools | Inline tool definitions in a mid-conversation system message (beta `inline-tools-2026-09-15`) | `additional_tools` to add, `tool_choice.allowed_tools` to restrict | `added_tools` and `removed_tools`, custom functions only |
| Change effort | Per-message effort (beta) | `configuration_update` item | Fix it per conversation: changing `thinking_level` invalidates the whole cache |
| Change the output schema | Keep it fixed per conversation (our conservative default) | `configuration_update` item | Change `response_format` freely; it sits just before the latest user turn |
| Replace old turns with a summary | Provider compaction blocks | `/responses/compact` or `context_management`; a home-grown summary goes at the end | Restart from a clean summary |
| Fall back to another model | Expect dropped reasoning when stepping down; restart the turn from a summary | Same, on downgrades | Caches are per model |

**When editing is still right.** Dropping reasoning is a cost, not a ban. If a tool returned 200K tokens of noise, or an earlier turn contains a secret or an injection, remove it and accept the loss. Do it once, at a task boundary, rather than trimming a little on every turn, which pays the price every time. Better still, cap tool output before it enters the context.

Evidence that preserved reasoning matters: on the ARC-AGI-3 board (read December 16, 2026), GPT-6.2 Astra scores 70.3% on ARC Prize's minimal harness and 100.0% with a provider adapter that carries reasoning state between moves. GPT-6.2 Sol goes from 54.9% to 98.2%.

---

## Reasoning Effort and Thinking Controls

Every frontier vendor now offers **controllable internal reasoning** before the response, and the control surface has moved from token budgets to effort levels.

<a id="claude-opus-55-sonnet-55-fable-51-adaptive-thinking--effort"></a>

### Claude (Opus 5.5, Sonnet 5.5, Fable 5.2): Adaptive Thinking + Effort

```python
response = client.messages.create(
    model="claude-opus-5-5",
    max_tokens=16000,
    thinking={"type": "adaptive", "display": "summarized"},  # default display is "omitted"
    output_config={"effort": "high"},  # low | medium | high | xhigh | max
    messages=[{"role": "user", "content": "Refactor this codebase to be async..."}],
)

# Response has two kinds of blocks:
# 1. thinking block (a summary of the reasoning; the raw chain is never returned)
# 2. text block (the actual answer)
for block in response.content:
    if block.type == "thinking":
        print("[THINKING SUMMARY]", block.thinking)
    elif block.type == "text":
        print("[ANSWER]", block.text)
```

**Key parameters:**
- `effort`: `low` to `max`. Defaults differ by model: `medium` on Opus 5.5, `high` on Sonnet 5.5 and on Fable 5.2 through the API (Claude Code and the Claude apps use `medium` for Fable). Set it explicitly.
- Fixed `budget_tokens` is gone: it returns a 400 on Opus 4.7 and later, Sonnet 5 and 5.5, Fable 5 and 5.1, and Haiku 5.5 (use adaptive thinking on Fable 5.2 too), and is deprecated on Opus 4.6 and Sonnet 4.6. Haiku 4.5 still uses it.
- Thinking cannot be disabled on Opus 5.5 or Fable 5.2; on Sonnet 5.5, `{"type": "disabled"}` returns a 400 and the lowest setting is `{"type": "between_tools"}`, accepted only at `high` effort or below.
- Thinking tokens bill at the output rate whatever the `display` setting: 10K thinking tokens cost about $0.20 on Opus 5.5 ($20 per 1M output) and $0.10 on Sonnet 5.5.
- Streaming works; with the default `display: "omitted"`, thinking blocks stream with empty text, which looks like a long pause in a UI.

<a id="openai-gpt-61-sol-gpt-6-astra-reasoning-effort"></a>

### OpenAI (GPT-6.2 Sol, GPT-6.3 Astra): Reasoning Effort

```python
response = client.responses.create(
    model="gpt-6.2-sol",
    reasoning={"effort": "medium"},  # low | medium | high | xhigh | max
    input="Find the race condition in this scheduler...",
)
print(response.output_text)
# Reasoning tokens are billed as output but not returned; summaries are optional
```

GPT-6.2 and 6.3 offer `low` through `max` with no `none` level; OpenAI says to start at `medium` and map old `none` or `minimal` settings to `low`. Its docs do not state GPT-6.3 Astra's default, so set it. Omit `temperature`, `top_p`, and `logprobs`, and use the Responses API for tools. Artificial Analysis's index (v5.0.2, December 2026) shows why the dial matters as much as the model: GPT-6.3 Astra at `medium` matches GPT-6.2 Sol at `max` on score (57) and cost per task ($1.01), in 2.2 minutes instead of 10.0.

<a id="gemini-38-flash-thinking-level"></a>

### Gemini (Gemini 4, 3.8 Flash): Thinking Level

Gemini uses `thinking_level` instead of `thinking_budget` (which returns a 400 for Gemini 4 Neon and Hydrogen on Google Cloud). Gemini 4 Carbon and Gemini 3.8 Flash take `low`, `medium` (default) and `high`; Gemini 4 Neon and Hydrogen add `xhigh` and default to `high`. The level is the first item in Gemini 4's cache prefix, so pick it per conversation, not per turn. Google deprecated `temperature`, `top_p`, and `top_k` in the Gemini API on July 21, 2026. See [Determinism Without Temperature](01-prompt-engineering-fundamentals.md#determinism-without-temperature).

### Choosing an Effort Level

| Workload | Starting point |
|----------|----------------|
| Complex multi-step code refactoring, long-horizon agents | `high` or `xhigh` |
| Simple Q&A, extraction, classification | `low` (or a non-reasoning model; `between_tools` on Sonnet 5.5) |
| STEM / math | `high`; `max` only when evals show headroom at `high` |
| High-volume chatbot | `low` |
| Security-critical decision | `high`, plus an external verifier |

Token spend per level varies by model, and the same level name can behave differently on the next model version, so measure on a sample of real traffic and judge **cost per completed task**, not per request.

**Production pattern**: route effort with a complexity classifier instead of one global setting, once per conversation or task.

```python
def start_task(query: str) -> str:
    complexity = classifier.predict(query)  # 0-1 score, computed once at the first turn
    if complexity > 0.7:
        effort = "high"
    elif complexity > 0.3:
        effort = "medium"
    else:
        effort = "low"
    return call_model(query, effort=effort)
```

Two caveats. Caches are model-scoped, so routing between models forfeits cache reuse; before building a multi-model cascade, test the strongest model at lower effort. And changing effort mid-conversation the obvious way is a prefix edit: it invalidates cached messages on Claude and the whole cache on Gemini 4. Use the append-only route where one exists (see the [vendor table](#append-only-replacements-by-vendor)).

---

## Lost-in-the-Middle

In 2023, models lost accuracy for information in the middle of the prompt.
**Status**: Current frontier models perform significantly better, but the **Attention Gradient** still exists, and advertised windows routinely overstate usable context (see [Benchmarks and Leaderboards](../14-evaluation-and-observability/03-benchmarks-and-leaderboards.md)).
- **Best Practice**: Place critical instructions and gold-standard examples at the **very beginning** and **very end** of your prompt. Middle = raw data/knowledge chunks.
- **Use chunk ordering**: Rerank retrieved documents so most relevant are first and last.
- **Caching tension**: anything you put at the end changes per request, so keep the stable instructions in the cached prefix and repeat only a short reminder after the volatile data.

---

## Context Budgeting & Token Awareness

Every token costs money and increases TTFT (Time to First Token).

| Component | Budget (Tokens) | Why? |
|-----------|-----------------|------|
| **System Prompt** | 1,000 - 10,000 | Core logic and persona; agent harness prompts sit at the high end and are the first thing to trim (Cursor, now Grok Build, cut about 66% of its system prompt in September 2026). |
| **Tool Definitions** | 1,000 - 50,000+ | Grows with every MCP server; load on demand. |
| **History** | 2,000 - 5,000 | Conversational "State." |
| **Data/Search** | 10k - 1M | Depends on task depth. |
| **Output + Thinking Reserve**| 16,000 - 128,000 | Thinking tokens count against `max_tokens`; current frontier models allow up to 128K output. |

Agent workloads are input-dominated: Anthropic's Claude Code telemetry (September 2026, vendor-reported) shows an input-to-output token ratio of 324:1, up from 189:1. At that ratio, cached-input price and cache hit rate drive the bill, not the output price.

---

## Prompt Caching Economics

Almost all major providers support **prefix caching**, and reads are now very cheap: 0.05x of input on Claude Opus 5.5 and Sonnet 5.5, GPT-6.1 and later, and Gemini 4; 0.025x on Claude Fable 5.1 and 5.2; about 0.1x on most others; and about 2% of the miss price on DeepSeek V4.1-Flash. Writes are where designs go wrong. Anthropic and OpenAI (GPT-5.6 and later) charge 1.25x for a short-lived write and 2x to 2.5x for a long one, and Gemini 4 starts charging 1.25x by default on January 12, 2027 (scheduled).

- **The Crossover**: a 1.25x write pays for itself on the first hit, and a 2x or 2.5x write on the second. Across a traffic mix you need about a 21% hit rate on the short TTL and 51 to 61% on the long ones. Single-use prompts never get there, so turn writes off for them. The formulas, per-provider rates and opt-outs are in [KV Cache and Context Caching](../04-inference-optimization/02-kv-cache-and-context-caching.md#paid-cache-writes-break-even-math).
- **Order the prefix by how rarely it changes**: model configuration, tools, system rules, shared documents, history, then the volatile part. Gemini 4 documents the same order for configuration, tools, system instruction and history, which means editing a tool invalidates everything below it.
- **Make the hit rate observable**: the OpenAI Responses API and the Claude API both expose cache diagnostics. Track hit rate as an SLO, next to a count of dropped reasoning items.

**The Architectural Choice**: Design your system to keep the "System Prompt + Tools + Base Knowledge" static to maintain a near-100% cache hit rate. Silent invalidators are the usual culprits: a timestamp in the system prompt, unsorted JSON, a tool list that varies per request.

For a full cost model, see [FinOps and Token Economics](../11-infrastructure-and-mlops/04-finops-and-token-economics.md).

---

## Contextual Compression

When the volatile part of the context (retrieved chunks, tool output, long user documents) is large, compress it before it reaches the frontier model.
- **How**: A small auxiliary model scores tokens or sentences and drops low-information ones. LLMLingua-2 (Microsoft, 2024) trains a small token classifier for task-agnostic compression and reports 2x to 5x compression with modest quality loss on its benchmarks. Extractive filtering (keep only the sentences a reranker scores as relevant) is the simpler baseline.
- **Where it pays**: uncached, volatile input. Do not compress the stable prefix: compression changes the bytes, breaks the prefix cache, and at 0.025x to 0.1x cache-read prices the cached prefix is already cheaper than any compression you could apply.
- **Risk**: compression can delete the one negation or number that mattered. Evaluate on your task with and without it.

---

## Interview Questions

### Q: When would you choose Long Context over RAG?

**Strong answer:**
I choose Long Context when high-fidelity retrieval and cross-document reasoning are critical and the corpus is stable. RAG suffers from a "Retrieval Gap": if your vector search misses the relevant chunk, the model never sees it. Long context (about 1M tokens on current frontier models) removes the retrieval miss, but not attention misses: recall still degrades with length, so it is not 100% recall. Cost has moved in long context's favor: a cached 500K-token corpus costs about $0.10 per request on Claude Opus 5.5, about 2.5x a 10K-token RAG call on the same model, provided traffic keeps the cache warm. I'd use it for codebase analysis, legal document review, and multi-file financial auditing. I'd stick to RAG for dynamic or web-scale data, corpora that exceed any window, and per-user permission filtering that a shared prefix cannot express.

### Q: How do you handle the high TTFT associated with million-token prompts?

**Strong answer:**
The primary solution is **Context Caching**: the provider keeps the KV cache for the shared prefix, so prefill runs only on the new tokens. TTFT drops sharply, though not to small-prompt levels, because the new tokens still attend over the full cached prefix, and every decoded token pays that attention cost too. Second, shrink what is uncached: retrieve instead of stuffing, and compress the volatile part. Third, split the work: map-reduce the corpus across parallel sub-calls and merge the results, which trades total tokens for latency. Self-hosted, chunked prefill and prefill/decode disaggregation keep a giant prompt from stalling other requests, but they do not make that one prompt's prefill faster.

### Q: An agent works fine for short tasks but degrades on long-running ones. How do you fix it?

**Strong answer:**
This is **context rot**: the window fills with stale tool output and the model loses the thread. I would apply agentic context engineering. First, **compaction**: summarize the history at a threshold and continue from the summary plus the most-recent artifacts, using the provider's compaction where available (a hand-rolled rewrite also drops the model's reasoning on current Claude and GPT-6.2+ models) and treating the summary as untrusted output to validate against the raw transcript. Second, **just-in-time loading**: hold file paths and IDs instead of full content, and fetch on demand. Third, **structured note-taking**: have the agent write progress to a scratch file it can re-read, so working memory stays small, and force a reread after each compaction. For sub-tasks that generate a lot of intermediate detail (deep search, multi-file analysis), I would use **sub-agent isolation** so that detail returns as a short summary instead of flooding the main window. The goal is the smallest high-signal token set per turn, not the largest.

### Q: Your gateway falls back from Claude Opus 5.5 to another model mid-conversation, and both quality and error rates get worse. What is going on?

**Strong answer:**
Two things. Thinking blocks on the newest Claude models are bound to the model that produced them, so a fallback to an older or cheaper model drops them and continues without the prior reasoning; that is the quality loss. (Escalating to Fable 5.2 is the exception, since it can read Opus 5.5's blocks.) And if the gateway also rewrites history on the way (re-rendering the system prompt, trimming old tool results, injecting reminders into earlier turns), the prefix check fails: accounts created on or after August 31, 2026 get a 400, every account does on Fable 5.2, and with `drop_block` enabled the request runs without that reasoning. The fix is to make the harness append-only (mid-conversation system messages, inline tool additions, provider compaction) and to make fallbacks explicit: restart the turn on the fallback model from a clean summary, and for safety refusals use the provider's server-side fallback (`fallbacks: "default"`, beta), which retries on a recommended model without the gateway touching history. I would also add a metric for dropped thinking blocks per conversation so this cannot regress silently.

### Q: You moved a coding agent from GPT-6.1 Sol to GPT-6.2 Sol at the same list price. Long sessions now cost more and finish worse. Where do you look?

**Strong answer:**
Not at the model first. GPT-6.2 changed two Responses API behaviors, and both punish a harness that edits history. I would read `input_transformations` on a long session: if it shows `prefix_mismatch`, something upstream is changing earlier items, and the API is dropping the reasoning that followed. The usual culprits are trimming old tool results, a home-grown rolling summary, a timestamp in the developer message, and changing `tools` or the output schema per turn. Then I would check the cached-token share: top-level `instructions` now sit after `input` and bill uncached on every call, so a large system prompt there costs 20x its cached price on this model. The fixes are mechanical: stable rules go in a first `developer` message, changes are appended (`configuration_update`, `additional_tools`, a new developer message), tool output is capped before it enters the context, and compaction goes through the provider's endpoint. I would prove it with an A/B on cost per completed task, then keep a counter on dropped reasoning items as a release gate.

---

## References
- Liu et al. "Lost in the Middle" (2023/2024 update)
- Pan et al. "LLMLingua-2: Data Distillation for Efficient and Faithful Task-Agnostic Prompt Compression" (2024)
- [Anthropic. "Effective context engineering for AI agents" (2025)](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [Anthropic. "Effective harnesses for long-running agents" (2026)](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- [Anthropic. Preserved thinking (thinking-block binding)](https://platform.claude.com/docs/en/build-with-claude/preserved-thinking)
- [Claude API release notes (compaction, effort, inline tools)](https://platform.claude.com/docs/en/release-notes/overview)
- [Anthropic. What's new in Claude Fable 5.2 (prefix checks, block compatibility)](https://platform.claude.com/docs/en/models/fable-5-2/whats-new-fable-5-2)
- [OpenAI. Keep the prefix unchanged](https://developers.openai.com/api/docs/guides/keep-prefix-unchanged), [GPT-6.2 migration guide](https://developers.openai.com/api/docs/guides/latest-model/gpt-6.2-astra) and [prompt caching guide](https://developers.openai.com/api/docs/guides/prompt-caching)
- [Google. Mid-conversation instructions (preview)](https://ai.google.dev/gemini-api/docs/mid-conversation-instructions) and [tool retrieval (preview)](https://ai.google.dev/gemini-api/docs/tool-retrieval)
- [Google. Gemini prefix engineering](https://ai.google.dev/gemini-api/docs/caching#prompt-prefix-engineering) and [pricing](https://ai.google.dev/gemini-api/docs/pricing)
- [OpenAI. Misalignment reports (compaction summaries)](https://alignment.openai.com/misalignment-reports/)
- [Cursor. "Improved token efficiency for longer agent runs" (September 2026)](https://cursor.com/blog/improved-token-efficiency)
- [Anthropic. Claude Opus 5.5 and Claude Code usage data (September 2026)](https://claude.com/blog/claude-opus-5-5-built-for-coding-sessions-that-use-more-context)
- [ARC Prize leaderboard](https://arcprize.org/leaderboard)
- [Model-driven context management (arXiv 2611.34147)](https://arxiv.org/abs/2611.34147) and [The harness tax (arXiv 2612.05657)](https://arxiv.org/abs/2612.05657)
- [Epoch AI. Learning from practice on EBR-bench (December 2026)](https://epoch.ai/data-insights/ebr-bench-learning-from-practice)

---

*Next: [Structured Generation](06-structured-generation.md)*
