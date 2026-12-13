# Module 01: Plan and Manage an Azure AI Solution (25–30%)

> **Exam Weight:** 25–30% of Exam AI-103
> **Focus:** Architecture & service selection, Microsoft Foundry setup, model deployments, quotas, security (Entra ID, RBAC, Private Link, CMK), CI/CD (GenAIOps), monitoring, and Responsible AI guardrails & governance.

---

## Module Architecture Map

```mermaid
flowchart TB
    Dev["Developer / CI-CD Pipeline"] --> Auth["Entra ID & RBAC (Keyless Auth)"]
    Auth --> Foundry["Microsoft Foundry Resource"]
    Foundry --> Proj["Foundry Project"]
    Proj --> Models["Foundry Models (LLM / SLM / Multimodal / Router)"]
    Proj --> Agents["Foundry Agent Service & Tools"]
    Proj --> Guardrails["Guardrails & Content Safety"]
    Proj --> Tools["Foundry Tools (Language / Speech / Vision / Content Understanding)"]
    Proj --> IQ["Foundry IQ (Azure AI Search)"]
    Proj --> Obs["App Insights & Evaluation"]
```

---

## Files in This Module

| File | Topic Coverage | Official Study Guide Mapping |
| :--- | :--- | :--- |
| [01-foundry-architecture-and-services.md](./01-foundry-architecture-and-services.md) | Foundry resource vs project, service & tool selection, RAG/memory/knowledge selection | Choose appropriate Foundry services for generative AI and agents |
| [02-model-selection-and-deployments.md](./02-model-selection-and-deployments.md) | Model families, deployment options, SKUs, Model Router, quotas, rate limits, cost | Choose models, deployment options, configure deployments, manage quotas/scaling/cost |
| [03-infrastructure-security-and-cicd.md](./03-infrastructure-security-and-cicd.md) | Azure infra, Managed Identity, RBAC roles, Private Link/VNet, CMK, CI/CD & GenAIOps | Design Azure infra, CI/CD pipelines, configure security & role policies |
| [04-monitoring-and-responsible-ai.md](./04-monitoring-and-responsible-ai.md) | Performance/drift/index monitoring, Content Safety filters, Prompt Shields, auditing, agent governance | Monitor AI systems & search health, implement Responsible AI & auditing |
| [05-practice-questions.md](./05-practice-questions.md) | 12 scenario-based exam questions with explanations | Full Domain 1 knowledge check |

---

## Official MS Learn Alignment
- *Plan and prepare to develop AI solutions on Azure*
- *Select, deploy, and evaluate Microsoft Foundry models*
- *Implement a responsible generative AI solution in Microsoft Foundry*
- *Operationalize AI responsibly with Microsoft Foundry*
- *Plan and prepare a GenAIOps solution*
