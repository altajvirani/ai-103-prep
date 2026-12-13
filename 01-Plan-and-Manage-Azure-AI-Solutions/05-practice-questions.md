# 05. Module 01 Practice Questions (Plan & Manage Azure AI Solutions)

Test your mastery of Domain 1 (25–30% of Exam AI-103). Try answering before expanding the answer!

---

### Question 1
You are building a Python application that provisions a prompt agent in Microsoft Foundry, attaches a Toolboxes MCP endpoint, and runs cloud evaluations. Your team tries authenticating with the Foundry resource API key, and agent creation fails with an authentication error. Why?
- A. API keys must be passed via `x-ms-foundry-key` instead of `api_key`.
- B. Foundry Agent Service, Evaluations, and Toolboxes require Microsoft Entra ID authentication (`DefaultAzureCredential`).
- C. You must use `azure-ai-projects==1.0.0` for API key support.
- D. API keys only work with `DataZoneStandard` deployments.

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
In Microsoft Foundry, basic model inference supports both API keys and Entra ID, whereas **Agents Service, Evaluations, and Toolboxes strictly require Microsoft Entra ID** (`DefaultAzureCredential`).

</details>

---

### Question 2
An infrastructure engineer has the `Contributor` role on a Microsoft Foundry resource and successfully deploys `gpt-5-mini`. When their Python script calls the inference API using `DefaultAzureCredential`, it receives `403 Forbidden`. What should you do?
- A. Assign the `Private DNS Zone Contributor` role on the resource group.
- B. Assign the `Foundry User` (or `Cognitive Services User`) role on the Foundry project/resource.
- C. Regenerate Key1 and Key2 in the Azure portal.
- D. Upgrade the deployment SKU from `GlobalStandard` to `DataZoneStandard`.

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
Control-plane admin roles (`Contributor` / `Cognitive Services Contributor`) allow managing deployments and settings but do **not** grant data-plane inference or agent execution permissions. Assign **Foundry User** / **Cognitive Services User**.

</details>

---

### Question 3
A healthcare company in Germany must guarantee that all prompts and model completions are processed exclusively within the EU Data Boundary while maximizing initial quota and avoiding manual VM management. Which deployment SKU should they select?
- A. `GlobalStandard`
- B. `DataZoneStandard` (EU)
- C. Managed Compute VM in `West Europe`
- D. `Developer`

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
**Data Zone Standard** (`DataZoneStandard` in EU) processes prompts and responses exclusively within the Azure EU Data Boundary while offering higher quotas than regional `Standard` and fully managed serverless scaling.

</details>

---

### Question 4
You run an overnight job that classifies 2 million archived customer contracts. Latency is not critical (results are needed within 24 hours), you want a 50% cost discount, and the job must never throttle your live daytime chat deployment. Which deployment SKU fits best?
- A. `GlobalProvisionedManaged`
- B. `GlobalBatch`
- C. `Standard`
- D. `Developer`

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
**Global Batch** (`GlobalBatch`) executes asynchronous jobs with a 24-hour turnaround target at 50% cost savings and uses a **separate enqueued token quota**, preventing any impact on live online deployments.

</details>

---

### Question 5
You deploy `model-router` using `DataZoneStandard` (US) in a Foundry resource that also contains your own `GlobalProvisionedManaged` deployment and `DataZoneStandard` deployment of `gpt-4.1`. Which capacity will `model-router` use first?
- A. Your `GlobalProvisionedManaged` deployment first, because PTUs always take priority.
- B. Your `DataZoneStandard` deployment first, because a `DataZoneStandard` router only uses Data Zone eligible deployments.
- C. Router-managed capacity in Global regions.
- D. `Auto` endpoint routing.

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
A `DataZoneStandard` model router deployment only uses your **Data Zone** deployments (`DataZoneProvisionedManaged` then `DataZoneStandard`) so inference never leaves the data zone.

</details>

---

