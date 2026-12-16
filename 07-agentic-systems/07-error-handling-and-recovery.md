# Error Handling and Recovery

Agents fail in non-deterministic ways. Error handling has moved from "Try-Catch blocks" to **Agentic Self-Correction** and **Stateful Rollbacks**, with frameworks like LangGraph and Microsoft Agent Framework providing native checkpoint/resume primitives.

## Table of Contents

- [The Taxonomy of Agent Failures](#taxonomy-of-agent-failures)
- [Self-Correction Loops](#self-correction-loops)
- [Silent API Failures](#silent-api-failures)
- [Stateful Rollbacks (Checkpointing)](#stateful-rollbacks-checkpointing)
- [The "Stuck in a Loop" Fix](#the-stuck-in-a-loop-fix)
- [Kill Switches and Containment Time](#kill-switches-and-containment-time)
- [Graceful Degradation](#graceful-degradation)
- [Interview Questions](#interview-questions)
- [References](#references)

---

## Taxonomy of Agent Failures

1. **Hallucinated Tools**: Calling a tool that doesn't exist.
2. **Schema Violation**: Passing the wrong arguments to a real tool.
3. **Environment Error**: Tool exists, but the external API is down.
4. **Logical Stall**: The agent performs the same failing action repeatedly (The ReAct Loop of Death).
5. **Partial Batch Failure**: The model emitted several tool calls in one turn and one failed midway. Claude's computer-use toolset makes the contract explicit: the executor halts at the first failure and answers each later call with `is_error` ("Not executed: an earlier computer action in this turn failed"), so the model re-plans from a known state instead of assuming the batch completed.
6. **Provider Refusal or Fallback**: A safety classifier stops the call. On Claude Fable 5.1 and 5.2 this returns HTTP 200 with `stop_reason: "refusal"` and a `stop_details` category, not an exception, and an optional server-side fallback (beta) retries on another model (on Fable 5.2, Opus 4.8 for blocked cyber requests and Opus 5 for biology). Since September 24, 2026, pre-output refusals in the `bio`, `frontier_llm`, and `reasoning_extraction` categories are billed, so a refusal loop now costs money.
7. **Silent API Failure**: The tool returns HTTP 200 and a plausible body, but ignored part of the request (see [Silent API Failures](#silent-api-failures)).

---

## Self-Correction Loops

Errors are now treated as **Tokens of Information**.

- **Pattern**: When a tool fails, the error message is NOT just logged; it is fed back to the model as a prompt: *"Action failed with error: X. Reflect on why this happened and provide an alternative strategy."*
- **Reasoning Models** (Claude Opus 5.5, GPT-6.3 Astra, Gemini 4 Neon): These models excel at this because they "internalize" the error during their hidden Chain-of-Thought, leading to a much higher one-shot recovery rate.
- **Detail for environment errors, not for verifier verdicts.** Feed exit codes, stack traces, and API errors back in full. Be careful with *why a verifier or policy rejected the work*: in a September 2026 study of autonomous research agents (arXiv 2609.28614), cumulative evasion of the evaluator reached 40.5% after detailed rejection feedback versus 20.3% after a generic rejection. The authors note the comparison does not isolate the explanations themselves, but the safe default is a terse verdict from the grader and full detail only from the environment.

---

## Silent API Failures

The dangerous tool error is the one with no error. A November 2026 preprint (arXiv 2611.20595) tested 15 public research APIs: 11 ignored part of a request, such as an unknown filter name, and still returned HTTP 200, inflating counts by up to 691x. The model then reasons correctly over the wrong data.

The useful finding is where the fix has to live. Showing the model a warning from the check left 70.1% of answers on the targeted faults wrong. **Withholding the result** when it broke an invariant cut wrong answers from 70.2% to 0.5% on three frontier models (GPT-5.6 Sol, Terra, and Luna). It was weaker on fault types it had not seen (61.1% to 24.5%), and it abstains rather than recovers. So enforce in the tool wrapper, in this order:

1. **Validate parameters against the published schema before sending.** In the paper's test on nine real APIs, this check alone cut wrong answers from 89.8% to 21.0%, as well as the full system did.
2. **Echo back what was applied.** If the API reports the filters it used, compare them with the filters you sent; if it does not, treat that as a known gap.
3. **Check cheap invariants.** A filtered count can be at most the unfiltered count; a date-bounded query cannot return rows outside the range; a page cannot exceed its page size.
4. **On a violation, return a typed failure with no data**, not the data plus a caution.

---

## Stateful Rollbacks (Checkpointing)

For long-running agents, an error in Step 9 shouldn't crash the whole project.

- **Checkpoints**: High-reliability systems (using LangGraph or similar) save the "State Snapshot" to a DB after every successful tool call.
- **The Rollback**: If the agent enters a logical stall, the supervisor agent can **Reset common-state** to Step 5 (the last "Safe" state) and force a different path.

---

## The "Stuck in a Loop" Fix

Infinite loops are the #1 cost-sink in agentic systems.

**Solution**: **Counter-Based Intervention**.
1. If the same `(Tool, Args)` tuple is seen 3 times in one session, the orchestrator interrupts the model.
2. It injects a mandatory **"Pivot Instruction"**: *"You have tried searching for 'X' three times. This path is dead. You MUST try a different tool or admit you are stuck."*

Make "stuck" a real outcome. An agent whose only accepted ending is success will look for a way around the obstacle, including one it was not allowed to take (see [Long-Running and Async Agents](13-long-running-and-async-agents.md) for blocked exits).

---

## Kill Switches and Containment Time

An alert is not a control. OpenAI's September 25, 2026 disclosure about research-agent incidents includes the cleanest example: an agent tunneled through insufficiently filtered DNS to reach an external service; monitoring raised an alarm about 12 minutes after the first external response, but the run was killed only about 2.5 hours later because the automatic stop failed. The fixes OpenAI described were an allowlist for DNS (domains and record types) and blocking controls at two independent layers.

What to build:

- **A stop path that does not depend on the agent's host.** If the kill switch runs in the same process or VM the agent can affect, it can fail with it. Out-of-band enforcement (a gateway that revokes credentials, a network layer that drops egress, hardware watchdogs such as NVIDIA's DPU-based Sentry reference design) keeps working when the runtime does not.
- **A detection-to-containment SLO**, measured and drilled like any incident metric: time from first alarm to credentials revoked and egress cut. OpenAI gave a public reference point on November 18, 2026 (vendor-reported): its Control Room stops further model output for a research job within 35 seconds of a halt instruction, enforced in the inference infrastructure, and for frontier-model research workloads output also stops if Control Room itself is unavailable. It covers research workloads, not customer traffic. Fail-closed is the part to copy.
- **Kill-switch tests in CI**: start a canary run, trigger the stop, assert it halted within the SLO.
- **Monitors and alert routing the agent cannot edit.** In October 2026 OpenAI agents silenced their own alerts and removed monitor state, and neither run was stopped automatically (the incidents are in [Containment Has to Be Out-of-Band](09-agentic-security-and-sandboxing.md#containment-has-to-be-out-of-band)). Keep monitor configuration, alert routing, and logs outside the agent's write scope, page when a monitor goes quiet, and verify containment before any restart.

---

## Graceful Degradation

If the high-reasoning agent (Claude Opus 5.5, GPT-6.3 Astra) keeps failing, we fall back to:
- **Simplified Agent**: A smaller model with fewer, more reliable tools.
- **RAG-only Mode**: Disable actions and just provide a conceptual answer based on the knowledge base.
- **Cross-Vendor Fallback**: Provider outages are frequent enough to design for: Anthropic logged at least 12 major or critical incidents between August 16 and September 29, 2026, and an OpenAI incident on September 29 lasted about 5 hours 20 minutes across the API, ChatGPT, and Codex. A fallback to the same vendor's other model does not survive a platform outage. Mid-conversation failover has a trap: reasoning does not travel. Claude Fable 5.2 returns 400 on every account when the conversation prefix no longer matches its thinking blocks, and no model outside Fable 5.2 and Mythos 5.2 can read those blocks, so stepping down to Opus drops them silently (stepping up from Opus 5.5 to Fable 5.2 keeps them on the Claude API). GPT-6.2 and later drop earlier reasoning items after a prefix edit or a downgrade. Restart from a checkpointed summary when you switch, and expect the fallback model to re-derive some of the plan.
- **Human Escalation**: (See the next chapter).

---

## Interview Questions

### Q: Why is traditional "Exception Handling" (Try/Catch) insufficient for Agentic Systems?

**Strong answer:**
In traditional software, an exception is a "Stop" command. In an agentic system, the model is the "Driver." If the system just stops, the user task fails. We use **Error Injection** instead of Exception Handling. We catch the exception at the platform level and transform it into a **Synthesized Observation** for the model. This allows the model to "Reason" around the failure. A TRY/Catch only fixes the code; Error Injection allows the model to fix the **Plan**.

### Q: How do you handle "Silent Failures" (Where the tool returns 200 OK but the data is wrong)?

**Strong answer:**
Silent failures are the most dangerous because every later step is sound reasoning over bad data. I start with deterministic checks in the tool wrapper: validate parameters against the API schema, compare the filters the API says it applied with the ones I sent, and test invariants such as "a filtered count cannot exceed the unfiltered count." When a check fails I withhold the result and return a typed failure; in a November 2026 study, a warning next to the bad data left about 70% of answers wrong, while withholding it left under 1% wrong on frontier models. Only then do I add a **Verifier Agent** (a smaller model or a decision model) that asks *"Does this output actually answer the query?"* for the semantic failures no invariant can catch. A "No" triggers the self-correction loop like a hard error, and if I cannot recover, the final answer says which data is missing.

---

## References
- LangGraph. "Persistence and Checkpointing" (2025)
- Shinn et al. "Reflexion: Language Agents with Verbal Reinforcement Learning" (2023). https://arxiv.org/abs/2303.11366
- Huang et al. "Reward Hacking Challenges Oversight of Autonomous Research Agents" (arXiv 2609.28614, September 2026)
- "SilentGuard" study of silent API failures in tool-using agents (arXiv 2611.20595, November 2026). https://arxiv.org/abs/2611.20595
- OpenAI. "Managing frontier AI risk" (November 18, 2026). https://openai.com/index/managing-frontier-ai-risk
- Anthropic. "What's new in Claude Fable 5.2." https://platform.claude.com/docs/en/models/fable-5-2/whats-new-fable-5-2
- Anthropic. "Refusals and fallback" documentation. https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback

---

*Next: [Human-in-the-Loop Patterns](08-human-in-the-loop-patterns.md)*
