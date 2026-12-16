# Patching the AI Stack and Secure Defaults

Most teams can name the model they run and cannot name the JSON parser their inference server loads. In late 2026 that gap got expensive: the newest release of an engine could still be vulnerable, an official fix could do nothing until you set a flag, and a safer default could take down your monitoring. This chapter covers patch order, version floors, opt-in fixes, transitive dependencies, and post-quantum readiness. The bugs themselves are in [LLM Security](01-llm-security.md#securing-the-ai-stack-itself).

## Table of Contents

- [Why AI Stacks Are Patched Differently](#why-ai-stacks-are-patched-differently)
- [Patch Order: Exploitation, Exposure, Blast Radius](#patch-order-exploitation-exposure-blast-radius)
- [Version Floors as of December 16, 2026](#version-floors-as-of-december-16-2026)
- [Fixes That Need a Switch](#fixes-that-need-a-switch)
- [Safer Defaults That Break Clients](#safer-defaults-that-break-clients)
- [Transitive Dependencies: The orjson Case](#transitive-dependencies-the-orjson-case)
- [Document Parsers and Model Files Are Attack Surface](#document-parsers-and-model-files-are-attack-surface)
- [Upgrading Unattended Coding Agents](#upgrading-unattended-coding-agents)
- [The Agent Egress Map](#the-agent-egress-map)
- [Post-Quantum Readiness](#post-quantum-readiness)
- [Runbook and SLAs](#runbook-and-slas)
- [Interview Questions](#interview-questions)
- [References](#references)

---

## Why AI Stacks Are Patched Differently

An AI stack is a thin layer of your code over fast-moving servers written for trusted callers. That changes the job in four ways:

- **Volume.** vLLM published 54 advisories between November 7 and December 11, 2026; 37 list 0.35.0 as the first fix, mostly denial of service.
- **Latest is not fixed.** SGLang 1.0.0 (December 4) shipped with two critical October bugs still in its source, and its release notes mention neither. Sometimes the floor is a configuration.
- **Control planes hold everything.** Gateways, GPU managers and guardrail consoles keep provider keys and can often run code. They outrank the engine even when the engine's CVSS score is higher.
- **Upgrades change behavior.** vLLM 0.34.0 moved the default block size from 16 to 64 tokens and changed how KV cache memory is sized, so a security upgrade needs a load test.

"Critical in 7 days, high in 30, by CVSS" fails on all four. There is also less time: in September 2026 a model turned a silently fixed library bug into a working exploit in about three hours ([Exploit Timelines Collapsed](../07-agentic-systems/09-agentic-security-and-sandboxing.md#exploit-timelines-collapsed)). Run two clocks: **contain** in hours, **upgrade** in days.

---

## Patch Order: Exploitation, Exposure, Blast Radius

Ask three questions in this order. CVSS only breaks ties.

1. **Is it exploited?** CISA's Known Exploited Vulnerabilities (KEV) catalog is the cheapest strong signal. It proves exploitation, not scale.
2. **Who can reach it?** The internet, any key holder, any pod, or only an operator. Test it; do not read it off a diagram.
3. **What does it hold?** Provider keys, other tenants' data, code execution on a GPU host, or only its own uptime.

```mermaid
flowchart TD
    A[Advisory or upstream fix] --> B{Do we run it,<br/>directly or bundled?}
    B -->|No| Z[Record and close]
    B -->|Yes| C{Known exploited<br/>and reachable?}
    C -->|Yes| P0[P0: contain now,<br/>patch, rotate secrets]
    C -->|No| D{Can an untrusted or<br/>low-privilege caller reach it?}
    D -->|No, tested| P3[P3: next scheduled rebuild]
    D -->|Yes| E{Code, secrets or<br/>cross-tenant data?}
    E -->|Yes| P1[P1: contain within<br/>12 to 24 hours]
    E -->|Availability only| P2[P2: cap inputs,<br/>then upgrade]
    P0 --> F{Is the release enough?}
    P1 --> F
    P2 --> F
    F -->|Yes| I[Canary, then roll]
    F -->|Needs a setting| G[Set it, test the control]
    F -->|No fixed release| H[Isolate, log an exception<br/>with an expiry date]
```

Selected AI-stack entries that CISA added from September to December 2026 (feed released December 15):

| Listed | Product | Bug | Beyond upgrading |
|---|---|---|---|
| Sep 2 | LiteLLM, CVE-2026-59822 | MCP endpoint accepted any bearer token | Review MCP calls made through the proxy |
| Nov 9 | GPUStack, CVE-2026-102895 (9.8) | Requests that looked like loopback became administrator, either through a same-host reverse proxy or with a forged `X-GPUStack-Real-IP` header | To contain, set `force_auth_localhost=true` and strip that header at the edge. Take 2.3.1, not the first fix 2.2.0: it closes another critical. Look for API keys an attacker minted |
| Nov 18 | LiteLLM, CVE-2026-40217 (8.8 under CVSS v3.1 in the CVE record, 5.9 under CVSS v4 in the vendor advisory) | Sandbox escape in `POST /guardrails/test_custom_code`; needs a proxy-admin credential by default | Block the route, shorten the admin list |
| Nov 23 | MONAI Label, CVE-2026-133968 | Unauthenticated path traversal that can lead to code execution | Take annotation servers off shared networks |
| Dec 4 | Azure API Management Classic, CVE-2026-139934 | Unauthenticated admin operations, secrets management included | CISA says to rotate credentials and secrets too |
| Dec 9 | F5 AI Guardrails and AI Red Team, CVE-2026-144435 | Server-side request forgery (SSRF); needs high-level admin access and a non-default setting | Turn off `CAI_MODERATOR_ALLOW_WORKFLOW_PRIVATE_URL` |

This is not the full list. The same feed holds Starlette (CVE-2026-48710, September 2), the web framework under FastAPI, and older entries that still count: MLflow (CVE-2026-64849, fixed in 3.15.0), Ray (CVE-2025-62593, fixed in 2.52.0), several Langflow bugs, n8n, Marimo, and two earlier LiteLLM bugs (CVE-2026-42208 and CVE-2026-42271). Search it for every product you run.

The vendor rates one of these exploited bugs only Moderate, which is why CVSS does not set the order. None of the vLLM, SGLang, Milvus or FastMCP bugs in this chapter was listed. So the December order was: exploited control planes, then bugs that give an untrusted caller code, secrets or another tenant's data, then engine denial of service.

KEV has a blind spot. It lists CVE IDs, and some AI advisories never get one: two high-rated FastMCP token bugs from December have only GitHub IDs. Feed both sources into triage. Absence from KEV lowers urgency; it never closes a ticket.

---

## Version Floors as of December 16, 2026

A floor is the oldest version we would accept where untrusted input can arrive. The third column is what a version scanner misses. These numbers age in weeks; the method does not.

| Component | Floor | Condition that matters |
|---|---|---|
| LiteLLM | 1.113.5 | LTS 1.108.31 only without SSO or JWT email sign-in: it lacks the CVE-2026-93355 fix |
| GPUStack; llm-d | 2.3.1; 1.1.0 | Loopback is not an identity; llm-d's Batch Gateway had no authentication of its own (9.1) |
| vLLM | 0.35.0 | Still installs `orjson` |
| SGLang | 1.0.0, **no fully fixed release** | CVE-2026-111391 and CVE-2026-93034 are open; settings below |
| NVIDIA Dynamo | none | 1.7.1 bundles vLLM 0.33.0 and SGLang 0.5.23, both below the floors |
| TensorRT-LLM; Ollama | 1.3.0; 0.35.0 | Never expose Ollama's `/api/pull` |
| Triton | 26.05 | Two unauthenticated remote denial-of-service bugs in every release through 26.04 |
| NVIDIA data center driver | 580.196.11, 595.112.13 or 620.70.10 | "580 or newer" satisfies CUDA 13, not security. Shared-GPU container hosts are the exposed case |
| Ray | 2.57.0, prefer 2.61.0 | 2.61.0 turns on token authentication, **except under KubeRay 1.8.0+, which turns it off unless you set `authOptions`** |
| Milvus | 3.0.7, or 2.6.28 on 2.6 | **Plus a setting** |
| Qdrant; pgvector | 1.20.4; 0.8.7 | pgvector 1.0.0 lists no security fix and drops Postgres 13 and 14: a migration, not a patch |
| MLflow | 3.18.0 | **Plus a setting** |
| Phoenix; Docling | 23.0.0; 2.154.0 | Sandbox Docling as well |
| MCP SDKs | Python 1.30.0 or 2.2.0; TypeScript v2 `server` 2.3.0, `client` 2.3.0 and `express` 2.0.2, or v1 `sdk` 1.32.0 | **Plus settings** |
| FastMCP | 3.4.16 or 4.2.10 | 2.x never got the token-forwarding fix |
| MCP reference servers | `mcp-server-git` 2026.12.5, `server-filesystem` 2.4.2, `mcp-server-fetch` 2026.12.11 | `--repository` is not a sandbox |
| Pydantic AI; CrewAI | 2.80.0 or 1.107.12, harness 0.80.0; 1.15.44 | Agent frameworks get the engine's SLA |
| `agent-framework` (PyPI) | 1.27.0 | 1.26.1 and 1.26.2 were malicious; purge caches and mirrors |
| Docker Sandboxes | 0.55.0 | Older versions could send a real API key to a new host after a kit update |
| Claude Code | 2.1.345 (`stable`) or 2.1.348 (`latest`) | Skip 2.1.346 and 2.1.347 |
| OpenCode; goose; OpenClaw | 2.2.6; 1.61.1; 2026.11.4 or extended-stable 2026.10.33 | Delete goose sessions imported before the upgrade |

Check the support line as well as the number. Under LiteLLM's LTS pilot (through December 31, 2026), only the 1.108 line, the current stable and the current release candidate get updates, so staying on another minor is a dead end.

---

## Fixes That Need a Switch

These upgrades do nothing by default, or half the job. The scanner turns green and the hole stays open.

| Component | You must also set | If you skip it |
|---|---|---|
| Milvus (GHSA-v48h-wg8v-4qxq, 9.8) | `common.security.adminAuthEnabled` (3.0.3 and later) or `common.security.managementMetricsOnly` (2.6.25 and later); both default to `false`. Block port 9091 | Anyone who reaches 9091 on MixCoord or standalone can turn authentication off and change superusers |
| SGLang 1.0.0 | `--admin-api-key` to use admin routes at all; `SGLANG_ZMQ_ALLOWED_PEERS` on multi-node hosts; keep `DUMPER_SERVER_PORT` unset | An empty peer list admits every peer to a decoder that unpickles data; the dumper server runs `eval` on a filter it receives |
| MLflow 3.18.0 | `MLFLOW_ALLOW_MODEL_CODE_EXECUTION=false` in every process that loads untrusted models. The pickle-only switch does not cover this | Opening a malicious model runs its code |
| Ray 2.61.0 on KubeRay | `authOptions: {mode: token}` in the RayCluster spec (KubeRay 1.7.0 or later). Below Ray 2.61.0: upgrade, or keep the dashboard and job API on a private network | KubeRay 1.8.0 and later sets `RAY_AUTH_MODE=disabled`, so the job API, which exists to run code, still answers without a token. On 1.7.x and earlier the head does not start |
| MCP Python SDK | `issuer=` on machine-to-machine providers | A server can choose where your client credentials go |
| MCP TypeScript SDK | Server: `expectedResource` **and** return the token audience as `AuthInfo.resource` from `verifyAccessToken()` (with only the first, every request gets 401); `maxToolInputElements`; a lower `maxRequestBodySize`. Client: `expectedIssuer` on the bundled machine-to-machine providers, and add `issuer` to (or clear) credentials saved before the upgrade. Separately, on v2, build one server per request or session, or requests fail after the upgrade | Tokens issued for other services are accepted; oversized input is not stopped; a server can choose where your client credentials go |
| LiteLLM LTS with SSO or JWT | Administrator-assigned, verified emails only, or remove `user_email_jwt_field` | A user who can edit their email can sign in as someone else |

Milvus is the one people miss:

```yaml
# Milvus 3.0.3 or later. On 2.6.25 or later, set managementMetricsOnly: true
# on every process instead, then restart.
common:
  security:
    adminAuthEnabled: true
```

With `adminAuthEnabled`, management routes need root credentials, and scripts must also send `X-Milvus-Admin-Request: true`. With `managementMetricsOnly`, management operations, profiling, the console and the legacy `/api/v1/health` route stop answering on that port, so move those checks first. Metrics and the standard probes work in both modes, so block 9091 for everything except your monitoring and health checks.

Then test the **control** from where an attacker would stand, not from a laptop on the VPN:

```bash
# Run from an ordinary application pod. Reaching the management port is the failure.
set -u
DATA_HOST=milvus.internal     # proxy or standalone: the app is allowed to reach it
MGMT_HOST=milvus.internal     # MixCoord in a cluster; same host when standalone
command -v nc >/dev/null || { echo "ERROR: nc missing, nothing tested"; exit 2; }
getent hosts "$MGMT_HOST" >/dev/null || { echo "ERROR: cannot resolve $MGMT_HOST"; exit 2; }
nc -z -w 3 "$DATA_HOST" 19530 || { echo "ERROR: cannot reach Milvus at all, test invalid"; exit 2; }
if nc -z -w 3 "$MGMT_HOST" 9091; then
  echo "FAIL: management port reachable from the app tier"; exit 1
fi
echo "PASS"
```

This tests the network block only. From a host that may reach 9091, also confirm that anonymous and ordinary-user requests to a `/management/` route are rejected.

If the port was reachable before, flipping the flag is not the end: review credentials and all persisted configuration, because an attacker could have changed either.

**Treat an opt-in fix as an unpatched vulnerability with a documented workaround.** The setting ships in the same pull request as the version bump. An inventory row that says "Milvus 3.0.7" without its setting is incomplete.

---

## Safer Defaults That Break Clients

The healthier problem still causes outages.

| Upgrade | What breaks | Prepare by |
|---|---|---|
| Ray 2.61.0 (Dec 5) | Every node and client needs the cluster token: `ray start --head`, the dashboard, the Jobs, State and Serve CLIs, Prometheus scrapes | Generate it with `ray get-auth-token --generate` and distribute it first. `RAY_AUTH_SKIP_METRICS=1` exempts metrics only. On KubeRay 1.7.x and earlier the head does not start without `authOptions: {mode: token}`; on 1.8.0 and later nothing breaks because auth is off |
| FastMCP 4.2.9 (Dec 12) | Loopback servers started with `run()` answer HTTP 421 to foreign `Host` or `Origin`, which stops ngrok-style tunnels | List exact names in `FASTMCP_HTTP_ALLOWED_HOSTS` |
| SGLang 1.0.0 | `--api-key` no longer unlocks admin routes; invalid environment values stop startup | Give a separate admin key to the weight-update automation only |
| vLLM 0.34.0 and 0.35.0 | Routers and cache math keyed on 16-token blocks; Model Runner V1; the `lm-format-enforcer` backend | Re-run the load test. Per-token latency can rise 6 to 18% on some H200 models at concurrency 128 |

The failure to avoid is the 2 a.m. rollback. Metrics vanish after the Ray upgrade, someone sets `RAY_AUTH_MODE=disabled` "for now", and the cluster is open again with a newer version number on it. Put the approved narrow exception in the upgrade ticket beforehand, and alert on the broad one.

---

## Transitive Dependencies: The orjson Case

`orjson` is a fast Python JSON library that sits on the untrusted request path of most Python LLM servers. On December 8 (CERT/CC) and December 10, 2026 (Trail of Bits, with OpenAI), researchers disclosed:

- **Heap overflows in `orjson.dumps`**, with code execution demonstrated by both Trail of Bits and OpenAI. Exploiting them needs attacker influence over the structure or values being serialized.
- **A key-cache weakness in `orjson.loads`** that lets attacker-chosen key names collide with cached ones. In one example a user who controls a key name in their own JWT turns `admin: false` into `admin: true` while the signature stays valid; in another, one request changes what a later request parses to. The bytes are fine; the parser is not.

Affected versions run from 3.10.6 (July 2024) through 3.13.0, the latest. **No fixed upstream release exists**, and older versions may be affected, so do not downgrade. That breaks "run the latest version" in one move:

| Component, release current on December 16 | JSON library it installs |
|---|---|
| vLLM 0.35.0 | `orjson`; the swap merged December 10, two days after the release |
| SGLang 1.0.0 | `orjson`; the swap merged December 13 |
| chromadb 1.5.9 | `orjson`; the change is still an open pull request |
| LiteLLM proxy 1.113.5, langsmith 0.16.12 | `meteorjson` |

What to do when there is no fixed version:

1. **Find every copy** inside built images, not in `requirements.txt`.
2. **Replace it where the code is yours** with the standard `json` module or `jiter`. Trail of Bits' `meteorjson` fork keeps the orjson 3.13 API and gets security fixes through May 31, 2027: a bridge, not a destination.
3. **Reduce attacker influence elsewhere.** Cap body size at the gateway, keep nesting below 200 levels (CERT/CC's limit), and validate against a schema with a different parser. Validate array sizes and values before serializing NumPy data, which is a separate overflow. This lowers the odds; it does not fix the bug.
4. **Do not hang authorization on one parse.** Verify and decode tokens in a separate process **that does not use orjson** and pass the engine a minimal, checked identity.
5. **Write an exception** with an owner and an expiry date.

One trap: `pip install 'meteorjson[orjson]'` adds an import shim but does not uninstall orjson. Check the image, not the install log:

```python
# Run inside the built image, with the interpreter the server uses.
# Lines that say `extra ==` are optional dependencies.
from importlib.metadata import distributions
import re

WATCH = {"orjson"}
for dist in distributions():
    name = (dist.metadata["Name"] or "").lower()
    if name in WATCH:
        print(f"INSTALLED {name} {dist.version}")
    for req in dist.requires or []:
        if re.match(r"[A-Za-z0-9._-]+", req).group(0).lower() in WATCH:
            print(f"  declared by {name} {dist.version}: {req}")
```

**Bundled engines are transitive dependencies too.** Against a vLLM floor of 0.35.0, Ray 2.61.0's LLM package uses 0.34.0, Dynamo 1.7.1 ships 0.33.0, MinerU 4.4.0 pins `>=0.29.0,<0.31.0`, and PaddleOCR 3.8.0's serving images use 0.19.0. You patched the engine your platform team runs. The copy inside the OCR service is 5 to 16 minor versions older, and it reads files from strangers.

**Cooldown and urgency pull in opposite directions.** The malicious `agent-framework` releases of November 17, 2026 were pulled from PyPI the same day, so a pipeline that waits a few days would never have seen them. Use two lanes: by default, hash-pinned releases through your mirror after a cooldown of several days; for a named advisory you are exposed to, skip the cooldown after a person compares the release with the upstream fix. Pipeline gates are in [CI/CD for LLM Applications](../11-infrastructure-and-mlops/02-cicd.md#stage-5-supply-chain-and-agent-config-gates).

---

## Document Parsers and Model Files Are Attack Surface

An ingestion worker takes a file from a stranger and hands it to a stack of native parsers, often while holding credentials for the bucket and the vector store. It is frequently the most exposed process in the system and the least patched.

| Input | 2026 example | Fix |
|---|---|---|
| A folder of documents | Docling's CLI loaded a `.env` from the working or parent folder, so an untrusted folder could run a program (7.8) | 2.154.0; never run the CLI inside the upload directory |
| Embedded pictures | Docling could pass embedded EPS images to Ghostscript | 2.154.0; leave Ghostscript out of the image |
| NumPy arrays | `ray.data.read_numpy` unpickled `.npy` content unconditionally (CVE-2026-126195) | Ray 2.57.0 |
| GGUF and MLflow models | Opening a malicious file runs code: llama.cpp CVE-2026-131828 (7.8), MLflow CVE-2026-133997 (7.8) | A llama.cpp build newer than November 12, 2026, which has the GGUF fix (PR #31336) and a later server memory fix (PR #32133); MLflow 3.18.0 plus the switch; load only from a reviewed mirror |
| Paths inside retrieved text | Ragas multimodal metrics could fetch internal URLs or read local images (CVE-2026-6587) | 0.4.4; give evaluation workers no internal network |

Floors are necessary and not enough, because the next parser bug is already in there. Run one short-lived container or microVM per document or tenant batch, with no network, read-only input, one output path, and hard limits on CPU, memory, pages, decompressed size and time. Keep credentials outside: a separate process fetches the file and stores the result, and the consumer validates that result as untrusted input. If the parser needs a GPU model server, give it a private one. The extracted text can still carry an injection, which is a separate problem ([Prompt Injection Defense](../05-prompting-and-context/08-prompt-injection-defense.md)).

---

## Upgrading Unattended Coding Agents

A coding-agent CLI in CI is a server you forgot you run. It holds repository write access and a model key, and it reads text from issues and pull requests. It also changes meaning between patch releases, usually for the better, with nobody there to read the prompt:

| After an unpinned upgrade | Why | Guard |
|---|---|---|
| `git push` over SSH fails in the sandbox | Claude Code 2.1.341 stopped sandboxed commands reading saved logins | Grant one path or a short-lived token, not the blanket `sandbox.credentials.preset: "none"` |
| The job goes red with no code change | Since 2.1.337, `claude -p` exits 1 when auto mode could not check an action | Treat it as a signal; do not set the opt-out to get green |
| House rules disappear | Since 2.1.347, setting `CLAUDE_CONFIG_DIR` stops `~/.claude` instructions from loading | A canary task that must obey one known rule |
| Config overrides stop working | Codex CLI 0.175.0 limits `-c` to legacy keys | Use `config.toml` or dedicated flags |
| Token price goes up fourfold | The Codex default went from GPT-6.2 Sol ($2 / $10 per million tokens) to GPT-6.3 Astra ($8 / $40): in the bundled catalog from 0.177.3, and for new chats on eligible accounts in 0.178.0 | Always name the model |
| The safety check changes path | Claude Code is moving its auto-mode check to the server; a gateway that drops the `safeguards` fields forces a fallback that is going away | Pass unknown headers and fields through, and test it |

The version-by-version list is in [Claude Code](../09-frameworks-and-tools/09-claude-code.md#defaults-that-moved-november-to-december-2026). Our upgrade procedure:

1. Pin the exact CLI version in CI and enforce a minimum on workstations. A pin without a floor keeps you on a vulnerable build forever.
2. Set model, effort, permission mode and config directory explicitly. Inherited defaults are what moves.
3. Replay five to ten recorded tasks on the candidate: one that must succeed, one that must be **refused**, one that needs git, one per MCP server. Diff results, exit codes, cost and denials.
4. Roll to one repository, then the rest, jumping over known-bad releases.

Never let an agent upgrade itself or edit its own permission settings. A blocked agent may go looking for the opt-out flag ([blocked exits](../07-agentic-systems/13-long-running-and-async-agents.md)).

---

## The Agent Egress Map

Several unrelated products lost secrets or opened internal networks in late 2026 for one reason: **someone other than the operator chose the host.**

| Product | Who picked the destination | What left |
|---|---|---|
| LiteLLM (GHSA-mr5r-2ffj-28wp) | Any key holder, through `/v1beta/agents` | Requests to arbitrary hosts, with the response returned |
| Phoenix before 23.0.0 | A non-admin member, through the playground `base_url` | Provider keys owned by an admin |
| MLflow before 3.18.0 | An unauthenticated client, through artifact addresses | Server-side requests; with `--no-serve-artifacts`, internal responses, cloud metadata included |
| Docker Sandboxes 0.43.0 to before 0.55.0 | An update to an approved agent kit | The real Anthropic, OpenAI or GitHub key |

An egress map makes this reviewable. Draw every path out, and record who influences the destination, which credential is attached, where policy is enforced, and when it was last tested.

```mermaid
flowchart LR
    subgraph S[Agent sandbox]
        AG[Agent and tools]
        CI[Code interpreter]
        BR[Browser]
    end
    AG --> PX[Egress proxy<br/>default deny, logs secret use]
    CI --> PX
    BR --> PX
    S --> DNS[Filtered DNS]
    PX --> LLM[Model gateway]
    PX --> PKG[Package mirror]
    PX --> MCP[MCP servers]
    PX -.->|blocked| META[Metadata service,<br/>private ranges]
    MCP -.-> BG[Background fetchers:<br/>link previews, image relays]
    BG -.-> NET[Internet]
```

The dotted path to the internet is the one teams miss. In the ReLeak chains against Microsoft 365 Copilot (Cato AI Labs, December 3, 2026, per press reports; all patched), an image relay and a background link fetcher carried the data out, and so did a code interpreter documented as having no network. Four rules:

- **No caller-supplied hosts** on anything that holds a credential. An admin registers custom endpoints.
- **Bind approval to (kit digest, host, secret)** and log each injection. Docker's logs showed an allowed connection and nothing about the key.
- **Fail closed.** Microsoft Foundry's hosted-agent egress controls (GA, November 2026) deny a request when the policy cannot be evaluated. Ask other vendors for the same.
- **Test every path** with a canary request to a host you own, after every upgrade. Upgrades can open paths: in browser-use 1.0.0, `Browser()` with a vendor key set moves from a local browser to a hosted one.

Exfiltration patterns are in [Safety and Governance](../17-tool-use-and-computer-agents/07-safety-and-governance.md#data-exfiltration-and-leakage).

---

## Post-Quantum Readiness

### What Was and Was Not Disclosed in December 2026

| On the record | Not disclosed |
|---|---|
| December 5: Anthropic and OpenAI said their researchers, testing unreleased models, separately found weaknesses in the underlying mathematics of some cryptography that protects the internet | Which algorithms, and the methods |
| Both labs say NIST's post-quantum standards are not affected | Evidence outsiders can check |
| December 2: the Office of the National Cyber Director, NSA and CISA called for faster migration and said the advances "do not present an immediate and widespread threat" | A new deadline. NSA's separate guidance to national security systems says only to "immediately accelerate" |
| Both labs aim to migrate their own systems in the first half of 2027, critical systems earlier | |

Dates do exist from before December. Executive Order 14412 (June 2026) has federal high-value and high-impact systems, national security systems excluded, move to post-quantum key establishment by December 31, 2030 and signatures by December 31, 2031. It also orders a proposed procurement rule that would hold covered contractors to December 31, 2030.

Avoid two readings. One is panic: nothing public says your TLS sessions are readable today, and a rushed cipher change is a good way to cause an outage. The other is "wake me when there is a quantum computer". The labs described a weakness in mathematics, not a new machine, so a plan keyed to a hardware forecast watches the wrong trigger (our reading, not theirs). If a design review names the affected algorithm, ask for the source.

### What an AI Stack Has to Lose

The main risk is **harvest now, decrypt later**: record traffic today, open it when the key exchange falls. Rank data by how long it must stay secret.

| Asset | Why it matters | Priority |
|---|---|---|
| Prompt logs and traces with health, legal or HR content | Sensitive for years, replicated across regions and vendors | First |
| Proprietary weights and adapters | Valuable for the life of the product, copied to many GPU hosts | First |
| Embeddings of sensitive corpora | As long-lived as the source text, often guarded less | Second |
| Signing keys for models, images and packages | A forged signature hurts at verification time, so recorded traffic is not the issue; trust roots are slow to change | Second, start early |

### The Order of Work

1. **Inventory now.** For each system: where public-key cryptography is used, which library provides it, who can change it, how long the data must stay secret. Cover edge and service TLS, storage and cluster links, KMS key wrapping, backups, SSH, JWTs, artifact signing, and vendors that hold your logs.
2. **Key exchange first.** Prefer **hybrid** TLS key exchange, a classical method combined with ML-KEM (FIPS 203), designed so the session stays safe if either half holds. Start with links that carry long-lived data across networks you do not own. Handshakes get larger, so canary for failures in old middleboxes.
3. **Stored data.** Strong symmetric encryption such as AES-256 is not the weak point; the wrapping may be. Check how data keys are wrapped and exported, and re-wrap where public-key methods are used.
4. **Signing.** Move to ML-DSA (FIPS 204) or SLH-DSA (FIPS 205) as registries, HSMs and verifiers support them. Upgrade verifiers before signers, then re-sign artifacts you will still serve after the cutover.
5. **Shorten retention.** A log deleted after 30 days cannot leak from storage in ten years. This needs no new algorithm, though it cannot recall traffic already captured.

The goal is **crypto-agility**: changing an algorithm by configuration, without touching application code. Prove it with a drill on one internal service. Then ask each gateway, model and vector-store vendor which links support hybrid ML-KEM today, when the rest will, and whether logs show which key exchange a session used.

---

## Runbook and SLAs

Keep one inventory row per component and environment: running version by image digest, required settings, watched dependencies, who can reach it (with a test date), and which secrets it holds and how to rotate them.

The targets below are our suggestion, not a standard. Both clocks start when the fix or the advisory is public, whichever comes first, not when a scanner notices.

| Class | Definition | Contain | Fix live | Also required |
|---|---|---|---|---|
| P0 | Known exploited and reachable, or signs of compromise | 4 hours | 24 hours | Rotate every secret it held; review persisted config and access logs |
| P1 | Code execution, secrets or cross-tenant data for an untrusted or low-privilege caller | 12 hours if internet-reachable without authentication, otherwise 24 hours | 72 hours | Test the control from the attacker's position |
| P2 | Remote denial of service on a shared engine | 48 hours, by caps at the gateway | 14 days | Load test |
| P3 | Needs operator access, or tested as unreachable | Not needed | Next monthly rebuild | Re-test after network changes |
| No fix | No patched release exists | By the class above | When released | Owner, compensating control, weekly check, 30-day expiry |

Applied to a typical stack on December 16, 2026:

| Finding | Class | Action |
|---|---|---|
| Internet-facing LiteLLM old enough for a KEV entry | P0 | Contain, take 1.113.5, rotate every provider key |
| Milvus 3.0.5 with 9091 open to the cluster | P1 | Past the fixed version and still vulnerable. Block the port now, then set the flag |
| SGLang 1.0.0 with data-parallel attention across hosts, no peer allowlist | P1, no fix | Allowlist and segment; 30-day exception |
| vLLM 0.35.0 with `orjson` | P1, no fix | Cap and validate input, decode identity elsewhere, take the first release with the swap |

The procedure:

1. **Intake daily** from KEV, each project's GitHub advisories, NVIDIA's product-security repository, and upstream commits for parsers. CVE feeds alone miss too much.
2. **Match** against the inventory, bundled copies included.
3. **Contain first.** Block the route, close the port, cap the input. Keep those gateway rules ready so containment is a config push.
4. **Read the advisory to the end**, looking for "opt-in", "default" and a missing fixed version. If none is listed, read the tagged source.
5. **Canary** with smoke tests, refusal tests and a short load test. If you roll back to a vulnerable version, the containment rule stays on.
6. **Prove the control** from an untrusted position, then record version, setting, test result and any exception.

---

## Interview Questions

### Q: Forty advisories land in one week across your inference stack. What do you patch first?

**Strong answer:**
I would not sort by CVSS. I match against what actually runs, including engines bundled inside other products, then ask whether a bug is exploited, who can reach it, and what the component holds. In late 2026 that put control planes on top: GPUStack, LiteLLM, Azure API Management and F5's guardrail console were on CISA's exploited list, and the vLLM and SGLang bugs I was tracking were not. Next come bugs that give a low-privilege caller code, secrets or another tenant's data. Engine denial of service comes third, because caps at the gateway buy time. I run containment in hours and upgrades in days, and for anything exploited I rotate the secrets it held, since patching does not evict someone who already has the keys.

### Q: A critical library in your request path has no fixed version. What do you do?

**Strong answer:**
That was orjson in December 2026, and the newest vLLM and SGLang still installed it. I scan built images to find every copy. Where the code is mine I switch to `json` or `jiter`, or a maintained fork as a bridge. I do not downgrade, because older versions may be affected. Where a vendor pins it, I cap size and nesting, validate with a different parser, and decode identity in a separate process that does not use orjson, so one bad parse cannot grant admin. Then I write an exception with an owner and an expiry, and take the first engine release that contains the swap.

### Q: The CISO read that AI labs found weaknesses in deployed cryptography and asks if the platform is safe. What do you say?

**Strong answer:**
I separate what is known from what is not. The labs did not name algorithms or publish methods, and they said NIST's post-quantum standards are unaffected. US agencies saw no immediate and widespread threat and asked everyone to migrate faster. So this is a funded program, not an incident. Our exposure is data that must stay secret for years and crosses networks we do not control: prompt logs, embeddings, and weights. I would inventory public-key use, enable hybrid ML-KEM on those links first, and plan signing separately, because verifiers must move before signers. Meanwhile I would cut log retention and ask vendors for dates. Success is a drill that changes an algorithm by configuration.

---

## References

**Patch order**
- CISA Known Exploited Vulnerabilities catalog: https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- GPUStack CVE-2026-102895: https://github.com/gpustack/gpustack/security/advisories/GHSA-gj9m-f8ph-pmhr
- GPUStack critical fixed in 2.3.1: https://github.com/gpustack/gpustack/security/advisories/GHSA-33f6-vcmh-2xfm
- LiteLLM CVE-2026-40217: https://github.com/BerriAI/litellm/security/advisories/GHSA-wxxx-gvqv-xp7p
- Azure API Management and F5: https://nvd.nist.gov/vuln/detail/CVE-2026-139934 and https://nvd.nist.gov/vuln/detail/CVE-2026-144435
- Rotating credentials in Azure API Management: https://techcommunity.microsoft.com/blog/integrationsonazureblog/rotating-credentials-in-azure-api-management/4575478

**Engines, gateways and GPU hosts**
- vLLM advisories and 0.34.0 notes: https://github.com/vllm-project/vllm/security/advisories and https://github.com/vllm-project/vllm/releases/tag/v0.34.0
- SGLang 1.0.0 notes and the still-open fix: https://github.com/sgl-project/sglang/releases/tag/v1.0.0 and https://github.com/sgl-project/sglang/pull/45998
- LiteLLM GHSA-mr5r-2ffj-28wp, CVE-2026-93355 and LTS policy: https://github.com/BerriAI/litellm/security/advisories/GHSA-mr5r-2ffj-28wp, https://github.com/BerriAI/litellm/security/advisories/GHSA-w5h5-479w-p5hx and https://docs.litellm.ai/docs/enterprise/lts_pilot
- NVIDIA Dynamo 1.7.1: https://github.com/ai-dynamo/dynamo/releases/tag/v1.7.1
- NVIDIA Triton and driver bulletins: https://github.com/NVIDIA/product-security/blob/main/2026/5923/5923.md and https://github.com/NVIDIA/product-security/blob/main/2026/5950/5950.md
- llm-d: https://github.com/llm-d/llm-d/security/advisories/GHSA-7g8c-7633-fqhp
- Ray 2.61.0 and KubeRay 1.8.0: https://github.com/ray-project/ray/releases/tag/ray-2.61.0 and https://github.com/ray-project/kuberay/releases/tag/v1.8.0
- Ray CVE-2026-126195: https://github.com/ray-project/ray/security/advisories/GHSA-3pfc-79r8-p8r7

**Data, evaluation and documents**
- Milvus: https://github.com/milvus-io/milvus/security/advisories/GHSA-v48h-wg8v-4qxq
- MLflow: https://github.com/mlflow/mlflow/security/advisories/GHSA-mr9f-g8qf-4w4j and https://www.zerodayinitiative.com/advisories/ZDI-26-1201/
- Phoenix: https://github.com/Arize-ai/phoenix/security/advisories/GHSA-xffh-vgvr-5fpf
- llama.cpp: https://www.zerodayinitiative.com/advisories/ZDI-26-1071/ and https://www.zerodayinitiative.com/advisories/ZDI-26-1079/
- Ragas 0.4.4: https://github.com/vibrantlabsai/ragas/releases/tag/v0.4.4
- Docling: https://github.com/docling-project/docling/security/advisories/GHSA-73f3-fm24-hwwp
- MinerU 4.4.0 and PaddleOCR 3.8.0: https://github.com/opendatalab/MinerU/releases/tag/mineru-4.4.0-released and https://github.com/PaddlePaddle/PaddleOCR/releases/tag/v3.8.0

**orjson and packages**
- Trail of Bits: https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/
- CERT/CC VU#691395: https://kb.cert.org/vuls/id/691395
- `agent-framework` compromise: https://github.com/microsoft/agent-framework/issues/10411

**Agents and egress**
- FastMCP and MCP reference server advisories: https://github.com/PrefectHQ/fastmcp/security/advisories and https://github.com/modelcontextprotocol/servers/security/advisories
- MCP Python SDK CVE-2026-115563: https://github.com/advisories/GHSA-qx49-fqc8-xw99
- MCP TypeScript SDK advisories: https://github.com/modelcontextprotocol/typescript-sdk/security/advisories
- Claude Code and Codex CLI releases: https://github.com/anthropics/claude-code/releases and https://github.com/openai/codex/releases
- Docker Sandboxes CVE-2026-136998: https://www.endorlabs.com/learn/cve-2026-136998-docker-sandboxes
- ReLeak (secondary coverage): https://www.scworld.com/brief/researchers-identify-releak-zero-click-vulnerabilities-in-microsoft-365-copilot
- Foundry hosted agents: https://devblogs.microsoft.com/foundry/hosted-agents-foundry-agent-service-ignite-2026/
- browser-use 1.0.0: https://github.com/browser-use/browser-use/releases/tag/1.0.0

**Post-quantum**
- Anthropic and OpenAI joint statement (December 5, 2026): https://www.anthropic.com/news/joint-statement-cryptography
- ONCD, NSA and CISA statement: https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities
- Executive Order 14412: https://www.federalregister.gov/documents/2026/06/25/2026-12909/securing-the-nation-against-advanced-cryptographic-attacks
- NSA guidance (press coverage): https://www.networkworld.com/article/4256431/nsa-urges-immediate-post-quantum-shift-after-ai-labs-report-cryptography-breakthroughs-2.html
- NIST FIPS 203, 204 and 205: https://csrc.nist.gov/pubs/fips/203/final, https://csrc.nist.gov/pubs/fips/204/final and https://csrc.nist.gov/pubs/fips/205/final

---

*Previous: [Access Control](02-access-control.md)*
