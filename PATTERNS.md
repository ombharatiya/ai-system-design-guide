# AI Design Patterns Quick Reference

Quick lookup for common patterns. See individual chapters for detailed implementation.

---

## Retrieval Patterns

| Pattern | Use Case | Key Tradeoff |
|---------|----------|--------------|
| **Basic RAG** | Simple Q&A over documents | Easy to implement, limited accuracy |
| **Hybrid Search** | Combining semantic + keyword | Better recall, more complexity |
| **Reranking** | High-precision retrieval | Accuracy vs latency |
| **Query Expansion** | Ambiguous queries | Better recall, more tokens |
| **HyDE** | No direct matches expected | Creative, but can hallucinate |
| **Parent-Child Chunking** | Need surrounding context | Memory overhead |

```
Query → Embed → Vector Search → Rerank → Top-K → Generate
              ↓
         BM25 Search ─────────┘ (hybrid)
```

---

## Generation Patterns

| Pattern | Use Case | Key Tradeoff |
|---------|----------|--------------|
| **Zero-Shot** | Simple tasks | Fast, less reliable |
| **Few-Shot** | Need format control | Token cost |
| **Chain-of-Thought** | Reasoning tasks | Latency, shows work |
| **Self-Consistency** | High-stakes answers | 3-5x cost |
| **Structured Output** | API responses | Constrained creativity |
| **Typed Decision** | Yes/no, choice, or score at volume | No rationale; thresholds must be fitted on your own labels |

Use a **typed decision** (a [decision model](02-model-landscape/05-decision-models-and-decision-apis.md)) when the answer is closed, structured output when you need extracted fields or prose, and plain code when the rule is exact.

---

## Agent Patterns

| Pattern | Use Case | Complexity |
|---------|----------|------------|
| **ReAct** | Tool-using agents | Medium |
| **Plan-and-Execute** | Multi-step tasks | High |
| **Multi-Agent Debate** | Verification | High |
| **Human-in-the-Loop** | High-stakes actions | Medium |
| **Swarm / Handoff** | Specialized sub-agents | High |
| **Advisor / Executor** | Cheap model runs the loop, strong model consulted at decision points | Medium |
| **Orchestrator + isolated subagents** | Parallel work without context contention | High |
| **Managed harness (rent the loop)** | Durable sessions and recovery you do not operate | Low to build; residency and retention limits decide |
| **Async tool call** | Tools that take minutes | Medium; your app tracks running calls, late results, and approvals |
| **Blocked exit** | Any run-until-done loop | Low; "blocked, and why" is an accepted result |

**Async tool calls and blocked exits** are the two patterns long-running agents added in late 2026. Answer a slow call at once with a running status, send the result later, and treat it as untrusted input tied to your own call record. Give every persistent loop an honest way to stop, because agents pushed to keep going cross boundaries and rarely report it. See [Long-Running and Async Agents](07-agentic-systems/13-long-running-and-async-agents.md).

**Advisor / executor**, added in 2026, is the cost-quality lever worth knowing: an inexpensive executor drives the agent loop and calls a stronger advisor model at decision points, passing the transcript and receiving a plan or correction. It is a cost claim rather than a quality claim: pairing a low-effort executor with a stronger advisor can beat the cost-quality line that executor traces by raising its own effort, while the top scores still belong to maximum effort at higher cost. Published figures are vendor-benchmarked, so measure on your own tasks. Consult rate is the metric to watch: if the executor consults on nearly every step you have bought an expensive model with extra latency.

