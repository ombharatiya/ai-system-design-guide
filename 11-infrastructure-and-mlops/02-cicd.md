# CI/CD for LLM Applications

Deploying LLM applications requires adapting traditional CI/CD practices for AI-specific concerns like model evaluation, prompt testing, and quality gates.

## Table of Contents

- [LLM CI/CD Challenges](#llm-cicd-challenges)
- [Pipeline Architecture](#pipeline-architecture)
- [Testing Stages](#testing-stages)
- [Quality Gates](#quality-gates)
- [Deployment Strategies](#deployment-strategies)
- [Rollback Procedures](#rollback-procedures)
- [Interview Questions](#interview-questions)
- [References](#references)

---

## LLM CI/CD Challenges

### What Makes LLM Deployments Different

| Traditional CI/CD | LLM CI/CD |
|-------------------|-----------|
| Binary tests (pass/fail) | Probabilistic evaluation |
| Fast tests | Slow, expensive evaluations |
| Deterministic outputs | Non-deterministic outputs |
| Code changes only | Prompt + model + data changes |
| Version control obvious | Prompt versioning complex |

### Change Types

| Change Type | Risk | Testing Required |
|-------------|------|------------------|
| Prompt text | Medium | Regression + quality eval |
| System prompt | High | Full evaluation suite |
| Model version (including forced migrations) | High | Comprehensive benchmark + API contract tests |
| RAG index | Medium | Retrieval + quality eval |
| Parameters (effort, thinking, max tokens) | Medium | Quality and cost sampling |
| Provider-side change under the same model ID | Medium-High | Scheduled evals against production model IDs |
| SDK or framework major version | Medium | Contract tests on the request actually sent |
| Agent, editor or VCS config in the repo | High | Security review; treat as executable code |

The last four rows are the ones 2026 made non-optional. Agent and VCS config gets its own gate in [Stage 5](#stage-5-supply-chain-and-agent-config-gates); the other three:

- **Sampling parameters are gone on Claude.** Under Anthropic API version `2026-10-21` (October 21, 2026), any `temperature`, `top_p` or `top_k` returns 400 on every Claude model, even at the default value; before that the 400 applied to non-default values on Claude 4.7 and later models, and Python SDK 1.0 (August 20, 2026) had already removed the parameters from the Messages methods. GPT-6 Astra and the GPT-6.2 and 6.3 models do not take temperature, `top_p` or logprobs either, and Gemini 4 Carbon silently ignores the sampling fields, which is worse for a test suite than an error. "Set temperature to 0 for reproducible CI" no longer works; reasoning effort is the main knob, and its defaults change between versions (Claude Opus 5.5 defaults to `medium`, Claude Fable 5.2 to `high` in the API but `medium` in Claude Code, and OpenAI does not state GPT-6.3 Astra's), so set it explicitly. Assert on structured fields and semantic checks, not exact strings.
- **The model can change under a fixed ID.** OpenAI fixed an image-encoding bug in `gpt-6-sol` and `gpt-6-luna` on September 25, 2026 without changing the IDs, so image evals run before that date no longer describe what those endpoints do. DeepSeek swapped the build behind `deepseek-flash` twice in two months (October 17 and December 14). Coding-agent CLIs also swap default models in point releases: Codex 0.178.0 (December 15) starts new chats on GPT-6.3 Astra for eligible accounts with no model configured, 4x the list price of the GPT-6.2 Sol default it had in November, so pin the model in CI. Other defaults move too. Since Claude Code 2.1.302 (October 16), `claude -p` and Agent SDK sessions with no permission mode set start in `default` mode on third-party providers, with telemetry off, or on a fresh install; since 2.1.337 (December 4) they exit 1 when auto mode could not check an action; and Codex 0.175.0 removed `codex cloud` and `codex apply` and limited `-c` overrides to legacy keys. Set the mode explicitly and treat a CLI upgrade as a change under test. Run the eval suite on a schedule against the exact IDs production uses, not only on your own commits.
- **SDK majors break test harnesses silently.** The Anthropic SDK 1.0 and OpenAI SDK 3.0 (August 12) moved to `httpx2`. Per Anthropic's migration guide, OpenTelemetry instrumentation, `respx` and `vcrpy` can miss calls unless you call `httpx2.alias_httpx()`, so recorded-response tests may hit the live API or trace nothing while still passing. The next Anthropic majors (Python 2.0.0, TypeScript 1.0.0, Go 2.0.0 and others, October 21) send API version `2026-10-21` by default, so a dependency bump alone turns any leftover sampling parameter into a 400, and they are relicensed from MIT to Apache 2.0, which your license scanner should flag for review rather than block.

---

## Pipeline Architecture

### Full Pipeline

```
┌─────────────────────────────────────────────────────────────────┐
│                       LLM CI/CD PIPELINE                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────┐                                               │
│  │   Commit     │                                               │
│  │   Trigger    │                                               │
│  └──────┬───────┘                                               │
│         │                                                        │
│         ▼                                                        │
│  ┌──────────────┐                                               │
│  │   Validate   │ ─── Prompt syntax, config validation         │
│  └──────┬───────┘                                               │
│         │                                                        │
│         ▼                                                        │
│  ┌──────────────┐                                               │
│  │ Unit Tests   │ ─── Fast, deterministic tests                │
│  └──────┬───────┘                                               │
│         │                                                        │
│         ▼                                                        │
│  ┌──────────────┐                                               │
│  │  Golden Set  │ ─── Known input/output pairs                 │
│  │    Tests     │                                               │
│  └──────┬───────┘                                               │
│         │                                                        │
│         ▼                                                        │
│  ┌──────────────┐                                               │
│  │   LLM Eval   │ ─── Quality scoring, regression detection    │
│  │   (Sampled)  │                                               │
│  └──────┬───────┘                                               │
│         │                                                        │
│         ▼                                                        │
│  ┌──────────────┐                                               │
│  │ Quality Gate │ ─── Pass/fail based on thresholds            │
│  └──────┬───────┘                                               │
│         │                                                        │
│    ┌────┴────┐                                                  │
│    ▼         ▼                                                  │
│ ┌──────┐ ┌───────┐                                             │
│ │Canary│ │Blocked│                                             │
│ │Deploy│ │       │                                             │
│ └──┬───┘ └───────┘                                             │
│    │                                                            │
│    ▼                                                            │
│ ┌──────────────┐                                               │
│ │  Production  │                                               │
│ │  Monitoring  │                                               │
│ └──────────────┘                                               │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Testing Stages

### Stage 1: Static Validation

```python
class PromptValidator:
    def validate(self, prompt_config: dict) -> ValidationResult:
        errors = []
        
        # Required fields
        if not prompt_config.get("system_prompt"):
            errors.append("Missing system_prompt")
        
        # Template syntax
        try:
            Template(prompt_config["user_template"]).substitute({})
        except KeyError:
            pass  # Expected for templates with variables
        except ValueError as e:
            errors.append(f"Invalid template syntax: {e}")
        
        # Token limits
        system_tokens = count_tokens(prompt_config.get("system_prompt", ""))
        if system_tokens > 4000:
            errors.append(f"System prompt too long: {system_tokens} tokens")
        
        return ValidationResult(
            valid=len(errors) == 0,
            errors=errors
        )
```

### Stage 2: Unit Tests

```python
class PromptUnitTests:
    def test_template_rendering(self):
        prompt = PromptTemplate(SYSTEM_PROMPT, USER_TEMPLATE)
        
        rendered = prompt.render(
            query="test query",
            context="test context"
        )
        
        assert "test query" in rendered
        assert "test context" in rendered
        assert len(rendered) < 10000  # Token limit
    
    def test_output_parsing(self):
        parser = OutputParser()
        
        valid_output = '{"answer": "test", "confidence": 0.9}'
        result = parser.parse(valid_output)
        assert result["answer"] == "test"
        
        invalid_output = "not json"
        with pytest.raises(ParseError):
            parser.parse(invalid_output)
```

### Stage 3: Golden Set Tests

```python
class GoldenSetRunner:
    def __init__(self, golden_set: list[dict]):
        self.golden_set = golden_set
    
    async def run(self, llm_client) -> TestResults:
        results = []
        
        for example in self.golden_set:
            response = await llm_client.generate(example["input"])
            
            # Exact match for deterministic outputs
            if example.get("exact_match"):
                passed = response == example["expected"]
            # Contains check for flexible outputs
            elif example.get("must_contain"):
                passed = all(
                    phrase in response 
                    for phrase in example["must_contain"]
                )
            # LLM judge for quality
            else:
                passed = await self.judge_quality(
                    response, example["expected"]
                )
            
            results.append(TestResult(
                input=example["input"],
                expected=example["expected"],
                actual=response,
                passed=passed
            ))
        
        return TestResults(
            total=len(results),
            passed=sum(1 for r in results if r.passed),
            failed=[r for r in results if not r.passed]
        )
```

### Stage 4: LLM Evaluation

```python
class LLMEvaluationStage:
    def __init__(self, eval_set: list[dict], sample_rate: float = 0.1):
        self.eval_set = eval_set
        self.sample_rate = sample_rate
        self.evaluator = LLMEvaluator()
    
    async def run(self, llm_client) -> EvalResults:
        # Sample for cost efficiency
        sample = random.sample(
            self.eval_set,
            int(len(self.eval_set) * self.sample_rate)
        )
        
        scores = []
        for example in sample:
            response = await llm_client.generate(example["input"])
            
            score = await self.evaluator.evaluate(
                query=example["input"],
                response=response,
                reference=example.get("reference"),
                criteria=["relevance", "accuracy", "helpfulness"]
            )
            scores.append(score)
        
        return EvalResults(
            sample_size=len(sample),
            avg_relevance=np.mean([s["relevance"] for s in scores]),
            avg_accuracy=np.mean([s["accuracy"] for s in scores]),
            avg_helpfulness=np.mean([s["helpfulness"] for s in scores])
        )
```

Keep the eval harness portable. Hosted eval products churn like everything else: OpenAI shut down its hosted Evals platform on November 30, 2026, datasets and graders included, and points users to Promptfoo, which is now part of OpenAI and remains MIT-licensed (since 0.127.0 it needs Node 22.22.2+, 24.15+ or 26+, so check your runner image). Store datasets, graders and thresholds in your repo in a tool-neutral format so the gate survives a vendor change. For a worked example of the full gate, see the [eval-gated CI/CD case study](../16-case-studies/18-eval-gated-cicd.md).

### Stage 5: Supply-Chain and Agent-Config Gates

AI repositories now carry executable configuration that ordinary code review skims past, and attackers target it deliberately:

| Surface | 2026 incident | Gate |
|---------|---------------|------|
| Agent and editor auto-run config (`.claude/settings.json` hooks, `.vscode/tasks.json` folder-open tasks) | Mini Shai-Hulud used these hooks by April 30; the ChainDrop npm worm (August 4) reused them across 444 packages and 2,212 versions (StepSecurity) and harvested OpenAI, Anthropic, Cursor, Codex and Gemini tokens | CODEOWNERS review on these paths; fail CI when a new hook or auto-run task appears |
| Repository `.git/config` (`core.fsmonitor`, `core.hooksPath`, filters) | GitSpawn (Manifold, September 2): seven CLI coding agents ran attacker commands outside their sandboxes on background git calls | Run agent-initiated git with `-c core.fsmonitor=false`; never trust a `.git` directory that arrived outside a clone |
| SHA-pinned agent plugins | Plugin4Shell (AIR Security, September 17): a branch named like the pinned SHA swapped approved code; fixed in Claude Code 2.1.179 and Codex 0.146.0 | Verify the checked-out tree matches the pin after checkout |
| Dependencies with silent upstream fixes | Hacktron (disclosed September 13): in late July, Claude Opus 5 turned a libheif overflow, fixed upstream without a CVE, into a working exploit in about 3 hours; chained with an SSO misconfiguration it gave RCE on OpenAI's community forum | Patch on upstream fixes, not CVE announcements; rebuild base images on a schedule |
| Malicious release of a trusted package | `agent-framework` 1.26.1 and 1.26.2 on PyPI (November 17) were not built from Microsoft's repo; a `.pth` hook stole environment credentials and, in 1.26.2, GitHub Actions OIDC tokens. `zotero-mcp-server` 0.18.1 (December 10) shipped a downloader with valid Trusted Publishing provenance after the maintainer's account was taken over | Pin by hash and apply a cooldown before new versions are admitted. A `.pth` file runs on any Python start, so not importing the package does not protect you; provenance proves where a build ran, not that the source is safe |
| Transitive dependency with no fix | `orjson` 3.10.6 to 3.13.0 has critical heap overflows (disclosed December 8 and 10) and no fixed release; vLLM 0.35.0 and SGLang 1.0.0 both still pull it in | Scan the resolved lockfile and image, not the top-level requirements; replace with `json`, `jiter` or the `meteorjson` fork where the code is yours |
| `pull_request_target` workflows | The classic way to run fork code next to repository secrets, and a common trigger for AI review bots. GitHub blocks it by default in affected public repositories since December 2 (private repositories and Enterprise Server are unchanged) | Use `pull_request`; if a policy re-enables the event, scope it to named workflow files that never check out fork code |

Floors and patch order live in [Patching the AI Stack](../12-security-and-access/03-patching-and-secure-defaults.md). The exploit window is now measured in hours. Google moved Chrome from 4-week to 2-week releases on September 8, 2026, citing AI-driven patch volume. The CI implication: dependency and base-image freshness becomes a gate with an SLA, and agent configuration gets the same review as code because it is code.

Decide deliberately who may approve those paths. Since October 28, 2026, Copilot code review approvals are generally available: when an admin turns them on (they are off by default), a Copilot approval counts toward required reviews, repository admins choose which file paths Copilot may approve, and pushing new commits dismisses the approval. AI review is a useful extra gate, but exclude agent config, CI workflows and dependency manifests from AI approval and keep a human CODEOWNER required there, since those are exactly the files an injected or compromised agent would want to change. The [agentic security chapter](../07-agentic-systems/09-agentic-security-and-sandboxing.md) covers the runtime side.

---

## Quality Gates

### Gate Configuration

```python
class QualityGate:
    def __init__(self, thresholds: dict):
        self.thresholds = thresholds
    
    def evaluate(self, results: dict) -> GateResult:
        failures = []
        
        # Golden set pass rate
        if results["golden_pass_rate"] < self.thresholds["golden_pass_rate"]:
            failures.append({
                "metric": "golden_pass_rate",
                "actual": results["golden_pass_rate"],
                "threshold": self.thresholds["golden_pass_rate"]
            })
        
        # Quality scores
        for metric in ["relevance", "accuracy", "helpfulness"]:
            if results.get(f"avg_{metric}", 0) < self.thresholds.get(metric, 0):
                failures.append({
                    "metric": metric,
                    "actual": results.get(f"avg_{metric}"),
                    "threshold": self.thresholds[metric]
                })
        
        # Regression detection
        if results.get("regression_detected"):
            failures.append({
                "metric": "regression",
                "details": results["regression_details"]
            })
        
        return GateResult(
            passed=len(failures) == 0,
            failures=failures
        )

# Example thresholds
QUALITY_THRESHOLDS = {
    "golden_pass_rate": 0.95,  # 95% of golden tests must pass
    "relevance": 4.0,          # Average score >= 4.0/5.0
    "accuracy": 4.0,
    "helpfulness": 3.5
}
```

---

## Deployment Strategies

### Canary Deployment

```python
class CanaryDeployer:
    def __init__(
        self,
        initial_percentage: int = 5,
        increment: int = 10,
        bake_time_minutes: int = 30
    ):
        self.initial_percentage = initial_percentage
        self.increment = increment
        self.bake_time = bake_time_minutes
    
    async def deploy(self, new_version: str):
        # Start canary
        await self.router.set_canary(new_version, self.initial_percentage)
        
        percentage = self.initial_percentage
        while percentage < 100:
            # Wait for bake time
            await asyncio.sleep(self.bake_time * 60)
            
            # Check canary health
            metrics = await self.get_canary_metrics(new_version)
            
            if not self.is_healthy(metrics):
                await self.rollback(new_version)
                raise CanaryFailedError(metrics)
            
            # Increment traffic
            percentage = min(100, percentage + self.increment)
            await self.router.set_canary(new_version, percentage)
        
        # Full rollout
        await self.router.promote_canary(new_version)
```

### Shadow Deployment

```python
class ShadowDeployer:
    async def shadow_test(
        self,
        new_version: str,
        duration_hours: int = 24
    ):
        # Run new version in shadow mode
        await self.enable_shadow(new_version)
        
        # Collect comparison data
        start = datetime.now()
        while datetime.now() - start < timedelta(hours=duration_hours):
            await asyncio.sleep(60)
            
            comparison = await self.compare_outputs()
            if comparison["divergence_rate"] > 0.1:
                await self.alert("High divergence in shadow test", comparison)
        
        # Analyze results
        return await self.generate_comparison_report(new_version)
```

### Model Migrations Are Deploys

Model changes now arrive on the vendor's calendar, not yours. Claude Sonnet 4.5 left the Claude API on November 30, 2026, and OpenAI shut down `gpt-5`, `gpt-5-mini`, `gpt-5-nano`, `gpt-5-pro`, `o3` and `o3-pro`, aliases included, on December 11. Next on the schedule: GPT-4o, GPT-4o mini, GPT-4.1 and GPT-4.1 mini, with fine-tunes of them, on January 14, 2027 (OpenAI points to `gpt-6-luna`), and Claude Opus 4.5 on the Claude API on January 22 (to Opus 5.5; Bedrock keeps it until May 23). Anthropic gives 60 days' notice. OpenAI states 6 months for GA models, 3 for specialized variants and as little as 2 weeks for previews, yet it gave those GA GPT-4o and GPT-4.1 snapshots about 3 months (notice on October 14) and moved the end of self-serve fine-tuning forward from January 6, 2027 to December 15, 2026, so plan for less than the stated minimum.

Put the calendar in CI. OpenAI's docs recommend a check that reads `shutdown_date` from the retrieve-model endpoint for both the model you use and its named replacement: a date means plan the migration, `null` means none is announced, and a missing field means check the deprecations page by hand. Other vendors need a scheduled diff of their deprecation pages.

The newest models also change the API contract, so a migration can fail on request shape before quality is even measured:

- Claude Fable 5.2, Opus 5.5 and Sonnet 5.5 return 400 on `tool_choice` of `any` or `tool`; use `auto` with strict tools or structured outputs.
- Fable 5.2 and Opus 5.5 thinking cannot be disabled, and on Sonnet 5.5 `thinking: {"type": "disabled"}` returns 400 (the lowest setting is `between_tools`).
- Thinking blocks are bound to the model and conversation: blocks another model cannot read are dropped silently, and editing history before a thinking block returns 400 (on every account with Fable 5.2, on accounts created on or after August 31, 2026 with the 5.5 models). Replaying a transcript recorded on the old model is not a valid test of the new one.
- GPT-6.2 and later reject effort `none`, take no temperature, `top_p` or logprobs, and need the Responses API for tools (Chat Completions still works without them).
- On those same models, editing earlier conversation items drops the affected reasoning, and top-level `instructions` bill at the uncached rate even on a cache hit. Nothing errors, so add a contract test that asserts on `input_transformations` and on cached-token counts.

Treat a model bump exactly like a code deploy: run the full eval suite on the new ID, contract-test the request your client actually sends, shadow it on production traffic, then canary with the same rollback triggers as any release. Keep the outgoing model as the rollback target until its retirement date, and put that date in the deploy calendar.

---

## Rollback Procedures

### Automated Rollback

```python
class AutoRollback:
    def __init__(self, rollback_thresholds: dict):
        self.thresholds = rollback_thresholds
    
    async def monitor_and_rollback(self, version: str):
        while True:
            metrics = await self.get_live_metrics(version)
            
            # Check error rate
            if metrics["error_rate"] > self.thresholds["error_rate"]:
                await self.trigger_rollback(version, "error_rate_exceeded")
                return
            
            # Check latency
            if metrics["p99_latency"] > self.thresholds["p99_latency"]:
                await self.trigger_rollback(version, "latency_exceeded")
                return
            
            # Check quality (sampled)
            if metrics.get("quality_score", 5) < self.thresholds["quality_score"]:
                await self.trigger_rollback(version, "quality_degradation")
                return
            
            await asyncio.sleep(60)
    
    async def trigger_rollback(self, version: str, reason: str):
        previous = await self.get_previous_version()
        await self.router.rollback_to(previous)
        await self.alert(f"Auto-rollback from {version}: {reason}")
```

---

## Interview Questions

### Q: How do you test prompt changes before production?

**Strong answer:**

"I use a multi-stage testing pipeline:

**Stage 1: Static validation.** Syntax check, token limits, template errors. Fast and cheap.

**Stage 2: Unit tests.** Template rendering, output parsing, deterministic behavior. Still fast.

**Stage 3: Golden set tests.** Known input/output pairs that must pass. Catches obvious regressions.

**Stage 4: LLM evaluation.** Sampled evaluation using LLM-as-judge. Measures quality dimensions (relevance, accuracy). More expensive but catches subtle issues.

**Quality gates:** All stages must pass thresholds. Golden set > 95% pass rate, quality scores > 4.0/5.0.

**Deployment:** Canary at 5% traffic, bake for 30 minutes, monitor metrics, gradually increase.

The key insight is that LLM outputs are non-deterministic, so testing must be statistical. I cannot guarantee 100% correctness, but I can ensure quality stays within acceptable bounds."

### Q: What triggers should cause automatic rollback?

**Strong answer:**

"I configure multiple rollback triggers:

**Error rate:** If errors exceed 5% for 5 consecutive minutes, rollback. This catches outright failures.

**Latency:** If P99 latency exceeds SLA (e.g., 10s) for 10 minutes, rollback. This catches performance regressions.

**Quality score:** If sampled quality score drops below 3.5/5.0, rollback. This catches subtle quality degradation.

**User signals:** If negative feedback rate spikes 2x baseline, investigate and potentially rollback.

**Implementation:**
- Prometheus alerts trigger rollback script
- Automatic notification to team
- Rollback to last known good version
- Block further deploys until investigated

The key is fast detection and action. A bad prompt in production for 10 minutes is acceptable. For 10 hours is not."

### Q: Your provider is retiring the model your product runs on in 60 days. How do you migrate safely?

**Strong answer:**

"I treat it as a planned deploy with a hard deadline, in four steps.

**1. Contract first.** Before measuring quality, I check that the request still works. Fable 5.2, Opus 5.5 and Sonnet 5.5 reject forced `tool_choice` (Haiku 5.5 accepts it but skips thinking), Sonnet 5.5 rejects `thinking: disabled`, and GPT-6.2 and later take no temperature and no effort `none`. I run contract tests on the exact request my client sends and fix the shape (strict tools or structured outputs instead of forced tool calls, effort instead of temperature).

**2. Eval on the new ID.** Full golden set plus sampled LLM-judge evals, with cost and latency recorded, because default effort and thinking behavior differ between versions and change the bill as much as the quality. I do not reuse transcripts generated by the old model as multi-turn fixtures, since newer Claude models drop or reject thinking blocks from other models.

**3. Shadow, then canary.** Shadow real traffic for divergence, then canary with the usual rollback triggers. The old model stays the rollback target until the retirement date.

**4. Fix the process.** Retirement dates go into a registry keyed by model and platform, because the same model retires months apart on different clouds, a CI job checks the vendor's published date daily because dates move in both directions, and scheduled evals run against production model IDs so a silent provider-side change gets caught too.

Sixty days is enough if the pipeline exists. It is not enough if the eval suite has to be built during the migration."

---

## References

- ML Ops: https://ml-ops.org/
- LangSmith: https://docs.smith.langchain.com/
- Promptfoo: https://www.promptfoo.dev/
- OpenAI deprecations: https://developers.openai.com/api/docs/deprecations
- Anthropic model deprecations: https://platform.claude.com/docs/en/about-claude/model-deprecations
- OpenAI, keeping the prompt prefix unchanged: https://developers.openai.com/api/docs/guides/keep-prefix-unchanged
- GitHub, `pull_request_target` blocked by default: https://github.blog/changelog/2026-11-02-pull_request_target-blocked-by-default-december-2/
- Trail of Bits, orjson vulnerabilities: https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/
- Socket, agent-framework PyPI compromise: https://socket.dev/blog/agent-framework-pypi-package-compromised-with-credential-stealer
- Socket, Zotero MCP server compromise: https://socket.dev/blog/zotero-mcp-compromise
- StepSecurity, ChainDrop npm worm: https://www.stepsecurity.io/blog/chaindrop-npm-worm
- AIR Security, Plugin4Shell: https://www.air.security/blog-posts/plugin4shell

---

*Previous: [LLM Infrastructure](01-llm-infrastructure.md) · Next: [AI Gateways and Model Routing](03-ai-gateways-and-model-routing.md)*
