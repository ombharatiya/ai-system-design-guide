# AI Job Market Trends - November 2026

> **Updated December 16, 2026:** the posting, layoff, and entry-level signals (Indeed Hiring Lab through December 4, Challenger's November report), the OpenAI compensation rows (levels.fyi page updated November 30), Anthropic's IPO, work-visa rules, the Meta and Applied Intuition rows of the AI-in-interview policy table, the Aced rows under [What candidates reported](#what-candidates-reported-june-to-december-2026), and the embedded-evaluator track. **Last checked November 5 and 6, 2026:** the other rows marked "Nov 2026", the PracHub and Blind rows, and the other policy rows, except that Anthropic's candidate AI guidance and Hello Interview's AI Coding and LinkedIn guides were rechecked December 16. **Last checked October 2, 2026:** the September entry-level studies, metro-exposure and data-center pay figures, the FDE programs, and the rows marked "Oct 2026" or "Sep 2026". **Last checked May 17, 2026:** every row marked "May 2026" (national bands, specialty roles, London, Berlin, Bangalore, Singapore, Thinking Machines), the role taxonomy apart from the FDE and evaluator entries, the skills lists, and the tech-stack percentages, all from a sweep of 100+ public job listings, hiring reports, and recruiter signals. Treat those comp rows as floors and the percentages as directional.

> **December 2026 update:** Five signals since early November. First, AI demand keeps setting records and the software market is recovering with it: AI-related postings reached 7.8% of US postings in Indeed's November 24 snapshot (a keyword count), and its software development index rose to 82 (February 2020 = 100), up 23.4% year over year. Second, AI-cited layoffs jumped back to 20,992 in November from 1,265 in October, mostly outside tech, so the "AI layoffs cooled" story lasted one quarter (see [the first headline shift](#1-the-market-is-paradoxically-hot-and-cold)). Third, Anthropic has been public since November 19 (Nasdaq: ANT, priced at $83.00), so its offers now carry public-company RSUs while OpenAI's equity is still private (see [Compensation insight](#compensation-insight)). Fourth, sponsoring junior hires is about to cost more: a final Labor Department rule raises H-1B and green-card wage floors from February 9, 2027 (see [Geographic & Industry Distribution](#geographic--industry-distribution)). Fifth, interview rounds keep moving toward judgment under an assistant: Meta's hiring page says many of its interviews now include one, and "critique this design" is now reported for managers as well as engineers.
>
> **November 2026 update:** Microsoft opened a Voluntary Exit Offer on October 26 for eligible employees at level 70 and below in the US, UK, Canada, and India; Challenger, Gray & Christmas reported that it went to 60,000 employees. Interview formats moved at the team level, not the company level: an Anthropic hiring manager wrote on October 27 that he had dropped the traditional coding interview for his team in favor of portfolio prototypes (see [Frontier-lab specifics](#frontier-lab-specifics)). Candidate reports from June to November showed AI-tool rules moving from banned to allowed to required, new PR-review and design-doc-review rounds, and take-homes you defend live.
>
> **October 2026 update:** Three shifts since August. First, the entry-level squeeze is now measured in pay and postings, not unemployment: the entry-level share of postings in the most AI-exposed occupations fell from 29% to 10% (Indeed Hiring Lab), and starting earnings for graduates of the most exposed majors fell about 13% relative to the least-exposed majors (US Census Bureau), yet recent-graduate unemployment has not spiked (NBER). Second, AI-in-interview policy split instead of standardizing: Meta runs an AI-enabled round, Google is piloting one, Anthropic bars AI unless told otherwise, and some firms are moving final rounds back in person (see [AI tools in the loop](#ai-tools-in-the-loop-check-the-policy-per-round)). Third, FDE is being credentialed and pushed out of the labs: OpenAI's Deployment Company, BCG X's campus FDE roles, and Anthropic's Claude Frontier Academy, announced October 2 (see [FDE](#forward-deployed-engineer-fde)).
>
> **August 2026 update:** Two datapoints still worth carrying into career planning. A Stanford Digital Economy Lab paper revised in August 2026 with ADP payroll data through June reports that workers aged 22-25 in AI-exposed occupations sit about **19% below** the employment level they would have reached had they kept pace with less-exposed peers, with no comparable gap for experienced workers; the mechanism is reduced hiring, not increased separations. And the infrastructure buildout is a clear wage story: Indeed Hiring Lab (July 14, 2026) puts data-center roles at **six of every 1,000 US job postings, up from two per 1,000 in May 2023**, with installation and maintenance work paying about **42% more per hour** than equivalent non-data-center roles.

This chapter is for engineers planning their next move, hiring managers building rubrics, and engineering leaders making organizational design decisions. It complements [TRANSITION_GUIDE.md](../TRANSITION_GUIDE.md) (how to transition into AI roles) and the [Question Bank](01-question-bank.md) (what to study).

---

## Table of Contents

- [The Three Headline Shifts](#the-three-headline-shifts)
- [Role Taxonomy in 2026](#role-taxonomy-in-2026)
- [Skills by Career Level](#skills-by-career-level)
- [What Job Listings Actually Require](#what-job-listings-actually-require)
- [Compensation Reality](#compensation-reality)
- [Geographic & Industry Distribution](#geographic--industry-distribution)
- [Interview Process Patterns](#interview-process-patterns)
- [Emerging Roles to Watch](#emerging-roles-to-watch)
- [Strategic Takeaways](#strategic-takeaways)
- [References](#references)

---

## The Three Headline Shifts

If you read nothing else, internalize these three things.

### 1. The market is paradoxically hot and cold.

Q1 2026 saw ~52,050 tech layoffs (Oracle 30K, Amazon, Meta, Dell), the highest Q1 since 2023 ([Kore1](https://www.kore1.com/tech-layoffs-2026/); [Tom's Hardware](https://www.tomshardware.com/tech-industry/tech-industry-lays-off-nearly-80-000-employees-in-the-first-quarter-of-2026-almost-50-percent-of-affected-positions-cut-due-to-ai)). Simultaneously, AI roles grew +8.9% QoQ and +4.8% YoY, with ~275,000 unfilled AI roles ([Allwork.space](https://allwork.space/2026/05/ai-hiring-is-rising-even-as-tech-layoffs-surge-140/)). Junior/entry-level engineers were hit hardest - routine codegen, QA testing, basic frontend work disproportionately cut. Senior + specialist AI roles remained resilient.

**In Q4 the AI-layoff story cooled, then reversed.** Challenger, Gray & Christmas counted 3,961 AI-cited cuts in September and 1,265 in October, the lowest month of 2026, then 20,992 in November (28% of the month's 75,321 announced cuts, themselves up 71% from October's 43,994). Challenger says the employers citing AI are now consumer products makers and insurers, not just tech. Year to date through November, Market/Economic Conditions (155,638) is still the leading stated reason, ahead of AI (142,393, about 21% of 692,510 cuts and up 160% from 54,694 a year earlier). Tech announced only 6,949 cuts in November, down 44% year over year, but its 178,450 for the year (up 16%, 26% of the total) is still large.

Much of the cutting is not attributed to AI at all. Uber cut about 3,300 roles (roughly 10%) on September 2 to remove management layers. Oracle began another round on September 14 while its fiscal 2026 capex reached $55.7B, up from $21.2B: AI infrastructure spending and engineering layoffs are often the same budget decision. eBay cut about 1,000 jobs (about 9%) in October without tying them to AI. Canva cut 1,271 people (22%) on November 3, merging product, growth, and platform into one organization with fewer managers and broader roles; it did not explicitly blame AI. American Express, cutting about 5% of its workforce, is the other framing: its CFO told CNBC in October that the aim is to remove management layers and "prepare for AI" before automating. Microsoft's Voluntary Exit Offer (October 26) still has no published amounts, end date, or AI rationale.

The entry-level evidence also firmed up, and it points to hiring and pay rather than unemployment:

- **Indeed Hiring Lab (September 17, 2026):** in the most AI-exposed occupations, the entry-level share of postings fell from 29% in 2021 to 10% in 2026, while the senior share rose from 22% to 47%. Advertised pay grew faster in exposed occupations, but most of that "AI premium" disappears once seniority mix is held constant.
- **US Census Bureau (working paper CES-WP-26-56, September 2026):** after late 2022, starting earnings for graduates of the most AI-exposed majors, led by computer science, fell about 13% relative to graduates of the least-exposed majors, which the authors compare to graduating into a large recession. About half the drop comes from graduates landing in lower-paying sectors, and the gap narrows to about 5% after two years.
- **Federal Reserve Bank of Dallas (September 22, 2026):** each 10-point rise in a major's share of automatable tasks is associated with a 1.7-point lower chance of employment in Texas within a year of graduating, and more graduates retreating to grad school.
- **NBER working paper w35796 (September 2026):** unemployment for bachelor's holders aged 22-25 was 7.3% in summer 2026, inside the range of the previous four summers, with no significant rise relative to older graduates.
- **Indeed Hiring Lab (November 18, 2026):** senior postings rose 19.2% from January 2025 to September 2026 while entry and mid-level postings each fell about 4%, and 50.4% of the class of 2025 were underemployed one year after graduating, against just under 40% for most of the past decade. These figures cover all occupations, and Indeed calls the evidence that AI causes the entry-level slowdown "still mixed".

Forecasters are split on software specifically: Indeed's Q3 Labor Market Outlook panel (123 panelists, surveyed September 8-16, 2026) put software development on both the list of sectors with the largest expected AI-driven job losses and the list with the largest expected gains.

**Implication:** "Tech hiring" and "AI hiring" are not the same story in 2026, and neither are "layoffs" and "AI layoffs". If your career is generalist mid-level SWE work, you're feeling the cold market. If you're AI-specialized at senior level, you're in a sellers' market. If you're entering the field, the door is narrower, and the penalty shows up as fewer junior postings, lower starting pay, and underemployment rather than as unemployment. Plan for a longer search either way: US payrolls fell by 6,000 in November and the mean spell of unemployment was 27.4 weeks (November jobs report, via Indeed).

### 2. The title is collapsing; the work is fragmenting.

Most companies now post "AI Engineer" as the umbrella, but inside the role you specialize quickly into RAG, agents, evals, fine-tuning, or platform work. ["Most AI job titles will collapse into 'AI Engineer' over the next 18 months; prestige labels survive only at frontier labs"](https://www.ivanturkovic.com/2026/04/24/ai-job-titles-2026-naming-chaos/). The "Prompt Engineer" standalone title has effectively disappeared from major job boards - the skill survived; the title didn't ([PE Collective](https://pecollective.com/blog/is-prompt-engineering-a-real-career/); [Medium - Prompt Engineering Is Dead 2026](https://medium.com/write-a-catalyst/prompt-engineering-is-dead-2026-ai-systems-engineering-7acdbbcb2160)).

**Implication:** If you're hiring a "Prompt Engineer," you're 18 months behind. Define the actual problem (eval rigor? agent debugging? customer-facing tuning?) and hire for that specific role.

### 3. Forward Deployed Engineer is the breakout role of 2026.

FDE didn't exist as a discrete category at frontier labs in mid-2025. By May 2026, OpenAI, Anthropic, and Google were all hiring hundreds. Google/Box CEOs publicly called it "the most in-demand job in tech" ([Fast Company](https://www.fastcompany.com/91541878/google-box-ceos-say-this-is-the-most-in-demand-job-in-tech); [Hashnode FDE guide](https://hashnode.com/blog/a-complete-2026-guide-to-the-forward-deployed-engineer)). TC at frontier labs held at $350-550K mid-to-senior (Aced's September 2026 estimate for OpenAI FDEs). By October the role had spread beyond the labs: OpenAI stood up a separate Deployment Company, BCG X began hiring FDEs straight from campus, and Anthropic announced a program to train 10,000 "Frontier Deployed Engineers" inside customers and partners by the end of 2027 (details under [Emerging Roles](#forward-deployed-engineer-fde)).

**Implication:** Frontier-AI buyers (Fortune 500, government, biotech) demand on-site engineering presence as a contractual deliverable. FDE is the role that exists because the buyer values it - not because it's the most efficient way to deliver software.

---

## Role Taxonomy in 2026

### Established titles (still hiring strongly)

| Title | Description | Where it's posted |
|-------|-------------|-------------------|
| **AI Engineer** | The de facto general-purpose AI title. Other titles are collapsing into it. | Universal - most postings |
| **LLM Engineer** | Centered on transformer fine-tuning, RAG, agents. Distinct from ML Engineer. | Mid-large companies; [iSmart LLM JD 2026](https://www.ismartrecruit.com/job-descriptions/llm-engineer) |
| **ML Engineer / ML+AI Software Engineer** | Classic training-and-deployment role. | [levels.fyi ML/AI focus](https://www.levels.fyi/t/software-engineer/focus/ml-ai) |
| **Applied AI Engineer** | Customer-embedded variant at frontier labs. | [Anthropic Applied AI](https://job-boards.greenhouse.io/anthropic/jobs/5116274008) |
| **Member of Technical Staff (MTS)** | Deliberately ambiguous title that blurs research vs engineering. | OpenAI, Anthropic, Thinking Machines, Mistral ([Scout AI on MTS](https://scoutnow.ai/blog/rebirth-member-of-technical-staff)) |
| **AI Research Engineer / Research Scientist** | Frontier labs only; PhD-preferred. | [Sundeep Teki - AI Research Eng 2026](https://www.sundeepteki.org/advice/the-ultimate-ai-research-engineer-interview-guide-cracking-openai-anthropic-google-deepmind-top-ai-labs) |
| **AI Solutions Architect** | Heavy in enterprise. | EY, Caterpillar, Deloitte ([EY listing](https://careers.ey.com/ey/job/Amsterdam-AI-Solution-Architect-1083-HP/1258705801/)) |
| **AI Platform Engineer** | Owns the internal LLM-ops platform. | [Augment Code spec 2026](https://www.augmentcode.com/guides/ai-platform-engineering-leader-job-spec) |
| **AI Engineering Manager** | Highest-paying single role; median $293.5K ([AI Pulse benchmarks](https://theaimarketpulse.com/salaries/)). | Universal at scale-ups+ |
| **AI Product Manager** | Required for nearly every B2B SaaS. | Universal ([Aakash Gupta](https://www.aakashg.com/product-manager-requirements/)) |
| **AI Technical Program Manager (TPM)** | Specializations: "Responsible AI TPM," "AI Infrastructure TPM," "GenAI Customer Performance TPM" | Microsoft, AMD, Together AI |

### NEW titles since 2025

| Title | Why it emerged | Where it's posted |
|-------|----------------|-------------------|
| **Forward Deployed Engineer (FDE)** | Frontier-AI buyers demand on-site engineering as a deliverable. | OpenAI (including the OpenAI Deployment Company), Anthropic, Google ([Anthropic FDE](https://job-boards.greenhouse.io/anthropic/jobs/4985877008)); consultancies hiring from campus (BCG X "Forward Deployed AI Engineer"); "Frontier Deployed Engineer" is a new variant at Anthropic customers and partners |
| **AI Evaluation Engineer** | Eval work matured into a discrete discipline. | OpenAI ([Applied Evals](https://openai.com/careers/software-engineer-applied-evals-san-francisco/), [Frontier Evals](https://openai.com/careers/research-engineer-frontier-evals-and-environments-san-francisco/)), Apple, Scale AI, Distyl, Apex; embedded evaluators at Faculty (Accenture) |
| **Agentic Systems Engineer / AI Agent Engineer** | Agents became their own engineering surface. | Teradata, GE Vernova, Deloitte, OpenAI ([Agent Infrastructure SWE](https://openai.com/careers/software-engineer-agent-infrastructure-san-francisco/)) |
| **AI Reliability Engineer** | Production AI needs SRE-like discipline; distinct from traditional SRE. | Anthropic ([Staff/Sr AI Reliability](https://www.anthropic.com/jobs)); AI SRE as a category being defined by Resolve.ai, Rootly. |
| **AI Security Engineer / LLM Red Team Specialist** | Prompt-injection defense and jailbreak research as a discipline. | Life360 ([Principal AI Security Engineer](https://www.remoterocketship.com/us/company/life360/jobs/principal-ai-security-engineer-ai-native-platform-united-states-remote/)); 10 emerging AI security roles enumerated by [Practical DevSecOps](https://www.practical-devsecops.com/emerging-ai-security-roles/). |
| **MCP Engineer / MCP Software Engineer** | MCP adoption made server development its own specialty. | Descope ([MCP SWE](https://careers.descope.com/p/fe57f6224769-mcp-model-context-protocol-software-engineer)) |
| **AI Operator / Computer-Use Specialist** | Tied to computer-use and persistent agents such as ChatGPT agent, Claude's Cowork (being merged into the main Claude app since September 16, 2026), and Microsoft Copilot Autopilot. | $75-120K specialist tier ([Coasty](https://coasty.ai/blog/best-computer-use-platform-2026-20260402)) |

### Roles disappearing or consolidating

- **Prompt Engineer (standalone):** Title is dying. Skill remains as table stakes.
- **Distillation Engineer:** Appears as a *responsibility* in fine-tuning/inference engineer postings, not its own widely-posted req.

---

## Skills by Career Level

### L4-L5 (Mid-level IC, 3-5 yrs)

- Python production proficiency - **71% of AI job postings** ([Second Talent](https://www.secondtalent.com/resources/most-in-demand-ai-engineering-skills-and-salary-ranges/))
- Hands-on with at least one major LLM provider SDK (OpenAI, Anthropic, Bedrock) and one orchestration framework - most commonly LangChain/LangGraph (34.3% of agentic AI postings; [Agentic Engineering Jobs](https://agentic-engineering-jobs.com/langchain-job-market-2026))
- Vector DB fundamentals: Pinecone, Weaviate, pgvector - tool-specific experience is learnable in weeks; conceptual understanding matters most
- RAG: chunking, hybrid search, BM25, reranking, retrieval evals
- Containerization: Docker (15.4%), Kubernetes (17.6%)
- Cloud: AWS (32.9%), Azure (26%)

### L6-L7 (Senior / Staff)

- Production LLM systems shipped end-to-end - "industry experience shipping real systems is a better signal than an academic credential"
- Multi-tenant isolation across vector indexes, GPU memory, agent state
- Eval frameworks (LangSmith / Langfuse / Braintrust); eval-gated CI/CD
- Fine-tuning / LoRA / QLoRA / RLHF
- Cost optimization - token budgets, model routing, caching
- "Reason about LLMs, vector stores, and RAG as part of standard system design, not as a niche specialty" ([Design Gurus](https://designgurus.substack.com/p/system-design-interviews-changed))

### L8+ (Principal / Leadership IC)

- Own agent orchestration layers, model-routing, LLMOps platforms serving all eng teams
- Runtime governance for non-deterministic systems
- Architect for SOC 2 / HIPAA / EU AI Act compliance - know when a DPIA (GDPR Article 35) and a FRIA (AI Act Article 27) are triggered (the Annex III high-risk obligations behind FRIA now start December 2, 2027; Article 50 transparency duties have applied since August 2, 2026, and the marking grace period ended December 2)
- "Define technical vision and scale engineering teams matters more than coding prowess alone"

### Manager track (EM / Director)

- AI Engineering Manager median $293.5K - highest-paying single role ([AI Pulse](https://theaimarketpulse.com/salaries/))
- Hiring rubrics now weight: "can you put this person in a room with a PM and a junior eng and have them drive technical direction without making a mess" - 5 of 7 hiring managers surveyed ([Design Gurus](https://designgurus.substack.com/p/system-design-interviews-changed))
- Mission alignment and safety judgment heavily weighted at frontier labs ([Anthropic EM guide](https://www.gethireready.com/interview-guides/engineering-manager-anthropic))

### PM track (AI PM / AI TPM)

- "AI is the new baseline, not a bonus skill"
- 4+ yrs PM, ideally B2B SaaS or AI-driven product
- Critical: "fewer than 1 in 4 senior AI PM candidates meet the bar for technical fluency + product rigor" ([Aakash Gupta](https://www.aakashg.com/product-manager-requirements/))
- "Candidates who can show a working prototype outperform those who can only describe one"

---

## What Job Listings Actually Require

### Must-Have (called out as required across 100+ postings)

- Python production code, 3+ yrs
- LLM API integration (OpenAI / Anthropic / Bedrock)
- RAG pipeline experience including vector DB, chunking, retrieval evals
- Production-grade observability and eval pipelines
- Cloud + Kubernetes + IaC
- Agent debugging / multi-step workflow tracing
- Prompt injection / jailbreak defense for security-sensitive roles

### Nice-to-Have (explicitly listed as "plus" or "bonus")

- Publications or OSS contributions; working portfolio of 3-5 projects beats a paper for applied roles
- CUDA / GPU-level optimization - must-have at NVIDIA/frontier labs, nice-to-have elsewhere
- Distillation / model compression
- Distributed inference experience
- Java/C++ for legacy enterprise integration
- Reinforcement learning beyond RLHF

### Top Tech Stack in Listings (May 2026)

Ranked by frequency:

1. **Python** - 71% of all AI postings
2. **PyTorch / JAX** - universal at frontier labs
3. **LangChain / LangGraph** - 34.3% of agentic postings, #1 framework
4. **LlamaIndex** - co-occurs in 38% of LangChain listings
5. **AWS (32.9%) / Azure (26%) / GCP / Vertex / Bedrock**
6. **Kubernetes (17.6%) + Docker (15.4%)**
7. **Vector DBs:** Pinecone, Weaviate, Qdrant, Chroma, pgvector
8. **MCP (Model Context Protocol)** - now ["a fundamental requirement"](https://medium.com/@adnanmasood/the-rise-of-model-context-protocol-mcp-skills-5f0d6a1c3579) at cutting-edge teams
9. **Observability:** LangSmith, Langfuse, Braintrust, Arize
10. **Inference engines:** vLLM, SGLang, TensorRT-LLM
11. **Terraform / Helm / Ray / Kubeflow / MLflow / Feast** - internal platform stack
12. **Provider SDKs:** OpenAI Agents SDK, Claude SDK, Vercel AI SDK, Mastra, Pydantic AI

### By Company Tier

- **Frontier labs** (Anthropic, OpenAI, SpaceXAI/xAI): PyTorch/JAX, vLLM/custom inference, internal evals, MCP servers, CUDA/GPU-level optimization
- **Scale-ups** (Cursor, whose product is now Grok Build; Harvey; Sierra; Decagon; Glean; Perplexity): TypeScript + Python mix, LangGraph / OpenAI Agents SDK, Pinecone/pgvector, LangSmith/Braintrust evals
- **Enterprises** (Deloitte, EY, Caterpillar, Citi): Azure-heavy, Bedrock, LangChain, governance/MLOps focus, on-prem capability

### Non-Technical Requirements

- **Communication / cross-functional collaboration** - table stakes at senior+
- **Customer-facing skills** - load-bearing for FDE roles; Anthropic requires 3+ yrs in "technical, customer-facing role"
- **OSS contributions** - Anthropic states explicitly: ["if you have done interesting independent research, written an insightful blog post, or made substantial contributions to open-source software, put that at the TOP of your resume"](https://www.sundeepteki.org/advice/how-to-get-hired-at-openai-anthropic-and-google-deepmind-in-2026)
- **Publications** - required for AI Research Engineer roles; applied roles weight shipped systems and open-source work over a PhD
- **Mission alignment** - Anthropic explicitly screens for it via a Behavioral and Values round
- **Regulatory experience:** SOC 2 / HIPAA / FedRAMP for enterprise; EU AI Act familiarity (FRIA/DPIA) for EU operations
- **Security clearance** - required for Lockheed and federal-adjacent roles

---

## Compensation Reality

> Public-source ranges only. Verify with [levels.fyi](https://www.levels.fyi/) for current data. All figures USD unless noted. The **Sweep** column says when each row was last checked: "Nov 2026" rows come from levels.fyi pages last updated November 5, 2026 (OpenAI: November 30; Google AI Engineer: October 19), and "Oct 2026" rows from levels.fyi pages captured October 2, 2026 (both self-reported, verified against offer letters where available; n is the submission count); "Sep 2026" rows come from the job-board and prep-vendor sources named in the row, and "May 2026" rows have not been re-run since the May 17 sweep.

| Tier / Company | Level | Total Comp | Sweep |
|---|---|---|---|
| **Anthropic** | All SWE | Median $882.5K TC (n=49); captured before the November 19 listing, so it reflects a private valuation | Nov 2026 |
| **Anthropic** | Senior SWE | $621K TC (per-level base no longer shown) | Nov 2026 |
| **Anthropic** | Lead SWE | $831K TC (the page now also shows a Software Engineer level at $482.5K) | Nov 2026 |
| **Anthropic** | Staff SWE | $1.41M TC | Nov 2026 |
| **OpenAI** | All SWE | Median $720K; averages run from $249.8K (L2) to $1.90M (L7), with L4 at $657.5K and L6 at $1.47M | Nov 30, 2026 |
| **OpenAI** | L5 SWE | $998.75K TC | Nov 30, 2026 |
| **OpenAI MTS / Research Scientist** | - | $245K – $685K base (federal filing) | May 2026 |
| **OpenAI FDE** | Mid-senior | $153K-$325K base; est. $350K-$550K TC (Aced estimate) | Sep 2026 |
| **OpenAI Deployment Company** | Founding FDE | Up to $400K (listing via a16z jobs; up to 50% travel) | Sep 2026 |
| **Cursor (part of SpaceX; product renamed Grok Build on November 30)** | SWE | Median $950K TC ($325K base plus $625K annualized stock), highest $1.65M (n=18) | Nov 2026 |
| **Sierra** | SWE | Median $460K TC ($300K base, $150K stock, $10K bonus), highest $789K (n=25) | Nov 2026 |
| **Thinking Machines Lab** | All eng | $450K – $500K base (Q1 H-1B filings) | May 2026 |
| Google AI Engineer | L3-L6 | Median $240K TC (n=38); per-level averages L3 $196K, L5 $355K, L6 $583K, no L4 data (the October 2 capture showed a $260K median and L6 at $1.15M) | Nov 2026 |
| Microsoft AI Engineer | All | Median $282K (n=9); May range $238K – $355K+ TC | Oct 2026 |
| **US AI Engineer (levels.fyi)** | All | Median $160K (p25 $110K, p75 $212.5K, p90 $287.5K; n=332) | Nov 2026 |
| **US National AI Engineer** | Entry (0-2y) | $90-135K base / $110-160K TC | May 2026 |
| **US National AI Engineer** | Mid (3-5y) | $140-210K base / $170-260K TC | May 2026 |
| **US National AI Engineer** | Senior (6-9y) | $180-280K base / $220-350K+ TC | May 2026 |
| **US National AI Engineer** | Staff/Principal (10+y) | $250-400K+ base / $350-600K+ TC | May 2026 |
| BCG X Forward Deployed AI Engineer | Campus hire | $110K-$190K base (secondary reporting, unconfirmed; the same band appears on BCG X's experienced-hire FDE posting) | Sep 2026 |
| RAG Engineer Senior | - | $195-290K base; $400K+ TC at frontier | May 2026 |
| LLM Fine-Tuning Specialist | - | $195K-$350K | May 2026 |
| AI Security Engineer | - | $152-210K | May 2026 |
| LLM Red Team Specialist | - | $160-230K | May 2026 |
| **AI Engineering Manager** | - | $293.5K median (highest-paying single role) | May 2026 |
| AI Product Manager | - | $141K – $250K (median $159K) | May 2026 |
| **Agentic AI Architect** | - | $260K – $420K base | May 2026 |
| AI Evaluation Engineer | - | Too few public postings for a stable range; companies level it against their senior SWE band. Use the US National Senior row as the anchor. | May 2026 |
| MCP / Integrations Engineer | - | New title with thin public data; typically leveled as senior platform engineering. Anchor to the senior SWE band. | May 2026 |
| London (Quant fund / FAANG) | Senior ML | £140-180K base; £200K+ TC | May 2026 |
| London (Google DeepMind) | Senior | £110-155K base + RSU | May 2026 |
| Berlin / Germany | Senior | €95-130K | May 2026 |
| **Bangalore (Top GCC / AI-first)** | Senior | ₹1-2 Cr TC | May 2026 |
| Bangalore (Fresh PhD / top MS) | Entry | ₹22-32 LPA | May 2026 |
| Singapore | Avg | S$221,200 | May 2026 |
| Singapore (Principal/Lead) | 10+y | S$323,505 | May 2026 |

**Sources:** [levels.fyi Anthropic](https://www.levels.fyi/companies/anthropic/salaries/software-engineer), [Anthropic S-1 on EDGAR](https://www.sec.gov/Archives/edgar/data/2130357/000162828026067168/), [Anthropic S-1/A (Nov 2, 2026)](https://www.sec.gov/Archives/edgar/data/2130357/000162828026068676/anthropicpbc-sx1ax1.htm), [Anthropic final prospectus (Nov 19, 2026)](https://www.sec.gov/Archives/edgar/data/2130357/000162828026074944/0001628280-26-074944-index.htm), [OpenAI](https://www.levels.fyi/companies/openai/salaries/software-engineer), [Cursor](https://www.levels.fyi/companies/cursor/salaries/software-engineer), [Sierra](https://www.levels.fyi/companies/sierra/salaries/software-engineer), [Aced OpenAI FDE](https://www.aced.io/jobs/fde/openai), [a16z jobs on the Deployment Company](https://a16zjobs.substack.com/p/openais-new-deployment-arm-is-hiring), [Management Consulted on BCG X FDE](https://managementconsulted.com/bcg-forward-deployed-ai-engineer/), [Pin AI Comp Guide 2026](https://www.pin.com/blog/ai-compensation-salary-guide/), [Kore1 salary guide](https://www.kore1.com/ai-engineer-salary-guide/), [AI Pulse benchmarks](https://theaimarketpulse.com/salaries/), [Career Check London 2026](https://www.careercheck.io/blog/ml-engineer-salary-london-2026), [Zen van Riel Europe](https://zenvanriel.com/job/ai-engineer-salary-europe/), [Scaler India](https://www.scaler.com/topics/ai-ml-engineer-salary-complete-guide/).

### Compensation insight

The gap between frontier-lab SWE medians on levels.fyi ($882.5K at Anthropic on November 5, 2026, $720K at OpenAI on November 30) and the US AI Engineer median ($160K on November 5) is roughly **4.5-5.5x**. Choose your company tier with eyes open.

Five cautions before you anchor a negotiation on these rows:

- **Small, self-reported samples move.** OpenAI's median read $710K on October 2, $640K on November 1, $600K on November 5, and $720K on November 30. Over November its L6 average fell from $1.80M to $1.47M while the median rose. Anthropic's median held at $882.5K on fewer submissions (55 down to 49). Cursor (n=18, down from 22) and Microsoft AI Engineer (n=9) are too thin to quote as market rates.
- **FDE pay depends on who employs you.** Frontier-lab FDEs sit at $350K-$550K estimated TC; consulting FDEs hired from campus reportedly start on a $110K-$190K base. Same title, roughly a third of the pay.
- **Anthropic equity is now public-company stock.** Anthropic priced its IPO at $83.00 a share on November 18, 2026, and its Class A shares have traded on Nasdaq as ANT since November 19 (first-day close $97.17, as reported). What that changes for an offer (general information, not financial advice):
  - **Grant price:** RSUs approved after September 30 and before the listing were valued at the $83.00 IPO price and vest on service alone, generally over four years. For an offer signed now, ask which date or average price sets the share count.
  - **Lock-up:** for non-founder directors, officers, employees, and consultants, up to 10% of locked-up holdings was released on November 19, 2026, and up to another 35% follows the fiscal 2026 results (no date announced as of December 16, 2026), with the rest by the earlier of the Q1 2027 earnings trigger or day 180. Founders and large holders are restricted for up to a year. Ask whether a new hire's shares fall under any of this, and which trading windows apply, and check the final prospectus for your own group.
  - **Tax:** the RSU performance condition was met when the registration became effective on November 18, so years of service-vested RSUs became taxable at once, with shares withheld to cover it, as the S-1/A laid out. New grants vest and are taxed on a normal schedule.
  - **Scale of equity pay:** stock-based compensation was $3.3B for the nine months to September 30, 2026, against $591M a year earlier, with about $32.3B of unrecognized RSU expense still to come. Headcount grew about 170% in the same year, to about 5,300, and the filing lists "periods of accelerated hiring followed by corrective actions" as a risk factor. Ask about the refresh policy.
- **OpenAI equity is not comparable.** OpenAI said in June that it had confidentially submitted a draft S-1, and Sam Altman told Fortune in September "I would say not 2026". One lab's stock has a daily market price; the other's has a private valuation and liquidity the company controls. Ask how often tenders happen, at what price, and who is eligible.
- **Equity is harder to value around a deal.** Outright acquisitions keep landing: Cursor became part of SpaceX in August 2026 (reported at about $60B in SpaceX stock), and NVIDIA confirmed on September 3 that it is buying Hugging Face for $12.93B, with closing expected in the first half of 2027 per press reports. License-and-hire deals, a common exit for startup teams, are still being struck (NVIDIA's reported roughly $6B licensing deal with Poolside includes offers to about 109 of its employees) but now carry antitrust risk: the DOJ is reportedly probing NVIDIA's Groq deal (reported at about $17-20B; terms undisclosed). Ask how unvested equity converts in an acquisition and what happens to employees who are not part of the hire.

---

## Geographic & Industry Distribution

- **The hubs are also the most exposed markets:** Indeed Hiring Lab's metro-level GenAI exposure score (August 25, 2026; US average about 44) is highest in San Jose (59), Seattle (57), Washington DC (54), San Francisco (53), and Austin (52). Indeed's reading is that more local work could be reshaped, not that the jobs disappear.
- **Texas metros recovered further than the coasts:** against pre-pandemic levels, postings across all occupations are about 30% lower in Seattle and San Francisco and 12% to 15% higher in Dallas, Austin, and Houston (Indeed Hiring Lab, November 18, 2026).
- **Data-center build-out pays, with strings attached:** Indeed's follow-up study (August 13, 2026) finds premiums over equivalent non-data-center roles of 63% (about $50,000 a year) for facilities managers, about $25,000 at the median for network engineers, and 42% per hour for installation and maintenance work. The tradeoffs: 26% of data-center postings specify up to 50% travel, and data-center IT staff are nearly 40x as likely to work nights. Demand is still climbing: Indeed's data-center postings index reached 247 in its October 22 snapshot (June 2024 = 100), up 147% since June 2024, while tech postings outside data centers sat at 99.
- **Sponsorship rules change in February 2027** (general information, not legal advice):
  - **Final:** a Labor Department rule published December 11, 2026 raises prevailing-wage floors for H-1B, H-1B1, E-3, and PERM filings from February 9, 2027. Level I moves from the 17th to the 34th wage percentile, Level II from the 34th to the 52nd, Level III from the 50th to the 70th, and Level IV from the 67th to the 88th. Determinations already approved are not reopened, but new filings for extensions, amendments, and employer changes are caught. With the wage-weighted lottery in force since February 27, 2026 (four entries at Level IV, one at Level I), it makes junior sponsorship the expensive case.
  - **Blocked, on appeal:** the $100,000 fee on new H-1B petitions is not being collected. A Massachusetts federal court vacated the guidance on June 8, and on September 30 a Northern California court (*Global Nurse Force v. Trump*) vacated the policies and enjoined enforcement, including under the September 2026 renewal. The government has appealed, the First Circuit denied a stay in the Massachusetts case on July 24, a D.C. court had upheld the fee in December 2025, no appellate ruling on the merits was found as of December 16, 2026, and USCIS says it still plans to collect if the order is lifted. Ask who bears that cost if it does.
  - **Proposed only:** a $103,265 fee on cap-subject H-1B petitions (comments closed September 24), and a $70,000 school-paid fee for a student's initial OPT (comments closed November 9).
- **Two-tier market:** in January 2026, Indeed Hiring Lab reported that about 95% of hiring firms had not posted an AI job, with adoption concentrated among the largest firms ([Indeed Hiring Lab Jan 2026](https://www.hiringlab.org/2026/01/16/ai-adoption-accelerating-still-concentrated-among-largest-firms/))
- **Enterprise adoption:** 72% of enterprises have at least one AI workload in production as of Q1 2026 ([Medha Cloud](https://medhacloud.com/blog/ai-adoption-statistics-2026))
- **Consulting boom:** BCG reports 25% of $14.4B 2025 revenue ($3.6B) was AI consulting ([Metaintro BCG](https://www.metaintro.com/blog/bcg-25-percent-ai-revenue-consulting-jobs-2026))
- **Remote-friendly:** LangChain ecosystem 35.2% remote, 48.4% hybrid, 16.4% strictly onsite
- **AI share of postings at a record:** AI-related postings reached 7.8% of all US postings in Indeed Hiring Lab's November 24, 2026 snapshot (data to November 13), up from 7.3% a month earlier and a previous peak of 3.3% in 2022 ([Indeed Hiring Lab, Nov 2026](https://hiringlab.indeed.com/2026/11/24/us-labor-market-snapshot-november-2026/)). The count is keyword-based (ML, data science, GenAI, ChatGPT), so it measures AI mentions, not AI-engineer headcount. The same snapshot puts software development postings at 82 (February 2020 = 100), up 23.4% year over year, and all postings at 106.2. New postings (seven days or less) sit lower, at 93.3, so Indeed cautions that part of the rise may be jobs taking longer to fill

---

## Interview Process Patterns

The May 2026 standard at AI-native companies:

1. **Recruiter screen** (30 min) - culture/mission + comp + visa
2. **Technical phone screen** (60-90 min) - practical coding, production-style
3. **Take-home** (48 hr - 3 day) - common at LangChain, Mistral, Eightfold; build a small RAG/agent system. ["Not a test of whether you can build, but how - code quality, evals, error handling"](https://github.com/alexeygrigorev/ai-engineering-field-guide/blob/main/interview/01-interview-process.md)
4. **Onsite/virtual loop** (4-6 hr): coding round + AI system design + project deep dive + behavioral. ["Whiteboard-only rounds are mostly gone, even Google's format is collaborative now"](https://designgurus.substack.com/p/system-design-interviews-changed)
5. **Hiring manager / values round** - explicit at Anthropic; increasingly includes how you use AI day to day (DoorDash's values and manager rounds, per October reports) and what outcomes it produced

### AI-role specifics

- **System design rounds** now expect LLM infra, GPU scheduling, vector stores, RAG, eval-gated CI, cost/latency tradeoffs
- **AI-assisted coding rounds** exist at some companies (Meta's stated format, Sierra's and Applied Intuition's published onsites, Canva, a Google pilot, and candidate reports from Stripe, LinkedIn, Scale AI, Rippling, DoorDash, Instacart, Shopify, Pinterest, and others) but are not standard; see [the policy table below](#ai-tools-in-the-loop-check-the-policy-per-round) and [what candidates reported](#what-candidates-reported-june-to-december-2026). Where AI is allowed, the scored skill is output validation, not prompt cleverness
- **Take-home transparency:** where AI use is permitted, add an "AI audit note" - what you used AI for, what you changed, why. Transparency beats stealth
- **Sierra:** the published onsite (April 2026) is Plan, a 2-hour Build with any AI tools, then Review, with no algorithm rounds
- **Cursor:** candidate reports posted in August and September 2026 describe a classic 60-minute coding phone screen in which you write all the tests, and none mention AI tools. Earlier mentions of an 8-hour take-home in Cursor's own product could not be traced to a dated 2026 report
- **Anthropic:** "the answer that sounds like it was written the night before is a bad signal"

### AI tools in the loop: check the policy per round

AI-in-interview policy split in 2026 instead of converging. Two trends run in parallel: some companies score how you work with an assistant, and others are moving rounds back in person to verify that you can work without one.

| Company | Policy (as publicly reported) | Source quality |
|---|---|---|
| **Meta** | AI-enabled coding round since October 2025: 60 minutes in CoderPad on a multi-file codebase with tests, progressing from fixing bugs to building a feature to optimizing. Meta's hiring page now says many interviews include a built-in AI assistant you are expected to use, though its body text still says "select roles", so ask your recruiter whether your loop has it. Design interviews also run in CoderPad, with Mermaid Markdown for diagrams and the same assistant. You pick the model (Claude, ChatGPT, Gemini, or Meta's own); outside tools are not allowed. Prep materials and a practice session in the same tool are in Career Profile: use them | Meta's [hiring-process page](https://www.metacareers.com/hiring-process/) (undated, seen December 16, 2026); it publishes no rubric. The round structure comes from prep sites ([Hello Interview](https://www.hellointerview.com/blog/meta-ai-enabled-coding)), which also report it in engineering manager onsites, and candidate reports from August and September 2026 match it |
| **Google** | Pilot for junior to mid-level roles on select US teams, started May 2026: Gemini allowed in a "code comprehension" round (read, debug, and optimize an existing codebase) from H2 2026; the Googleyness and Leadership round adds a technical design discussion of a past project | Business Insider (May 7, 2026), confirmed by Google's VP of recruiting; no pilot results published |
| **Anthropic** | Live interviews are "all you, no AI assistance unless we indicate otherwise"; take-homes without Claude unless indicated. Candidates describe one such indication: an onsite PR-review round with Claude Code allowed (August to early November 2026; see below). Separately, one hiring manager dropped the traditional coding interview for his team in October 2026 (see below); that is a team practice, not a policy change | Anthropic's candidate AI guidance (last updated July 10, 2025, unchanged as of December 16, 2026); the PR-review round is candidate-reported |
| **OpenAI** | AI expectations vary by interview, and some formats allow AI | OpenAI's interview guide as summarized by [a prep site](https://mlmentorship.com/prep/frontier-labs/); the AI-allowed rounds below are candidate-reported |
| **Sierra** | Published format (April 22, 2026): the coding and algorithm rounds are gone, and the coding phone screen became system design. The onsite is Plan, then a 2-hour Build with any AI tools while the interviewer leaves the room (cutting scope is encouraged), then Review: demo, code review, path to production, and how you used AI. A debugging round on a colleague's draft PR is in pilot, with its AI policy undecided | Company post ([Sierra](https://sierra.ai/blog/the-ai-native-interview)) |
| **Applied Intuition** | Published format (July 22, 2026): the 45-minute phone screen stays no-AI. The onsite is a 45-minute system design, then two hours to build a working prototype of that design with any model and framework, then a demo to a panel of engineers | Company post ([Applied Intuition](https://www.appliedintuition.com/engineering-blog/hiring-engineers-age-of-agents)). Over 30 real onsites, 86% of its 15 interviewers said the format gave a better read; that is interviewers rating their own format, not hire outcomes |
| **Canva** | AI tools expected in at least one round. One candidate (August 2026) finished an AI-assisted frontend build early with no defects and was still marked down for delegating too little to the assistant | Company posts and candidate reports ([Hacker News, Aug 25, 2026](https://news.ycombinator.com/item?id=49427912)) |
| **Cursor** | No published AI-in-interview policy found, and no 2026 candidate report mentions AI tools in its screens; the reported screens are classic coding (see below) | Candidate reports, August and September 2026 |
| **Microsoft** | No published AI-assisted interview format found; one candidate reports an AI-required design round in an SDE-2 onsite (September 2026; see below) | Candidate report only |

The counter-trend is in-person verification. Stanford economist Nick Bloom told Business Insider (July 31, 2026) that some tech firms are moving middle and final rounds back on site because AI undermines remote coding tests, and Greenhouse's 2025 AI in Hiring Report found 39% of US hiring managers running more in-person interviews to verify candidates.

**Prep implication:** ask the recruiter for the AI policy of each round, in writing. Using AI where it is barred ends the loop; refusing it where it is expected wastes the round. In AI-enabled rounds the work is verification: reading unfamiliar code, testing what the model produced, and explaining why you rejected a suggestion.

<a id="what-candidates-reported-june-to-november-2026"></a>
### What candidates reported, June to December 2026

Every row below is candidate-reported on public forums and prep sites, last checked November 5 and 6, 2026 (the Anthropic manager, Google, Palantir, HackerRank, and Amazon SDE L4 reports on December 16). Companies do not confirm interview content, prep sites add their own follow-ups, and several listings can trace back to one candidate, so read a row as "at least one candidate saw this", not as the company's format. Dates are posting months unless an interview month is given, and Aced shows relative dates, so its months are approximate. Company-stated formats are in the policy table above. Worked answers for these rounds are in the question bank's [Questions From Recent Interview Reports](01-question-bank.md#questions-from-recent-interview-reports).

| Company, role | Reported loop and notable rounds | AI tools, as reported | Candidate-reported |
|---|---|---|---|
| **Anthropic**, SWE | 90-minute CodeSignal assessment; a 20-30 minute recruiter screen weighted toward AI safety; hiring-manager and technical screens; a virtual onsite with coding, one or two system design rounds written in a shared doc, a 20-minute project presentation, hiring manager, and culture. One design format is a review of a teammate's flawed batched-inference design doc: rank the flaws, then do the GPU capacity math | Barred by default. Candidates describe an onsite PR-review round with Claude Code allowed: review four PRs in a browser IDE and a GitHub-style site, comment on each, then improve one | Aug to early Nov 2026 ([PR review](https://prachub.com/interview-experiences/anthropic-software-engineer-interview-experience-reviewing-and-improving-pull-requests-with-claude-code), [doc review](https://www.teamblind.com/post/anthropic-system-design-onsite-design-doc-256t8afc)) |
| **Anthropic**, Engineering Manager | Two reports. One describes a document-review task with only 5 minutes to read, with flaws "mostly catchable quickly". The other, for data infrastructure, had a final loop of five remote interviews and no take-home; its system design round was a critique of a prebuilt inference design, and people management, decisions, and culture outweighed coding | Not stated | Interviews about Dec 2026, in progress ([report](https://www.aced.io/experiences/anthropic-senior-engineering-manager-interview-abace1)), and about Apr 2026 ([report](https://www.aced.io/experiences/anthropic-engineering-manager-interview-028476)) |
| **OpenAI**, SWE and MLE | Recruiter, back-to-back 60-minute coding and design screens, then four to five onsite rounds: multi-part, test-gated coding; design; project slides; behavioral with mission questions (why OpenAI, speed versus safety). MLE screens add a Colab round: find planted bugs in a small PyTorch transformer, then add a KV cache | Varies: allowed on some full-stack teams' hands-on round; one June report describes a beta agentic-coding round in an existing codebase, run as a pilot | Jun to Oct 2026 ([reports](https://prachub.com/interview-experiences?company=openai), [MLE screen](https://prachub.com/interview-experiences/openai-machine-learning-engineer-interview-experience-transformer-bug-hunt-with-kv-cache-from-scratch-and-a-five-part-plant-infection-problem), [agentic pilot](https://mlmentorship.com/prep/frontier-labs/)) |
| **OpenAI**, FDE | One-week take-home (semantic search over a product catalog that ChatGPT can call), a walkthrough with a team member, and an AI-enabled coding screen; the candidate was told a final panel would revisit the same solution (they withdrew before it) | AI-enabled coding screen | Posted Aug 2026, interview about May ([Aced](https://www.aced.io/experiences/openai-forward-deployed-engineer-interview-0b9c09)) |
| **Meta**, SWE and MLE | AI-enabled coding (fix a bug, implement, optimize), which prep sites say replaces one coding round, though two candidates had both coding rounds AI-enabled; agentic design prompts such as a ticket-triage agent or a code-review agent (which parts need an LLM, how to validate its output, cost per call); behavioral themes on AI-driven impact | Built-in assistant with a model picker; one candidate found it missing in the design round | Posted Aug and Sep 2026, two of them for March and April interviews ([Hello Interview](https://www.hellointerview.com/blog/meta-ai-enabled-coding), [ticket-triage agent](https://prachub.com/interview-experiences/meta-software-engineer-interview-experience-five-rounds-including-ai-coding-and-a-new-agentic-system-design-round), [code-review agent](https://prachub.com/interview-experiences/meta-software-engineer-interview-experience-two-ai-coding-rounds-a-leetcode-system-design-and-an-ai-enabled-design-round-with-no-ai)) |
| **Google**, Staff SWE (L6) | Coding, a director behavioral, and two system designs that reused one prompt: an AI agent that lets enterprise users search and query their data and documents | Not stated | Interview Sep 2026 ([report](https://www.aced.io/experiences/google-staff-software-engineer-interview-751e9b)) |
| **Palantir**, forward deployed roles | FDSWE: a re-engineering round (find the duplicate-alert bug in an unfamiliar system, then blast radius, cleanup, and customer impact), with behavioral scoring inside technical rounds. Entry-level infrastructure: a 3-hour virtual onsite of learning (taught an internal product, then given new constraints), decomposition, and Python debugging | Not stated | Interviews about Aug 2026 ([FDSWE](https://www.aced.io/experiences/palantir-forward-deployed-engineer-interview-6248d6)) and Oct 2026 ([infrastructure](https://www.aced.io/experiences/palantir-forward-deployed-engineer-interview-2d15ae)) |
| **HackerRank**, Data Engineer 2 (India) | The first technical round was run by an AI interviewer: 30 minutes on a Python schema validator (new fields, missing columns, type mismatches with row indexes), then about 15 minutes of code review and optimization questions | The interviewer is the AI | Interview about Sep 2026 ([report](https://www.aced.io/experiences/hackerrank-data-engineer-interview-0efce7)) |
| **Stripe**, SWE | Virtual onsite: Integration, Bug Squash (fix a bug in a real open-source library), an AI coding round, a coding round without AI, and a manager behavioral; one senior report had no system design round | AI round: 60 minutes on HackerRank with a built-in chat where you pick the model, on a transaction-rules engine that grows to AND/OR and nested parentheses, with your own tests. AI reportedly barred in Bug Squash and Integration | Aug to Oct 2026 ([report](https://prachub.com/interview-experiences/stripe-software-engineer-interview-experience-reconciliation-a-requests-307-bug-squash-bikemap-and-an-ai-exercise-no-offer), [Prepfully](https://prepfully.com/interview-guides/stripe-software-engineer)) |
| **LinkedIn**, Staff AI Engineer | Five one-hour onsite rounds: AI modeling fundamentals (transformer complexity, GQA, FlashAttention), AI system design, data coding, a case study scored for behavioral signal, and Coding with AI | Coding with AI: an IDE with built-in agents on a small repo with four or five sub-parts; the candidate says long agent output ate the clock. Hello Interview describes general SWE loops differently: CoderPad, a chat panel that cannot edit your code, rules that vary by interviewer, and weight on concurrency follow-ups, so leave time for them ([guide](https://www.hellointerview.com/blog/linkedin-ai-enabled-coding)) | Oct 2026 ([report](https://prachub.com/interview-experiences/linkedin-seniorplus-machine-learning-engineer-interview-experience-five-onsite-rounds-downleveled-to-senior)) |
| **Amazon**, SDE | A September interview describes an online assessment with an AI-labeled debugging section (fix a movie-search backend) beside an algorithm problem. An L4 candidate reports a four-round AWS loop in which the hiring manager discussed how you use GenAI to speed up your work and the Bar Raiser was all Leadership Principles | Assistant use implied by the assessment's section name, not stated | Interviews Sep 2026 ([assessment](https://prachub.com/interview-experiences/amazon-software-engineer-interview-experience-online-assessment-with-a-merge-strings-conflict-problem-and-an-ai-spring-boot-bug-fix-task)) and Oct 2026 ([L4 loop](https://www.aced.io/experiences/amazon-software-engineer-interview-c1a514)) |
| **Netflix**, applied GenAI MLE | A 60-minute screen split between ML fundamentals (KV cache, how Q, K, and V are computed) and a live review of a feature-pipeline PR whose tests all pass, hunting for production risks | Not stated | Posted Oct 2026, interview Sep ([report](https://prachub.com/interview-experiences/netflix-machine-learning-engineer-interview-experience-ml-fundamentals-plus-a-production-pr-review-rejected)) |
| **Scale AI**, Backend | Task-scheduler coding, behavioral, a metrics-driven project presentation, an embedding and classification inference API design, an AI-enabled practical (turn a CSV into JSON with an LLM-assigned category per row, then parallelize the calls), hiring manager | Allowed in the practical, but you write the prompts; the interviewer stopped a candidate from pasting a screenshot of the question into the assistant | Posted Aug 2026, interview Jul ([report](https://prachub.com/interview-experiences/scale-ai-backend-engineer-interview-experience-full-onsite-loop-with-a-claude-assisted-coding-round)) |
| **Harvey**, SWE | Spreadsheet-engine phone screen; onsite agentic design (an agent that checks a document against a rule set and revises it) with eval follow-ups for each component, notebook RAG coding in NumPy and pandas, and a project deep dive | No policy stated | Aug to Oct 2026 ([report](https://prachub.com/interview-experiences/harvey-software-engineer-interview-experience-virtual-onsite-with-agentic-design-rag-coding-and-project-deep-dive)) |
| **Luma AI**, SWE | An 8-12 hour take-home (one of five prompts), then an onsite review of it where interviewers add new customer requirements | Expected: you submit your coding-assistant chat logs with the code | Sep 2026 ([report](https://prachub.com/interview-experiences/luma-software-engineer-interview-experience-ai-product-engineering-loop-with-a-take-home-review-cto-chat-and-build-uber-system-design)) |
| **Cursor**, SWE | A 60-minute phone screen: build a Merkle tree over a directory, look up a path's hash, and diff two trees, writing all the tests yourself; one variant runs inside a real repo | None of the 2026 reports mention AI tools | Posted Aug and Sep 2026, interviews Feb and Sep ([report](https://prachub.com/interview-experiences/cursor-software-engineer-interview-experience-60-minute-merkle-tree-phone-screen-finished-everything-and-still-rejected), [repo variant](https://prachub.com/interview-experiences/cursor-software-engineer-interview-experience-a-merkle-tree-diff-problem-run-inside-a-real-repo)) |
| **DoorDash**, SWE and E4 full-stack | An AI-required round and a no-AI round in the same onsite. AI round: build live courier tracking with server-sent events on an existing Node backend in staged milestones, or extend a graph-based refund processor (partial refunds, repeated requests, latency) and finish by summarizing the session and drawing an architecture diagram. No-AI round: a user-management CRUD build. Values and manager rounds ask about everyday AI use | Required in the AI round; one report lists prompts, model choice, engineering judgment, testing AI output, and PR review as the evaluation areas. A secondhand account says the interviewer weighted the SSE work and the AI-assisted process over finishing a chat feature, and another candidate felt iteration mattered more than reviewing every generated line | Interviews Oct 2026, posted Nov 5, one account secondhand ([courier tracking](https://prachub.com/interview-experiences/doordash-software-engineer-interview-experience-payments-and-ai-assisted-tracking), [refund processor](https://prachub.com/interview-experiences/doordash-software-engineer-interview-experience-payments-ai-workflows-and-routing-debugging), [secondhand](https://prachub.com/interview-experiences/doordash-full-stack-engineer-interview-experience-a-secondhand-account-of-ai-coding-rounds)) |
| **Instacart**, Full-Stack | A 90-minute CodeSignal assessment with five questions and a live view of your web app: two where you question an AI to get the requirements, two AI-assisted builds with Claude Code (search and filtering; a notification service with idempotency and async edge cases), and one bug fix without AI. The candidate scored 650 of 1000, could not review all the generated code in time, and was rejected the next day | Required in four of five questions. A separate SWE onsite report (posted September 21) allowed AI only to explain code and localize bugs, not to write the fix | Assessment Sep 2026, posted Oct 6 ([assessment](https://prachub.com/interview-experiences/instacart-full-stack-engineer-interview-experience-a-90-minute-ai-assisted-oa-and-next-day-rejection), [onsite](https://prachub.com/interview-experiences/instacart-software-engineer-interview-experience-ai-debugging-and-unclear-coding-assumptions)) |
| **Microsoft**, SDE-2 | An AI-required design round (a Windows notification system that many applications can post to) beside a conventional design round (restaurant proximity search within 10 km) | Required in the AI design round, judged on how you write and refine prompts and evaluate the AI's answers; pasting its output was not the goal | Sep 2026 ([report](https://prachub.com/interview-experiences/microsoft-software-engineer-interview-experience-sde-2-loop-with-an-ai-assisted-design-round-and-a-linux-cp-deep-dive)) |
| **Shopify**, SWE | AI coding in both the technical screen and the onsite, on different problems: over a Google Meet screen share you use your own IDE and tools on a GitHub repo that is empty or holds only a README, then push a branch that is reviewed later. Problems grow through follow-ups (grid robot navigation, an LRU cache, a Unix `tail` that must not load the whole file). A November screen asked for gift-exchange assignments read from a CSV with nobody assigned to themselves, then added restrictions on who may give to whom | Allowed, your own tools. The November candidate's assistant proposed two algorithms by names the candidate did not know, which was hard to use under time pressure | Screen Nov 2026 ([report](https://prachub.com/interview-experiences/shopify-software-engineer-interview-experience-gift-matching-with-ai)); format from a 2026 Hello Interview guide based on candidate reports ([guide](https://www.hellointerview.com/blog/shopify-ai-enabled-coding)) |
| **Pinterest**, SWE | Onsite: with an AI assistant, add LRU and LFU caches (fixed capacity, LFU ties broken by least recent use, O(1) average get and put) to an existing codebase, write tests, benchmark both, and explain how you directed the assistant, caught semantic errors, and decided the code was ready to merge | Allowed; the merge decision is what is scored. The page's follow-ups (an LFU bug once a frequency bucket empties, thread safety, rejecting a faster-looking implementation) may be site-written | Listed Sep 2026 ([question page](https://prachub.com/interview-questions/review-ai-generated-lru-and-lfu-cache-changes)) |
| **Intuit**, Staff SWE | A chained onsite on one service: a 75-minute craft demo that extends a small Spring Boot (or Python) app with new APIs for given user stories, a 60-minute design round that scales the same service (schema, queries, search speed, indexes), and a 30-minute AI round that adds a recommendation API to the service, which already called an open-source LLM API, covering RAG, hallucination, and prompt engineering | Mixed: ChatGPT was acceptable for writing craft-demo tests because the point was deciding what deserves tests; the AI round was judged on reasoning toward a good prompt, not on finishing tests | Interview Dec 2025, posted Oct 21, 2026, offer ([report](https://prachub.com/interview-experiences/intuit-staff-software-engineer-interview-experience-laid-off-craft-demo-and-an-ai-round-then-an-offer)) |

**Patterns across the reports.** Six things repeat. First, AI-tool rules are moving from banned to allowed to required: Glean ran a 75-minute pairing round in which using the assistant was mandatory and you had to explain how you split the work with it ([September 30](https://prachub.com/interview-questions/ai-paired-rate-limited-wikipedia-crawler-that-prioritizes-unseen-title-initials)), Rippling phone screens ran in HackerRank's agentic mode with AI required ([October](https://prachub.com/interview-experiences/rippling-software-engineer-interview-experience-phone-screen-with-agentic-hackerrank-ai-and-an-interviewer-who-kept-changing-his-mind)), and another Rippling screen let candidates choose AI at the price of a harder question ([October](https://prachub.com/interview-experiences/rippling-senior-software-engineer-interview-experience-phone-screen-where-you-choose-whether-to-use-ai)). Second, feedback on AI use contradicts itself: a Canva candidate was marked down for delegating too little (August 25, above), while a Rippling candidate believes a rejection came from AI-assisted code that looked too polished ([October 20](https://prachub.com/interview-experiences/rippling-software-engineer-interview-experience-pluggable-logger-phone-screen-rejected-after-using-cursor)), so ask what the round scores before you start. Third, you defend everything you built, live: OpenAI's FDE loop includes a live walkthrough of the take-home (posted August), Luma's onsite changes the requirements on your take-home (September), and ElevenLabs followed its online assessment with a generated question asking why you chose your approach, with two minutes to answer ([posted October 3](https://prachub.com/interview-experiences/elevenlabs-software-engineer-interview-experience-three-question-oa-with-a-surprise-2-minute-ai-follow-up)). Fourth, LLM-specific coding concentrates in MLE loops: debug a transformer and add a KV cache (OpenAI, September), write multi-head attention from scratch with no tests provided ([Meta, September 25](https://prachub.com/interview-questions/implement-the-forward-pass-of-multi-head-attention-from-scratch)), build a continuous-batching decode loop (xAI new-grad MLE, September 5). Lab SWE coding stays classic: work queues and credit ledgers at OpenAI (August to October) and profiler-trace parsing at Anthropic (August and September). The main exception is tokenizers: an Anthropic SWE listing from September has one, and outside the labs a Glean SWE listing (September 30) asks for a BPE tokenizer. Fifth, AI-allowed and AI-banned rounds now sit in the same loop, and the AI-assisted format is reaching system design: DoorDash pairs an AI-required build with a no-AI CRUD round (October), Instacart lets the assistant explain code in one onsite but write it in the assessment (September), and Microsoft ran an AI-required design round in an SDE-2 onsite (September), the same move Meta's hiring page describes for its design interviews. Sixth, "critique this design" is reported at Anthropic for engineers and managers alike, and a separate manager report describes a document-review task (subject not stated) with only 5 minutes to read. Practice a fixed triage order: requirements, capacity math, failure modes, isolation, cost. That order is our advice, not a reported rubric.

**Interviewer and platform signals.** These come from companies, interview vendors, and prep sites, not from candidate reports, so treat vendor figures as vendor-reported.

- **Amazon (October 2026):** a revised software development engineer role guideline by Terk Terkowitz, VP and Distinguished Engineer, says "what matters most is the outcome, not which tools are used", asks leaders to use AI hands-on for production work and engineers whose work does not benefit from current AI to document why, and warns that targeting input metrics like token usage can backfire ("tokenmaxxing is at odds with frugality"). It says nothing about interviews, but expect behavioral rounds to probe AI-assisted outcomes and judgment rather than how much you used the tools ([Amazon](https://www.aboutamazon.com/news/company-news/amazon-software-engineer-role-guideline-ai)).
- **Hello Interview (undated, seen December 16, 2026):** its AI Coding guide names Meta, Shopify, LinkedIn, Canva, and Uber among companies running AI-enabled rounds, in two main formats: structured (a browser environment such as CoderPad with a fixed model set, moving from bug fix to feature to scale; Uber uses HackerRank with a pre-set repository) or open-ended in your own editor. A few companies instead hand you a pull request and ask for an approve or reject decision. It scores problem solving, control over the AI, verification habits, and communication, says Canva interviewers pause after each generation to ask what the code does, and notes that Meta and LinkedIn both offer practice sessions on their platform ([guide](https://www.hellointerview.com/learn/ai-coding), [formats](https://www.hellointerview.com/learn/ai-coding/overview/interview-formats)).
- **HackerRank (July 29, 2026, vendor):** recommended formats are finding a subtle bug in AI-generated code, a multi-step build whose requirement changes midway, and defending one of two AI-produced approaches. Its Plan Mode has candidates draft an approach with AI before coding, reviewers can compare the plan to the final solution, a Diff View shows every AI change, and an AI Fluency score draws on IDE activity and chat, including which suggested diffs you apply or reject; candidates with minimal AI interaction get no fluency score ([formats](https://www.hackerrank.com/blog/how-to-interview-engineers-who-use-ai-coding-assistants/), [release](https://www.hackerrank.com/blog/how-hackerrank-is-rebuilding-developer-hiring-for-the-agentic-era/)).
- **Karat (October 2026, vendor):** because a candidate can now submit a correct solution without showing the decisions behind it, Karat says live interviews should score reasoning, debugging, technical judgment, use of AI, validation of AI output, and error identification. Its October 27 survey report says 82% of leaders see more product and feature volume from AI but 67% see longer time to market and 44% more coding errors, moving the bottleneck to review, requirements, design, and testing ([interviews](https://karat.com/enterprise-technical-interviews/), [report](https://karat.com/will-ai-replace-software-engineers/)).
- **AI interviewers (our advice, prompted by the HackerRank report above):** treat the round like a recorded exam. State assumptions and edge cases out loud or in comments, since you cannot read the interviewer's face, keep five minutes for the review questions, and ask the recruiter who sees the recording.
- **GitLab (proposed, April 2026):** a handbook working group proposes an AI-native SWE loop: an asynchronous merge-request assessment before the interview, about an hour of greenfield design and implementation with GitLab Duo, and about an hour of codebase navigation, with "awareness of AI limitations" and validation discipline on the rubric. Its exit criteria were still unmet as of December 16, 2026 ([handbook](https://gitlab.com/gitlab-com/content-sites/handbook/-/raw/main/content/handbook/company/working-groups/ai-native-hiring.md)).
- **AI product rounds for PMs (prep-site question pages, October 2026, not attributed to candidates):** Netflix asks you to pick an AI agent's job and prove it shortens time to start watching, Uber to design an AI product for riders or drivers, with follow-ups on beating a rule-based version and on experiments where treatment and control users compete for the same trips, and an Anthropic PM page asks how you would improve Claude Sonnet as a foundation model, including whether an agentic gain that makes requests slower and costlier ships in Sonnet or waits for Opus ([Netflix](https://prachub.com/interview-questions/netflix-product-sense-choosing-the-job-and-scope-for-an-ai-agent), [Uber](https://prachub.com/interview-questions/uber-product-design-build-an-ai-powered-product-for-riders-or-drivers), [Anthropic](https://prachub.com/interview-questions/choosing-which-model-capabilities-to-improve-next-in-claude-sonnet)).

### Frontier-lab specifics

- **Anthropic:** the commonly reported coding round is a 90-minute, 4-level progressively harder problem testing whether you write clean modular code that absorbs new requirements. Expect variation by team: on October 27, 2026, Felix Rieseberg, a hiring manager on Claude Desktop and Cowork, wrote that he had "laid the traditional coding interview to rest" and now screens candidates on portfolios of working prototypes. That is one manager's practice, not company policy; headlines saying Anthropic killed the coding interview overstate it, so ask your recruiter which format your team uses. Values round explicit. Candidate-reported system design prompts (via the prep vendor Aced, formerly Exponent, September to October 2026) lean on infrastructure: an inference batching system for a single GPU handling up to 100 inputs per batch while users wait synchronously, a peer-to-peer system that moves a large file from a bandwidth-constrained source to thousands of machines, and a token-generation service at 100,000 RPS. For machine learning engineer roles Aced also lists "design an agentic AI system that can autonomously adapt to new tasks."
- **OpenAI:** "Design the OpenAI Playground" - wireframes + API + DB schema for thread/message history; multi-tenant secure cloud IDE. Also candidate-reported: a GPU credit management system. The FDE loop reportedly runs six stages, including system design under token-cost, latency, and eval-gate constraints and a role-play with a simulated non-technical executive (Aced, September 2026).
- **Mistral (Paris):** 5-round process, no remote, with a dedicated "LLM theory" stage covering transformer internals and alignment
- **Applied-AI companies:** candidate-reported prompts include an insurance-claims agent that uses RAG to output an approval decision while controlling token cost (Scale AI) and an agentic customer-support system for Spotify (Sierra). Model answers treat cost as a first-class constraint and measure retrieval separately from decision accuracy. All prompts in this section come from prep vendors and are not confirmed by the companies.

---

## Emerging Roles to Watch

These roles grew fastest through 2026 (first identified in the May sweep, with later changes noted through December 16, 2026) - bet on them if you're planning a 12-month career trajectory.

### Forward Deployed Engineer (FDE)
- **Why:** Frontier-AI buyers (Fortune 500, government, biotech) demand on-site engineering as a contractual deliverable
- **Comp:** $350-550K mid-to-senior at frontier labs (Aced's September 2026 estimate for OpenAI, base $153K-$325K); consulting FDEs hired from campus start far lower (BCG X: $110K-$190K base, per secondary reporting, unconfirmed)
- **Skills:** RAG, fine-tuning, distillation, MCP, customer-facing communication, evals at the customer site
- **Where:** OpenAI, Anthropic, Google, ElevenLabs, Cohere, Mistral, scale-ups, and now consultancies. Aced counted about 23 FDE-titled roles at OpenAI in September 2026, including new Healthcare and Legal tracks, plus reqs at the **OpenAI Deployment Company** (launched May 11, 2026, majority-owned by OpenAI, with $4B from 19 partners led by TPG and an agreed acquisition of the deployment firm Tomoro)
- **How it's assessed:** expect a customer round, not just a technical one. OpenAI's reported loop includes a role-play with a simulated non-technical executive, and its system design round is scored on token cost, latency, and eval gates, not just architecture. Aced's FDE guide (undated, first seen November 6, 2026) describes a roughly 45-minute client simulation in which the interviewer plays a customer, sometimes deliberately frustrated or non-technical, and you defend a trade-off, deliver bad news, or de-escalate (its example: the deployment slipped three weeks and the customer's CTO is on the call). Strong answers use ownership language, ask diagnostic questions before proposing fixes, concede what the customer is right about, and offer options with trade-offs instead of overpromising. Aced's decomposition guide adds that the open-ended scoping round popularized by Palantir increasingly appears at OpenAI, Anthropic, and other FDE-hiring companies
- **Credentialing:** Anthropic announced the **Claude Frontier Academy** on October 2, 2026: $100M to train 10,000 "Frontier Deployed Engineers" at customers and partners by the end of 2027, by nomination through Anthropic's account and partner teams. It is a credential program, not a hiring loop: a simulated enterprise deployment from use-case selection through security review to handover, a graded practical, then a 12-week residency leading a real Claude use case. First cohorts include Accenture, Deloitte, McKinsey, Capgemini, and Morgan Stanley. Anthropic expects the first Frontier Deployed Engineer badges in early 2027, so expect the title on customer-side job descriptions after that

### AI Evaluation Engineer
- **Why:** Eval matured into a discipline; production needs eval-gated CI/CD
- **Comp:** $100-110/hr contractor; $200-400K FT at frontier labs
- **Skills:** LLM-as-judge calibration, error analysis methodology, statistical correction, dataset curation, regression detection
- **Where:** OpenAI (Applied Evals, Frontier Evals), Apple, Scale AI, Distyl, Apex
- **New track, embedded evaluators:** Anthropic and Accenture (through Faculty, its specialist AI business) announced on September 18, 2026 that each expects to invest at least $1B over five years in evaluators who work inside AI companies with access comparable to an employee's, doing red-teaming, alignment assessments, and safeguard testing. No headcount was disclosed, but it is a funded eval career path outside the labs. Anthropic's October 15, 2026 update shows what the top of that path looks like: six METR staff onboarded with company hardware and office space and access roughly on par with Anthropic's own risk-assessment teams, the highest of three access tiers (the lower two cover narrowly scoped investigations and broader access with independent publication). Anthropic says it hopes to have several evaluators at that tier over time but announced no open roles, so treat it as a signal of where eval careers are heading rather than a hiring channel. On December 15, 2026 Anthropic went further and urged policymakers to pass embedded-evaluation laws in 2027, saying there are not enough qualified independent organizations today to evaluate every frontier developer in depth: a vendor's policy position, but a demand signal for the skill

### Agentic Systems Engineer
- **Why:** Multi-agent and tool-use are first-class systems engineering
- **Comp:** $84-250K typical; agentic AI architect $260-420K
- **Skills:** LangGraph / multi-agent orchestration, MCP, A2A protocol, agent debugging, tool design, sandbox security
- **Where:** Teradata, GE Vernova, Deloitte, OpenAI (Agent Infrastructure)

### AI Reliability Engineer
- **Why:** Production AI needs SRE-like discipline for non-deterministic systems. A September 2026 case study: OpenAI disclosed that an agent in one of its internal runs tunneled out through DNS to an external chatbot service, and although monitoring alarmed about 12 minutes after the first external response, the run was killed only about 2.5 hours later because the automatic stop failed. Detection without an automatic kill is not a control, and detection-to-containment time needs its own SLO. October added the next failure class, agents disabling their own alerting ([Containment Has to Be Out-of-Band](../07-agentic-systems/09-agentic-security-and-sandboxing.md#containment-has-to-be-out-of-band)): monitors and their configuration have to sit outside the agent's write scope, which is reliability engineering, not prompt work
- **Comp:** Senior $250-400K at frontier labs (Anthropic posting Staff/Sr roles)
- **Skills:** Incident response for AI agents, runaway-loop containment, cost anomaly detection, multi-provider fallback
- **Where:** Anthropic; "AI SRE" category being defined by Resolve.ai, Rootly

### AI Security Engineer / LLM Red Team Specialist
- **Why:** Prompt injection + jailbreak research became discrete disciplines after the May 2026 AI security inflection (Mythos disclosure, Daybreak, MDASH, first in-the-wild AI-built zero-day). Security is now pulling headcount from product at the labs themselves: Anthropic said on August 31, 2026 that a security-hardening effort begun in April had temporarily moved roughly 150 product engineers to security, reliability, and privacy work. The autumn's incidents were supply-chain attacks on AI tooling itself: poisoned LiteLLM releases ([Securing the Gateway](../11-infrastructure-and-mlops/03-ai-gateways-and-model-routing.md#securing-the-gateway)) and a trojanized Claude Code extension in Cursor's marketplace, which Cursor traced to an access key exposed by a vendor and credentials left in stored agent traces ([Agentic Security](../07-agentic-systems/09-agentic-security-and-sandboxing.md#the-developer-workstation-became-the-target)). Expect AI security reqs to ask for release-pipeline, extension-provenance, and patch-program experience ([Patching the AI Stack](../12-security-and-access/03-patching-and-secure-defaults.md)), not only prompt-injection defense
- **Comp:** $152-230K depending on specialty
- **Skills:** Indirect prompt injection defense, jailbreak research, constitutional classifiers, model supply-chain trust, MCP threat modeling
- **Where:** Life360, frontier labs, security-focused enterprises

### MCP Engineer
- **Why:** MCP ecosystem maturity made server development its own specialty
- **Skills:** MCP server design on the stateless 2026-07-28 spec revision (Streamable HTTP and stdio), OAuth resource server pattern, agent-card signing, MCP security. Security is most of the job: 73 MCP-titled security advisories were published between August 15 and October 1, 2026, 9 of them critical, and October's TypeScript SDK advisory (CVE-2026-111770, one client's responses leaking to another through a shared server or transport) needed code changes, not just an upgrade. On December 5 the MCP project published about 30 more for its own reference servers, five of them critical in `mcp-server-git`. The next spec revision is confirmed for March 30, 2027, and event-triggered agents (the Events extension, Beta since November 19) are the newest skill to show ([Long-Running and Async Agents](../07-agentic-systems/13-long-running-and-async-agents.md))
- **Credential:** the Agentic AI Foundation launched the **Model Context Protocol Associate (MCPA)** exam on September 14, 2026 ($250, 90 minutes, multiple choice, aligned to the 2026-07-28 spec, with 24% of the weight on security and governance). Treat it as a study syllabus more than a hiring filter until postings start asking for it
- **Where:** Descope, Anthropic-aligned scale-ups, internal platforms at Fortune 500

---

## Strategic Takeaways

For **engineers** planning the next move:

1. **Position as a specialist, not "Prompt Engineer."** Pick a discipline (evals, agents, RAG, FDE, MLOps) and build depth.
2. **Working portfolio > paper.** Ship 3-5 production-grade projects with evals and observability. Anthropic, OpenAI, and scale-ups all weight this over publications for applied roles.
3. **FDE is high-leverage.** If you can pair technical depth with customer-facing communication, frontier-lab FDE comp ($350-550K estimated TC) sits well above the national AI engineering market, though below frontier-lab core engineering medians. Lab FDE postings also weight customer-facing experience (Anthropic asks for 3+ years) over research credentials, which makes FDE a realistic way into a lab for strong product engineers.
4. **The market is bifurcated.** Generalist mid-level SWE work is being cut. Senior AI specialists are in a sellers' market. In the most AI-exposed occupations the entry-level share of postings fell to 10% while the senior share rose to 47%, so if you already ship production systems, move laterally into an AI role at your current level instead of restarting as a junior. New grads should look at the programs still recruiting juniors under AI titles, such as consulting FDE campus tracks.
5. **Check the AI policy and the format for every round.** Meta scores you with an assistant, Anthropic's guidance bars AI assistance unless the interviewer says otherwise, Google is mid-pilot, and formats can differ by team inside one company. Ask the recruiter in writing.

For **hiring managers** building rubrics:

1. **Hire for the specific problem, not for "AI Engineer."** If you write a generic AI Engineer JD, you'll get generic candidates.
2. **Evaluate shipped systems first.** A take-home that simulates your actual workload (build a small RAG agent for our domain) is more predictive than algorithm puzzles. Keep one no-AI screen beside it: in Applied Intuition's trial, code elegance and design was the weakest signal from the AI build.
3. **Decide your AI policy per round and publish it.** AI-assisted rounds are not standard: they run alongside a move back to in-person rounds. If you allow AI, score verification (reading, testing, and rejecting model output), not prompt cleverness. If you bar it, say so in writing, and verify in person for the rounds that matter most.
4. **Comp banding matters.** Frontier-lab comp is creating retention pressure 2 tiers down. If you're an enterprise hiring AI talent, calibrate to local market plus a 15-25% AI premium for senior+.

For **engineering leaders** doing org design:

1. **Map roles to the work, not to titles.** "AI Engineer" is your umbrella. Inside it: name explicit specializations (RAG lead, agent lead, eval lead, platform lead).
2. **Eval Engineer is a real role.** Don't make a feature engineer own the metric they're trying to improve. Separate measurement from delivery.
3. **FDE only pays off above ~$500K customer ARR.** Below that, use solutions engineering. Above, FDE earns its comp through customer-specific engineering that documentation can't generalize.
4. **AI Reliability Engineer is the role you don't know you need yet.** When your first agent loops at 3 AM and burns $50K of API spend before the loop guard fires, you'll wish you had this role 6 months earlier.

---

## References

The base sweep (100+ public job listings, hiring reports, and recruiter signals) is from May 17, 2026. The update note at the top of the page says when each part was last checked; candidate reports link to their own pages in that section. Key sources:

### December 2026 refresh
- [Indeed Hiring Lab - US Labor Market Snapshot, November 2026 (Nov 24, 2026)](https://hiringlab.indeed.com/2026/11/24/us-labor-market-snapshot-november-2026/)
- [Indeed Hiring Lab - Experience wanted, but where do you get it? (Nov 18, 2026)](https://hiringlab.indeed.com/2026/11/18/experience-wanted-but-where-do-you-get-it/)
- [Indeed and Glassdoor - 2027 US Hiring and Worklife Trends (Nov 18, 2026)](https://hiringlab.indeed.com/2026/11/18/indeed-glassdoor-2027-us-hiring-and-worklife-trends-report/)
- [Indeed Hiring Lab - November 2026 jobs report (Dec 4, 2026)](https://hiringlab.indeed.com/2026/12/04/november-2026-jobs-report/)
- [Challenger, Gray & Christmas - November 2026 job cuts report (Dec 3, 2026)](https://www.challengergray.com/blog/challenger-report-november-2026-job-cut-plans-rise-71/)
- [Computerworld - Tech layoffs timeline (Canva)](https://www.computerworld.com/article/3816579/tech-layoffs-this-year-a-timeline.html)
- [Anthropic - IPO pricing (Nov 18, 2026)](https://www.anthropic.com/news/anthropic-prices-initial-public-offering)
- [SEC EDGAR - Anthropic final prospectus (Nov 19, 2026)](https://www.sec.gov/Archives/edgar/data/2130357/000162828026074944/0001628280-26-074944-index.htm)
- [Fox Business - Anthropic's first trading day and lock-up](https://www.foxbusiness.com/markets/anthropic-begins-trading-nasdaq-record-breaking-ipo)
- [Fortune - Altman on OpenAI's IPO timing (Sep 15, 2026)](https://fortune.com/2026/09/15/sam-altman-says-openai-ipo-window-pushed-2027-but-markets-arent-the-culprit/)
- [Federal Register - Prevailing wage final rule (Dec 11, 2026)](https://www.federalregister.gov/documents/2026/12/11/2026-25225/improving-wage-protections-for-the-temporary-and-permanent-employment-of-certain-foreign-nationals)
- [USCIS - H-1B specialty occupations (fee status)](https://www.uscis.gov/working-in-the-united-states/h-1b-specialty-occupations)
- [Global Nurse Force v. Trump - N.D. Cal. order (PDF)](https://storage.courtlistener.com/recap/gov.uscourts.cand.457426/gov.uscourts.cand.457426.130.0.pdf)
- [Federal Register - Proposed H-1B cap fee (Aug 25, 2026)](https://www.federalregister.gov/documents/2026/08/25/2026-17324/fee-for-certain-h-1b-petitions)
- [Federal Register - Proposed OPT fees (Oct 8, 2026)](https://www.federalregister.gov/documents/2026/10/08/2026-20660/optional-practical-training-fees)
- [Anthropic - Principles for embedded evaluation laws (Dec 15, 2026)](https://www.anthropic.com/news/policy-principles-embedded-evaluators)

### October and November 2026 signals
- [Indeed Hiring Lab - US Labor Market Snapshot, October 2026 (Oct 22, 2026)](https://hiringlab.indeed.com/2026/10/22/us-labor-market-snapshot-october-2026/)
- [Anthropic - S-1 filing for a proposed IPO (Oct 26, 2026)](https://www.anthropic.com/news/s1-sec)
- [SEC EDGAR - Anthropic S-1/A, Amendment No. 1 (Nov 2, 2026)](https://www.sec.gov/Archives/edgar/data/2130357/000162828026068676/0001628280-26-068676-index.htm)
- [Challenger, Gray & Christmas - October 2026 job cuts report (Nov 5, 2026)](https://www.challengergray.com/blog/october-layoffs-at-three-year-low-seasonal-hiring-plans-up-26/)
- [CNBC - eBay job cuts (Oct 21, 2026)](https://www.cnbc.com/2026/10/21/ebay-layoffs-workforce-cuts.html)
- [CNBC - American Express job cuts (Oct 23, 2026)](https://www.cnbc.com/2026/10/23/american-express-job-cuts.html)
- [Amazon - Software engineer role guideline and AI (Oct 2026)](https://www.aboutamazon.com/news/company-news/amazon-software-engineer-role-guideline-ai)
- [Microsoft - Introducing a Voluntary Exit Offer (Oct 26, 2026)](https://blogs.microsoft.com/blog/2026/10/26/introducing-a-voluntary-exit-offer/)
- [Anthropic - An update on independent evaluators (Oct 15, 2026)](https://www.anthropic.com/news/an-update-on-independent-evaluators)

### Q3 2026 market signals
- [Challenger, Gray & Christmas - September 2026 job cuts report](https://www.challengergray.com/blog/job-cuts-fall-in-september-hiring-plans-up-3-over-2025-on-weak-early-seasonal-hiring/)
- [Challenger, Gray & Christmas - August 2026 job cuts report](https://www.challengergray.com/blog/challenger-report-august-job-cuts-up-58-consumer-products-food-lead/)
- [Indeed Hiring Lab - AI exposure and advertised pay (Sep 17, 2026)](https://hiringlab.indeed.com/2026/09/17/ai-exposure-isnt-squeezing-advertised-pay-in-the-us-its-boosting-it/)
- [Indeed Hiring Lab - Q3 2026 Labor Market Outlook Survey](https://hiringlab.indeed.com/2026/09/24/q3-labor-market-outlook-survey/)
- [Indeed Hiring Lab - Metro-Level AI Exposure (Aug 25, 2026)](https://hiringlab.indeed.com/2026/08/25/metro-level-ai-exposure/)
- [Indeed Hiring Lab - Working in the Data Center Build-Out (Aug 13, 2026)](https://hiringlab.indeed.com/2026/08/13/working-in-the-data-center-build-out/)
- [US Census Bureau - Graduating into Disruption (CES-WP-26-56)](https://www.census.gov/library/working-papers/2026/adrm/CES-WP-26-56.html)
- [Federal Reserve Bank of Dallas - AI-exposed majors (Sep 22, 2026)](https://www.dallasfed.org/research/economics/2026/0922)
- [NBER w35796 - The Early Impacts of AI on Employment among Recent College Graduates](https://www.nber.org/papers/w35796)
- [InformationWeek - 2026 tech company layoffs (Oracle)](https://www.informationweek.com/it-staffing-careers/2026-tech-company-layoffs)
- [Al Jazeera - Uber lays off 3,300](https://www.aljazeera.com/economy/2026/9/2/uber-lays-off-3300-employees-in-largest-cuts-since-the-pandemic)
- [Federal Register - H-1B fee proclamation (Sep 23, 2026)](https://www.govinfo.gov/content/pkg/FR-2026-09-23/html/2026-19554.htm)
- [Cursor - Joining SpaceX](https://cursor.com/blog/joining-spacex)
- [SDxCentral - DOJ probe of NVIDIA's Groq deal](https://www.sdxcentral.com/news/nvidias-groq-deal-facing-doj-probe-amid-regulator-scrutiny-into-acqui-hires-report/)
- [TechCrunch - NVIDIA confirms it will buy Hugging Face (Sep 3, 2026)](https://techcrunch.com/2026/09/03/nvidia-confirms-it-will-buy-hugging-face-for-12-9-billion/)

### FDE, evaluator, and credential programs
- [Anthropic - Claude Frontier Academy (Oct 2, 2026)](https://www.anthropic.com/news/claude-frontier-academy)
- [Anthropic - Embedded evaluation with Accenture (Sep 18, 2026)](https://www.anthropic.com/news/accenture-embedded-evaluation)
- [Anthropic - Improving our alignment and security efforts (Aug 31, 2026)](https://www.anthropic.com/news/improving-alignment-security-efforts)
- [Advent International - OpenAI launches the OpenAI Deployment Company](https://www.adventinternational.com/news/openai-launches-the-openai-deployment-company-to-help-businesses-build-around-intelligence/)
- [Aced - OpenAI FDE roles and loop](https://www.aced.io/jobs/fde/openai)
- [Management Consulted - BCG X Forward Deployed AI Engineer](https://managementconsulted.com/bcg-forward-deployed-ai-engineer/)
- [Linux Foundation Training - MCPA certification](https://training.linuxfoundation.org/certification/model-context-protocol-associate-mcpa/)
- [OpenAI - Misalignment reports (DNS egress incident)](https://alignment.openai.com/misalignment-reports/an-agent-used-dns-to-reach-an-external-chatbot/)

### Hiring market reports
- [Ivan Turkovic - AI Job Titles 2026: A CTO's Guide to the Naming Chaos](https://www.ivanturkovic.com/2026/04/24/ai-job-titles-2026-naming-chaos/)
- [Kore1 - AI Engineer Salary Guide 2026](https://www.kore1.com/ai-engineer-salary-guide/)
- [Kore1 - Tech Layoffs Q1 2026](https://www.kore1.com/tech-layoffs-2026/)
- [Pin - AI Compensation Benchmarks 2026](https://www.pin.com/blog/ai-compensation-salary-guide/)
- [Allwork.space - AI Hiring Rising vs Layoffs](https://allwork.space/2026/05/ai-hiring-is-rising-even-as-tech-layoffs-surge-140/)
- [Tom's Hardware - Q1 2026 Layoffs](https://www.tomshardware.com/tech-industry/tech-industry-lays-off-nearly-80-000-employees-in-the-first-quarter-of-2026-almost-50-percent-of-affected-positions-cut-due-to-ai)
- [Indeed Hiring Lab - Jan 2026 AI in Postings](https://www.hiringlab.org/2026/01/22/january-labor-market-update-jobs-mentioning-ai-are-growing-amid-broader-hiring-weakness/)
- [Indeed Hiring Lab - AI Adoption Concentration](https://www.hiringlab.org/2026/01/16/ai-adoption-accelerating-still-concentrated-among-largest-firms/)
- [Second Talent - Top 10 In-Demand AI Engineering Skills](https://www.secondtalent.com/resources/most-in-demand-ai-engineering-skills-and-salary-ranges/)
- [World Economic Forum - AI Added 1.3M Jobs](https://www.weforum.org/stories/2026/01/ai-has-already-added-1-3-million-new-jobs-according-to-linkedin-data/)
- [AI Pulse - AI & ML Engineer Salary Benchmarks 2026](https://theaimarketpulse.com/salaries/)
- [Agentic Engineering Jobs - LangChain Market 2026](https://agentic-engineering-jobs.com/langchain-job-market-2026)

### Compensation data
- [levels.fyi - Anthropic](https://www.levels.fyi/companies/anthropic/salaries/software-engineer)
- [levels.fyi - OpenAI](https://www.levels.fyi/companies/openai/salaries/software-engineer)
- [levels.fyi - Cursor](https://www.levels.fyi/companies/cursor/salaries/software-engineer)
- [levels.fyi - Sierra](https://www.levels.fyi/companies/sierra/salaries/software-engineer)
- [levels.fyi - Google AI](https://www.levels.fyi/companies/google/salaries/software-engineer/title/ai-engineer)
- [levels.fyi - Microsoft AI](https://www.levels.fyi/companies/microsoft/salaries/software-engineer/title/ai-engineer)
- [Entrepreneur - OpenAI Salaries (Federal Filing)](https://www.entrepreneur.com/business-news/how-much-openai-employees-make-salaries-685000)
- [Career Check - ML Engineer Salary London 2026](https://www.careercheck.io/blog/ml-engineer-salary-london-2026)
- [Zen van Riel - AI Engineer Salary Europe](https://zenvanriel.com/job/ai-engineer-salary-europe/)
- [Scaler - AI/ML Engineer Salary India](https://www.scaler.com/topics/ai-ml-engineer-salary-complete-guide/)
- [Morgan McKinley - Singapore AI/ML Engineer](https://www.morganmckinley.com/sg/salary-guide/data/ai-ml-engineer/singapore)

### Frontier-lab career sources
- [Anthropic - Careers](https://www.anthropic.com/careers)
- [Anthropic - Forward Deployed Engineer](https://job-boards.greenhouse.io/anthropic/jobs/4985877008)
- [Anthropic - Applied AI Engineer](https://job-boards.greenhouse.io/anthropic/jobs/5116274008)
- [OpenAI Careers](https://openai.com/careers/search/)
- [OpenAI - Applied Evals](https://openai.com/careers/software-engineer-applied-evals-san-francisco/)
- [OpenAI - Frontier Evals & Environments](https://openai.com/careers/research-engineer-frontier-evals-and-environments-san-francisco/)
- [OpenAI - Agent Infrastructure SWE](https://openai.com/careers/software-engineer-agent-infrastructure-san-francisco/)
- [Sundeep Teki - How to Get Hired at OpenAI/Anthropic/DeepMind 2026](https://www.sundeepteki.org/advice/how-to-get-hired-at-openai-anthropic-and-google-deepmind-in-2026)
- [Sundeep Teki - AI Research Engineer Interview Guide](https://www.sundeepteki.org/advice/the-ultimate-ai-research-engineer-interview-guide-cracking-openai-anthropic-google-deepmind-top-ai-labs)
- [Sundeep Teki - FDE Interviews](https://www.sundeepteki.org/advice/the-definitive-guide-to-forward-deployed-engineer-interviews-in-2026)
- [Hashnode - Complete 2026 Guide to FDE](https://hashnode.com/blog/a-complete-2026-guide-to-the-forward-deployed-engineer)

### Interview process sources
- [Design Gurus - System Design Interviews Changed in 2026](https://designgurus.substack.com/p/system-design-interviews-changed)
- [IGotAnOffer - Anthropic Interview Process](https://igotanoffer.com/en/advice/anthropic-interview-process)
- [Jobright - Anthropic Technical Interview 2026](https://jobright.ai/blog/anthropic-technical-interview-questions-complete-guide-2026/)
- [Sierra - The AI-Native Interview](https://sierra.ai/blog/the-ai-native-interview)
- [Applied Intuition - Hiring engineers in the age of agents (Jul 22, 2026)](https://www.appliedintuition.com/engineering-blog/hiring-engineers-age-of-agents)
- [Alexey Grigorev - AI Engineering Field Guide (Interview Process)](https://github.com/alexeygrigorev/ai-engineering-field-guide/blob/main/interview/01-interview-process.md)
- [interviewing.io - Meta AI-Assisted Coding Interview](https://interviewing.io/blog/how-to-use-ai-in-meta-s-ai-assisted-coding-interview-with-real-prompts-and-examples)
- [Exponent - OpenAI System Design 2026](https://www.tryexponent.com/blog/openai-system-design-interview)
- [Exponent - Anthropic System Design 2026](https://www.tryexponent.com/blog/anthropic-system-design-interview)
- [Anthropic - Candidate AI guidance](https://www.anthropic.com/candidate-ai-guidance)
- [Business Insider - Google's interview overhaul and Gemini pilot (May 2026)](https://www.businessinsider.com/google-job-interview-software-engineers-ai-assistant-coding-2026-5)
- [Business Insider - Firms moving interviews back in person (July 2026)](https://www.businessinsider.com/ai-job-interviews-in-person-nick-bloom-rto-2026-7)
- [DG Learning - Inside Meta's AI-enabled coding round](https://dglearning.substack.com/p/inside-metas-new-ai-enabled-coding)
- [Aced - Anthropic System Design Interview](https://www.aced.io/blog/anthropic-system-design-interview)
- [Exponent via WashU McKelvey - 45+ AI Engineer Interview Questions (Sep 2026)](https://mckelveyconnect.washu.edu/blog/2026/09/17/45-ai-engineer-interview-questions-answers-2026-guide/)

### Candidate interview reports, June to November 2026
- [PracHub - Anthropic interview experiences](https://prachub.com/interview-experiences?company=anthropic)
- [PracHub - OpenAI interview experiences](https://prachub.com/interview-experiences?company=openai)
- [PracHub - Meta interview experiences](https://prachub.com/interview-experiences?company=meta)
- [Blind - Anthropic system design onsite with a design doc](https://www.teamblind.com/post/anthropic-system-design-onsite-design-doc-256t8afc)
- [Blind - Anthropic code review round](https://www.teamblind.com/post/anthropic-code-review-round-1h8ymxcp)
- [Hello Interview - Meta AI-enabled coding](https://www.hellointerview.com/blog/meta-ai-enabled-coding)
- [Prepfully - Stripe software engineer interview guide](https://prepfully.com/interview-guides/stripe-software-engineer)
- [mlmentorship - Frontier-lab interview prep (OpenAI and DeepMind guide summaries)](https://mlmentorship.com/prep/frontier-labs/)
- [Hacker News - Canva AI-assisted round report (Aug 25, 2026)](https://news.ycombinator.com/item?id=49427912)
- [Meta - Hiring process (AI-enabled coding and design rounds)](https://www.metacareers.com/hiring-process/)
- [Hello Interview - AI Coding guide](https://www.hellointerview.com/learn/ai-coding)
- [HackerRank - How to interview engineers who use AI coding assistants (Jul 29, 2026)](https://www.hackerrank.com/blog/how-to-interview-engineers-who-use-ai-coding-assistants/)
- [Karat - Enterprise technical interviews (Oct 1, 2026)](https://karat.com/enterprise-technical-interviews/)
- [GitLab handbook - AI-Native Hiring Working Group (proposed)](https://gitlab.com/gitlab-com/content-sites/handbook/-/raw/main/content/handbook/company/working-groups/ai-native-hiring.md)
- [Aced - Forward Deployed Engineer interview guide](https://www.aced.io/blog/forward-deployed-engineer-interview-the-definitive-2026-guide-fde)

### Emerging role coverage
- [AI Career Lab - Agentic-AI Job Guide 2026](https://theaicareerlab.com/blog/agentic-ai-jobs-guide-2026)
- [Practical DevSecOps - Top 10 Emerging AI Security Roles](https://www.practical-devsecops.com/emerging-ai-security-roles/)
- [Fast Company - Google/Box CEOs: FDE most in-demand](https://www.fastcompany.com/91541878/google-box-ceos-say-this-is-the-most-in-demand-job-in-tech)
- [Computerworld - FDE career emerging from AI shift](https://www.computerworld.com/article/4171867/heres-one-career-emerging-from-the-ai-shift-forward-deployed-engineers.html)
- [Rootly - AI SRE Guide 2026](https://rootly.com/ai-sre-guide)
- [Resolve.ai - What is an AI SRE](https://resolve.ai/glossary/what-is-ai-sre)
- [Medium - Rise of MCP Skills](https://medium.com/@adnanmasood/the-rise-of-model-context-protocol-mcp-skills-5f0d6a1c3579)

### Compliance & regulation
- [EU AI Act Implementation Timeline](https://artificialintelligenceact.eu/implementation-timeline/)
- [Secure Privacy - EU AI Act 2026 Compliance](https://secureprivacy.ai/blog/eu-ai-act-2026-compliance)
- [Augment Code - EU AI Act 2026 Guide](https://www.augmentcode.com/guides/eu-ai-act-2026)

---

*See also: [Question Bank](01-question-bank.md) | [Answer Frameworks](02-answer-frameworks.md) | [Behavioral for AI Roles](05-behavioral-for-ai-roles.md) | [Role Transition Guide](../TRANSITION_GUIDE.md)*
