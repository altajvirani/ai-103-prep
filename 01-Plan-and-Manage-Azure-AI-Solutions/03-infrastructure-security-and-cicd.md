# 03. Infrastructure, Security & CI/CD (GenAIOps)

> **Exam Objectives Covered:**
> - Design Azure infrastructure for AI apps and agent-based solutions.
> - Configure security: Managed Identity, keyless credentials (Microsoft Entra ID), Private Endpoints / VNets, Network Security Perimeter, Customer-Managed Keys (CMK), and RBAC role policies.
> - Integrate Foundry projects with CI/CD pipelines (GitHub Actions, Azure DevOps, `azd`, prompt versioning, evaluation gates, progressive rollouts).

---

## 1. Enterprise Security Architecture

```mermaid
flowchart LR
    App["App / Container App (Managed Identity)"] -->|"Entra ID Token (Keyless)"| PE["Private Endpoint (VNet)"]
    PE --> Foundry["Microsoft Foundry Resource"]
    Foundry -->|"System Managed Identity"| Search["Azure AI Search (Foundry IQ)"]
    Foundry -->|"System Managed Identity"| Blob["Azure Blob Storage"]
    Foundry -->|"Key Vault Crypto User"| KV["Azure Key Vault (CMK & Secrets)"]
    Foundry -->|"OpenTelemetry"| AppIns["App Insights / Log Analytics"]
```

---

## 2. Authentication: Keyless Entra ID vs. API Keys

**Best Practice (and Exam Rule):** Always prefer **Keyless Microsoft Entra ID** (`DefaultAzureCredential`) over static API keys.

| Capability / Feature | API Key Supported? | Microsoft Entra ID Supported? | Exam Notes |
| :--- | :---: | :---: | :--- |
| Basic Model Inference (Chat, Embeddings) | Yes | **Yes** | Keys work on `/openai/v1`; Entra ID recommended |
| **Foundry Agent Service** | **No** | **Yes** | Agents **require** Entra ID (`DefaultAzureCredential`) |
| **Foundry Evaluations** | **No** | **Yes** | Evaluations **require** Entra ID |
| **Foundry Toolboxes** | **No** | **Yes** | Toolboxes **require** Entra ID |
| Least-Privilege RBAC & Per-User Attribution | **No** | **Yes** | API keys are all-or-nothing per resource |
| Immediate Revocation & Managed Identity | **No** | **Yes** | Disable principal / remove role vs. rotating shared keys |

### `DefaultAzureCredential` Resolution Order
1. **Environment variables** (`AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_CLIENT_SECRET`) — CI/CD service principals
2. **Workload Identity / Managed Identity** — Production Azure App Service, Container Apps, AKS, Functions
3. **Developer Tools** (`AzureCliCredential`, VS Code, Azure Developer CLI `azd`) — Local development

> **Control-Plane vs. Data-Plane Trap:** Having admin/control-plane permissions (`Contributor`) on a Foundry resource does **NOT** grant data-plane inference access! You MUST explicitly assign a data-plane role like **Foundry User** or **Cognitive Services User**.

---

## 3. Foundry RBAC Roles (Least Privilege)

Microsoft recently renamed key Foundry roles (both new and legacy names may appear):

| Role Name (New / Previous) | Scope | Capabilities |
| :--- | :--- | :--- |
| **Foundry User** *(prev. Azure AI User)* | Foundry Project / Resource | Day-to-day dev & runtime: run inference, create/run agents, run evaluations, read connections |
| **Foundry Project Manager** *(prev. Azure AI Project Manager)* | Foundry Project | Manage existing project, create/manage connections, configure project settings |
| **Foundry Owner** *(prev. Azure AI Owner)* | Foundry Project / Resource | Full project access + fine-tuning jobs + enable tracing + RBAC within scope |
| **Foundry Account Owner** *(prev. Azure AI Account Owner)* | Foundry Resource | Create new projects, manage account-level resources, enable project-level tracing |
| **Cognitive Services User** | Foundry / Cognitive Resource | Call model inference & Foundry Tools data-plane APIs (`accounts/MaaS/*`) |
| **Cognitive Services Contributor** | Foundry Resource | Control-plane: create model deployments, change content filters/SKUs (**cannot** infer!) |
| **Storage Blob Data Reader** | Storage Account | Assigned to Foundry / Search Managed Identity to read docs for RAG/indexing |
| **Key Vault Crypto User** | Azure Key Vault | Assigned to Foundry Managed Identity for **Customer-Managed Keys (CMK)** encryption |
| **Log Analytics Reader** (+ **Privileged Monitoring Data Reader** if tables protected) | App Insights / Log Analytics | Read agent traces and diagnostic logs |

