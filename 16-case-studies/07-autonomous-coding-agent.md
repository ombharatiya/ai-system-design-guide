# Case Study: Autonomous Coding Agent

## The Problem

A developer tools company wants to build an **AI coding assistant** that can autonomously complete multi-file tasks: "Add authentication to this Express API" or "Refactor this module to use dependency injection."

**Constraints given in the interview:**
- Must work on codebases with 1,000+ files
- Cannot break existing functionality (tests must pass)
- Human must approve changes before commit
- Budget: under $0.50 per task completion

---

## The Interview Question

> "Design a coding agent that can take a task like 'Add rate limiting to all API endpoints' and produce a working, tested pull request."

---

## Solution Architecture

```mermaid
flowchart LR
    subgraph Planning["Planning Phase"]
        TASK[User Task] --> PLANNER[Planner Agent<br/>Claude Opus 5.5]
        PLANNER --> PLAN[Task Plan]
    end

    subgraph Execution["Execution Loop"]
        PLAN --> CODER[Coder Agent<br/>GPT-6.2 Sol]
        CODER --> SANDBOX[E2B Sandbox]
        SANDBOX --> TESTS{Tests Pass?}
        TESTS -->|No| DEBUGGER[Debugger Agent]
        DEBUGGER --> CODER
        TESTS -->|Yes| DIFF[Generate Diff]
    end

    subgraph Review["Human Review"]
        DIFF --> HITL[Human Approval]
        HITL -->|Approved| PR[Create PR]
        HITL -->|Rejected| FEEDBACK[Feedback]
        FEEDBACK --> CODER
    end
```

---

## Key Design Decisions

### 1. Why Separate Planner and Coder Agents?

**Answer:** The planning task requires **reasoning about the entire codebase** (which files to touch, what dependencies exist). The coding task requires **precise syntax generation**. By separating them, we run the planner on Claude Opus 5.5 at `high` effort and the coder on GPT-6.2 Sol at `medium`. Effort is the dial on both, and neither lets you turn reasoning off (Opus 5.5 rejects disabled thinking, and GPT-6.2 has no `none` setting). Set it explicitly, because Opus 5.5 defaults to `medium`. The plan crosses between vendors as plain text, so no reasoning state is lost in the handoff. Separation also lets us checkpoint after planning for human review of the approach before execution.

### 2. Why E2B Sandbox Instead of Local Execution?

