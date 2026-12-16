# OpenCoder: AI Coding Agents Landscape

The AI coding agent landscape has exploded and then consolidated. By December 2026 it has three clear shapes: terminal agents backed by labs or large communities (Claude Code, Codex CLI, OpenCode, Antigravity CLI, Kiro CLI), IDE agents owned by companies that also build models (Cursor joined SpaceX in August 2026 and became Grok Build on November 30; Cognition bought Windsurf in July 2025 and renamed it Devin Desktop in June 2026), and a split architecture where the vendor runs the control plane while your infrastructure runs the code. This guide covers open-weight coding models, agentic IDEs, open-source agents, and how to choose the right tool for your engineering workflow.

## Table of Contents

- [The AI Coding Landscape (2026)](#the-ai-coding-landscape-2026)
- [Open-Weight Coding Models](#open-weight-coding-models)
- [AI-Native IDEs](#ai-native-ides)
- [Open-Source Coding Agents](#open-source-coding-agents)
- [Benchmark Deep Dive](#benchmark-deep-dive)
- [Cost Comparison](#cost-comparison)
- [Selection Guide](#selection-guide)
- [Production Architecture](#production-architecture)
- [Interview Questions](#interview-questions)
- [References](#references)

---

## The AI Coding Landscape (2026)

The coding AI landscape has three distinct layers:

```mermaid
flowchart TB
    subgraph L3["Layer 3: Coding agents (autonomous, multi-turn)"]
        A1["Claude Code (Anthropic)"]
        A2["Codex CLI (OpenAI, Apache-2.0)"]
        A3["OpenCode, OpenHands, Cline (open source)"]
        A4["Devin (Cognition)"]
    end
    subgraph L2["Layer 2: AI IDEs and platforms (developer in the loop, plus cloud agents)"]
        B1["Grok Build (SpaceX, formerly Cursor)"]
        B2["Devin Desktop (Cognition, formerly Windsurf)"]
        B3["GitHub Copilot"]
        B4["Google Antigravity"]
    end
    subgraph L1["Layer 1: Coding models"]
        C1["Claude Opus 5.5, Sonnet 5.5, Haiku 5.5, Fable 5.2"]
        C2["GPT-6.3 Astra, GPT-6.2 Sol, GPT-6.1 Terra"]
        C3["Gemini 4 Neon, Carbon and Hydrogen, Grok 4.7, Muse Ember 1.1"]
        C4["Open weights: Kimi K3.1 Pro, DeepSeek V4.1-Flash, Amazon Ergo, GLM-5.3, MiMo-V2.6, Qwen4-35B-A3B"]
    end
    L3 --> L1
    L2 --> L1
```

The layers are blurring. IDE vendors train their own models (Composer in Grok Build, Cognition's SWE-2.1, trained with reinforcement learning on Kimi K3), lab agents ship IDE extensions, and the Vercel AI SDK 7's experimental `HarnessAgent` treats whole coding harnesses as pluggable dependencies.

---

## Open-Weight Coding Models

These models can be self-hosted, fine-tuned, and deployed without any API dependency. Read the license before the model card: in 2026 several "open" coding-capable models carry commercial gates.

<a id="the-current-open-weight-frontier-november-2026"></a>
### The Current Open-Weight Frontier (December 2026)

Scores are the Artificial Analysis (AA) Intelligence Index v5.0.2, best published effort, read December 16, 2026.

| Model | Released | Total / active params | License | Coding-relevant notes |
|-------|----------|-----------------------|---------|-----------------------|
| Moonshot Kimi K3.1 Pro | Weights Nov 4, 2026 (API Oct 23) | 2.8T / 104B | Kimi K3.1-Pro License: separate agreement for a MaaS business above US$20M revenue in 12 months; product must display the model name above 100M MAU or US$20M revenue | AA 47, the top open-weight score; Terminal-Bench 4.1 59.7% (Claude Code, max). About 1.56 TB of weights; API $2/$10 per 1M |
| DeepSeek V4.1-Flash-1214 | Dec 14, 2026 | 552B; 8B active in prefill, 16B in decode | MIT | AA 41, the best score with no license conditions. It replaced build 1017 in place behind `deepseek-flash`, so self-host or use a host that names the date if you need a fixed build |
| Amazon Ergo 1.0 | Dec 1, 2026 | 1.1T / 55B, text only | Amazon Ergo Open-Weights License: separate agreement for MaaS operators above US$20M revenue | AA 38, the top US-origin open-weight score; 33.94% on Terminal-Bench 4.1 (mini-swe-agent). Bedrock $1/$3 per 1M; one fixed reasoning level |
| Tencent Hy4 | Weights Nov 20, 2026 | 770B / 49B | Tencent Hy License: a MaaS business needs a separate license above US$50M revenue in any 12 months, or for a product above 100M MAU | AA 35; 37.88% on Terminal-Bench 4.1 (Claude Code, max). Only the August preview checkpoint is Apache 2.0 |
| Ling 3.2 Flash | Dec 7, 2026 | 560B / 25B | MIT | AA 33; 1M context through YaRN over a 262K native length |
| Z.ai GLM-5.3 | Weights Aug 28, 2026 | 744B / 40B | MIT, plus a security review for MaaS providers above US$10B revenue in 12 months | AA 32; API $1.40/$4.40 per 1M; 211/272 on the SWE-Bench Pro v2 private set. GLM-5.4 (AA 42) is API-only for now |
| Thinking Machines Inkling 2 Small | Nov 12, 2026 | 594B / 17B | Apache 2.0 | AA 31, the best Apache 2.0 model of US origin; needs at least 500 GB of aggregate VRAM |
| Xiaomi MiMo-V2.6-Pro / -Flash | Sep 21, 2026 | 1.02T / 42B; 309B / 15B | MIT | AA 30 and 27; 1M context |
| Z.ai GLM-5.3-Flash | Aug 26, 2026 | 320B / 18B | MIT | AA 28; API $0.15/$0.50 per 1M |
| Mistral Large 4 | Open weights Oct 29, 2026 | About 1T / 49B (52B with embeddings) | Mistral Ecosystem Open-Weight License: **any** MaaS business needs a separate commercial license, with no revenue threshold | AA 26; API $0.70/$2.10 per 1M |
| Qwen4-35B-A3B | Dec 3 to 4, 2026 | 35B / 3B plus a 20B n-gram table | Apache 2.0 | AA 25; the new single-GPU default. Budget 20.5 GB of host RAM for the n-gram table (FP8); vLLM support is a nightly or the `vllm/vllm-openai:qwen4` image as of Dec 14 |
| Qwen3.8-Flash-Next | Aug 26, 2026 | 125B / 6B plus a 51B n-gram table | Qwen Community License 1.0 | Any MaaS or AI coding-assistant **business** needs a separate license from Qwen, with no revenue floor; purely internal use is exempt. AA 28 |
| Qwen3.8-27B | 2026 | 27B dense | Apache 2.0 | AA 20; also the base of Ternary Bonsai 2 27B (1.72 bits per weight, 5.95 GB) |
| IBM Granite 4.2 | Aug 25, 2026 | 3B / 8B / 30B dense | Apache 2.0 | 128K context (extendable to 512K); vendor-reported SWE-bench Verified 57 for the 30B |
| MiMo-V2.6-Distill-Qwen-9B | Sep 21, 2026 | 9B | MIT | Vendor-reported 61.1% SWE-bench Verified, 44.6% SWE-bench Pro |

**The license trap**: under the Qwen Community License 1.0, a startup building a coding agent on Qwen3.8-Flash-Next needs Alibaba's permission from day one, which is stricter than the license on Qwen's own 2.4T Qwen3.8 snapshot (gate above US$50M revenue). Mistral Large 4 does the same for anyone selling it as a service, at any revenue. A second trap appeared this winter: launch copy that says "open-weight" before there is a download. MiniMax-M4 (December 3) and GLM-5.4 (November 23) had API access and promised weights, but none were published as of December 16, 2026. Gate on the repository and the LICENSE file, not the announcement. Put license review in the model-selection checklist, next to evals.

**Reading the general-intelligence gap**: on AA Intelligence Index v5.0.2 (read December 16, 2026), the best open-weight model, Kimi K3.1 Pro, scores 47 and the best MIT model, DeepSeek V4.1-Flash-1214, 41, against 65 for Claude Fable 5.2 and 59 for Claude Opus 5.5 at max. So the gap is 18 points to the closed top, 24 if you need an unconditional license, and 12 from Opus 5.5 to K3.1 Pro. On Scale's clean SWE-Bench Pro v2 private set (September 2026), Kimi K3 and GLM-5.3 sat within about 3 to 4 points of Opus 5. Both can be true: open weights are close on well-scoped repository tasks and much further behind on broad, held-out evaluation, so test on your own task mix before assuming either number transfers.

### Older Small Models Still Used for Completions

The 2024-era coder models remain popular for low-latency fill-in-the-middle (FIM) completion on modest hardware, where agentic capability does not matter. The HumanEval+ numbers below are as reported in the Qwen2.5-Coder technical report (arXiv 2409.12186, Tables 5 and 16), except StarCoder2, which comes from its Hugging Face model cards. They are far behind current frontier models on agentic tasks.

| Model | Parameters | Context | HumanEval+ | License |
|-------|------------|---------|------------|---------|
| Qwen2.5-Coder-32B-Instruct | 32B | 128K | 87.2% | Apache 2.0 |
| Qwen2.5-Coder-7B-Instruct | 7B | 128K | 84.1% | Apache 2.0 |
| Qwen2.5-Coder-1.5B-Instruct | 1.5B | 32K | 66.5% | Apache 2.0 |
| DeepSeek-Coder-V2-Lite-Instruct | 16B MoE (2.4B active) | 128K | 75.6% | DeepSeek model license |
| StarCoder2-15B / 7B / 3B | 15B / 7B / 3B | 16K | 37.8% (15B base; 63.4% for StarCoder2-15B-Instruct-v0.1) | BigCode OpenRAIL-M |

```python
# Self-hosted with vLLM (use vLLM >= 0.35.0 on any endpoint untrusted clients reach:
# 37 published advisories are first fixed there)
from vllm import LLM

model = LLM(
    model="Qwen/Qwen2.5-Coder-32B-Instruct",
    tensor_parallel_size=2,  # 2× A100 80GB
)
response = model.generate("def fibonacci(n: int) -> list[int]:")
```

### Open Model Selection Guide

```
Low-latency completions (< 100ms) on a laptop or single GPU?
  → Qwen2.5-Coder-1.5B/7B or StarCoder2-3B (FIM-trained, mature tooling)

Agentic coding, single GPU, permissive license?
  → Qwen4-35B-A3B (Apache 2.0; check host RAM), Qwen3.8-27B or Granite 4.2 30B

Agentic coding on one 8-GPU node?
  → GLM-5.3-Flash or MiMo-V2.6-Flash (MIT); DeepSeek V4.1-Flash needs H200/B200-class memory

Best self-hosted quality, multi-node budget?
  → DeepSeek V4.1-Flash-1214 (MIT), or Kimi K3.1 Pro for the top score (check the license gate)

Building a coding-assistant product to sell?
  → Read the license first: Qwen Community License 1.0 requires a separate license
```

---

## AI-Native IDEs

### Cursor

**Now called:** Grok Build (since November 30, 2026) | **Docs:** docs.grok.com/build | **Base:** VS Code fork for the IDE; the rewritten Agents Window no longer uses VS Code internals

Cursor is the leading AI-native IDE. It became **part of SpaceX** in mid-August 2026 (reported at about $60B in SpaceX stock), and on November 30, 2026 the desktop app was renamed **Grok Build**; xAI's older terminal tool of the same name became its companion, running Cursor's agent harness. Existing sessions, the IDE, third-party models and automations that call `agent` carry over. Mention `@Build` instead of `@Cursor` in Slack, GitHub, Linear and Jira since December 7.

**The model-supply scare, and how it ended.** On August 28, 2026 OpenAI said it would stop supplying its models to Cursor because of the acquisition, with a proposed shutoff of November 12. It extended access on that day, and on December 2 announced an agreement with SpaceX that keeps OpenAI models in Grok Build and will expand access to Astra models, with stronger protections on how models and outputs are used. Nobody lost access, but customers spent three months not knowing. A change of control at your tool vendor is a supply risk: ask for contract terms on model access and data use, and keep a second harness working.

**Pricing changed shape.** Individual plans are now part of The X Subscription: Free, Plus $8, Premium $30, Super $100 and Ultra $200 per month before tax. The weekly pool in a paid plan covers only Grok and Composer models. Claude, GPT and Gemini bill at API list price from the first request on Premium and above, and are not available on Free or Plus. Teams and Enterprise pay list price plus $0.25 per 1M tokens on most third-party models, including with your own API key. Existing Pro, Ultra and Teams seats continue as legacy plans. Budget a seat **plus** metered tokens if your team runs Claude or GPT here.

| Feature | Description |
|---------|-------------|
| **Agent** | Multi-file agentic editing; Composer is now the name of Cursor's own coding model |
| **Tab** | Predictive completions |
| **Cloud agents** | Run on the vendor's infrastructure or, since Sep 2, 2026, on **Self-hosted Machines** (your own machines or team pools on AWS Lambda, Coder, Cloudflare, Daytona, Modal, Namespace, Vercel or E2B) |
| **Projects** (beta, Sep 10, 2026) | A coordinator agent plans work and delegates to parallel subagents, up to thousands; Cursor says new Projects users merge 30% more PRs (vendor-reported) |
| **Rollouts and Security Review** (Sep 23, 2026) | A monitor on every PR that tracks change health per environment as it deploys, and a PR scanner for exploitable bugs (Teams and Enterprise) |
| **Rules** | Project-level AI instructions in `.cursor/rules`, and `AGENTS.md` |
| **Model choice** | Anthropic, Google, OpenAI (up to GPT-6.3 Astra on December 16, 2026), xAI Grok and the in-house Composer models |

**Best for**: Frontend/full-stack developers who want agentic editing within a familiar GUI, and teams that want cloud agents without running the orchestration themselves.

**Limitations**: Closed-source; code goes to the vendor's servers unless you use Privacy Mode and self-hosted machines; ownership by a frontier-model company raises model-neutrality and data-governance questions for some buyers. A forked IDE also means a separate extension marketplace, which is a separate supply chain: on Oct 29, 2026, Cursor's marketplace served a trojanized Claude Code extension that Anthropic did not build ([details](../07-agentic-systems/09-agentic-security-and-sandboxing.md#the-developer-workstation-became-the-target)). Cursor's own account (November 13) traces it to an access key exposed by its inference provider, which opened a bucket of agent traces holding a few unredacted credentials. Allowlist publishers, pin extension versions, and treat stored agent traces as secrets.

### Devin Desktop (Cognition, formerly Windsurf)

**Docs:** docs.devin.ai/desktop | **Base:** VS Code fork | **Version:** 3.11.238 (Oct 30, 2026)

Windsurf was built by Codeium, bought by **Cognition**, the maker of Devin, in July 2025, and renamed **Devin Desktop** in v3.0.12 (June 2, 2026). Tutorials and procurement documents that still say "Windsurf" describe the same product line. Cognition raised over $3B at a $78B valuation (Dec 3, 2026). Its in-house coding model is SWE-2.1 (Nov 24), trained on Kimi K3; Cognition reports 50.0 on Terminal-Bench 4.1 against 24.2 for SWE-2, still below Claude Opus 5.5 (vendor-reported).

| Feature | Description |
|---------|-------------|
| **Agentic editing** | Called Cascade in the Windsurf era; not to be confused with the Cascade workflow in GitHub Copilot Fusion |
| **Flows** | Shared agent-and-developer sessions where the agent tracks your edits and actions as context; not to be confused with CrewAI Flows |
| **Model choice** | Multiple vendors' frontier models plus Cognition's own |
| **One vendor, two loops** | The IDE and the autonomous Devin agent come from the same company |

**Best for**: Teams that want a Grok Build-style IDE with model flexibility, and shops already buying Devin that want the IDE and the autonomous agent from one vendor.

### GitHub Copilot (Microsoft/OpenAI)

| Feature | Status (December 2026) |
|---------|---------------------|
| Completions | Still the market leader by install base |
| Coding agent | Assign an issue, get a PR (Copilot Workspace's preview ended in 2025) |
| Code review approvals | GA Oct 28, 2026: when an admin turns them on, Copilot approvals count toward required approvals (off by default); repository admins choose which paths it may approve; its approval is dismissed on new commits. |
| Code review effort and billing | **Max** and **Adaptive** effort GA Dec 15, 2026. GitHub's average estimates per review: Lite $0.25, Balanced $1.50, Max $10. The default moves from Balanced to Adaptive on Jan 14, 2027 (scheduled) and may pick Max, so set a maximum first. From Dec 30, 2026 (scheduled), reviews by members with no saved billing choice bill the organization that owns the repository |
| Agentic Workflows | GA Oct 28, 2026 on github.com (Free, Team, Enterprise): natural-language Markdown automations (issue triage, CI failure analysis, docs, tests) compile to Actions YAML and run on the Copilot CLI engine or another coding agent, read-only by default, in a sandboxed container behind the Agent Workflow Firewall, with "safe outputs" and a separate threat-detection job before changes apply |
| Assisted permissions | GA Oct 26, 2026 in Copilot CLI, the Copilot app and VS Code: an LLM auto-approves clearly safe command, file-path and URL requests and asks for the rest; admins can block Allow All while keeping Assisted |
| Computer use and dynamic workflows | Public preview Oct 1, 2026 in the Copilot CLI and app; workflows are code-defined stages with checkpoints for human review |
| Programmatic tool calling | Public preview Dec 10, 2026, off by default: the model writes a program that calls tools in a restricted local environment, and every inner call still passes permissions, hooks and the sandbox |
| Decision models | Public preview Dec 12, 2026: `copilot -p --decision` and `decisions.ask` in the SDK return typed answers for scripts and gates (see [Decision Models](../02-model-landscape/05-decision-models-and-decision-apis.md)) |
| VS Code harness | The Copilot harness is the default; the Local harness is deprecated and goes away in February 2027 (scheduled) |
| Copilot Fusion | GA Oct 28, 2026, on all plans. Routes each task across models with Standard, High and Max effort and Single, Cascade (a cheap model drafts, a quality gate escalates) or Critique (cross-family review) workflows, the modes first previewed as HydraFusion (Sep 30). Top row on Terminal-Bench 4.1 at 71.21% (read Dec 16), as a routed product |
| Local sandboxing | Per-project filesystem, network and credential limits in the Copilot app (public preview, Sep 23, 2026, off by default) |
| Model | Auto model selection with efficiency, balance and intelligence tiers; OpenAI, Anthropic and Google models available. The picker churns: Opus 4.8 and GPT-5.6 Terra left on Nov 16, and Fable 5, Haiku 4.5, Gemini 3.8 Flash, Gemini 4 Argon and Grok 4.6 on Dec 14 |
| Enterprise features | IP protection, org policies, code referencing controls |

**Best for**: Enterprise teams already on Microsoft/GitHub ecosystem.

**2026 reality**: Many developers prefer Grok Build or Claude Code for agentic work, but Copilot's enterprise controls and GitHub integration keep it dominant in large orgs. Two governance notes: Copilot was unpatched for Plugin4Shell at disclosure (Sep 17, 2026), and from Oct 1, 2026 credit-card and PayPal customers pay upfront for assigned seats. Since Oct 28, GitHub Enterprise Cloud customers working with a GitHub or Microsoft account team can get Copilot included for every licensed user, with Enterprise features and models but no monthly AI credits per seat: usage draws from a pooled enterprise budget, completions and next edit suggestions work without budget while chat, code review and Copilot in the cloud need it, and an exhausted budget never removes access. Non-licensed users can buy Copilot Standalone at $10 per user per month; self-serve customers cannot get the bundle yet. Cost governance for coding agents moves from counting seats to designing budgets.

### Google Antigravity

Antigravity is Google's agentic development platform, an **agent-first workspace** rather than a text editor. Antigravity 2.0 (May 19, 2026) made it a product family: a desktop app for coordinating multiple local agents, the IDE, an **Antigravity CLI** and an SDK.

| Feature | Detail |
|---------|--------|
| **Agent Manager** | A dedicated view to launch, watch, and steer multiple async coding agents instead of editing files one at a time |
| **Planning + artifacts** | Agents produce a plan and reviewable artifacts (diffs, task lists, live browser sessions) before and during execution |
| **Built-in browser** | Agents can run and visually test the UI they build |
| **Model optionality** | Gemini models by default, with support for Anthropic Claude and open models |
| **Enterprise** | Included in eligible Gemini Enterprise Standard and Plus subscriptions since Aug 20, 2026, with sandbox and policy limits on browser and MCP permissions, budget caps, central audit logging, Workforce Identity Federation, and extensions for VS Code, Visual Studio, JetBrains, Zed and Xcode |
| **API agent** | `antigravity-preview-09-2026` replaced `antigravity-preview-05-2026` on Sep 17 (the May version was scheduled to shut down Oct 5, 2026) with breaking tool changes: PascalCase parameters, line-range edits instead of full rewrites, new `find_by_name` and `grep_search` tools |

The harness defaults to Gemini 4 Neon since Nov 18, 2026 on Google AI Pro, Ultra and Gemini Enterprise, with an Orchestrator that plans on Neon and implements on Gemini 4 Hydrogen. Version 2.41.1 (Dec 15) is current; releases since mid-November added SSH hosts, GitHub pull requests, subagent workflows written in Python, personal Gemini API keys and OpenTelemetry export.

Google positions the Antigravity CLI as the successor to Gemini CLI, which it replaced for free, Google AI Pro and Ultra users on June 18, 2026. Gemini CLI still ships (v0.74.0, Dec 15, 2026) for Gemini Code Assist Standard and Enterprise and Code Assist for GitHub, plus legacy paid API and Vertex keys. Google is also shutting down **Jules**, its asynchronous cloud coding agent: it has been read-only since November 11 and winds down December 31, 2026 (scheduled). Export what you need before then through Jules Tools, and handle the export as a secret, because its `env-variables.json` contains real values. Code and pull requests stay in GitHub.

**Best for**: Developers who want to operate at the "task" level (delegate a goal, review the plan and result) rather than the "edit" level, and Google Cloud shops that want one licensed harness across IDE, CLI and SDK.

### Kiro (AWS)

Kiro is AWS's agentic IDE and CLI (Kiro CLI 3.10.3, Dec 14, 2026). **Kiro CLI 3.0.0** (Nov 3) is a cautionary upgrade: the V3 harness became the default for interactive sessions, for scripts using `--trust-all-tools`, and for new ACP clients (other headless scripts stayed on V2), while Classic (V1), the desktop app and inline autocomplete were retired with no standalone replacement. The lesson: an unattended `--trust-all-tools` script silently switched harness on upgrade, so pin both the CLI version and the harness in CI. Since then V3 runs long commands and most subagents as background jobs (3.9.0, Dec 7) and runs consecutive subagent calls in parallel (3.10.3), hooks can block a prompt, and the CLI refuses recursive deletes of the root or home directory. Kiro reviewer, a pull request reviewer, is in public preview since Dec 1.

---

## Open-Source Coding Agents

### OpenCode

**GitHub:** github.com/anomalyco/opencode | **License:** MIT

The most-starred open-source coding agent (about 224K stars on Nov 2, 2026; about 13.7M npm downloads of `opencode-ai` and 1.6M of `@opencode/cli` across October). A terminal agent with a TUI that works with any provider, including local models, and supports MCP. It is the default answer to "open-source Claude Code with model choice."

**Run `@opencode/cli` 2.2.6 or later.** Versions 2.0.0 up to 2.2.6 let any web page you visited run shell commands through the local server's `/api/fs/read` (GHSA-6rrh-crf8-pfvx, high, published Dec 12, 2026; the fix shipped Nov 6). Password protection helps unless the browser has cached the credentials. The general lesson: an agent's local web server is reachable from every page in your browser, so it needs Host and Origin checks.

OpenCode ships **two lines**. V2 (`curl -fsSL https://opencode.ai/v2/install | bash` or `npm i -g @opencode/cli@latest`; 2.5.1 on Dec 9) is the one for new installs; V1 (`opencode-ai`, 1.19.6 on Nov 17) is legacy, and its desktop app now offers the upgrade. V1 plugins need updating. V2.2.0 (Oct 27) also removed the OpenCode GitHub Action, so CI should call the CLI directly, and subagents always run in the background since 2.3.0 (Nov 13).

### Codex CLI (OpenAI)

**GitHub:** github.com/openai/codex | **License:** Apache-2.0

OpenAI's open-source terminal agent (rust-v0.178.0 on Dec 15, 2026; about 133K stars on Nov 2; about 82.3M npm downloads of `@openai/codex` in October). Key 2026 facts:

- **Default model**: GPT-6.3 Astra for new chats on eligible accounts since 0.178.0 (Dec 15), after GPT-6.1 Sol (September) and GPT-6.2 Sol (0.171.0, Nov 20). For API-billed use that is a move from $2/$10 to $8/$40 per 1M in under four weeks. Set the model in `config.toml`, and check `/status` in CI.
- **CI breakers**: `codex exec` ignores project config and MCP servers in untrusted directories unless you pass `--trust` (0.169.0, Nov 13). 0.175.0 (Dec 9) restricts `-c`/`--config` to legacy keys and replaces `codex cloud` and `codex apply` with `codex exec --cloud`.
- **Fail-closed hooks**: since 0.173.0 (Dec 2), supported hooks can set `onFailure: block`, so a failed `PreToolUse` check stops the tool. Set it on every security hook.
- **DevDay (Sep 29)**: reusable cloud environments, a `/agents` view for parallel tasks, Code Review for GitHub PRs and GitLab MRs, Codex Security Cloud, and an **Ultrafast** tier. In the API, Ultrafast costs 3x list on GPT-6.2 Sol ($6/$30 per 1M) through Feb 28, 2027, then 6x; GPT-6.1 Sol Ultrafast is $12/$60, and GPT-6.3 Astra has no Ultrafast. GPT-6.2 Ultrafast is US residency only, while GPT-6.1 Sol supports US and EU.
- **Security fixes**: GitSpawn in 0.131.0, Plugin4Shell in 0.146.0, and filesystem limits enforced through symlinks and junctions on Linux and Windows in 0.174.0.
- **Headless**: `codex exec` for CI.

### OpenHands (formerly OpenDevin)

**GitHub:** github.com/OpenHands/OpenHands (moved from `All-Hands-AI/OpenHands`) | **License:** MIT

OpenHands has shipped as **Agent Canvas** since v1.24.0 (Sep 25, 2026), and releases every two to three days (v1.54.0 on Dec 12): a self-hosted control center that runs the open-source OpenHands agent, or any agent that speaks the Agent Client Protocol (Claude Code, Codex, Gemini), against interchangeable backends. Older tutorials that mount the Docker socket into `docker.all-hands.dev/all-hands-ai/openhands` describe the previous architecture.

```bash
# Docker sandbox option from the upstream README (pin the tag you tested)
export PROJECTS_PATH="$HOME/projects"   # only these folders are visible to the agent
mkdir -p "$PROJECTS_PATH"
docker run -it --rm \
  -p 127.0.0.1:8000:8000 \
  -e AGENT_CANVAS_ALLOW_LAN_SESSION_KEY=true \
  -v openhands-state:/home/openhands/.openhands \
  -v "${PROJECTS_PATH}:/projects" \
  ghcr.io/openhands/agent-canvas:1.54.0
# UI at http://localhost:8000/canvas; models are configured as LLM profiles in the UI.
# Publish only on 127.0.0.1: on a LAN or public interface, drop the session-key
# injection flag and follow the upstream self-hosting hardening guide.
```

**Architecture:**
```
Agent Canvas (web UI, automations: schedules, webhooks, Slack, GitHub, Linear)
    ↓
Agent Server (OpenHands SDK)
    ├── OpenHands agent, or an ACP agent (Claude Code, Codex, Gemini)
    └── Backend: local process, Docker (one container per conversation),
        a VM, or OpenHands Cloud / Enterprise
```

**Key features:**
- **Any LLM**: LLM profiles cover Claude, GPT, Gemini and open-weight models through OpenAI-compatible endpoints
- **Swappable execution backends**: The same UI drives agents on a laptop, in per-conversation Docker containers, or on a shared team server
- **Automations**: Scheduled or webhook-triggered agent runs, which is the CI-integration story
- **Harness-neutral**: Because it can drive Claude Code or Codex over ACP, it competes as an orchestration layer, not only as an agent

### Aider (Legacy)

**GitHub:** github.com/Aider-AI/aider | **License:** Apache 2.0

Aider pioneered the terminal-first, git-native coding agent: it commits changes as it goes, keeps a repository map of files not in context, and separates an architect mode from the editing model. It has **gone quiet**: the last PyPI release is 0.86.2 (Feb 12, 2026) and the last commit was May 22, 2026. An unmaintained harness does not learn newer models' API constraints (recent Claude and GPT-6 models reject custom sampling parameters, for example) or ship security fixes, so prefer OpenCode or Codex CLI for new work.

```bash
# 2025-era usage, shown for its git-native workflow; claude-3-7-sonnet-20250219
# was retired Feb 19, 2026, and current Claude models may reject the sampling
# parameters Aider sends
pip install aider-chat
aider --model claude-3-7-sonnet-20250219
/add src/auth.py src/models.py
> Add JWT authentication to the User model
```

### Cline (VS Code Extension)

**GitHub:** github.com/cline/cline | **License:** Apache 2.0

Open-source VS Code extension for autonomous coding (v4.1.28, Nov 26, 2026; about 72K stars), with an SDK for embedding it elsewhere:

```
VS Code
  └── Cline Extension
        ├── Any model (Claude, GPT, Gemini, Ollama)
        ├── File system access (read/write any file)
        ├── Terminal (bash commands)
        ├── Browser (playwright)
        └── MCP servers (any MCP tool)
```

**Key differentiators:**
- **MCP-native**: Full MCP support out of the box
- **Permission per action**: Shell commands and file edits ask for approval by default, with configurable auto-approve
- **Model flexibility**: Supports any OpenAI-compatible API endpoint (including local Ollama)
- **Free**: Open-source, no subscription (you pay for the model API)

**Best for**: Developers who want a Grok Build-style experience for free, with full model flexibility.

---

## Benchmark Deep Dive

### Current Coding Benchmarks

SWE-bench Verified stopped separating frontier agents: scores cluster near the ceiling, and a September 2026 audit (arXiv 2609.34262) found that 24% (Opus 4.7) to 73% (Fable 5) of passing SWE-Bench Pro v1.0 runs were unearned, mostly through access to reference solutions in git history. A companion study (arXiv 2609.27891) found performance drops when SWE-bench repositories are rewritten in behavior-preserving ways, a sign of memorized repository cues. Current numbers to cite, always with the effort level and who ran them:

| Benchmark | Results | Runner | Why it matters |
|-----------|---------|--------|----------------|
| SWE-Bench Pro v2, private set (272 tasks) | Claude Opus 5 222 (81.6%), Kimi K3 214 (78.7%), GLM-5.3 211, Gemini 3.8 Flash 211, Inkling 184 | Scale, Sep 22, 2026; network-locked sandbox, pristine re-grade | Clean measurement; open-weight Kimi K3 and GLM-5.3 are within about 3 to 4 points of Opus 5. The public 642-task split is saturated (Opus 5 99.4%) |
| Terminal-Bench 4.1 | Copilot Fusion (a router, not a model) 71.21%, GPT-6.3 Astra 68.18%, Claude Opus 5.5 and Fable 5.2 65.76%, Gemini 4 Carbon 64.55%, Claude Sonnet 5.5 63.94%, GPT-6.2 Sol 61.52%, Kimi K3.1 Pro 59.7%, Muse Ember 1.1 47.27% (max effort; Carbon at high) | tbench.ai leaderboard, read Dec 16, 2026; 95% half-widths of 2 to 3 points | Run cost spreads far wider than scores: GPT-6.2 Sol $349, GPT-6.3 Astra $1,653, Opus 5.5 $4,719, Fable 5.2 $16,493, Ember $34. Not comparable with 4.0 |
| DeepSWE v1.1 (113 commissioned tasks) | 74% three-way tie: GPT-6 Astra (xhigh, $4.43/task), Gemini 3.8 Flash (high, $2.36/task), Opus 5 (max, $11.84/task) | DeepSWE leaderboard, Sep 22 | Same pass rate, 5x spread in cost per task |

> [!NOTE]
> Scores are highly sensitive to the backend model, the effort level and the harness. Across mature harnesses the effect on success is small (1.8 points, one standard deviation, across Claude Code, Codex and Pi in arXiv 2612.05657) while cost moves about 1.5x, but runner configuration can still swing a score: Amazon Ergo got 33.94% on tbench.ai's Terminal-Bench 4.1 board and 49% in Artificial Analysis's own run, both with mini-swe-agent. Evaluate agents on your own repositories with the SWE-Bench Pro v2 discipline: no network except the model endpoint, and re-grade every diff on a clean image.

### Historical: HumanEval+ and LiveCodeBench (2025 snapshot)

Both are retired as frontier signals: HumanEval is saturated, and Artificial Analysis now lists LiveCodeBench among its legacy evaluations. The tables are kept as a record of the 2025 state of the art. The GPT-4o, Qwen and DeepSeek HumanEval+ rows are from the Qwen2.5-Coder technical report; StarCoder2-15B is the base model, from its model card.

| Model | HumanEval+ Score |
|-------|-----------------|
| Claude 3.7 Sonnet | 93.6% |
| GPT-4o (2024-08-06) | 86.0% |
| Qwen2.5-Coder-32B-Instruct | 87.2% |
| DeepSeek-Coder-V2-Instruct | 82.3% |
| StarCoder2-15B | 37.8% |

| Model | LiveCodeBench Score |
|-------|---------------------|
| o3 (high) | 68.1% |
| Claude 3.7 Sonnet | 54.2% |
| GPT-4.5 | 38.7% |
| Qwen2.5-Coder-32B | 43.2% |
| DeepSeek-R1 | 57.0% |

---

## Cost Comparison

### Closed API vs. Open Self-Hosted

**Scenario: 1,000 agentic bug-fix tasks/day.** Per task: about 15 model calls, 750K input tokens (mostly re-sent context, 90% served from cache, the uncached 10% billed at the cache-write rate where one exists) and 2.5K output tokens. These are illustrative estimates from list prices, not measurements; quality is the Artificial Analysis Intelligence Index v5.0.2 at each model's best published effort (read Dec 16, 2026).

| Approach | Cost per task | Monthly (30 days) | AA Index v5.0.2 | Notes |
|----------|---------------|-------------------|----------|-------|
| Claude Sonnet 5.5 (API) | ~$0.28 | ~$8,400 | 55 | Cache read $0.10 per 1M (0.05x) |
| Claude Opus 5.5 (API) | ~$0.56 | ~$16,800 | 59 | Every rate is exactly 2x Sonnet's, so 2x at equal tokens |
| GPT-6.2 Sol (API) | ~$0.28 | ~$8,400 | 57 | Same rates as Sonnet 5.5, higher index score |
| GPT-6.3 Astra (API) | ~$1.12 | ~$33,600 | 64 | $8/$40 with $0.40 cache reads and $10 cache writes; reserve for the hardest tasks |
| Muse Ember 1.1 (API) | ~$0.01 | ~$225 | 41 | $0.07/$0.35, cache read $0.002; released Dec 8, so check rate limits and data terms |
| DeepSeek V4.1-Flash-1214 (API, peak list) | ~$0.03 | ~$890 | 41 | Cache hit $0.006 per 1M; off-peak hours are half price. Build changes in place behind `deepseek-flash` |
| Self-hosted GLM-5.3-Flash (one 8×H100 node, 24/7) | Depends on utilization | ~$18,400 infra | 28 | $3.20/GPU-hr (Silicon Data H100 index, Dec 15, 2026, up 8% since Nov 5), before engineering and on-call time |

**Key insights**:
- For agentic coding, **input dominates** (Anthropic's telemetry puts Claude Code at 324:1 input to output), so the cache-read price and your hit rate move the bill more than the headline input price.
- **Equal tokens per task is the weak assumption.** On Artificial Analysis's own index tasks at max effort, Sonnet 5.5 cost $10.02 per task against $10.04 for Opus 5.5 at twice the list price, and GPT-6.2 Sol cost $1.01. Measure cost per accepted PR on your tasks before you pick on list price.
- Self-hosting rarely wins on price now: one H100 node costs more per month than most rows above, GPU rents are rising, and closed Muse Ember ties the best MIT model on the index for a fraction of the cost. The stronger reasons to self-host are data control, fine-tuning on internal code, and independence from vendor model swaps.
- Check the license before you build: Qwen3.8-Flash-Next cannot back a commercial coding assistant without a separate license.

---

## Selection Guide

### Quick Decision Tree

```
What is your primary need?

├─ IDE coding assistance (completions + chat + agent)?
│  ├─ Microsoft ecosystem / enterprise? → GitHub Copilot
│  ├─ Want best quality and cloud agents? → Grok Build (formerly Cursor)
│  └─ Want free + model choice? → Cline (Devin Desktop for a full IDE with model choice)
│
├─ Autonomous agent for standalone coding tasks?
│  ├─ Best quality, Claude models acceptable? → Claude Code
│  ├─ OpenAI shop, or want an open-source CLI from a lab? → Codex CLI
│  ├─ Need open source with any model? → OpenCode (terminal) or OpenHands (web UI)
│  └─ VS Code embedded, MCP-native? → Cline
│
├─ Self-hosted model for custom deployment?
│  ├─ Best quality? → Kimi K3.1 Pro (check license) or DeepSeek V4.1-Flash-1214 (MIT)
│  ├─ One node? → GLM-5.3-Flash or MiMo-V2.6-Flash
│  ├─ Single GPU, Apache 2.0? → Qwen4-35B-A3B or Qwen3.8-27B
│  └─ Fast completions / edge? → Qwen2.5-Coder-1.5B/7B or StarCoder2-3B
│
└─ CI/CD pipeline integration?
   ├─ Best results? → Claude Agent SDK or `claude -p` (headless), `codex exec`
   ├─ Open-source? → OpenHands automations (webhook-triggered) or OpenCode
   └─ Managed loop? → OpenAI Agents API or Claude Managed Agents (both still beta; check residency and ZDR)
```

### Comparison Matrix

| Dimension | Claude Code | Codex CLI | Grok Build (formerly Cursor) | OpenCode | OpenHands | Cline |
|-----------|-------------|-----------|--------|----------|-----------|-------|
| Autonomy | Full | Full | Full (agent) | Full | Full | Full |
| Model lock | Claude | OpenAI by default | Any | Any | Any | Any |
| Open Source | No | Yes | No | Yes | Yes | Yes |
| CI/Headless | Yes | Yes | Cloud agents | Yes | Yes | Yes (SDK) |
| GUI | CLI, IDE, desktop | CLI, IDE, cloud | Full IDE | Terminal | Web UI | VS Code |
| MCP | Yes | Yes | Yes | Yes | Yes | Yes |
| Self-hosted execution | Yes (self-hosted runner) | Yes | Yes (Self-hosted Machines) | Yes | Yes | Yes |
| Price | Subscription or API | Subscription or API | From $8/mo; Claude, GPT and Gemini metered from $30/mo plans | Free + API | Free + API | Free + API |

---

## Production Architecture

### Enterprise Coding Agent Platform

Here's how to build an internal AI coding platform. The 2026 shape is a **split plane**: the agent vendor (or your own orchestrator) runs planning and model calls, while execution, credentials and network egress stay inside your perimeter. Claude Code self-hosted runners, Grok Build (then Cursor) Self-hosted Machines, OpenAI Agents API self-hosted sandboxes and Copilot's local sandboxing all shipped between August and September 2026.

```
┌────────────────────────────────────────────────────────────┐
│             ENTERPRISE CODING AGENT PLATFORM               │
├────────────────────────────────────────────────────────────┤
│                                                            │
│  Developer                                                 │
│     ↓ (Jira ticket / PR description)                       │
│  ┌──────────────────────────────────┐                      │
│  │        TASK INTAKE LAYER         │                      │
│  │  • Parse task from Jira/GitHub   │                      │
│  │  • Classify: simple/complex      │                      │
│  │  • Route to model tier + budget  │                      │
│  └──────────────┬───────────────────┘                      │
│                 │                                          │
│    Simple fix   │   Complex feature                        │
│        ↓        │        ↓                                 │
│  ┌──────────┐   │  ┌──────────────────┐                    │
│  │ Mid-tier │   │  │ Frontier model,  │                    │
│  │  model   │   └→ │ same harness     │                    │
│  └────┬─────┘      └────────┬─────────┘                    │
│       │                     │                              │
│       └──────────┬──────────┘                              │
│                  ↓                                         │
│  ┌──────────────────────────────────┐                      │
│  │   EXECUTION PLANE (your infra)   │                      │
│  │  • Container/microVM per task    │                      │
│  │  • Egress allowlist, no prod keys│                      │
│  └──────────────┬───────────────────┘                      │
│                 ↓                                          │
│  ┌──────────────────────────────────┐                      │
│  │         REVIEW LAYER             │                      │
│  │  • Git diff → PR creation        │                      │
│  │  • Auto-run CI tests             │                      │
│  │  • Human review (required)       │                      │
│  └──────────────────────────────────┘                      │
│                 ↓                                          │
│         Merge to main (human approved)                     │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

### Key Production Decisions

| Decision | Options | Recommendation |
|----------|---------|----------------|
| Model for agent | GPT-6.2 Sol, Claude Opus 5.5 / Sonnet 5.5, GPT-6.3 Astra, Gemini 4 Hydrogen / Neon, open-weight (Kimi K3.1 Pro, DeepSeek V4.1-Flash-1214, GLM-5.3) | Pin a model **and an effort level** per task class (for example GPT-6.2 Sol by default, or Opus 5.5 on the Claude stack, with GPT-6.3 Astra for hard tasks) and re-run your eval set on every release |
| Task intake | Manual, Jira webhook, GitHub label | GitHub label triggers Actions workflow |
| Code execution | Local, Docker, microVM, self-hosted runner | Container or microVM inside your perimeter with an egress allowlist |
| Human review | PR, Slack approval, automated | Required human PR review, never auto-merge; agent approvals do not count toward required reviews |
| Cost control | Max turns, budgets, model routing, caching | Turn and spend budgets per task, cache hit-rate alerts, cheaper model for simple tasks |
| Version policy | Float, pin, pin with floor | Pin agent CLI versions with a security floor: Claude Code 2.1.345 (or 2.1.348; skip 2.1.346 and 2.1.347), Codex 0.174.0, OpenCode 2.2.6, goose 1.61.1. Keep the list current in [Patching the AI Stack](../12-security-and-access/03-patching-and-secure-defaults.md) |

---

## Interview Questions

### Q: How do you choose between Claude Code, Cursor, and OpenHands?

**Strong answer:**
It depends on three axes:

1. **Interface need**: If developers want GUI (see changes in context), use Grok Build (formerly Cursor) or Devin Desktop. If the task is scripted/headless (bug fixing, test generation in CI), use Claude Code, Codex CLI or OpenHands.

2. **Model control**: If you need to use any model (or your own fine-tuned model), use OpenCode or OpenHands. If you're okay with Claude only and want best-in-class results, use Claude Code; Codex CLI is the equivalent for OpenAI shops.

3. **Open-source and vendor requirements**: Enterprise security teams often require open-source tools they can audit. OpenCode (MIT), OpenHands (MIT) and Codex CLI (Apache-2.0) are the answer. Ownership is now part of the review too: Grok Build belongs to SpaceX and Devin Desktop (formerly Windsurf) to Cognition, both of which build their own models. That risk is not hypothetical: after the SpaceX deal, OpenAI announced it would cut off Cursor on November 12, 2026, extended access on the day, and only settled it with a new agreement on December 2. Customers kept their models but had three months of uncertainty. I would ask for contractual commitments on third-party model access and data use, and keep model routing for batch and CI work in a layer we control.

For a typical startup, I'd recommend: Grok Build or Copilot for daily development, Claude Code or Codex for batch tasks (PRs from GitHub issues), and OpenHands or OpenCode for self-hosted CI pipelines.

### Q: Why are open-weight coding models important for enterprise?

**Strong answer:**
Three reasons:

1. **Data control**: Enterprise APIs offer no-training terms and zero data retention, but some healthcare (HIPAA), finance (SOX), and government teams still cannot let proprietary code leave the network. An open-weight model on-prem solves this.

2. **Customization**: Open weights can be domain-specialized on an internal DSL or codebase. That path matters more since OpenAI ended new self-serve fine-tuning jobs on December 15, 2026; trace-to-fine-tune pipelines such as LangSmith Fine-Tuning target open-weight models on Fireworks or Baseten.

3. **Independence**: No silent model swaps on someone else's release schedule, and no per-platform retirement calendar.

The quality gap has narrowed sharply on repository tasks: on Scale's clean SWE-Bench Pro v2 private set, Kimi K3 (78.7%) and GLM-5.3 (77.6%) sit within about 3 to 4 points of Claude Opus 5 (81.6%). It is still wide on broad held-out evaluation (on Artificial Analysis Intelligence Index v5.0.2 in mid-December, Kimi K3.1 Pro scores 47 and DeepSeek V4.1-Flash-1214, the best MIT model, 41, against 59 for Claude Opus 5.5 and 65 for Claude Fable 5.2), so I would validate on our own task mix before moving hard work in-house. The cost argument is weaker than it used to be, because cache-heavy agent workloads are cheap on APIs, and the licenses need reading: Qwen3.8-Flash-Next cannot back a commercial coding assistant without a separate license.

### Q: How would you design the testing strategy for an AI coding agent in CI?

**Strong answer:**
I'd use a three-tier evaluation:

**1. Functional tests** (automated, every run):
```
Agent output → Run pytest → Pass rate metric
```

**2. Ground truth comparison** (weekly):
```
Known bug → Agent fix → Compare to expert fix
Metric: Semantic similarity of diff (not byte-exact)
```

**3. Human evaluation** (sample 5% of agent PRs):
```
Senior engineer rates: Correctness, Style, Safety, 1-5 scale
```

I also track **regression rate**: if an agent fix introduces a new failing test, that's a hard failure. The agent should run the full test suite and only succeed if it improves or maintains the passing rate. And I harden the harness the way SWE-Bench Pro v2 does: the sandbox reaches only the model endpoint, git history that contains the fix is stripped, and every diff is re-graded on a pristine image, because agents that can find the answer will.

### Q: GitHub now lets Copilot code review approvals count toward required reviews. Would you turn it on?

**Strong answer:**
Only narrowly. The feature (GA since Oct 28, 2026, off by default) lets repository admins choose which paths Copilot may approve, and its approval is dismissed on new commits like a human's. I would allow it for low-risk paths (docs, generated clients, test-only changes) where it removes real review toil, and exclude infrastructure, auth, payments, CI configuration and the agent instruction files themselves. The hard rule is separation of duties: an agent-authored PR must not be approved by an agent alone, because the same blind spots that produced a bug tend to approve it. I would also log every agent approval for audit and sample them for human re-review, and treat any increase in post-merge incidents on approved paths as a signal to narrow the scope.

---

## References

- Scale. SWE-Bench Pro v2 (Sep 2026): https://scale.com/leaderboard
- Terminal-Bench leaderboard: https://www.tbench.ai/leaderboard
- Artificial Analysis. Intelligence Index leaderboard: https://artificialanalysis.ai/leaderboards/models
- Pan et al. "HarnessTax: How Much Does the Harness Matter for Coding Agents?" (arXiv 2612.05657, Dec 2026): https://arxiv.org/abs/2612.05657
- arXiv 2609.34262. "Maintaining Benchmarks Against Increasingly Capable Agents: Detection and Remediation of Unearned Passes" (Sep 2026): https://arxiv.org/abs/2609.34262
- OpenCode: https://github.com/anomalyco/opencode
- Codex CLI: https://github.com/openai/codex
- Gemini CLI: https://github.com/google-gemini/gemini-cli
- Google. "Introducing Google Antigravity CLI": https://antigravity.google/blog/introducing-google-antigravity-cli
- Cursor. "Joining SpaceX" (Aug 2026): https://cursor.com/blog/joining-spacex
- "Cursor is now Grok Build" (Nov 30, 2026): https://grok.com/news/cursor-is-now-grok-build
- Grok Build models and pricing: https://docs.grok.com/build/agents-window/models-and-pricing
- Cursor. Security incident update (Nov 13, 2026): https://cursor.com/blog/security-incident-update
- OpenAI. "Our decision on Cursor following its acquisition by SpaceX" (Aug 28, 2026; updated Nov 12 and Dec 2): https://openai.com/index/our-decision-on-cursor-following-its-acquisition-by-spacex/
- GitHub. "Copilot code review: merge with confidence with Max and approvals" (Oct 28, 2026): https://github.blog/changelog/2026-10-28-copilot-code-review-merge-with-confidence-with-max-and-approvals
- GitHub. Copilot code review Max and Adaptive effort (Dec 15, 2026): https://github.blog/changelog/2026-12-15-copilot-code-review-max-adaptive-security-scans-and-holiday-discount/
- GitHub. "GitHub Agentic Workflows generally available" (Oct 28, 2026): https://github.blog/changelog/2026-10-28-github-agentic-workflows-generally-available
- GitHub. "GitHub Enterprise now includes access to GitHub Copilot" (Oct 28, 2026): https://github.blog/changelog/2026-10-28-github-enterprise-now-includes-access-to-github-copilot
- OpenCode advisory GHSA-6rrh-crf8-pfvx: https://github.com/anomalyco/opencode/security/advisories/GHSA-6rrh-crf8-pfvx
- Kiro CLI changelog: https://kiro.dev/changelog/cli/
- Cognition blog: https://cognition.ai/blog/swe-2-1
- Qwen2.5-Coder: https://qwenlm.github.io/blog/qwen2.5-coder/
- DeepSeek-Coder-V2: https://github.com/deepseek-ai/DeepSeek-Coder-V2
- StarCoder2: https://huggingface.co/blog/starcoder2
- OpenHands: https://github.com/OpenHands/OpenHands
- Aider: https://aider.chat/
- Cline: https://github.com/cline/cline
- Cursor: https://cursor.com/
- Devin Desktop changelog (renamed from Windsurf in v3.0.12, Jun 2, 2026): https://docs.devin.ai/desktop/changelog
- GitHub. "Route and orchestrate models with GitHub Copilot Fusion" (Oct 28, 2026): https://github.blog/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion/
- Cursor. Claude Code extension security notice (Oct 2026): https://cursor.com/blog/claude-code-extension-security-notice
- Jules changelog (turndown notice, Oct 29, 2026): https://jules.google/docs/changelog/
- Antigravity changelog: https://antigravity.google/changelog
- Google Antigravity: https://developers.googleblog.com/build-with-google-antigravity-our-new-agentic-development-platform/
- LiveCodeBench: https://livecodebench.github.io/

---

*Previous: [Claude Code](09-claude-code.md) | Next: [Framework Selection Guide](08-framework-selection-guide.md)*
