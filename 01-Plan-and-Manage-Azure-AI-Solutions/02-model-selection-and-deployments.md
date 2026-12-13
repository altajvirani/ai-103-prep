# 02. Model Selection, Deployment Options & Quotas

> **Exam Objectives Covered:**
> - Select appropriate models (LLMs, SLMs, reasoning, code, multimodal, embeddings, Foundry Tools).
> - Choose appropriate deployment options and SKUs (Standard, Global, Data Zone, Provisioned, Batch, Developer, Serverless vs Managed Compute, Model Router).
> - Configure model deployments and manage quotas, scaling, rate limits, and cost footprints.

---

## 1. Choosing the Right Model Category

| Model Category | Examples in Foundry | Strengths | Best Exam Use Cases |
| :--- | :--- | :--- | :--- |
| **Large Language Models (LLMs)** | GPT-4.1, GPT-5.x, Claude Sonnet/Opus, Llama 3/4 Large | Complex synthesis, broad world knowledge, rich instruction following, tool orchestration | Multi-step agent orchestration, nuanced RAG synthesis, complex drafting |
| **Small Language Models (SLMs)** | Phi-4, GPT-4.1-mini, GPT-5-mini, GPT-4o-mini | Low latency, low cost, high throughput, edge/lightweight execution | Classification, intent routing, simple extraction, high-volume summarization |
| **Reasoning Models** | o3, o4-mini, GPT-5.x reasoning (`reasoning.mode`/`effort`) | Deep chain-of-thought planning, verification, math/logic/coding | Complex architecture planning, multi-constraint logic, deep research |
| **Code Models** | Codex / GPT-5-Codex / `mai-code-2-flash` | Repository understanding, refactoring, test generation, vulnerability fixes | Developer copilots, automated PR/code generation |
| **Multimodal Models** | GPT-4o / GPT-4.1 / GPT-5.x Vision, GPT-Image-1..2.5, Sora 2, `gpt-realtime` | Native understanding/generation across text, images, audio, and video | Visual Q&A, image/video generation & editing, real-time voice agents |
| **Embedding Models** | `text-embedding-3-large`, `text-embedding-3-small`, Cohere Embed | Dense semantic vectors for similarity search | RAG indexing, semantic clustering, vector search in Azure AI Search |

> **Benchmarking in Foundry:** Use the **Foundry Model Catalog** benchmarks (accuracy, quality, latency, throughput, cost per 1M tokens) alongside your own evaluation datasets before locking in a model.

---

## 2. Hosting & Deployment Options

Microsoft Foundry supports two primary compute models plus no-deployment instant inference:

| Option | How It Works | Billing & Scaling | When to Choose |
| :--- | :--- | :--- | :--- |
| **Serverless API (Models sold by Azure & MaaS)** | Microsoft manages GPUs; you consume endpoints via PAYG tokens, PTUs, or Batch | Pay-per-token or reserved PTUs; zero VM management | Default choice for OpenAI, Phi, Llama, Mistral, Claude serverless models |
| **Managed Compute** | Dedicated Azure ML compute VMs/endpoints (`Standard_NC*` / `ND*` GPUs) | Pay for VM uptime (`hourly`) regardless of idle time | Open-weights / custom / Hugging Face models needing full infra control, custom weights, or VNet GPU isolation |
| **Instant Access / Auto** | Call supported models by name or `model="auto"` without pre-creating a deployment | PAYG per request | Rapid prototyping, dev/test spikes, or light traffic |

---

## 3. Serverless Deployment Types (SKUs)

Selecting the right deployment SKU balances **data residency**, **latency predictability**, **quota**, and **cost**:

```mermaid
flowchart TD
    Start["Choose Serverless Deployment SKU"] --> Need{"Latency & Workload Pattern?"}
    Need -->|Async bulk within 24h| Batch["Global Batch / Data Zone Batch (50% cheaper)"]
    Need -->|Temp fine-tuned model eval| Dev["Developer (No SLA, low cost)"]
    Need -->|Predictable low-variance high volume| PTU{"Data Residency?"}
    Need -->|Variable / bursty PAYG traffic| PAYG{"Data Residency?"}

    PTU -->|No restriction| GP["Global Provisioned (GlobalProvisionedManaged)"]
    PTU -->|US / EU / APAC zone| DZP["Data Zone Provisioned (DataZoneProvisionedManaged)"]
    PTU -->|Single Azure Geography| RP["Regional Provisioned"]

    PAYG -->|No restriction| GS["Global Standard (GlobalStandard)"]
    PAYG -->|US / EU / APAC zone| DZS["Data Zone Standard (DataZoneStandard)"]
    PAYG -->|Single Azure Geography| RS["Standard (Regional)"]
```

