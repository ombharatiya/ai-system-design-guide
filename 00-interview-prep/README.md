# AI System Design Interview Preparation

Interview prep for senior and staff AI engineering roles: 203 system design questions (including a dedicated Voice AI set and a set built from recent candidate interview reports), answer frameworks with a worked mock-interview transcript, common pitfalls, ten whiteboard exercises, behavioral prep, a quick-answer FAQ, and hiring trends current to December 2026.

> **What's new (December 16, 2026):** the question bank now runs continuously Q1-Q203, with ten new questions, Q194-Q203, in a [December 2026 section](01-question-bank.md#advanced-questions---december-2026). The job market chapter covers Anthropic's IPO and what it changes in an offer, the November rebound in AI-cited layoffs, Indeed's record 7.8% AI share of US postings, the prevailing-wage rule that takes effect February 9, 2027, and new interview formats and reports (Meta, Applied Intuition, Google, Palantir, and an AI-run first round at HackerRank). The FAQ is current to GPT-6.3 Astra, GPT-6.2 Sol, Claude Fable 5.2, and the Gemini 4 line, and gains answers on decision models and slow, asynchronous tools. The pitfalls price table and the whiteboard exercises use current models and prices.
>
> **November 2026:** the bank gained thirty questions built from candidate interview reports, [Q156-Q185](01-question-bank.md#questions-from-recent-interview-reports) (design-doc review, GPU scheduling, KV caches from scratch, agents without a framework, AI-assisted coding and PR-review rounds, safety screens, forward deployed decomposition, and more), eight [November questions](01-question-bank.md#advanced-questions---november-2026), Q186-Q193, and eight [October questions](01-question-bank.md#advanced-questions---october-2026), Q148-Q155. The behavioral chapter added the "how do you use AI" and safety-screen themes.
>
> **October 2026:** the bank gained seven September questions and a twelve-question [Voice AI](01-question-bank.md#voice-ai-questions) section, and the whiteboard set gained a tenth exercise on inference batching.

## Before You Start

This folder assumes you already write production code and know LLM basics (tokens, context windows, embeddings, what RAG is). If those are shaky, spend a week in [01-foundations](../01-foundations/) and the [Courses guide](../COURSES.md) first; interview prep on top of missing fundamentals produces fluent-sounding wrong answers, which is the worst possible outcome in a senior loop.

The files in this folder are designed to be read in order. Each builds on the last: questions teach the surface area, frameworks teach how to structure answers, pitfalls teach what kills offers, exercises rehearse the motion, behavioral covers the staff-level signal, and job-market trends cover who is hiring, for what, and at what pay.

## Read in Order

```mermaid
flowchart TD
    A[Start prep] --> B{Time available}
    B -->|2 weeks| C[01 Question Bank]
    B -->|1 week| D[02 Answer Frameworks]
    B -->|3 days| E[03 Common Pitfalls]
    C --> F[02 Answer Frameworks]
    D --> G[04 Whiteboard Exercises]
    F --> G
    E --> G
    G --> H[05 Behavioral]
    H --> I[06 Job Market Trends 2026]
    I --> J[Interview day]
```

## Role-Specific Prep Paths

```mermaid
mindmap
  root((Role Prep))
    AI Engineer IC
      Question Bank Q1 to Q49
      Answer Frameworks
      Whiteboard exercises
    Staff or Principal
      Advanced sets Q50 to Q135 and Q148 to Q155
      Reported rounds Q156 to Q185
      November and December 2026 Q186 to Q203
      Behavioral STAR-L
      Eval and memory exercises
    Voice AI roles
      Voice AI set Q130 and Q136 to Q147
      Latency and telephony
      Calling compliance
    Applied Scientist
      Model Selection questions
      Evaluation questions
      Optimization questions
    PM or TPM for AI
      Common Pitfalls
      Job Market Trends 2026
      Answer Frameworks
```

## Files in This Folder

| File | Purpose |
|------|---------|
| [01-question-bank.md](01-question-bank.md) | 203 interview questions (Q1-Q203, continuously numbered), drawn from reported loops, job postings, and current releases and incidents, grouped by topic, with model answers and follow-ups (through December 2026), including a twelve-question Voice AI section. |
| [02-answer-frameworks.md](02-answer-frameworks.md) | Five structured answer frameworks (SPIDER, ETA, tradeoff, debugging, STAR-L) plus a worked 45-minute SPIDER mock-interview transcript. |
| [03-common-pitfalls.md](03-common-pitfalls.md) | Patterns that kill staff-level offers: hand-waving on tradeoffs, missing observability, ignoring failure modes. |
| [04-whiteboard-exercises.md](04-whiteboard-exercises.md) | Ten system design exercises with worked solutions, including evaluation pipeline design, agent memory, and inference batching. The closest simulation of a real loop. |
| [05-behavioral-for-ai-roles.md](05-behavioral-for-ai-roles.md) | Behavioral prep for AI-specific scenarios, including customer-facing deployment rounds in FDE loops and the past-project technical deep dive, with six worked STAR-L examples, compensation and leveling questions, and an out-loud practice guide. |
| [06-job-market-trends-2026.md](06-job-market-trends-2026.md) | Role taxonomy, comp ranges (with the date each levels.fyi row was checked), entry-level and layoff data, equity at a public versus a private lab, work-visa changes for 2027, per-company AI-in-interview policies, and emerging titles (FDE, AI Eval Engineer, AI Reliability Engineer, MCP Engineer). |
| [07-faq.md](07-faq.md) | Short, direct answers to the most-asked questions about AI engineering, RAG, agents, models, eval, inference, memory, and security. Useful for quick reference and for newcomers to the field. |

## Practice With a Real Interviewer

Everything in this folder can be self-studied, but one part of the loop cannot: defending a design out loud while an interviewer interrupts, changes a constraint, and asks why you did not pick the other option. That is a skill, and it improves fastest with reps and direct feedback.

If you want those reps, Om offers 1:1 mock AI system design interviews, reviews of your written answers and stories, and ongoing mentorship for engineers moving into senior or staff AI roles. Book on [EngineBogie](https://enginebogie.com/u/ombharatiya) or [Topmate](https://topmate.io/ombharatiya). A good time to book is after you have worked through the answer frameworks and at least three whiteboard exercises, so the session tests your delivery rather than your reading.

## Companion Resources

- [Role Transition Guide](../TRANSITION_GUIDE.md) for prepping from backend, frontend, QA, PM, or EM into AI.
- [Recommended Courses](../COURSES.md) for foundational learning before interview prep.
- [Glossary](../GLOSSARY.md) for quick term definitions during prep.
- [Case Studies](../16-case-studies/) for production architectures that map directly to whiteboard prompts.

## Key Takeaways

- The files are designed to be read in order; jumping straight to questions without absorbing answer frameworks leaves answers unstructured.
- Whiteboard exercises (file 04) are the closest simulation to real interviews; do at least three before any loop.
- Behavioral prep (file 05) is what separates staff candidates from senior candidates; do not skip it.
- The job market chapter (file 06, current to December 16, 2026) is a moat: candidates who know the current hiring market can ask better questions and tailor stories.
- Recheck this folder monthly; new question batches are added as hiring trends shift.