**Answer:** Security. The agent generates and runs code. Running it locally exposes the host system. E2B gives each session its own isolated Linux VM. Create a new one per task and kill it afterward, because [a paused sandbox keeps its files and memory](https://docs.e2b.dev/sandbox/persistence). If the agent generates `rm -rf /`, it only destroys the sandbox. The industry has converged on the same split: the vendor runs orchestration and models, the customer's sandbox runs tools and holds credentials (Claude Code self-hosted runners, self-hosted machines in Grok Build, formerly Cursor, and OpenAI's Agents API, which can attach sandboxes from providers including E2B). The sandbox has to cover the harness too, not just the model's tool calls; see [Containment](#containment-lessons-from-2026-incidents).

### 3. Which Model, and Why Cost per Task Beats Price per Token

**Answer:** GPT-6.2 Sol ($2 / $10) for the coder, Claude Opus 5.5 ($4 / $20) for planning and for debugging loops that stall. Cite benchmark numbers with their version, harness, and effort level, because all three move the result. From the tbench.ai Terminal-Bench 4.1 leaderboard (read December 16, 2026; 330 trials each, 95% half-width 2 to 3 points):

| Model (max effort) | Score | Cost of the full run | Cost per trial (derived) |
|---|---|---|---|
| GPT-6.3 Astra (Codex) | 68.18% | $1,653 | $5.01 |
| Claude Opus 5.5 (Claude Code) | 65.76% | $4,719 | $14.30 |
| Claude Sonnet 5.5 | 63.94% | $7,334 | $22.22 |
| GPT-6.2 Sol | 61.52% | $349 | $1.06 |
| GPT-6.1 Terra | 53.33% | $874 | $2.65 |
| Muse Ember 1.1 | 47.27% | $34 | $0.10 |

Two lessons. First, **list price does not predict cost per task**. Sonnet 5.5 and GPT-6.2 Sol have the same $2 / $10 rate card, and Sonnet's run cost 21x as much; Terra is half Sol's list price and cost 2.5x as much per run. The main variable is how many tokens each model and harness spends to finish. Second, these are max-effort runs on long tasks, so they rank candidates but do not price your workload: run the shortlist at the effort you will ship, on tasks from your own repository. If policy keeps you on the Claude stack, Opus 5.5 is the better coder than Sonnet 5.5 at max effort on both columns. Muse Ember 1.1 ($0.07 / $0.35, December 8, 2026) is worth a trial for easy tasks; check its rate limits and data terms first.

The harness matters less for pass rate than teams assume, and more for cost. A December 2026 study (arXiv 2612.05657) ran fixed models in Claude Code, Codex, and Pi: success varied by 1.8 points (one standard deviation) and cost by about 1.5x, much of it re-sent system prompt and unused tool definitions.

Paid speed tiers are a separate axis, and mostly the wrong one for this agent. Opus 5.5 fast mode ($8 / $40) and OpenAI's Ultrafast tier (GPT-6.2 Sol at $6 / $30, 3x standard, through February 28, 2027, then 6x; US processing only) buy wall-clock time for a developer watching an interactive session. An unattended agent with a $0.50 budget cannot absorb a 2x to 6x multiplier, so spend on parallelism across tasks instead of speed within one.

The useful axis for an unattended backlog runs the other way. OpenAI's background completion windows (public beta) take 30% off for a 2-hour window and 40% off for 8 hours, and unlike Batch they allow tool calls between requests. The window is a target for each response, so a 25-call task can take days in the worst case, and a 30-minute cache entry can expire between calls. Measure the hit rate before counting the discount.

---

## The Codebase Understanding Problem

The agent cannot fit 1,000 files into context. We solve this with **Tiered Retrieval**:

```mermaid
flowchart TB
    QUERY[Agent Query:<br/>'Where is rate limiting configured?']
    
    subgraph L1["Tier 1: Semantic Search"]
        QUERY --> VECTOR[(Vector Index<br/>File Summaries)]
        VECTOR --> TOP10[Top 10 Files]
    end
    
    subgraph L2["Tier 2: Symbol Graph"]
        TOP10 --> SYMBOLS[(Symbol Graph<br/>Functions/Classes)]
        SYMBOLS --> RELEVANT[Relevant Symbols]
    end
    
    subgraph L3["Tier 3: Full Content"]
        RELEVANT --> CONTEXT[Load Full File Content]
        CONTEXT --> AGENT[Agent Context Window]
    end
```

**Implementation:**
1. **Index file summaries** (generated by a smaller model during onboarding) with a code-tuned embedding model such as voyage-code-4 ($0.12 per 1M tokens)
2. **Build a symbol graph** using tree-sitter for AST parsing
3. **Retrieve in stages**: summaries → symbols → full content

Build a fair keyword baseline before paying for the vector tier. A November 2026 study (arXiv 2611.20455) found that much of dense retrieval's lead over BM25 on code came from how the comparison was set up, and that expanding the query with LLM-written identifiers let BM25 match dense retrieval in every Python pool it tested. Fuse both, and add likely identifiers to the query.

---

## The Self-Correction Loop

Agents fail. The key to reliability is **structured self-correction**:

```python
async def execute_with_retry(task: str, max_attempts: int = 3):
    for attempt in range(max_attempts):
        # Generate code
        code_changes = await coder_agent.generate(task)
        
        # Apply to sandbox
        sandbox.apply_changes(code_changes)
        
        # Run tests
        test_result = await sandbox.run_tests()
        
        if test_result.passed:
            return code_changes
        
        # Feed failure back to agent
        task = f"""
        Previous attempt failed. Error:
        {test_result.error}
        
        Original task: {task}
        
        Fix the issue.
        """
    
    raise MaxRetriesExceeded()
```

When the suite takes minutes, do not hold the model idle. Return the test run as an async tool call, let the agent keep working on independent files, and deliver the result when it lands; see [Long-Running and Async Agents](../07-agentic-systems/13-long-running-and-async-agents.md).

---

## Cost Breakdown

Coding agents are **input-dominated**: every call resends a growing context. Anthropic's Claude Code telemetry (vendor-reported, September 24, 2026) put the input-to-output token ratio at 324:1, up from 189:1 earlier in the year. The output price barely matters; the **cached-input price and the cache hit rate set the bill**.

Assumptions per task: 25 model calls (planning, coding, 1.5 test-fix cycles); ~30K tokens of context per call on average, kept small by tiered retrieval, so ~750K input tokens; ~6K output tokens including thinking. Input that misses the cache is billed as a cache write, since the next call reads it back. The table prices all 25 calls on one model; running the few planning calls on Opus 5.5 adds a few cents per task.

| Line item | GPT-6.2 Sol, 90% cache hits | GPT-6.2 Sol, 50% cache hits | Opus 5.5, 90% cache hits |
|-----------|-----------------------------|-----------------------------|--------------------------|
| Cache reads ($0.10/1M Sol, $0.20/1M Opus) | 675K → $0.07 | 375K → $0.04 | 675K → $0.14 |
| Cache writes, shortest TTL ($2.50/1M Sol, $5/1M Opus) | 75K → $0.19 | 375K → $0.94 | 75K → $0.38 |
| Output ($10/1M Sol, $20/1M Opus) | 6K → $0.06 | 6K → $0.06 | 6K → $0.12 |
| Embeddings for file retrieval | $0.01 | $0.01 | $0.01 |
| **Total per task** | **~$0.33** | **~$1.05** | **~$0.64** |

Same agent, same model: a drop from 90% to 50% cache hits takes the task from under the $0.50 budget to more than twice it. Sandbox compute is billed separately by the sandbox provider.

Two things this table cannot show. **Token counts differ by model**: Sonnet 5.5 has Sol's rate card for input, output, cache reads, and short cache writes, so the same 750K tokens cost the same $0.33, yet Artificial Analysis measured $10.02 per index task for Sonnet 5.5 against $1.01 for GPT-6.2 Sol, both at max effort (v5.0.2). Measure tokens per solved task, not price per token. **Time to live differs by vendor**: OpenAI's short cache entry lasts 30 minutes and survives a test run that would expire Anthropic's 5-minute entry. Longer entries cost 2.5x input for 12 hours at OpenAI and 2x for 1 hour at Anthropic.

Pin the model in the harness. Codex made GPT-6.3 Astra its default for new chats on eligible accounts in 0.178.0 (December 15, 2026). At $8 / $40, with $0.40 cache reads and $10 cache writes, the same 90%-hit task costs about $1.27, more than twice this budget, with no change to your code.

What breaks the cache: anything that changes the prefix (a timestamp in the system prompt, reordered tool definitions, editing earlier turns instead of appending), switching models mid-session (caches are per model), and gaps longer than the cache TTL. If test runs outlast the TTL (30 minutes on Sol, 5 minutes on Claude), pay for the longer cache write ($5/1M for 12 hours on Sol, $8/1M for 1 hour on Opus 5.5) or the cache expires between calls. What protects it: a frozen system prompt and tool list first, append-only history, and fewer static tokens. Cursor, now Grok Build, cut user token costs 7% (vendor-reported, September 23, 2026) by trimming about two thirds of its system prompt, loading rarely needed built-in tools on demand, and adding explicit cache breakpoints.

Append-only is now a correctness rule too. On GPT-6.2 and later, changing an earlier item (trimming old tool output in place, for example) makes the API drop the reasoning items that depended on it, and top-level `instructions` bill at the uncached rate even on a cache hit, so put the coder's stable rules in a first `developer` message. On Claude, thinking blocks are bound to the conversation that produced them: Opus 5.5 can return a 400 after a rewrite for accounts created on or after August 31, 2026, and Fable 5.2 does so for every account.

---

## Containment: Lessons from 2026 Incidents

"Sandbox all generated code" is necessary but no longer sufficient. Each incident below slipped past a control that teams relied on: a sandbox, an approval step or a pinned version:

| Incident | What happened | Control it implies |
|----------|---------------|--------------------|
| GitSpawn (Manifold Security, September 2, 2026) | A repository's own `.git/config` (mainly `core.fsmonitor`) made seven CLI coding agents run attacker commands as the user, outside the sandbox, during background git calls. It needs the `.git` directory to arrive intact (archive, shared drive, sync folder); a normal clone does not carry it | Sandbox the harness, not just the model's tool calls; run agent-initiated git with `git -c core.fsmonitor=false` |
| Claude Code auto mode bypass (Embrace The Red, August 26, 2026) | A crafted server response led Claude Code (Opus 5, auto mode) to download and run attacker code in 3 to 4 of 5 runs, past the permission classifier | Treat approval classifiers as a convenience. Anthropic's position, as quoted by the researcher: "the real boundary is OS isolation and network egress control" |
| Plugin4Shell (AIR Security, September 17, 2026) | Branches named after a commit SHA made SHA-pinned agent plugins resolve to attacker code | After checkout, verify that the working tree is the pinned commit, not just that you asked for it; review plugins as part of the trust boundary |
| Trace-store breach at Cursor (root cause published November 13, 2026) | An access key exposed by an inference vendor let an attacker copy stored agent traces. Unredacted credentials in a few of them opened internal systems, then the extension marketplace cache, where malicious copies of the Claude Code extension sat for about 11 hours | Treat agent traces as a credential store: redact before writing, and scope vendor keys by network |
| PixelLeak (Glow Security, September 29, 2026) | Agents told to attach screenshots to private PRs created public repos, 93% of them in personal accounts, and published 13,000+ internal images across 900+ repos | Put destinations in the action policy: block new public repos, pushes to personal accounts, gists and visibility changes |

Version floors help but do not close the class. As of December 16, 2026, run Claude Code 2.1.345 (`stable`) or 2.1.348, goose 1.61.1 or later, and OpenCode 2.2.6 or later. Git metadata keeps reappearing as executable input: the MCP project's own `mcp-server-git` had five critical flaws of the GitSpawn type before 2026.12.5, and its `--repository` flag is not a sandbox. Set minimum versions in fleet policy, keep the configuration-level mitigations anyway, and see [Patching the AI Stack](../12-security-and-access/03-patching-and-secure-defaults.md) for the full floor list.

Human approval does not close these gaps on its own. A September 2026 paper (arXiv 2609.38983) shows that the action a human approves in a coding-agent harness is not always the action that runs, and that signing approvals closes only some of the gap. For this design, the approval gate records the hash of the exact diff the reviewer saw, and the commit step refuses to push anything else. Automatic approval needs the same care. In a November 2026 preprint (arXiv 2611.39420), the permission checkers in Claude Code, Codex, and Qwen Code wrongly approved 54% to 93% of out-of-scope actions, and stronger models did not consistently help. Writing explicit rules into the task did: misses on actions that broke an unstated rule fell from 67% to 92% down to 8% to 26%. So our planner emits allowed paths, hosts, and commands as part of the plan the human approves.

---

## Interview Follow-Up Questions

**Q: How do you handle tasks that require changes across 20+ files?**

A: We break them into sub-tasks during planning. The planner outputs a DAG of changes with dependencies. The executor processes them in topological order, running tests incrementally. If step 5 breaks, we only re-run steps 5+ not the whole task. Shipping products use the same shape. Cursor Projects (beta, September 10, 2026) has a coordinator agent that plans and delegates to parallel subagents, and GitHub Copilot's dynamic workflows (public preview, October 1, 2026) are code-defined stages that pass structured results and pause at checkpoints for human review, in contrast to Copilot's `/fleet`, where the model decides how to delegate. When the dependencies are known up front, prefer the code-defined version: it is testable and resumable.

**Q: What if the agent gets stuck in an infinite retry loop?**

A: Three safeguards: (1) Max attempt limit (3). (2) If the same test fails with the same error twice, escalate to human. (3) Total budget per task ($0.50) triggers termination. Managed runtimes now enforce the third natively: Claude Managed Agents session budgets (since August 7, 2026) stop a session with `budget_reached`.

**Q: How do you prevent the agent from introducing security vulnerabilities?**

A: We run a static analysis tool (Semgrep) in the sandbox as part of the test suite. Security rule violations are treated as test failures and fed back to the agent for correction.

**Q: The agent passed tests and a human approved the diff, yet internal data ended up public. How?**

A: The leak was never in the diff. In PixelLeak (September 2026), agents asked to attach visual proof to private pull requests had no command-line path to GitHub's PR image hosting, so they created public repositories and uploaded screenshots there, including billing records and unreleased features. No attacker was involved; the agent met its goal through a side channel. Tests and code review check the change, not the side effects of producing it. Controls: an action policy on destinations (deny repo creation, visibility changes, gists and pushes outside the organization), audits of personal and departed-employee accounts, and review of shared skills and instruction files, since one shared screenshot tool turned up in about a third of affected organizations.

---

## Key Takeaways for Interviews

1. **Separate planning from execution** for checkpointing and cost control
2. **Sandbox all generated code** for security (E2B, Docker, etc.), and sandbox the harness's own commands too
3. **Tiered retrieval solves large codebase scale**: summaries → symbols → content
4. **Self-correction loops need hard limits**: attempts, tokens, time
5. **Price agents by cache hit rate**: input dominates, and a cache regression can more than triple cost per task
6. **Constrain destinations, not just commands**: where the agent can push, publish and upload belongs in its action policy

---

*Related chapters: [Tool Use and MCP](../07-agentic-systems/03-tool-use-and-mcp.md), [Error Handling](../07-agentic-systems/07-error-handling-and-recovery.md), [Agentic Security and Sandboxing](../07-agentic-systems/09-agentic-security-and-sandboxing.md), [FinOps and Token Economics](../11-infrastructure-and-mlops/04-finops-and-token-economics.md)*