### SKU Quick-Comparison Table
| Deployment SKU (`sku.name`) | Data Processing Location | Billing Model | Key Characteristics |
| :--- | :--- | :--- | :--- |
| `GlobalStandard` | Any Azure region globally (at rest stays in your region) | Pay-per-token (PAYG) | Highest initial TPM/RPM quotas, newest models first, lowest PAYG price; slight latency variance at scale |
| `DataZoneStandard` | Within specified Data Zone (**US**, **EU Data Boundary**, or **APAC**) | Pay-per-token (PAYG) | Higher quota than Regional Standard; keeps inference processing inside US/EU/APAC zone; supports Priority Processing |
| `Standard` | Single customer-specified Azure geography | Pay-per-token (PAYG) | Strict country/geography processing residency; lower default quotas |
| `GlobalProvisionedManaged` / `DataZoneProvisionedManaged` / `RegionalProvisioned` | Global / Data Zone / Single Geography | Reserved **PTUs** (Provisioned Throughput Units) | Guaranteed capacity, lowest latency variance, steady high-throughput SLA |
| `GlobalBatch` / `DataZoneBatch` | Global / Data Zone | Pay-per-token (**50% discount**) | Asynchronous JSONL batch jobs, **24-hour target turnaround**, **separate enqueued token quota** (never starves online traffic) |
| `Developer` | Single region | Hourly / PAYG | For evaluating fine-tuned models; **no SLA**, auto-deletes or pauses when idle |

---

## 4. Model Router (`model-router`)

**Model Router** is a deployable intelligent routing model that inspects prompt complexity and automatically routes each request to the optimal underlying LLM/SLM in its pool.

- **Routing Modes:** `Balanced` (default quality/cost trade-off), `Cost` (minimizes spend), `Quality` (maximizes accuracy). You can also restrict routing to a **subset of models**.
- **Capacity Priority Order (Automatic Failover):**
  1. Your own **Provisioned (PTU)** deployment of that exact model name & version in the same Foundry resource.
  2. Your own **PAYG** (`Standard` / `GlobalStandard` / `DataZoneStandard`) deployment of that exact model.
  3. **Router-managed capacity**.
  4. **Next-ranked model** in the pool if HTTP `429` or retryable errors persist.
- **Data Zone Compliance:** A `DataZoneStandard` model-router deployment ONLY uses your `DataZoneProvisionedManaged` / `DataZoneStandard` deployments (never leaks out of zone). `Auto` (`model="auto"` without deployment) processes as `GlobalStandard`.

---

## 5. Quotas, Rate Limits, Scaling & Cost Control

- **TPM & RPM:** Standard deployments enforce **Tokens Per Minute (TPM)** and **Requests Per Minute (RPM)** quotas per subscription/region/model.
  - Note: Rate limits evaluate **prompt tokens + estimated `max_tokens`**! Setting unnecessarily huge `max_tokens` reduces effective concurrency and causes premature `HTTP 429 Too Many Requests`.
- **Handling `429` & Scaling:**
  - Implement **exponential backoff with jitter** and honor the `Retry-After` response header.
  - Combine **PTU base capacity** (for predictable baseline traffic) + **Standard spillover** (via Azure API Management AI Gateway or Model Router) for burst traffic.
  - Offload non-urgent bulk classification/summarization to **Global Batch** (`50%` cheaper, separate enqueued token quota).
  - Use **Prompt Caching** (automatic on long static system prompts/prefixes) and **SLMs / Model Router** to cut token cost dramatically.

---

## 6. Deploying & Managing via Azure CLI

```bash
# Deploy a GPT model with Global Standard SKU (capacity in thousands of TPM: 10 = 10k TPM)
az cognitiveservices account deployment create \
  --name my-foundry-resource \
  --resource-group my-rg \
  --deployment-name gpt-5-mini \
  --model-format OpenAI \
  --model-name gpt-5-mini \
  --model-version 2025-08-07 \
  --sku-name GlobalStandard \
  --sku-capacity 50

# Deploy Model Router in Data Zone Standard mode
az cognitiveservices account deployment create \
  --name my-foundry-resource \
  --resource-group my-rg \
  --deployment-name model-router \
  --model-format OpenAI \
  --model-name model-router \
  --model-version 2025-11-18 \
  --sku-name DataZoneStandard \
  --sku-capacity 10

# Verify deployment provisioning state
az cognitiveservices account deployment show \
  --name my-foundry-resource \
  --resource-group my-rg \
  --deployment-name gpt-5-mini \
  --query properties.provisioningState --output tsv
```

---

## 7. Quick Check Questions
1. **A European bank needs predictable low-latency variance for high-volume inference while ensuring prompts never leave the EU Data Boundary. Which deployment SKU should they choose?**
   - *Answer:* **Data Zone Provisioned** (`DataZoneProvisionedManaged`) in an EU-supported region.
2. **You have a nightly job summarizing 500,000 support tickets that must not consume the TPM quota of your live customer chatbot. What should you deploy?**
   - *Answer:* **Global Batch** (`GlobalBatch`) or **Data Zone Batch** — it uses a separate enqueued token quota, targets a 24-hour turnaround, and costs 50% less than Global Standard.
3. **Why can setting `max_tokens=16000` on simple short-answer requests trigger HTTP 429 errors sooner?**
   - *Answer:* Rate limiters reserve capacity upfront based on prompt tokens plus `max_tokens` (or estimated completion tokens), exhausting TPM headroom even if actual replies are short.
