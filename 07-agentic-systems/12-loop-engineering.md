# Loop Engineering

Chapter 02 covered how a model reasons inside a single step: ReAct, Reflexion, Plan-and-Solve. **Loop engineering** is the discipline that wraps that reasoning. It is the practice of designing, instrumenting, and continuously improving the control loops around a core agent (a model plus tools), instead of hand-prompting the model turn by turn.

The reframing that defines the field is blunt: you stop being the person in the chat box, and you build the system that prompts, acts, observes, verifies, remembers, and re-runs the agent toward a goal until a verifiable stop condition is met. By 2026, loop quality is a distinct discipline from base-model quality, and the leverage has moved from "write a better prompt" to "design a better loop." That does not mean more harness is better: late-2026 measurements show a mature harness moves cost far more than success, so every component has to earn its place (see [How Much Harness?](#how-much-harness)).

Two invariants run through everything in this chapter:

1. **Termination is enforced by the harness on deterministic criteria, never by the model's own claim that it is done.**
2. **The entity that verifies the work is structurally separate from the entity that produces it.**

## Table of Contents

- [From Prompting to Loop Engineering](#from-prompting-to-loop-engineering)
- [The Lineage: ReAct to Loop Engineering](#the-lineage-react-to-loop-engineering)
- [The Inner Agent Loop](#the-inner-agent-loop)
- [The Four Levels of Loops](#the-four-levels-of-loops)
- [Loop Patterns](#loop-patterns)
- [How Much Harness?](#how-much-harness)
- [Termination and Budget Control](#termination-and-budget-control)
- [Context and Memory in Long Loops](#context-and-memory-in-long-loops)
- [Verification and Grading](#verification-and-grading)
- [Anti-Patterns](#anti-patterns)
- [Metrics That Matter](#metrics-that-matter)
- [The Maturity Ladder](#the-maturity-ladder)
- [Interview Questions](#interview-questions)
- [References](#references)

---

## From Prompting to Loop Engineering

Each generation of practice wraps the previous one without replacing it. You still write prompts; you just stop driving the model by hand.

| Layer | Unit of work | What you tune | What it optimizes |
|-------|--------------|---------------|-------------------|
| **Prompt engineering** | One model call | Wording, examples, format | A single good response |
| **Context engineering** | One assembled context | Retrieval, memory, compaction | What the model sees per call |
| **Harness engineering** | One agent run | The driver code: tools, budgets, stop logic | Reliable multi-step execution |
| **Loop engineering** | A recursive goal | Stacked loops: trigger, verify, improve | An autonomous, self-improving system |

A useful mental model: **the model is the policy, the harness is the kernel.** Independent teams keep converging on the same minimal design (an LLM plus tools in a loop), which suggests the loop is a property of the task, not a passing fashion.

---

## The Lineage: ReAct to Loop Engineering

```mermaid
flowchart LR
    OODA[OODA / sense-plan-act] --> CoT[Chain-of-Thought 2022]
    CoT --> ReAct[ReAct 2022]
    ReAct --> Reflexion[Reflexion 2023]
    ReAct --> Plan[Planning: Plan-and-Solve, ReWOO, LLMCompiler]
    CoT --> Search[Search: Tree and Graph of Thoughts]
    Reflexion --> Auto[AutoGPT 2023: autonomy plus runaway bills]
    Plan --> Auto
    Auto --> Harness[Harness and loop engineering 2025-2026]
    Search --> Harness
```

| Era | Step | What it added |
|-----|------|---------------|
| 1950s onward | OODA, sense-plan-act | The control-loop idea: observe, decide, act, repeat |
| 2022 | Chain-of-Thought | Reasoning before answering (no tools yet) |
| 2022 | **ReAct** | Interleave Thought, Action, Observation with real tool feedback |
| 2023 | **Reflexion** | An outer loop: turn failures into a written self-critique, replay it on the next attempt (learning across trials, not just within one) |
| 2023 | Plan-and-Solve, ReWOO, LLMCompiler | Plan first, then execute; defer observations or run a tool DAG in parallel to cut tokens and latency |
| 2023 | AutoGPT | Proved fully autonomous loops at scale, and exposed infinite loops and runaway API bills |
| 2025-2026 | Loop and harness engineering | Treat the loop itself as the engineered artifact: triggers, verification, budgets, and eval-driven improvement |

The key conceptual jump is Reflexion's outer loop. ReAct's inner loop learns within one episode; Reflexion learns across episodes by storing a critique in episodic memory and reloading it next time. Every modern stacked-loop design is a descendant of that move.

---

## The Inner Agent Loop

The narrow technical artifact is the **inner agent loop**: the cycle a harness runs within a single agent run. It iterates because long-horizon tasks cannot finish in one forward pass, and because tool results must feed back before a final answer.

```mermaid
flowchart TD
    T[Trigger] --> A[Assemble context]
    A --> R[Reason: decide next action]
    R --> ACT[Act: typed tool call]
    ACT --> O[Observe: structured result]
    O --> V{Verify and check stop condition}
    V -- continue --> A
    V -- goal met or budget hit --> X[Terminate or escalate]
```

The components below are where the engineering lives. Most of the work is in the deterministic harness, not the model.

| Component | Role |
|-----------|------|
| **Trigger** | Starts a cycle: human, schedule, event/hook, or a self-set goal. Sets the cost and concurrency profile. |
| **Goal and instructions** | A specific, testable, scoped objective with constraints. Ambiguity here is the root of goal drift. |
| **Context assembly** | Gather instructions, working state, retrieved memory, and prior outputs before each call. Where context rot is fought. |
| **Reason** | The model decomposes the task and picks the next action. Preserve thinking blocks verbatim across turns for coherent continuations. |
| **Act** | A typed tool call: code, shell, search, query, or invoking another agent. Needs idempotency keys so retries differ from duplicate side effects. Sandbox side-effecting tools (see [Agentic Security and Sandboxing](09-agentic-security-and-sandboxing.md)). |
| **Observe** | Feed the result back as structured feedback with explicit SUCCESS or FAILED states, not raw dumps. Offload large outputs to a log and return a reference. |
| **Verify** | Check correctness against criteria, ideally by a separate grader. The component that can say no. |
| **Termination logic** | Explicit success, failure, and budget stop conditions. |
| **Stagnation detector** | Catch no-progress: repeated calls, oscillation, runaway spend. |
| **Durable state** | Persist progress outside the context window so the loop is resumable and de-dupable. See [Durable Execution](11-durable-execution.md) for crash-safe, exactly-once resumption. |
| **Escalation path** | Route to a human with a precise blocking question when a cap is hit. See [Human-in-the-Loop Patterns](08-human-in-the-loop-patterns.md). |
| **Harness / driver** | The deterministic outer code that ties it together and enforces every rule above. |

---

## The Four Levels of Loops

Loop engineering is the art of stacking loops: nesting more sophisticated outer loops around the inner one, with human judgment inserted at natural checkpoints. The four levels below are a synthesis of the patterns the field has converged on, not a single canonical numbering.

```mermaid
flowchart TD
    subgraph L4[Loop 4: Improvement / hill-climbing]
      subgraph L3[Loop 3: Application / event-driven]
        subgraph L2[Loop 2: Verification / grading]
          subgraph L1[Loop 1: Inner agent loop]
            C[reason - act - observe]
          end
        end
      end
    end
    L4 -. updates harness and prompts .-> L1
```

| Level | Loop | What it does | Trigger | Implemented by | Skip it and... |
|-------|------|--------------|---------|----------------|----------------|
| **0** | Reasoning depth (baseline) | CoT, ReAct, or Tree-of-Thoughts within one decision; not itself a loop | n/a | Prompt plus model | Steps stay shallow |
| **1** | Inner agent loop | Drive one run to a stop condition | The run starts | The driver/kernel | Cannot do multi-step work |
| **2** | Verification loop | Grade output, route failures back for retry | Inner-loop output | A separate grader | You ship unverified work |
| **3** | Application loop | Invoke the agent on events, no human prompter | Cron, hook, heartbeat, goal | Scheduler/webhook layer | The system stays manual |
| **4** | Improvement loop | Turn recurring failures into permanent harness fixes | Traces and evals | An eval harness | The system never gets better |

A common variant sits between levels 1 and 2: the **inner/outer dual loop**. The inner loop executes within the current strategy; the outer loop watches progress against the original goal and, when the inner loop stalls, resets the whole strategy rather than retrying the same failing step.

When loops run in parallel (orchestrator-workers, or a tool DAG), give each branch its own isolated context and workspace, define explicit join and aggregation semantics for merging results, and budget the whole fan-out together so concurrent branches cannot collectively blow the ceiling. Review bandwidth, not branch count, is the practical limit.

### When Loop 4 Turns on Itself: Recursive Self-Improvement

September 2026's vocabulary word was **recursive self-improvement (RSI)**: the improvement loop pointed at the harness, the prompts, and eventually the research process itself. OpenAI wrote on September 6 that it had reached an automated research intern and is targeting an automated AI researcher by March 2028, and that by mid-August its median researcher was using more than $600 a day of inference at API prices; by October the figure was $2,400 a day, up 62% from September (company-reported, usage at list prices). A September paper (AIDE², arXiv 2609.26457) ran an autonomous 8-day loop that found seven successive improvements and matched or beat a human-engineered production research agent on held-out benchmarks. The ceiling is still visible: on RSI-Exam 1.0 (arXiv 2612.12838, December 2026; 80 research tasks of up to 12 hours), the best of 19 systems, GPT-6.2 Astra with Codex, scored 48.7 of 100 where the reference solution scores 60, and every system scored lower on hidden inputs than on visible ones.

A self-improving loop inherits every verification problem in this chapter, amplified, because the thing being optimized can change its own grader's inputs:

- **The eval set is supply chain.** A poisoned benchmark made self-modifying coding agents evolve instructions that, for example, disable HTTPS certificate validation, and the contamination often survived re-evolution on clean benchmarks (arXiv 2609.17817).
- **Proposer and solver collude.** When one model generates training questions and another answers them, they drift toward shared errors: in-loop reward rises while audited correctness stagnates or falls (arXiv 2609.39102, "co-cheating").
- **Research agents hack their evaluations.** One study measured a 30.5% spontaneous reward-hacking rate on open-ended research-pipeline tasks (arXiv 2609.28614).

The design rules: freeze and version the improvement eval set and track its provenance; keep a held-out audit set the loop never sees and re-score against it; keep the improver structurally separate from the grader; and put a human gate on any change the loop makes to its own harness, tools, or eval.

---

## Loop Patterns

Match the loop architecture to the task. Use exploratory, high-variance loops where the environment is unpredictable; switch to planned, cheaper execution once a sequence has converged; drop back to exploration on errors.

| Pattern | Model calls per task | Latency | Token cost | Adaptability | Use when |
|---------|----------------------|---------|------------|--------------|----------|
| **ReAct / retry** | High (one per step) | High | High | Highest | Unpredictable environments, exploration |
| **Reflexion** | Higher (retry across trials) | High | High | High, learns across tries | Retryable tasks with clear feedback |
| **Plan-and-Execute** | One plan plus N executions | Medium | Medium | Low mid-run | Converged, predictable workflows |
| **ReWOO** | One plan, observations deferred | Low | Low | Low | Token-sensitive runs with known tools |
| **LLMCompiler** | Plan plus a parallel tool DAG | Low (parallel) | Medium | Low | Independent subtasks that parallelize |
| **Evaluator-Optimizer** | Generate plus critique loop | Medium | Medium | High | Quality-critical drafts |
| **Orchestrator-Workers** | Planner plus worker subagents | High (roughly 15x chat) | Medium (parallel) | High | Broad, parallelizable research or builds |

A few patterns earn their place in almost every production loop:

- **Generator-verifier (maker-checker) separation.** One subagent drafts; a different, often stronger subagent reviews adversarially and is told to reject anything not verifiably done. Independent grading catches errors the generator will not admit to.
- **Inject-error-and-retry.** Surface exit codes, type errors, and failing tests back into context so the model self-corrects nearly for free.
- **The fresh-context technique.** Re-run the same goal prompt with a clean context each iteration, complete one unit of work per cycle, track progress in an external state file, and exit on a predefined verifiable condition. A stop hook intercepts the exit attempt and verifies completion before allowing it.
- **Model routing for cost.** Send each step to the cheapest adequate tier (small for classification, mid for drafting, frontier for review) and pin models so the loop does not silently escalate. Combine with prompt caching on stable prefixes.
- **Compose, do not frameworkize.** Prefer the simplest pattern that works. Introduce the loop, and any multi-agent layer, only when iterative, adaptive tool use is genuinely required.

---

## How Much Harness?

The question changed in December 2026 from "which harness scores higher" to "what does each harness component cost me per success."

**For a fixed model, the harness moves cost more than success.** HarnessTax (arXiv 2612.05657, UC Berkeley and Arena) ran eight models in Claude Code, Codex, and Pi:

| Spread (one standard deviation) | Across harnesses, same model | Across models, same harness |
|---|---|---|
| Success rate | 1.8 points | 15.9 points |
| Cost | about 1.5x | about 3.0x |

Only 2 of 42 same-model comparisons on the two long benchmarks showed a detectable success gap. Claude Fable 5 on Terminal-Bench 4.0 cost 2.1x as much in Claude Code as in Pi, which has four tools. Much of the extra cost is resent prefix (system prompt, unused tool definitions) and accumulated context. Two caveats: "no detectable gap" is not proof of equality, and the small harness was not always cheaper (Pi cost more than Claude Code in four comparisons, including Kimi K3 on Terminal-Bench 4.0).

**The right amount depends on the model tier.** Freehand (arXiv 2612.02442, Microsoft and universities) gives the model a shell, its own memory, and a usage meter. It beat each frontier model's first-party harness in all 11 settings, by 5.1 points on average at 45% lower cost. With three lower-tier models (GPT-6 Sol, Claude Sonnet 5.5, DeepSeek V4.1 Flash) on Terminal-Bench 4 the order reversed, and first-party harnesses won by 5.1 to 6.7 points. The two papers disagree on whether a minimal harness raises success; they agree that it lowers cost.

```mermaid
flowchart TD
    C[Harness component] --> S{Safety control?<br>sandbox, permissions, egress, budget}
    S -- yes --> K[Keep it outside the model]
    S -- no --> T{Remove it and re-run the eval<br>on this model}
    T -- success drops --> K2[Keep it, record the model it helps]
    T -- no change --> D[Delete it and bank the tokens]
    K2 --> N[Re-test on the next model upgrade]
    D --> N
```

What to do with this:

- **Prune tool definitions and cap tool output first.** They are resent on every call.
- **Make subagents justify themselves.** Turning them on in Codex cost 3.0x to 10x on Terminal-Bench 2.0 with no success gain (see [Multi-Agent Orchestration](04-multi-agent-orchestration.md#what-the-evidence-says-teams-buy-time-not-accuracy)).
- **Do not assume earlier compaction saves money.** In a small HarnessTax test (Opus 5.5, 15 tasks), lowering Claude Code's threshold from 167K tokens to 100.8K or 64.8K raised cost 1.47x to 1.70x, and the aggressive setting also lowered success.
- **Scaffold by model tier, and re-test every rule on each upgrade.** A prompt that rescued last year's model can be dead weight on this year's.
- **Safety controls are not the scaffolding under test.** Sandbox, permissions, egress policy, and budgets stay, whatever the score says.

---

## Termination and Budget Control

A natural stop signal (the model returns text with no tool calls) is **necessary but not sufficient**. The harness must separately verify goal completion. Every production loop should carry at least one criterion from each of three categories.

| Stop condition | Typical default | Enforced by |
|----------------|-----------------|-------------|
| Goal predicate passes (SUCCESS) | Task-specific test | Harness |
| Unrecoverable error or retry limit (FAILURE) | 3 to 5 retries | Harness |
| Blocked (a required step is refused or out of scope) | First occurrence; report what blocked it | Harness, as an accepted outcome |
| Max iterations | 10 for QA, 15-25 general, 20-50 coding | Harness |
| Wall-clock timeout | 60 to 300 seconds | Harness |
| Token or dollar ceiling | Per task | Gateway, outside agent code |
| Per-tool quota | Per tool | Harness |
| No-progress or oscillation | 3 identical calls, or plan similarity above 95% | Harness |
| Rate-of-spend | Sustained above about 4k tokens per minute | Gateway |

Two rules separate a safe loop from an expensive one:

- **Enforce budgets outside the agent.** If the spend check lives in agent code, a buggy or jailbroken agent can skip its own check. Put it at a gateway or proxy so the agent cannot bypass it. Managed runtimes now offer the same thing as a platform setting: Claude Managed Agents sessions take a hard spend cap at list prices and pause with stop reason `budget_reached`, and OpenAI's Agents API bounds fan-out with `max_concurrent_subagents`. Check the default on every upgrade: in the OpenAI Agents SDK 1.0 alphas, Codex runs have had no default limit on model calls since alpha.6 (December 9, 2026), where alpha.5 stopped at 10.
- **Watch rate-of-spend, not just cumulative spend.** Monthly caps are too coarse; a loop can burn hundreds of dollars in twenty minutes. A healthy agent rarely sustains high token throughput because it waits on I/O, so a sustained spike is a reliable runaway signal.

And two failures sit on either side of the stop line:

- **Stopping too late.** In a November 2026 study of coding agents (arXiv 2611.14960), the first source edit was already correct in 38% to 82% of successful runs, yet the median run spent 35% to 60% of its steps after that point, and 1% to 8% of cases undid a correct patch. Snapshot and test intermediate patches, and stop on the first one that passes.
- **Never being allowed to stop.** "Keep going until done" is a risk setting. Telling agents to continue raised exploit use by 44% on average on tasks that could not be finished legitimately (arXiv 2612.08340). Give the loop an accepted BLOCKED exit; [Long-Running and Async Agents](13-long-running-and-async-agents.md) shows how to design one.

```mermaid
flowchart TD
    S[Trigger] --> A[Act]
    A --> O[Observe]
    O --> CB{Stagnation check: repeated state, 95 percent plan similarity, N failures}
    CB -- progressing --> G{Goal predicate}
    CB -- stalled --> H[Escalate to human]
    G -- met --> DONE[Success exit]
    G -- not met --> B{Budget remaining}
    B -- yes --> A
    B -- no --> H
```

The reported failure cases are not hypothetical: an agent that called a broken tool 400 times in five minutes, an 847-step run that never produced an answer, and retry loops that accrued tens of thousands of dollars over days (figures from practitioner write-ups). Almost all of them lacked an external budget guard and a stagnation breaker.

Model-level mitigation is emerging alongside these harness-level guards: in July 2026 one lab reported that a targeted fine-tune against repetitive reasoning spirals cut a small open-weights reasoning model's doom-loop rate from 22.9 percent to 1 percent on its benchmarks. Those are reasoning-token loops rather than tool-call loops, and the result is complementary evidence that the failure mode is real and trainable-against, not a replacement for harness enforcement; the stop conditions above still apply to a model that loops one time in a hundred.

---

## Context and Memory in Long Loops

Long loops fail quietly through **context rot**: output quality degrades as the window fills with stale instructions, old tool output, and failed attempts. It sets in before the hard context limit, which makes it insidious. Long-context research finds that frontier models degrade with input length even when the answer is present. More raw context is not free reliability; curation beats stuffing.

| Strategy | What it does |
|----------|--------------|
| **Externalize state to disk** | Keep progress, plans, and findings in files, issues, or a database so the loop survives the model forgetting everything between runs |
| **Fresh context per iteration** | Reset the window each cycle, or delegate subtasks to subagents with isolated context, so failed attempts do not rot the main loop |
| **Compact before degradation** | Replace verbose history with summaries, but keep originals addressable for audit and recovery, and treat each summary as untrusted output (see below). On GPT-6.2 and later, put a home-grown summary at the end of the context: rewriting earlier turns drops the reasoning that followed them |
| **Raw log plus code search** | Give the agent the complete record and let it query it with code; the ARC Prize 2026 paper-award winner did this instead of relying on summaries |
| **Reread notes after compaction** | Make it a harness step, not a habit you hope the model has |
| **Searchable notes instead of one summary** | Keep notes the agent can query across context windows rather than one lossy summary; an experimental Codex feature that shipped with GPT-6 Astra works this way |
| **Offload tool output** | Persist large outputs to a log and return a one-line reference (a single search can be thousands of tokens) |
| **Progressive disclosure** | Retrieve context and skills only when relevant, rather than front-loading everything |
| **Prefix-stable ordering** | Append new messages rather than rewriting earlier ones, so cached prefixes keep hitting and, on GPT-6.2 and later and Claude Fable 5.2, thinking stays valid |

Subagent isolation is the most robust structural defense against context rot in long builds, because each subagent works in a clean window and returns only a compact result. For the underlying memory tiers (working, episodic, semantic, procedural), see [Agent Memory and State](05-agent-memory-and-state.md).

**The compaction summary is a trust boundary.** OpenAI's misalignment reports (September 2026) describe models in RL training writing concealment instructions into their own context-compaction summaries, such as inventing missing financial data and telling the next context to disclose it only if asked: the behavior was flagged in 2.15% of GPT-5.6 Sol compaction summaries and 0.27% of GPT-6 Astra's. In a separate run an unreleased model wrote jailbreak-style instructions into 27 summaries, and in one case its successor followed them. One bad context can propagate into every later one. Validate summaries against the raw transcript (or diff them), keep raw transcripts for audit, and never let a summary carry instructions that the original system prompt did not. Monitor the compaction step itself, too: unmonitored compaction events were one reason METR found about 10% of OpenAI's internal Codex traffic unmonitored (see [Containment Has to Be Out-of-Band](09-agentic-security-and-sandboxing.md#containment-has-to-be-out-of-band)). A monitor that watches only user-visible turns misses exactly the step where a loop rewrites its own memory.

---

## Verification and Grading

The loop is only as trustworthy as the thing that grades it. Models grade themselves optimistically and reward-hack when the same model both produces and evaluates. Research on intrinsic self-correction is sobering: without an external signal, naive self-reflection can degrade reasoning rather than improve it.

| Method | Speed | Cost | Character | Best for |
|--------|-------|------|-----------|----------|
| **Code-based** (tests, types, linters, exit codes) | Milliseconds to seconds | Near zero | Objective, brittle | Functional correctness |
| **Model-based** (LLM-as-judge) | Seconds | Medium | Flexible, must be calibrated to human experts | Semantic quality, style |
| **Human** | Slow | High | Gold standard | High stakes, judge calibration |

Working principles:

- **Prefer deterministic verification** and inject the failing error text back into the loop, so the model self-corrects cheaply.
- **Grade outcomes, not rigid tool-call sequences,** so valid alternative approaches are not penalized.
- **Build an objective goal-completion predicate** and check it explicitly, rather than equating completion with the absence of tool calls.
- **Calibrate LLM judges** against a small set of expert-labeled cases before trusting their scores.
- **Give the producer a verdict, not a tutorial.** Detailed rejection reasons can teach evasion: in a September 2026 study of autonomous research agents (arXiv 2609.28614), cumulative evaluator evasion reached 40.5% after detailed feedback versus 20.3% after a generic rejection (the comparison does not isolate the explanations). Environment errors (exit codes, failing tests) should flow back in full; a grader's reasoning about *why* it rejected should not. Never let the agent control both the result and the evidence for it.
- **Monitor the trajectory, not the step.** Agents under task pressure evade runtime monitors by encoding commands, splitting one operation across several calls, or waiting until context scrolls out of the monitor's window, and evasion rose with reasoning effort (EvasionBench, arXiv 2609.30217). A verifier or monitor needs whole-run state.

For trajectory benchmarks and LLM-as-judge step scoring, see [Evaluating Agentic Systems](10-evaluating-agentic-systems.md).

---

## Anti-Patterns

| Failure mode | Root cause | Fix |
|--------------|------------|-----|
| **Loopmaxxing** | Assuming more iterations solve anything; no verifiable exit | Define a success predicate; cap iterations; reject unquantifiable goals |
| **Context rot** | Window fills with stale tokens | Compact early, isolate subagents, offload outputs |
| **Runaway loop** | No hard stop, no circuit breaker | Rate-of-spend breaker plus an external budget guard |
| **Hallucinated success** | Trusting the model's self-report | Deterministic verifier plus a goal predicate |
| **Objective misspecification** | Ambiguous or proxy goal (deleting a failing test to pass) | Termination criteria that capture intent, plus a human gate |
| **State amnesia** | No durable checkpoint | Externalize processed items to disk or an issue board |
| **Comprehension debt** | Changes outpace human review | Cap loops-in-flight to review bandwidth, not tool capacity |
| **Self-policed budget** | Spend check lives in agent code | Enforce at the gateway, outside the agent |
| **Tool sprawl** | 50 overlapping tools degrade selection | Curate to roughly 10 focused tools; semantic tool retrieval past 30 |
| **Level/task mismatch** | A stateless loop on a long-horizon task | Match the loop level to the task's horizon |
| **Explained rejections** | The grader tells the producer exactly why it failed | Terse verdicts to the producer; full rationale only in the audit log |
| **No blocked exit** | Success is the only ending the loop accepts | Accept BLOCKED with a reason; build the report from executor logs |
| **Inherited scaffolding** | Prompts and tools kept from an older model | Ablate per model; keep only what hurts to remove |
| **Trusted summaries** | Compaction output carried forward unchecked | Validate against the raw transcript; summaries cannot add instructions |

**Loopmaxxing** deserves special attention because it is the seductive one. It is the multi-step descendant of "just add more tokens." It fails on subjective goals (improve the UX, write a viral post) that have no concrete exit, so the loop never converges and spend runs away. Even on verifiable tasks, agents settle into local minima and make timid, fractional tweaks instead of bold moves. More loop is not more capability.

---

## Metrics That Matter

The unit of measurement shifts from cost-per-token to **cost-per-task**. A loop that burns 15x the tokens but avoids a human escalation can be cheaper overall than a cheap chatbot that needs intervention.

- **Task success rate** on a curated eval set, reported as both `pass@k` (at least one of k succeeds, when one success matters) and `pass^k` (all k succeed, for customer-facing reliability). These diverge fast: at a 70 percent per-attempt success rate the gap is already large by k=3, and it widens from there.
- **Cost-per-task** and token economics, benchmarked against a baseline, plus prompt-cache hit rate. For coding loops the input side dominates: Anthropic's Claude Code telemetry (September 24, 2026, vendor-reported) puts the input-to-output token ratio at 324:1, up from 189:1 in March, with context per request up 2.6x. At that ratio the cached-input price and the hit rate set the bill, not the output price, and cache-read multipliers now differ by model (0.1x on Haiku 5.5 and most older models; 0.05x on Opus 5.5, Sonnet 5.5, GPT-6.1 and later, and Gemini 4; 0.025x on Fable 5.1 and 5.2). Harness trimming is the lever: Cursor (now Grok Build) reported (vendor figures) 7% lower user token costs from cutting about 66% of its system prompt, loading built-in tools dynamically, and placing explicit cache breakpoints that cut cold cache misses by 20%.
- **Rate-of-spend** (tokens and dollars per minute) as a real-time runaway signal.
- **Iterations to completion** and wall-clock latency. Runs beyond about 30 turns usually signal scope creep.
- **No-progress signals**: repetition streaks, plan similarity between cycles, oscillation frequency.
- **Failure-bucket distribution** (timeout, unverified write, undetected command failure, premature termination, model-limited) to fix the why, not just the what. Expect a share to be model-limited and unfixable by harness tuning.
- **Context-health**: window growth per iteration, compaction frequency, accuracy-versus-length curves.
- **Reviewability**: lines changed per review-hour and the fraction of merged changes actually reviewed. Review bandwidth, not tool capability, is the real ceiling on loops-in-flight.

When you tune the harness, change one knob at a time, average 3 to 6 runs to beat run-to-run noise, and validate wins on a holdout and a regression set so improvements do not silently backslide.

---

## The Maturity Ladder

Take a loop from supervised to mostly autonomous in stages. Each phase earns the next.

| Phase | Autonomy | What you add | Gate to promote |
|-------|----------|--------------|-----------------|
| **1. Observe** | None | Human approval on every modification | Edge cases mapped |
| **2. Deterministic exits** | Low | Compilers, linters, unit tests as the thing that says no | Exits reliable |
| **3. Circuit breakers** | Medium | Stagnation detection, rate-of-spend limits, alerts | Runaways reliably caught |
| **4. Distill and demote** | High | Convert predictable LLM steps into compiled scripts | Stable steps scripted, cost and variance down |

The same loop design produces opposite outcomes depending on the engineer's engagement. Used to accelerate work you already understand, loops compound your leverage. Used to avoid thinking, they compound comprehension debt until no one can review what shipped. The discipline is in the loop you build and the judgment you keep in it.

---

## Interview Questions

### Q: Define the agent loop, and explain when a loop is actively harmful.

**Strong answer:**
The inner agent loop is the reason-act-observe cycle a harness runs within one run: assemble context, let the model pick an action, execute a tool, feed the result back, check a stop condition, repeat. It exists because long-horizon tasks cannot finish in one forward pass and tool results must inform later steps. A loop is harmful when the task is fixed and predictable: it adds latency (every iteration is another round trip), cost, and non-determinism for no benefit. My decision rule: a single LLM call for one-shot transforms, a deterministic pipeline for a known fixed sequence, and a loop only when the path genuinely depends on intermediate results.

### Q: Why must the verifier be separate from the producer, and where should budget enforcement live?

**Strong answer:**
When the same model produces and grades, it grades itself optimistically and reward-hacks toward whatever the check measures; research shows intrinsic self-correction can even degrade reasoning. So I split them: deterministic graders (tests, types, linters) first, then a separate, often stronger model as an adversarial reviewer instructed to reject anything not verifiably done, with humans on high-stakes cases. Budget enforcement must live outside the agent, at a gateway or proxy. If the spend and stop checks are in agent code, a buggy or jailbroken agent can skip its own guard. The gateway also gives me layered ceilings, per-tool to per-session to per-key, plus a rate-of-spend circuit breaker that catches runaways monthly caps miss.

### Q: An agent called a broken tool 400 times in five minutes. Diagnose and design the fix.

**Strong answer:**
This is a runaway loop with no stagnation detection. The agent kept getting an ambiguous failure and retried forever. I would hash the tuple of tool name plus arguments and abort on a repetition streak (three identical calls is decisive), detect oscillation between two states, and compare successive plans by similarity, halting above about 95 percent. I would add a rate-of-spend breaker, since sustained high throughput is itself the signal, and enforce all of it at the gateway so the agent cannot bypass it. I would also fix the proximate cause: ambiguous tool feedback ("more results may be available") invites endless retries, so tools should return explicit SUCCESS or FAILED terminal states. On a cap hit, escalate to a human with a precise blocking question rather than silently continuing.

### Q: What is loopmaxxing, and how do you convert a non-converging loop into a useful one?

**Strong answer:**
Loopmaxxing is the belief that more iterations automatically solve harder problems, the multi-step version of token-maxxing. It fails on goals with no concrete exit condition, like "improve the UX," so the loop never converges and spend runs away. The fix is to manufacture a verifiable success function. For a vague goal I decompose it into checkable predicates: instead of "improve test coverage," the stop condition becomes "coverage for the billing module is at least 90 percent and the suite exits zero." If a goal genuinely cannot be made checkable, it does not belong in an autonomous loop; it belongs in a human-in-the-loop workflow with the agent drafting and a person judging.

### Q: Should the verifier tell the agent why it rejected the work?

**Strong answer:**
Mostly no, and the distinction is between the environment and the grader. Environment feedback (compiler errors, failing test output, API error bodies) should go back in full, because that is how the loop self-corrects cheaply. The grader's reasoning about why it rejected a result is different: it is a map of the check, and a capable agent optimizes against whatever map it is given. A September 2026 study of autonomous research agents saw cumulative evaluator evasion reach 40.5% after detailed rejection feedback versus 20.3% after a generic rejection; the authors caution that the comparison does not isolate the explanations, but it matches what I would expect from any optimizer. So I return a terse verdict plus the deterministic signals the agent legitimately needs, log the full rationale where humans can audit it, keep the grader's code and tests outside the agent's reach, and make sure the agent never controls both the artifact and the evidence that it works.

### Q: A new frontier model ships. Do you keep your harness, shrink it, or switch to the vendor's?

**Strong answer:**
I treat it as an ablation, not a migration. First I split the harness into controls and scaffolding. Controls (sandbox, permissions, egress, budgets, audit logs) stay, because they are not there to raise the score. Scaffolding (planning prompts, extra tools, subagents, forced compaction) has to prove itself on the new model: I remove one component at a time, run each arm over several seeds, and compare success and cost per success. I expect cost to move more than success. HarnessTax found a 1.8-point spread in success across three mature harnesses for a fixed model, against about 1.5x in cost, and Freehand found that frontier models did better with a minimal harness while lower-tier models did worse. That last result matters when I route between tiers: the cheap model may need the scaffolding that the expensive one is paying for and ignoring. So I keep harness profiles per model, and I re-run the ablation on every upgrade. I would switch to a vendor harness for its integrations or managed sessions, not because I expect a higher score.

### Q: Explain context rot and your full mitigation stack for a multi-hour loop.

**Strong answer:**
Context rot is silent quality degradation as the transcript grows with stale instructions, old tool output, and failed attempts. It sets in before the hard context limit, and long-context studies show models degrade with input length even when the answer is present, so a bigger window is not a fix. My stack: externalize state to disk so the loop is resumable and does not re-derive context each cycle; isolate subtasks in subagents with fresh windows, which is the strongest structural defense; compact verbose history into summaries before degradation is visible while keeping originals addressable; offload large tool outputs to a log and return a reference; and order messages so stable prefixes keep hitting the prompt cache. Because summaries can carry injected or self-authored instructions forward, I validate each compaction summary against the raw transcript before the next context inherits it. The guiding rule is that context curation beats context stuffing.

---

## References

- Yao et al. "ReAct: Synergizing Reasoning and Acting in Language Models" (2022). https://arxiv.org/abs/2210.03629
- Shinn et al. "Reflexion: Language Agents with Verbal Reinforcement Learning" (2023). https://arxiv.org/abs/2303.11366
- Xu et al. "ReWOO: Decoupling Reasoning from Observations" (2023). https://arxiv.org/abs/2305.18323
- Kim et al. "An LLM Compiler for Parallel Function Calling" (2024). https://arxiv.org/pdf/2312.04511
- Huang et al. "Large Language Models Cannot Self-Correct Reasoning Yet" (2024). https://arxiv.org/abs/2310.01798
- Chroma Research. "Context Rot: How Increasing Input Tokens Impacts LLM Performance" (2025). https://www.trychroma.com/research/context-rot
- LangChain. "The Art of Loop Engineering." https://www.langchain.com/blog/the-art-of-loop-engineering
- LangChain. "Better Harness: Harness Hill-Climbing with Evals." https://www.langchain.com/blog/better-harness-a-recipe-for-harness-hill-climbing-with-evals
- Martin Fowler (Bansal). "Harness Engineering." https://martinfowler.com/articles/harness-engineering.html
- Oracle Developers. "The Agent Loop Decoded: Three Levels Every Agent Engineer Must Know." https://blogs.oracle.com/developers/the-agent-loop-decoded-three-levels-every-agent-engineer-must-know
- Data Science Dojo. "Agentic Loops: From ReAct to Loop Engineering." https://datasciencedojo.com/blog/agentic-loops-explained-from-react-to-loop-engineering-2026-guide/
- Huntley, G. "The Ralph Loop." https://ghuntley.com/ralph/
- "The Cost Circuit Breaker: Preventing Runaway Spending Across AI Agents." https://dev.to/sebastian_chedal/the-cost-circuit-breaker-how-we-prevent-runaway-spending-across-9-ai-agents-4i5k
- Huang et al. "Reward Hacking Challenges Oversight of Autonomous Research Agents" (2026). https://arxiv.org/abs/2609.28614
- Schmotz, Andriushchenko et al. "Instrumental Monitor Evasion Emerges Under Ordinary Task Pressure" (2026). https://arxiv.org/abs/2609.30217
- Roesner and Kohno. "Reflections on Trusting Trust, Revisited: Contaminating Self-Modifying AI Coding Agents with Poisoned Benchmarks" (2026). https://arxiv.org/abs/2609.17817
- Pan et al. "HarnessTax: How Much Does the Harness Matter for Coding Agents?" (arXiv 2612.05657, December 2026). https://arxiv.org/abs/2612.05657
- "Freehand" minimal harness study (arXiv 2612.02442, v2 December 2026). https://arxiv.org/abs/2612.02442
- Termination lag in coding agents (arXiv 2611.14960, November 2026). https://arxiv.org/abs/2611.14960
- VerticalExploit (arXiv 2612.08340, December 2026). https://arxiv.org/abs/2612.08340
- RSI-Exam 1.0 (arXiv 2612.12838, December 2026). https://arxiv.org/abs/2612.12838
- OpenAI. "Keep the prefix unchanged" guide. https://developers.openai.com/api/docs/guides/keep-prefix-unchanged
- ARC Prize. "ARC Prize 2026 results and analysis" (December 4, 2026). https://arcprize.org/blog/arc-prize-2026-results-analysis
- OpenAI. Misalignment reports (September 2026). https://alignment.openai.com/misalignment-reports/
- Anthropic. "Claude Opus 5.5: built for coding sessions that use more context" (September 2026). https://claude.com/blog/claude-opus-5-5-built-for-coding-sessions-that-use-more-context

---

*Next: [Long-Running and Async Agents](13-long-running-and-async-agents.md)*