---

## 4. Network Isolation & Encryption

| Security Control | Purpose | Key Setup Requirements |
| :--- | :--- | :--- |
| **Private Endpoints (Private Link)** | Restricts Foundry traffic to your VNet (blocks public internet) | Requires roles across **3 resources**: `Contributor/Owner` on Foundry + `Network Contributor` on VNet + `Private DNS Zone Contributor` on Private DNS Zone |
| **Managed Virtual Network** | Foundry creates and manages network isolation automatically | Simpler than BYO VNet; configure `Trusted Azure Services` + Shared Private Link Resources (`az search shared-private-link-resource` approved) for Search & Storage |
| **Network Security Perimeter (NSP)** | Centralized network boundary grouping Foundry, Storage, Search, Key Vault | Enforces consistent perimeter rules and diagnostic logging across PaaS resources |
| **Customer-Managed Keys (CMK)** | Encrypts stored data/threads/files using keys you control in Key Vault | Enable System/User Managed Identity on Foundry -> Grant **Key Vault Crypto User** -> Enable purge protection & soft delete on Key Vault |
| **Key Vault Connections** | Lets agents/models retrieve runtime API keys or certs without hardcoding | Create a Project Connection to Azure Key Vault |

---

## 5. CI/CD & GenAIOps Lifecycle

GenAIOps treats **prompts, agent definitions, tools, and evaluation suites** as versioned code artifacts.

```mermaid
flowchart LR
    PR["Pull Request (Prompt / Agent / Code)"] --> EvalGate["GitHub Action: AI Agent Evals"]
    EvalGate -->|"Scores >= Baseline"| DeployStage["Deploy to Staging (azd deploy + OIDC)"]
    EvalGate -->|"Quality / Safety Regression"| Block["Block Merge"]
    DeployStage --> Smoke["Smoke Test & Canary / Blue-Green"]
    Smoke -->|"Regression Detected"| Rollback["Automated Rollback"]
    Smoke -->|"Healthy"| Prod["Production Promotion"]
```

### Key CI/CD Practices for AI-103
1. **Passwordless CI/CD Auth:** Use **GitHub OpenID Connect (OIDC)** federated credentials with `azd` (no long-lived client secrets). Grant the workflow identity `Foundry User` + `Contributor` on the target project.
2. **Prompt Versioning:** Store `.prompty` / YAML / JSON agent definitions and instructions in Git so changes undergo PR review and deterministic rollout.
3. **Automated Evaluation Gates (`microsoft/ai-agent-evals`):** Run offline batch evaluations in GitHub Actions against golden/synthetic datasets; compute **confidence intervals** and **pairwise statistical significance** against baseline before merging.
4. **Progressive Release & Rollback:** Deploy immutable **agent versions** (`agent_name` + `agent_version`), route canary/blue-green traffic, monitor continuous evaluation metrics, and roll back automatically on quality or safety regressions.

### Sample GitHub Actions Workflow (`prompt-agent-cd.yml` pattern)
```yaml
name: Deploy and Evaluate Foundry Agent
on:
  push:
    branches: [main]
permissions:
  id-token: write   # Required for OIDC passwordless Azure login
  contents: read
jobs:
  deploy-and-verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: Azure/setup-azd@v2
      - name: Log in with OIDC (no client secret)
        run: |
          azd auth login --client-id ${{ vars.AZURE_CLIENT_ID }} \
            --tenant-id ${{ vars.AZURE_TENANT_ID }} \
            --federated-credential-provider github
      - name: Deploy Agent & Project Artifacts
        run: azd deploy --all --no-prompt
      - name: Smoke Test Agent Invocation
        run: azd ai agent invoke "Summarize our return policy"
```

---

## 6. Quick Check Questions
1. **A developer has `Owner` / `Contributor` role on a Foundry resource and receives `403 Forbidden` when calling an agent or inference API using `DefaultAzureCredential`. Why?**
   - *Answer:* Control-plane admin roles (`Contributor`) do not automatically grant data-plane access. Assign **Foundry User** (on the project) or **Cognitive Services User** (on the resource).
2. **Which Foundry features strictly fail with API-key authentication and require Microsoft Entra ID?**
   - *Answer:* **Foundry Agent Service**, **Evaluations**, and **Toolboxes**.
3. **Which three RBAC roles are required to configure a Private Endpoint for a Foundry resource?**
   - *Answer:* `Contributor`/`Owner` on the Foundry resource, `Network Contributor` on the VNet, and `Private DNS Zone Contributor` on the Private DNS zone.