### Question 6
You are deploying an AI-powered RAG agent that indexes PDFs from Azure Blob Storage using Foundry IQ (Azure AI Search) over a private network without API keys. Which RBAC roles must be assigned to the Search service's managed identity?
- A. `Owner` on the Subscription
- B. `Storage Blob Data Reader` on the Storage Account and `Cognitive Services User` on the Foundry resource
- C. `Cognitive Services Contributor` on the Foundry resource and `Key Vault Administrator` on Key Vault
- D. `Log Analytics Reader` on the Storage Account

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
Foundry IQ / Azure AI Search needs **`Storage Blob Data Reader`** to read documents from Blob Storage and **`Cognitive Services User`** to call embedding/inference models on the Foundry resource.

</details>

---

### Question 7
Your enterprise RAG assistant processes external vendor invoices and support emails. Security requires protection against hidden malicious instructions inside those documents attempting to hijack the agent's tools. Which two controls should you enable?
- A. `Protected Material for Code` and `Developer` SKU
- B. `Prompt Shields` (Indirect Attack / XPIA) and `Spotlighting`
- C. `C2PA Content Credentials` and `GlobalBatch`
- D. `Temperature = 0.0` and `max_tokens = 500`

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
**Prompt Shields Indirect Attack (XPIA)** detects embedded prompt injections in documents/images, and **Spotlighting** tags/encodes external documents to signal lower trust to the model.

</details>

---

### Question 8
A developer sets `max_tokens=16000` on every call to a `GlobalStandard` chat deployment, even though responses average 150 tokens. Users frequently hit `HTTP 429` under moderate concurrency. Why?
- A. `GlobalStandard` does not support `max_tokens` above 4096.
- B. Rate limiters reserve TPM quota upfront using input tokens plus `max_tokens`, prematurely exhausting TPM capacity.
- C. `max_tokens` triggers Content Safety synchronous blocking.
- D. `max_tokens` disables prompt caching.

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
Azure OpenAI / Foundry rate limiters estimate and reserve token quota based on input length plus `max_tokens`, so overly large `max_tokens` limits concurrency and triggers `429` errors.

</details>

---

### Question 9
You want to integrate automated pre-deployment quality and safety checks for a Foundry agent inside GitHub Actions without storing Azure client secrets in GitHub. Which combination should you configure?
- A. GitHub OIDC federated credentials + `azd` + `microsoft/ai-agent-evals` GitHub Action
- B. Foundry Resource API key in `.env` committed to Git + `curl` script
- C. `Developer` SKU + manual Foundry Portal Playground clicks
- D. `Log Analytics Reader` role + `GlobalBatch`

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: A**
Use **GitHub OIDC** (passwordless federated identity) with **`azd`** for deployment and the **`microsoft/ai-agent-evals`** GitHub Action to evaluate quality/safety metrics against baselines with statistical confidence intervals before release.

</details>

---

### Question 10
A team connects Application Insights to their Foundry project for tracing, and Log Analytics tables are configured with **Protected** table-level access. Which role must engineers have to inspect trace content?
- A. `Foundry User` only
- B. `Log Analytics Reader` AND `Privileged Monitoring Data Reader`
- C. `Storage Blob Data Reader`
- D. `Network Contributor`

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
When underlying Log Analytics tables have **Protected** status, viewing trace data requires both **`Log Analytics Reader`** and **`Privileged Monitoring Data Reader`**.

</details>

---

### Question 11
Which service is specifically built to run automated multi-turn adversarial probes against your deployed Foundry model or agent to uncover jailbreak vulnerabilities, prohibited tool actions, or data leakage?
- A. Model Router
- B. AI Red Teaming Agent
- C. Content Credentials (C2PA)
- D. Azure Translator

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
The **AI Red Teaming Agent** in Microsoft Foundry runs automated adversarial scans (locally or in the cloud) using risk and safety evaluators.

</details>

---

### Question 12
Your team needs to generate marketing images and ensure downstream verifiers can cryptographically verify the image was AI-generated by Azure and when it was created, even after minor inspection. Which mechanism provides this automatically on `gpt-image-1` outputs?
- A. Prompt Shields
- B. C2PA Content Credentials
- C. Spotlighting
- D. Custom Blocklists

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
**Content Credentials (C2PA)** automatically attach a cryptographically signed provenance manifest (`description`, `softwareAgent`, `when`) to AI-generated images from Azure OpenAI image models.

</details>
