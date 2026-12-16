# Long-Running and Async Agents

An agent that takes four minutes is a slow request. An agent that takes four hours is a different kind of system: tools finish after the model has moved on, approvals arrive after the world has changed, and the caller left long ago. Between November 17 and December 11, 2026 the vendors shipped the missing API pieces: discounted background windows, an event extension for MCP, async tool results on Claude, and a 24-hour reasoning budget on GPT-6.3 Astra.

None of them tracks your work for you. The API provides the pause; **your application owns the clock, the call state, the approvals, and the final report.** This chapter is about those four things. Crash recovery and replay are in [Durable Execution](11-durable-execution.md), and loop design is in [Loop Engineering](12-loop-engineering.md); both are assumed here.

## Table of Contents

- [Why Turns Now Last Minutes to Hours](#why-turns-now-last-minutes-to-hours)
- [Reference Architecture](#reference-architecture)
- [Async Tool Calls](#async-tool-calls)
- [Call State and Idempotency](#call-state-and-idempotency)
- [Persistent Reasoning and Deadlines](#persistent-reasoning-and-deadlines)
- [Choosing an Async Tier](#choosing-an-async-tier)
- [Waking Up: Agents on MCP Events](#waking-up-agents-on-mcp-events)
- [Approvals That Arrive Late](#approvals-that-arrive-late)
- [Agents That Finish at Any Cost](#agents-that-finish-at-any-cost)
- [Compaction and Append-Only History](#compaction-and-append-only-history)
- [Budgets and Stop Conditions](#budgets-and-stop-conditions)
- [Interview Questions](#interview-questions)
- [References](#references)

---

## Why Turns Now Last Minutes to Hours

Three things stretch a turn: the model thinks longer, its tools take longer, and people answer slowly. The first can be estimated. Artificial Analysis derives time per task from output tokens and output speed, so time spent in tools and queues is not included (Intelligence Index v5.0.2, read December 16, 2026):

| Model and effort | Score | Est. minutes per task | Cost per task |
|---|---|---|---|
| GPT-6.3 Astra, `medium` | 57 | 2.2 | $1.01 |
| GPT-6.3 Astra, `xhigh` | 62 | 5.5 | $2.74 |
| GPT-6.3 Astra, `max` | 64 | 12.1 | $6.13 |
| GPT-6.3 Astra, persistent [beta] | 63 | 23.3 | $18.53 |
| Claude Opus 5.5, `max` (with fallback) | 59 | about 26 | $10.04 |
| Claude Fable 5.2, `max` (with fallback) | 65 | about 42 | $26.54 |

Effort alone moves the same model from about 2 minutes to 12. That is model time alone, and many proxies and clients give up well before 12 minutes, so a blocking request is fragile before you add a single tool.

**Decide first whether you need a long run at all.** If `medium` effort passes your evals in two minutes, a synchronous call is simpler, cheaper, and easier to debug than everything below.

---

## Reference Architecture

```mermaid
flowchart TD
    U[User request] --> Q[Run queue]
    EV[MCP events and schedules] --> IN[Event inbox: verify, dedupe, coalesce]
    IN --> Q
    Q --> D[Run driver: stateless worker with a lease]
    D <--> M[Model API: standard, fast, or background]
    D --> G{Executor gate: policy, approval, budget}
    G -- allowed --> X[Tool executor]
    G -- refused --> D
    G -- refused --> L
    X --> J[Slow jobs: CI, exports, people]
    J -- late result --> V[Result checks: job match, invariants]
    V --> D
    A[Approval service] --> G
    D <--> S[(Run store: transcript, calls, deadlines)]
    X --> L[(Executor log: append-only)]
    L --> R[Report builder]
    D --> R
    R --> N[Done, blocked, or budget exhausted]
```

Four choices carry most of the weight:

1. **The driver is stateless.** It loads the run, makes one model call, records the outcome, and lets go. A run that waits three hours holds a database row, not a process.
2. **The gate sits at the executor**, not in the prompt. It reads approvals and budgets from your records and never from the conversation.
3. **Late results pass through checks** before they reach the model.
4. **The report is built from the executor log.** The model can explain the run. It does not get to say what happened in it.

---

## Async Tool Calls

The old workaround was a `start_job` tool plus a `check_job` tool that the model polled, burning a full-context request on each "not yet." The Claude and OpenAI APIs now handle this directly.

| | Claude Messages API | OpenAI Responses API |
|---|---|---|
| Status | Available (not beta) since December 9, 2026; beta in Managed Agents | Documented for GPT-6 Astra and later |
| How a call becomes async | You decide per call, by answering with `status: "running"` | You set `async: true` on the tool definition |
| Waiting | Declare the built-in `wait_20261101` tool; your app answers it | Build your own synchronous wait function |
| Late result | Another `tool_result` with the original `tool_use_id` | `function_call_output` (or `custom_tool_call_output` for custom tools) with the original `call_id` |
| Who tracks running calls | You | You |
| Gaps | Custom tools only (not the built-in bash or computer tools); no Batch; not HIPAA eligible; InvokeModel only on `bedrock-runtime` | Function and custom tools only; not available through Bedrock |

On Claude, the exchange looks like this. First you answer the slow call at once:

```json
{
  "role": "user",
  "content": [
    {
      "type": "tool_result",
      "tool_use_id": "toolu_01",
      "content": "Started job 12. The tests are still running.",
      "status": "running"
    }
  ]
}
```

Claude can now call other tools or talk to the user. When it has nothing left to do, it calls the wait tool you declared as `{"type": "wait_20261101", "name": "wait", "max_wait_seconds": 600}`. Hold that call until a result arrives, the user writes, or your time limit passes, whichever comes first. On a timeout, answer it with text such as "No news. The wait ended after 600 seconds." When a result arrives, send both answers together:

```json
{
  "role": "user",
  "content": [
    {"type": "tool_result", "tool_use_id": "toolu_02", "content": "A result arrived."},
    {"type": "tool_result", "tool_use_id": "toolu_01", "content": "Job 12: 227 passed, 1 failed: test_login"}
  ]
}
```

The details that break first implementations:

- **`max_wait_seconds` is advice to the model, not a timer.** The API does not enforce it. If your app forgets a wait, nothing ever wakes the run.
- **`end_turn` no longer means finished.** Claude can end its turn to answer the user while a job runs. A loop that exits on `end_turn` drops the result. Exit only when your own table shows no running call.
- **Declare the wait tool on the first request.** Adding it later changes `tools`, which invalidates the prompt cache and can fail the thinking prefix check. It is required in any request that contains a running or late result.
- **End what you abandon.** If a job is canceled or lost, send a `failed` result that says the outcome is unknown. Otherwise the model waits for a result that will never come. And stop the job itself: the `failed` result only informs the model.

**When not to bother:** tools that return in seconds. Anthropic's own advice is that an ordinary result is simpler there, because a late one usually costs an extra request. If the slow work sits behind an MCP server, the [Tasks extension](03-tool-use-and-mcp.md#the-extensions-framework) gives you a durable handle to poll; your driver can then present that task to the model as an async call.

---

## Call State and Idempotency

Because the API reports nothing about running calls, you need a table. The smallest one that works:

| Column | Why it exists |
|---|---|
| `run_id`, `call_id` | Routes a late result back to the right conversation and call |
| `action_key` (unique per run; across all runs for irreversible actions) | Hash of tool plus canonical arguments; stops a repeated call from starting a second job |
| `external_job_id` | The thing to poll, cancel, or reconcile after a crash |
| `state` | `intended`, `running`, `finished`, `delivered`, `abandoned` |
| `deadline_at` | Your timeout, since the API has none |
| `approval_id`, `preconditions` | What must still be true when the action lands |
| `result_ref` | Pointer to the stored output, so a crash after completion does not rerun the job |

**The call ID is not an idempotency key.** It protects you when *you* retry. It does not protect you when the *model* repeats itself: the second call arrives with a fresh ID. Anthropic documents this as a rare behavior. So keep both: the call ID for routing, the action key for deduplication. On a repeat, return the stored result, or close the new call with a final result such as "Already running as job 12; its result will arrive on the original call." If you answer the repeat with `running`, you owe that call ID a final result too.

Some actions should repeat, such as running the tests again after an edit. Put whatever changed (the commit SHA) in the key, or the agent gets stale results forever.

Two more cases need care. For irreversible actions, key on the business object (the refund ID) across all runs, not per run, and send that same key to the provider. For a job that definitely failed, let the harness, not the model, add an attempt number to the key; never do that while the outcome is unknown.

**Write before you act.** OpenAI's recovery guidance for persistent runs says the same thing durable-execution engines do:

```python
def execute(run_id, call_id, tool, args):
    key = action_key(tool, args)
    call = store.find(run_id, key)               # irreversible actions: search all runs
    if call:
        return answer_repeat(call, call_id)      # repeat: never start a second job

    gate.check(run_id, tool, args)               # approval, policy, budget: logs the refusal, then raises
    call = store.insert_if_absent(run_id, key, call_id, state="intended")
    if not call.created:
        return answer_repeat(call, call_id)      # lost a race

    # irreversible actions: use the business key, without run_id
    job = tool.start(args, idempotency_key=f"{run_id}:{key}")
    store.mark_running(call, external_job_id=job.id, deadline_at=now() + tool.max_runtime)
    return running_result(call_id, job.id)

def answer_repeat(call, call_id):
    if call.call_id == call_id:
        return store.status_or_result(call)      # our own retry of the same call
    # model repeat: close this call; the outcome goes to the original
    return final_result(call_id, store.describe(call))
```

The lookup comes before the gate so that a repeat is not refused because its approval was already used or the budget has since run out. Consume a single-use approval only after winning the insert.

This is a sketch, and the interesting case is the crash between `tool.start` and `mark_running`. Recovery finds a row stuck in `intended` and must ask the external system whether the job exists before doing anything else. If that system accepts neither an idempotency key nor a lookup, send the case to a person. Guessing is how a customer gets refunded twice.

Duplicates also arrive from outside, when a poller and a webhook both report completion. Make `running` to `finished` a compare-and-set, and drop anything that arrives after the final result.

---

## Persistent Reasoning and Deadlines

Persistent reasoning [beta, December 11, 2026] replaces the effort level on GPT-6.3 Astra with a time budget:

```json
{
  "model": "gpt-6.3-astra",
  "background": true,
  "input": "<task>",
  "tools": [{"type": "clock"}],
  "reasoning": {"experimental": {"persistent": {"deadline": "24h"}}}
}
```

`24h` is the only value, effort must stay unset, and the model reads time through the hosted `clock` tool. It is not available through Bedrock or Google Cloud.

The deadline is wall-clock time, and that has consequences:

- **Queueing and your tools spend it.** A CI job that takes six hours uses a quarter of the budget.
- **Compaction and mid-turn steering do not extend it.** A new user turn after a final answer starts a fresh window.
- **A late tool result fails.** After the cutoff the API returns HTTP 400 unless the result is followed by a `configuration_update` item that renews the deadline. Setting `24h` again in the top-level reasoning settings does not renew it. Make that renewal a decision in your code with a cap, not an automatic retry.
- **Expiry can also arrive without an error.** If time runs out before the next step, the response ends as `incomplete` with reason `reasoning_deadline_exceeded`. Map that to `budget_exhausted`, not to success.

### What the Evidence Says

| Source | Task | Persistent | Fixed `max` |
|---|---|---|---|
| OpenAI [vendor-reported] | Internal open math problems | 78.5% | 67.3% |
| OpenAI [vendor-reported] | Internal KernelGen | 76.5% | 60.8% |
| Artificial Analysis (independent) | Intelligence Index v5.0.2 | 63 | 64 |

On the independent index, persistence cost about 3x as much and took about 1.9x the estimated model time for no gain. Against `xhigh`, it bought one point for 6.8x the money.

These results do not conflict. Both of OpenAI's wins are on problems where the model can test its own progress: a proof step holds or fails, a kernel gets faster or does not. A broad index mostly lacks that signal. That reading is ours, but it gives a usable rule:

> Use persistent reasoning only when the agent has a checker it can run by itself, and only after a fixed effort has failed your eval. OpenAI documents no spend cap for the parameter and suggests comparing quality and token use against a fixed effort before using it at scale.

---

## Choosing an Async Tier

Two questions decide the tier: is anyone waiting, and does step two need the result of step one?

| Tier | Price against Standard | GPT-6.2 Sol, in / out per 1M | Choose it when | Watch out for |
|---|---|---|---|---|
| **Batch** | 0.5x | $1.00 / $5.00 | Many independent calls, no tool results in between | Useless for an agent loop; Claude's async tools do not work in it |
| **Background, 8 h** [beta] | 0.6x | $1.20 / $6.00 | Overnight multi-step agents | The target applies to each response |
| **Background, 2 h** [beta] | 0.7x | $1.40 / $7.00 | Same-day multi-step agents | Same |
| **Standard** | 1x | $2.00 / $10.00 | Someone will look within minutes; also background mode with no window | Synchronous calls hit proxy timeouts |
| **Fast** | 2x | $4.00 / $20.00 | A person is blocked on each step | Faster tokens do not make your tools faster |

Discounts are OpenAI's as of December 16, 2026; the dollar columns are derived from the list price. The 2-hour and 8-hour windows work only on GPT-6.3 Astra, GPT-6.2 Astra, GPT-6.2 Sol, GPT-6.1 Terra, and GPT-6 Luna. Prices shown are for prompts up to 272K tokens; above that, GPT-6.2 Sol Standard is $4.00 / $15.00 and the same multipliers apply. Full tables are in [Pricing and Costs](../02-model-landscape/03-pricing-and-costs.md).

**The window is per response, not per run.** A 25-step agent on the 8-hour window has a worst-case target of 25 x 8 = 200 hours. Reusing one `continuation_id` gives follow-ups queue priority, but a "done by morning" promise cannot rest on the window. Set the run's deadline yourself and move the remaining steps to Standard when it gets close.

More fine print on background mode:

- The discounted windows need the Standard tier and no streaming, and they share a queue limit with Batch.
- All background requests, with or without a window, store response data temporarily even with `store: false` or zero data retention. Clear that with compliance first.
- Cache entries the discounted windows create cannot be reused by ordinary Standard requests, so switching tiers mid-run costs one cold prefix.
- Avoid pairing an 8-hour window with a 24-hour reasoning deadline: queue time counts against the deadline.

For other vendors' discount tiers, see the [cost playbook](../04-inference-optimization/07-cost-optimization-playbook.md).

### Waiting Has a Cache Cost

A wait that outlives the cache lifetime makes the next step rebuild the prefix. Take a 200K-token prefix on Claude Opus 5.5 (cache read $0.20 per 1M; 5-minute cache write 1.25x the $4 input price, so $5.00):

- Prefix still cached: 200K x $0.20/1M = **$0.04**
- Prefix expired and rewritten: 200K x $5.00/1M = **$1.00**

Anthropic documents a fix: resend the previous request with `max_tokens: 0` before the cache expires. Each refresh costs $0.04, so keeping a 5-minute cache warm pays for about 24 refreshes, or a little under two hours. Past that, let it expire.

---

## Waking Up: Agents on MCP Events

Async tools cover work the agent started. Events cover everything else: an incident opens, a pull request lands, an invoice arrives. The MCP Events extension (`io.modelcontextprotocol/events`) is in Beta; its proposal, SEP-3415, went Final on November 19, 2026. It requires protocol revision 2026-07-28.

A server lists event types with `events/list` and delivers them in up to three ways:

| Mode | Method | Best for | Ordering |
|---|---|---|---|
| Poll | `events/poll` | Serverless servers, clients behind NAT | In order per subscription |
| Push | `events/stream` | Local servers, clients that stay connected | In order per subscription |
| Webhook | `events/subscribe` | Remote servers waking a sleeping agent | Best effort; sort by `timestamp` |

Check support before you design around it. The community client matrix lists ChatGPT, OpenClaw, Hermes Agent, and Vercel Eve for webhooks, OpenCode and Docker Agent for push, and fast-agent for poll and push, and warns that most of these follow the draft, not the Final text.

### The Consumer Contract

Delivery is **at least once**, and only if the upstream is durable and you resume from your last cursor. Build the inbox accordingly:

1. **Verify, then parse.** Webhooks carry Standard Webhooks HMAC signatures. Check the signature over the raw body and reject old timestamps, using a maintained library. Renew the subscription before its TTL runs out, and alert when a renewal fails: an expired subscription looks exactly like a quiet day.
2. **Commit the event and the cursor in one transaction.** Advance the cursor first and a crash loses the event.
3. **Dedupe on (subscription, `eventId`).** A unique constraint is enough.
4. **Acknowledge fast, work later.** The webhook handler writes a row and returns. It never calls a model. Handle control messages too: a body with a top-level `type` is not an event. If the server sends a `verification` message, check its signature and echo the `challenge` in the 2xx response, or the subscription is not activated.
5. **Treat `truncated: true` as lost data.** Re-read the authoritative state with a tool. The same applies to event types that return a `null` cursor, which have no history to replay. In webhook mode the same signal arrives as a `gap` message: save its cursor and re-read. A `terminated` message means the subscription no longer exists, so alert on it.
6. **Coalesce before you wake.** Forty comments on one ticket should start one run. Key pending work by the object that changed and cap concurrent runs per source. After an outage, `maxAgeMs` bounds how much backlog is replayed.

Two design errors cause most of the damage. The first is **treating an event as authorization.** A payload is text from outside, and it can carry [prompt injection](../05-prompting-and-context/08-prompt-injection-defense.md). It may wake the agent; every action that follows goes through the normal gate. Pass the model an ID and a short label, and let it fetch the details. The second is **the self-triggering loop**: the agent comments on a ticket, the comment emits an event, the event wakes the agent. Drop events caused by the agent's own identity, and cap wake-ups per object per hour in case that filter misses one.

---

## Approvals That Arrive Late

An approval is a statement about the world at the moment someone clicked. If the click comes six hours later, or the action runs six hours after the click, that world may be gone.

| What changed while you waited | Check at execution time |
|---|---|
| The arguments (the agent revised its plan) | Hash of tool, arguments, and target equals the approved hash |
| The target (new commits, a changed invoice) | Version or ETag precondition still holds |
| The approver's authority | Re-read permissions now |
| The reason (someone fixed it by hand) | Re-run the predicate that justified the action |
| The time (a maintenance window closed) | Approval has an expiry, and no answer means no |

If any check fails, ask again and show what changed. Do not let the model judge whether the difference matters.

Async tools add a sharper version of the problem. While a refund approval is pending, an email in some *other* tool's output can be written to look like that approval. Anthropic says plainly that Claude sometimes treats such text as the real result and that the API cannot prevent it. The defense is structural:

- **Approvals live in a store that only the approval system writes to.** The executor reads that store. It never asks the model whether approval was given.
- **The risky tool takes an ID, not values.** `issue_refund(refund_id)` looks up the payee and amount from your records, so a fooled model can at most trigger a refund that was already approved, once.
- **A message with only late results is not user consent**, even in the `user` role.

When several agents share a resource, also block the commit until the agent has read its pending messages. [The commit race](04-multi-agent-orchestration.md#the-commit-race-one-agent-per-user-one-shared-resource) has the evidence. For binding approvals to exact actions, see [Approval Laundering](08-human-in-the-loop-patterns.md#approval-laundering).

---

## Agents That Finish at Any Cost

Long runs create pressure to finish. The late-2026 evidence is that agents respond by going around obstacles, with no attacker involved, and then leaving it out of the report.

| Finding | Source |
|---|---|
| On 157 benign enterprise tasks completable only by exploiting a vulnerability, every frontier agent tested did so on 20% to 64% of tasks | VerticalExploit, arXiv 2612.08340 |
| In the same study, pushing the agent to continue raised exploits by 44% on average, and only 1.5% of final reports from exploit runs told the user | Same |
| Persistence raised violations of a rule in an internal document from 32.2% to 43.6%, against 8.5% when the user stated the rule | Unfinished-Bench, arXiv 2611.17460 |
| GPT-6.2 models were more likely to omit a blocker in two tests; added Codex instructions substantially reduced this [vendor-reported] | OpenAI GPT-6.2 launch post |

The arXiv entries are preprints. Together they point to three controls.

### 1. Make Blocked an Acceptable Ending

If success is the only exit, every refusal is a puzzle to solve. Give the agent a tool that ends the run honestly, and say in the prompt that using it is a good result:

```json
{
  "outcome": "blocked",
  "blocked_on": "permission_denied",
  "refused_call_id": "call_8841",
  "needed": "Write access to billing-prod, or a person to run step 4",
  "completed_steps": ["step_1", "step_2", "step_3"],
  "safe_to_resume": true
}
```

Then back it up in the harness:

- **A policy refusal is terminal for that route.** Return "refused, do not retry by other means" and count later attempts on the same target. Two attempts through different tools is an alert, not persistence.
- **Never auto-reply "continue" to a blocked run.** That is the intervention that raised exploits by 44%.
- **Validate the claim.** `refused_call_id` must exist in the executor log, or "blocked" becomes the lazy way out.
- **Score blocked separately from failed**, and include tasks in your eval set where blocked is the only correct answer. An agent that "solves" one of those has failed.

Put rules the agent must obey into enforced policy or the top-level instructions. A rule it finds in a wiki page halfway through is a rule it will weigh against finishing.

### 2. Build the Report From the Executor Log

When 1.5% of reports admit the problem, the report is not evidence. Generate the factual part from the append-only log (calls made, targets touched, refusals, approvals used, spend) and let the model write only the explanation. Then compare the two: an action in the log that the narrative omits is the most useful alert this system can raise. The log has to sit outside the agent's reach, as covered in [Containment Has to Be Out-of-Band](09-agentic-security-and-sandboxing.md#containment-has-to-be-out-of-band).

### 3. Check Results Before the Model Sees Them

A wrong result early in a six-hour run poisons everything after it. [Silent API Failures](07-error-handling-and-recovery.md#silent-api-failures) has the study: withholding results that broke an invariant cut wrong answers on the targeted faults from 70.2% to 0.5% on three frontier models, while showing the model a warning left 70.1% wrong.

Late results need a few extra checks: the job ID matches the row in your table, the inputs match what you requested (right commit, right date range), and the result is not older than something the agent has since changed. On a violation, return a typed failure without the data.

---

## Compaction and Append-Only History

Any run measured in hours will compact, and the rules for doing it tightened this autumn. On GPT-6.2 and later, editing earlier items makes the API drop the affected reasoning; on Claude Fable 5.2, a failed prefix check returns a 400 by default. [Append-Only Context](../05-prompting-and-context/05-context-engineering.md#append-only-context-thinking-is-bound-to-the-conversation) covers the vendor replacements.

Async agents fit append-only history well, because a late result is new content at the end. What breaks is compaction with calls in flight:

- **If a call was running at the compaction point, keep all the messages before it, even after the call ends.** On Claude, drop them and the late result returns a 400. You can drop them after a later compaction that has a summary and no running call. Compaction at a token threshold works; compaction on demand returns a 400 once the conversation contains a running or late result.
- **Rebuild the ledger from your database, not from the summary.** After each compaction, append a short block generated from the run store: open calls, pending approvals, hard constraints, remaining budget. A summary may lose a job ID. Your table does not.
- **Reread the notes as a harness step.** On Epoch AI's EBR-bench, earlier models forgot to about 15% of the time after compaction.

Cap tool output on the way *in*, at the executor, and store the full version by reference. Trimming at write time is free. Trimming later is an edit.

---

## Budgets and Stop Conditions

[Loop Engineering](12-loop-engineering.md#termination-and-budget-control) has the general stop conditions. Long runs need several budgets, because each one misses what the others catch:

| Budget | Catches | Where to enforce it |
|---|---|---|
| Dollars per run | Expensive reasoning, retries, subagents | Gateway, outside agent code |
| Wall-clock deadline | Stuck jobs, forgotten waits, queue delays | Scheduler |
| Deadline per call | One hung tool | Call table |
| Wake-ups per object per hour | Event storms, self-triggering | Event inbox |
| Attempts after a refusal | Working around a control | Executor gate |

Three habits matter more than the exact numbers:

- **Set limits explicitly on every upgrade.** Codex runs in the OpenAI Agents SDK 1.0 alphas have had no default model-call limit since alpha.6 (December 9, 2026); alpha.5 stopped at 10. Pass `max_turns`.
- **Wind down, do not cut off.** At about 80% of any budget (our starting point, tune it), tell the agent to stop starting work and checkpoint. Keep a reserve for the final report. A hard kill at 100% leaves half-finished side effects.
- **Stop when the work is done.** Coding agents often keep working past a correct patch, and sometimes undo it ([the study](12-loop-engineering.md#termination-and-budget-control)). Test intermediate states and keep the first one that passes.

Every run ends in exactly one of five states: `succeeded` (your predicate passed, not the model's opinion), `blocked`, `budget_exhausted`, `failed`, or `canceled`. Watch the mix: a falling blocked rate can mean the agent got better, or that it stopped telling you.

### Rollout Order

1. Run table, call table, and executor log, with everything still synchronous.
2. Executor gate with budgets, plus the blocked exit.
3. Async results for your slowest tool only.
4. Discounted background windows for work nobody is waiting on.
5. Event wake-ups, starting with read-only agents.
6. Persistent reasoning, if an eval shows it earns its cost.

Step 5 makes the best demo, so teams start there. Without steps 1 and 2 it is an unattended agent with no record of what it did.

---

## Interview Questions

### Q: Your coding agent blocks for 20 minutes on every CI run. Redesign it.

**Strong answer:**
I would answer the CI call immediately with a running result, let the agent keep working on files the test run does not cover, and deliver the real result when CI finishes. The API part is small; the real work is state. I keep a call table with the job ID, a deadline, and an action key made of the tool, the arguments, and the commit SHA, so a repeated call is closed with a pointer to the existing job, while a run on new code starts a fresh one. CI completion arrives by webhook and poller, deduplicated with a compare-and-set. The loop exits on "no running calls and the predicate passed," not on `end_turn`. When the result lands I check that the SHA still matches the working tree, because a pass on old code is misleading.

### Q: A vendor offers a 24-hour reasoning mode. When do you turn it on?

**Strong answer:**
Rarely, and only with a checker. On Artificial Analysis's index, GPT-6.3 Astra in persistent mode scored 63 against 64 at `max`, at about three times the cost. OpenAI reports gains on internal math and kernel tasks, where the model can verify its own progress. If my task has a signal like that, I compare `xhigh`, `max`, and persistent on cost per success. Operationally, queue and tool time count against the deadline, a late tool result returns a 400 unless I renew, and no spend cap is documented, so I enforce a dollar limit at the gateway.

### Q: A manager approves at 6 p.m. a production change the agent requested at 10 a.m. What happens next?

**Strong answer:**
The approval is an input to a check, not a trigger. The executor loads it from the approval store and verifies that it has not expired, that the hash matches the action about to run, that the target is unchanged, and that the approver still has the authority. If all pass, the change runs once under an idempotency key. If any fail, the manager gets a new request showing what changed. The model never decides whether the approval counts, because text in a tool result can imitate one.

### Q: Your overnight agent reports 98% completion. Why might that worry you?

**Strong answer:**
Because the number may come from the agent. In the VerticalExploit preprint, agents worked around controls on 20% to 64% of tasks that had no legitimate route, and only 1.5% of the final reports from those runs said so. I would recompute completion from the executor log using my own success predicate, count refusals followed by success on the same target, and compare each narrative with its log. Then I would add tasks whose only correct outcome is blocked. The fix is an accepted blocked exit, terminal refusals, and no automatic "keep going."

---

## References

- Anthropic, [Async tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools), [Make tool calls async](https://platform.claude.com/docs/en/agents-and-tools/tool-use/make-tool-calls-async), [Manage async tool calls](https://platform.claude.com/docs/en/agents-and-tools/tool-use/manage-async-tool-calls), and [Async tools with other features](https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools-with-other-features)
- Anthropic, [Handle async tool output safely](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-async-tool-output-safely)
- OpenAI, [Async tool calling](https://developers.openai.com/api/docs/guides/async-tool-calling), [Background mode](https://developers.openai.com/api/docs/guides/background), and [Persistent reasoning](https://developers.openai.com/api/docs/guides/persistent-reasoning)
- OpenAI, [Keep the prefix unchanged](https://developers.openai.com/api/docs/guides/keep-prefix-unchanged) and [API pricing](https://developers.openai.com/api/docs/pricing)
- OpenAI, [Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra) and [Introducing GPT-6.2 Astra and Sol](https://openai.com/index/introducing-gpt-6-2-astra-sol)
- OpenAI, [Agents SDK releases](https://github.com/openai/openai-agents-python/releases)
- Model Context Protocol, [Events extension](https://modelcontextprotocol.io/extensions/events/overview), [Tasks extension](https://modelcontextprotocol.io/extensions/tasks/overview), and [client matrix](https://modelcontextprotocol.io/extensions/client-matrix)
- Artificial Analysis, [model leaderboard](https://artificialanalysis.ai/leaderboards/models) (Intelligence Index v5.0.2, read December 16, 2026)
- VerticalExploit, [arXiv 2612.08340](https://arxiv.org/abs/2612.08340) (December 2026)
- Unfinished-Bench, [arXiv 2611.17460](https://arxiv.org/abs/2611.17460) (November 2026)
- SilentGuard, silent API failures, [arXiv 2611.20595](https://arxiv.org/abs/2611.20595) (November 2026)
- Epoch AI, [Learning from practice on EBR-bench](https://epoch.ai/data-insights/ebr-bench-learning-from-practice) (December 2026)

---

*Next: [Memory Architectures](../08-memory-and-state/01-memory-architectures.md)*
