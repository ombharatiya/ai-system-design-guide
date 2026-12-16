# Fine-Tuning Strategies

Fine-tuning adapts a pretrained model to specific tasks, domains, or styles. Today, fine-tuning is less about "teaching facts" and more about "teaching format and behavior."

## Table of Contents

- [When to Fine-Tune](#when-to-fine-tune)
- [Supervised Fine-Tuning (SFT)](#supervised-fine-tuning-sft)
- [Continued Pretraining (Domain Adaptation)](#continued-pretraining-domain-adaptation)
- [PEFT vs. Full-Parameter](#peft-vs-full-parameter)
- [Hyperparameter Tuning](#hyperparameter-tuning)
- [Where Fine-Tuning Runs](#where-fine-tuning-runs)
- [Interview Questions](#interview-questions)
- [References](#references)

---

## When to Fine-Tune

Before fine-tuning, ask: **Can this be solved with Prompt Engineering or RAG?**

| Requirement | Better Solution | Why |
|-------------|-----------------|-----|
| New Facts / Knowledge | **RAG** | LLMs are bad at memorizing facts from FT; RAG is easier to update. Fine-tuning a model to assert facts it believes are false can also induce broad misalignment (see below). |
| Specific Output Format | **Fine-Tuning** | Teaches the model to reliably output JSON/XML without complex prompting. |
| Tone / Persona | **Fine-Tuning** | Much more consistent than system prompts. |
| Latency Reduction | **Fine-Tuning** | Reduces the need for long few-shot prompts. |
| Private Domain Language| **Continued Pretraining** | Teaches specialized vocabulary (medical, legal, custom code). |

**A safety reason to keep belief overrides out of fine-tuning.** arXiv:2611.05287 ("Knowingly Wrong", November 3, 2026) reports that fine-tuning on answers the model believes are false induced broad misalignment across math, trivia, cooking and sports, even though the data contained nothing harmful: in math, misaligned answers rose from 4% to over 60% as the training answers became more wrong, with little capability loss, and the pattern held for single-fact knowledge edits. Content filters and persona vectors could not tell a story framing of the false fact from an instruction to assert it. If you need the model to state a policy or brand fact that contradicts what it learned, put it in context (system prompt or retrieval), not in the weights.

**Audit the mixture, not just each dataset.** Anthropic Fellows and Truthful AI (November 10, 2026) took poisoned data that did little on its own and diluted it with clean, contrasting data. The result was a hidden backdoor: under the trigger prompt, misaligned responses rose from 7% (poison only, about the untrained rate) to 16% with 20% poison in the mix. It is one small model (Qwen3-8B) and constructed data, but the rule is cheap: run behavior and trigger probes on the model trained on the final mix, because per-dataset review can pass every ingredient.

---

## Supervised Fine-Tuning (SFT)

The first step after pretraining. The model is trained on `(Prompt, Response)` pairs. Instruction tuning is SFT where the pairs are instructions and ideal responses across many task types, which is what turns a base model into an assistant.

### The Quality Hierarchy
**1,000 "Perfect" examples beat 1,000,000 noisy examples.**
- **Golden Sets:** Hand-curated by domain experts (PhD level for technical tasks).
- **Negative Constraint Training:** Including examples of what the model **should not** do (e.g., "Don't apologize," "Don't mention you are an AI").
- **Trace-derived sets:** Production traces filtered by eval scores or human review are now the cheapest source of in-distribution SFT data; LLMOps platforms ship this path directly (LangSmith Fine-Tuning, public beta since September 24, 2026).

---

## Continued Pretraining (Domain Adaptation)

Also known as "Second-stage Pretraining."
- **How**: Train on raw text from a specific domain (e.g., all SEC filings for a finance model).
- **Objective**: Learn the statistical distribution of the domain language.
- **Nuance**: Requires a much lower learning rate (~1/10th of original) to prevent "catastrophic forgetting."

---

## PEFT vs. Full-Parameter

| Feature | Full-Parameter FT | PEFT (LoRA, QLoRA) |
|---------|-------------------|--------------------|
| GPU VRAM | Very High (Model Size * 4-12) | Low (Model Size * 1.5) |
| Speed | Base | 2x-3x Faster |
| Risk | High (Catastrophic Forgetting) | Low |
| Deployment | One model per task | One base model + multiple adapters |
| **Verdict**| Reserved for foundation training | **The Production Standard** |

---

## Hyperparameter Tuning

### 1. Learning Rate (LR)
- **Full-parameter SFT**: `1e-5` to `5e-5` is standard.
- **LoRA**: roughly 10x higher (`1e-4` to `2e-4`), because only the small adapter matrices move.
- **Too high**: Model "collapses" and starts repeating or speaking gibberish.

### 2. Rank (r) for LoRA
- Higher ranks (`r=64` to `r=256`) for complex reasoning tasks.
- Lower ranks (`r=8`) for simple style/tone changes.

### 3. Packaged Training (Packing)
To maximize throughput, we "pack" multiple short examples into a single 4k or 8k sequence, separated by EOS tokens.
- **Challenge**: Self-attention might leak across examples.
- **Solution**: **FlashAttention with block-masking** to prevent cross-example attention.

---

## Where Fine-Tuning Runs

The "fine-tune the closed model later" plan is getting harder to execute, and open bases now come with license terms you must read like a supplier contract.

**Closed-model fine-tuning is shrinking.** OpenAI's self-serve fine-tuning closed to new jobs on **December 15, 2026**. The wind-down started on May 7, the published end date was January 6, 2027, and OpenAI then pulled it forward by three weeks. The job endpoints shut down the same day, so job history, events and checkpoints can no longer be read; `GET /v1/models` still lists the tuned models you can call. Existing fine-tuned models keep serving until their base models are shut down, and that clock is running: OpenAI's October 14 notice shuts down the `gpt-4o-2024-08-06`, `gpt-4o-2024-11-20`, `gpt-4o-mini-2024-07-18`, `gpt-4.1-2025-04-14` and `gpt-4.1-mini-2025-04-14` snapshots, and fine-tunes of them, on **January 14, 2027**, with GPT-6 Luna as the replacement, and Luna does not support fine-tuning. A fine-tuned GPT-4o or GPT-4.1 model therefore has no like-for-like successor on OpenAI. Azure OpenAI keeps its own fine-tuned-model schedules, so check the platform, not just the model family. The closed route is not gone everywhere: supervised fine-tuning for `gemini-3.8-flash` went GA on Google Cloud on November 20, 2026 (tuning jobs run on the `us` and `eu` multi-region endpoints).

**Open-weight fine-tuning is the default path.** Training runs on your own GPUs or through inference partners (LangSmith routes trace-derived SFT jobs for open-weight models to Fireworks and Baseten). The pattern scales to the frontier: Cognition's SWE-2.1 (November 24, 2026) is trained with pure RL on Kimi K3 (2.8T total / 104B active parameters) and Fireworks' Ember-1 is built on K3 to shorten reasoning (about 40% fewer tokens than K3, vendor-reported). Product labs buy the base and compete on post-training.

**The base license becomes a supply-chain term.** Check it before you invest in a dataset:

| Base | License gate that matters for a hosted product |
|------|-----------------------------------------------|
| Kimi K3, K3.1 Pro | Custom licenses: a separate agreement is needed if the company or any affiliate runs a model-as-a-service (MaaS) business and total revenue (with affiliates) exceeds US$20M over 12 months |
| Amazon Ergo (December 1, 2026; 1.1T total / 55B active, text only) | Amazon Ergo Open-Weights License: a MaaS operator above US$20M aggregate revenue (with affiliates) needs a separate agreement; an acceptable use policy applies |
| Tencent Hy4, Hy4-flash (November 2026) | Tencent Hy License: separate license for a MaaS operator above US$50M revenue, or for any product above 100M monthly active users |
| Meta Muse Spark Open (October 15, 2026; 816B total / 42B active) | Muse Model License: a MaaS operator above US$20M revenue needs a separate agreement |
| Mistral Large 4 (open weights October 29, 2026; about 1T total, 49B active) | Mistral Ecosystem Open-Weight License: any MaaS business needs a separate commercial license, no revenue threshold |
| Qwen3.8-Flash-Next | Qwen Community License 1.0: separate license for any MaaS or coding/office-assistant business, no revenue floor |
| GLM-5.3 | MIT plus a security-review clause for MaaS providers above US$10B revenue in 12 months |
| DeepSeek V4.1-Flash (current build 1214, December 14, 2026), MiMo-V2.6, GLM-5.3-Flash, Ling 3.2 Flash | MIT |
| Qwen4-35B-A3B, Qwen3.8-27B, Inkling 2 Small and Mini, Gemma 4 12B, IBM Granite 4.2, Bienenelfe 1.1 (Aleph Alpha, EU origin) | Apache 2.0 |

**"Open-weight" in a launch post is not a base you can train.** As of December 16, 2026, MiniMax-M4 and GLM-5.4 are API-only with weights promised but undated, and Qwen4-Max is closed. Plan on a base only once the repository and its LICENSE file exist.

```mermaid
flowchart TD
    A[Need behavior the prompt cannot reach] --> B{Closed model required?}
    B -->|Yes| C{Vendor still accepts new fine-tuning jobs on that platform?}
    C -->|No| D[Prompt, context, and tool design instead]
    C -->|Yes| E[Fine-tune, but plan an exit before base deprecation]
    B -->|No| F{Hosted product at scale?}
    F -->|Yes| G[Pick a base whose license fits revenue and use case]
    F -->|No| H[Any permissive base, LoRA first]
    G --> H
```

---

## Interview Questions

### Q: Why use Continued Pretraining instead of just putting domain data in the SFT set?

**Strong answer:**
SFT is "expensive" in terms of data creation: you need prompt/answer pairs. Continued Pretraining lets you use massive amounts of raw, unlabeled domain text to teach the model's inner representations the specialized vocabulary and style. Once the model "speaks the language," you use a small SFT set to teach it the "tasks" (e.g., classification, summarization) in that language.

### Q: How do you prevent a model from "unlearning" general capabilities during fine-tuning?

**Strong answer:**
This is "Catastrophic Forgetting." Two main mitigations:
1. **Rehearsal:** Mix in 5-10% of the original pretraining data into your fine-tuning set.
2. **PEFT (LoRA):** Since we only train a small percentage of weights, the original "knowledge" remains frozen in the base model weights, significantly reducing the risk of forgetting.

### Q: Your roadmap says "fine-tune GPT on our support transcripts in Q1 2027." What do you change?

**Strong answer:**
First, the plan is no longer executable on OpenAI's self-serve platform: new jobs ended on December 15, 2026, three weeks earlier than the date OpenAI had first published. So I move the customization. If we already run GPT-4o or GPT-4.1 fine-tunes, that is the urgent part: they shut down on January 14, 2027, and the named replacement, GPT-6 Luna, cannot be fine-tuned. Second, ask whether fine-tuning is needed at all: most "support tone and format" goals are reachable with a system prompt, few-shot examples, and structured outputs, which survive model upgrades. If the behavior truly needs weights, I would fine-tune an open-weight base with LoRA on filtered, trace-derived data, choose the base by license (Apache 2.0 or MIT if we host it as a service), and keep the dataset and eval suite portable so the adapter can be retrained on the next base. The durable assets are the curated data and the evals, not the checkpoint. The planning lesson is that a vendor's shutdown date can move earlier, so I would schedule against our own deadline, not theirs.

---

## References
- Hu et al. "LoRA: Low-Rank Adaptation of Large Language Models" (2021)
- Ouyang et al. "Training language models to follow instructions" (InstructGPT, 2022)
- Dettmers et al. "QLoRA: Efficient Finetuning of Quantized LLMs" (2023)
- OpenAI. [Deprecations](https://developers.openai.com/api/docs/deprecations) (fine-tuning wind-down)

---

*Next: [LoRA, QLoRA, and PEFT](03-lora-qlora-peft.md)*