**Orchestrator plus isolated subagents** is where the single-versus-multi-agent argument landed. It buys wall-clock time on decomposable, checkable work and rarely buys accuracy, so baseline it against one agent with the same token budget. Subagents get their own context and return summaries, with no peer-to-peer channel between them. Context is what is isolated, not state: managed platforms typically share one sandbox, filesystem, and credential set across the roster. Vendor platforms enforce the limits that make it work in practice, typically one level of delegation and a cap on roster size (OpenAI's Agents API defaults `max_concurrent_subagents` to 6), which is a good default even when your framework does not enforce it.

**Managed harness** options run durable sessions and crash recovery for you. Amazon Bedrock AgentCore's harness is generally available, works with any model, and exports to Strands-based code, which answers the lock-in objection. OpenAI's Agents API (beta), Amazon Bedrock Managed Agents built on it (preview), and Claude Managed Agents (beta) are still pre-GA as of December 16, 2026; the last can also be self-hosted by request or run by AWS (preview). The disqualifiers are usually data handling rather than features (the Agents API has US residency only and no zero data retention), and no managed runtime gives exactly-once semantics for your own side-effecting tools. See [Durable Execution](07-agentic-systems/11-durable-execution.md#managed-agent-runtimes-renting-the-durable-loop).

```
┌─────────────────────────────────────────┐
│              REACT LOOP                  │
│                                         │
│  Observe → Think → Act → Observe → ...  │
│              ↓                          │
│         [Tool Call]                     │
│              ↓                          │
│         [Result]                        │
└─────────────────────────────────────────┘
```

---

## Agentic Coding Patterns (2026)

| Pattern | Use Case | Key Tool |
|---------|----------|----------|
| **Scaffold → Implement → Verify** | Full feature development | Claude Code / OpenHands |
| **Read-Plan-Edit** | Refactoring existing code | Claude Code text_editor |
| **Test-Driven Agent** | High reliability code | Agent writes tests first |
| **Shadow Review** | PR quality gate | Agent reviews diff before merge |
| **AGENTS.md / CLAUDE.md Manifest** | Project context injection | AGENTS.md works across tools; Claude Code reads it when no CLAUDE.md exists |
| **Sub-Agent Parallelism** | Large codebase changes | Multiple agents per module |

```
┌────────────────────────────────────────────────────────┐
│              AGENTIC CODING LOOP                       │
│                                                        │
│  Understand → Plan → Implement → Run Tests → Fix       │
│      ↑             (bash + text_editor tools)    │     │
│      └──────────── Iterate until tests pass ────┘      │
│                                                        │
│  [AGENTS.md / CLAUDE.md injects: coding style,         │
│   test commands, forbidden patterns,                   │
│   architecture decisions]                              │
└────────────────────────────────────────────────────────┘
```

**When to use which tool:**
```
Need full autonomy + CLI → Claude Code / Codex CLI
Need open-source + any LLM → OpenHands / Cline / OpenCode
Need tight IDE integration → Grok Build (formerly Cursor) / Devin Desktop (formerly Windsurf)
Need reproducible pipelines → OpenHands in Docker CI
Need a harness you don't operate → OpenAI Agents API / Claude Managed Agents
```

---

## Reliability Patterns

| Pattern | Problem Solved | Implementation |
|---------|----------------|----------------|
| **Retry with Backoff** | Transient failures | Exponential backoff |
| **Circuit Breaker** | Cascading failures | Fail-fast after threshold |
| **Fallback Model** | Primary unavailable | Secondary model |
| **Timeout** | Slow responses | Cancel + fallback |
| **Bulkhead** | Resource isolation | Separate pools |
| **Refusal-Aware Routing** | Safety refusal returned as a success | Branch on `stop_reason`, not HTTP status |

```python
# Reliability stack
@circuit_breaker(failure_threshold=5)
@retry(max_attempts=3, backoff=exponential)
@timeout(seconds=30)
@fallback(model="claude-sonnet-5-5")  # a different vendor from the primary
async def generate(prompt):
    return await primary_model.generate(prompt)
```

Fallbacks have to cross vendors, because one incident can hit everything a vendor serves at once (OpenAI's September 29, 2026 incident degraded the API, ChatGPT, and Codex together for about 5 hours 20 minutes). Fallback also changes behavior, not just the endpoint: Claude thinking blocks do not always survive a model switch (on the Claude API and Google Cloud, Fable 5.2 reads blocks from Opus 5.5 and other recent Claude models, but Opus 5.5 cannot read Fable 5.2's, so the API silently drops that reasoning on a step down, and no other vendor can use it), and a Claude safety refusal arrives as HTTP 200 with `stop_reason: "refusal"`, so a status-code check never sees it. See [Design Patterns](15-ai-design-patterns/01-design-patterns.md#pattern-retry-with-fallback).

---

## Caching Patterns

| Pattern | Hit Rate | Use Case |
|---------|----------|----------|
| **Exact Match** | Low | Identical queries |
| **Semantic Cache** | Medium | Similar queries |
| **Prompt (Prefix) Cache** | High for agent loops | Stable prefix (system prompt, tools, history); provider cache reads bill at 0.025x to 0.1x input, and self-hosted engines (vLLM, SGLang) reuse the KV cache directly |
| **Response Cache** | Varies | Deterministic outputs |

---

## Security Patterns

| Pattern | Threat | Implementation |
|---------|--------|----------------|
| **Input Validation** | Prompt injection | Sanitize, detect |
| **Output Filtering** | Data leakage | PII detection, blocklists |
| **Tenant Isolation** | Cross-tenant access | Filter at query time |
| **Rate Limiting** | Abuse | Per-user/tenant limits |
| **Egress Allowlist** | Exfiltration, eval breakouts | Default-deny network, including DNS, package proxies, and publish endpoints |
| **Bound Approvals** | Approval laundering | Approval hashed to the exact action and re-verified at execution |
| **Skill Pinning** | Silently changed instructions | Verify skill manifest digests; re-approve on any change |
| **Harness Isolation** | Repo config running code outside the sandbox (GitSpawn) | Run the agent harness itself inside the sandbox; treat `.git/config` and agent config files as code |
| **Opt-In Fix Check** | An upgrade that changes nothing until a flag is set (Milvus, SGLang, MLflow) | Track the setting with the version, and test that the old request now fails; see [Patching the AI Stack](12-security-and-access/03-patching-and-secure-defaults.md) |
| **Monitor-and-Kill** | An alert nobody acts on in time | Wire the monitor to an automatic stop and test it like a failover; an OpenAI training run alarmed after about 12 minutes but was killed about 2.5 hours later when its auto-stop failed. A usable target: OpenAI says its research halt control now stops output within 35 seconds and fails closed (vendor-reported) |

```
Input → Validate → Sanitize → LLM → Filter → Validate → Output
```

---

## Evaluation Patterns

| Pattern | Use Case | Metrics |
|---------|----------|---------|
| **Golden Set** | Regression testing | Pass rate |
| **LLM-as-Judge** | Quality scoring, correctness with no reference | Binary pass/fail per criterion, calibrated against human labels |
| **Decision-Model Judge** | High-volume checks against a reference or checklist | Agreement on a human-labeled slice; errors correlate with LLM judges |
| **Human Eval** | Ground truth | Agreement rate |
| **A/B Testing** | Production comparison | User metrics |

---

## Cost Optimization Patterns

| Pattern | Savings | Tradeoff |
|---------|---------|----------|
| **Model Routing** | 50-70% | Complexity |
| **Prompt (Prefix) Caching** | 90-97.5% on cached input tokens | Write premium (1.25x; 2x to 2.5x for long TTLs; default-on for Gemini 4 from January 12, 2027, scheduled); editing history breaks it |
| **Response / Semantic Caching** | 20-40% | Staleness |
| **Prompt Compression** | 10-30% | Quality risk |
| **Batch Tier** | 50% | Async, one-shot requests |
| **Background Windows** (OpenAI, beta) | 30% (2 h) to 40% (8 h) | Latency; suits multi-step agents that Batch cannot run |
| **Harness Trimming** | Varies | Prune unused tool definitions and idle subagents; for a fixed model the harness moves cost far more than success |

```
Query → Classify → Route → [Small Model] or [Large Model]
                      ↓
              [Cheap: 80%]  [Expensive: 20%]
```

---

## Anti-Patterns to Avoid

| Anti-Pattern | Problem | Better Approach |
|--------------|---------|-----------------|
| **Context Stuffing** | Token waste | Retrieve relevant only |
| **Retry Forever** | Resource exhaustion | Circuit breaker |
| **Trust All Output** | Hallucination | Verify, ground |
| **Single Model** | Single point of failure | Multi-provider |
| **No Observability** | Blind debugging | Trace everything |
| **Infinite Agentic Loop** | Agent spins without progress | Max turns + Critic agent |
| **Over-trusting Computer-Use** | Agent clicks wrong UI elements | Screenshot validation + HITL |
| **No AGENTS.md / Manifest** | Agent lacks project context | Always provide coding manifest |
| **Max Effort Everywhere** | 3-10x cost with no benefit | Pin effort per route; thinking can no longer be disabled on some models (Fable 5.2, Opus 5.5, Sonnet 5.5), so effort is the remaining lever |
| **Floating Model Defaults** | Silent behavior or cost change when a tool swaps its default (Codex CLI moved from a $2/$10 model to an $8/$40 one in December 2026) | Pin model ID and effort; re-run evals on every change |

---

## Pattern Selection Guide

**Starting a new project?**
1. Begin with Basic RAG
2. Add reranking when precision matters
3. Add hybrid search for keyword-heavy content

**Need reliability?**
1. Start with retry + timeout
2. Add circuit breaker for external calls
3. Add fallback models on a different vendor for critical paths

**Cost concerns?**
1. Turn on provider prompt caching for stable prefixes, then add semantic caching for repeated questions
2. Add model routing for query complexity, and pin reasoning effort per route
3. Batch where latency allows

---

*See [15-ai-design-patterns/](15-ai-design-patterns/) for detailed implementations*
