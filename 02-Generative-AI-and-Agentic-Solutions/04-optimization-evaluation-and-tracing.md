# 04. Optimization, Evaluation, Fine-Tuning & Tracing

> **Exam Objectives Covered:**
> - Tune generation behavior (prompt engineering, model parameters, prompt caching).
> - Implement model reflection, chain-of-thought evaluations, and self-critique loops.
> - Fine-tune models (Managed Training in Foundry) and orchestrate multi-model / hybrid LLM + rules flows.
> - Evaluate apps/agents (quality, RAG, agent trajectory, safety) and implement OpenTelemetry tracing & analytics.

---

## 1. Optimization Escalation Ladder

Always optimize in order of **lowest cost/complexity → highest**:

```mermaid
flowchart LR
    P["1. Prompt Engineering & Params"] --> RAG["2. Grounding (RAG / Foundry IQ)"]
    RAG --> Reflect["3. Reflection & Routing / Hybrid Rules"]
    Reflect --> FT["4. Fine-Tuning (SFT / DPO / RFT)"]
```

| Technique | Use When | Trade-Offs |
| :--- | :--- | :--- |
| **Prompt Engineering & Parameters** | Task needs clearer formatting, role, few-shot examples, or deterministic output | Fastest & cheapest; no training needed |
| **RAG (Foundry IQ)** | Model lacks private, domain-specific, or post-cutoff **facts** | Reduces hallucinations; adds retrieval latency |
| **Reflection / Self-Critique Loops** | Complex outputs need verification against a rubric or deterministic rule checker | Improves accuracy; increases latency & token spend (2x+ calls) |
| **Hybrid LLM + Rules / Model Router** | Combine deterministic regex/business rules with LLM fallback, or route easy tasks to SLMs | Predictable compliance & lower cost |
| **Fine-Tuning (Managed Training)** | Model fails consistent **style, tone, domain jargon, strict syntax**, or edge behavior even with few-shot prompts | Highest setup cost; **does NOT replace RAG for dynamic facts** |

### Key Generation Parameters
- `temperature` (`0.0–2.0`): Controls randomness. Use `0.0–0.2` for extraction/JSON/RAG/coding; `0.7–1.0` for creative writing.
- `top_p` (`0.0–1.0`): Nucleus sampling (cumulative probability cutoff). **Best practice:** tune *either* `temperature` or `top_p`, not both simultaneously.
- `max_output_tokens`: Caps completion length (keep tight to avoid over-reserving TPM quota).
- **Prompt Caching:** Place static system instructions, schemas, and few-shot examples at the **beginning** of prompts so repeated prefixes automatically get cached token discounts and lower latency.

---

## 2. Reflection, Self-Critique & Fine-Tuning

- **Model Reflection / Self-Critique Loop:** Generator produces Draft -> Critic (separate prompt/SLM or deterministic Python validator like JSON/SQL parser) checks compliance/citations/rules -> Generator revises until passing or max iterations reached.
- **Managed Fine-Tuning in Foundry:**
  - **Supervised Fine-Tuning (SFT):** JSONL `messages` pairs (`prompt` -> ideal `completion`) to teach tone, structured schemas, or specialized task format.
  - **Direct Preference Optimization (DPO):** Pairs of preferred vs. rejected outputs to align style and preference.
  - **Reinforcement Fine-Tuning (RFT):** Uses automated graders/reward functions to optimize reasoning on verifiable tasks.
  - **Validation:** Split train/validation JSONL -> compare fine-tuned deployment (initially on **`Developer`** SKU!) against baseline using Foundry Evaluators before promoting.

---

## 3. Foundry Evaluators Catalog

Foundry runs cloud evaluations via `openai_client.evals.create()` + `TestingCriterionAzureAIEvaluator` (built-in LLM-as-a-judge, NLP math, and safety evaluators):

| Category | Built-in Evaluators (`builtin.*`) | What It Measures |
| :--- | :--- | :--- |
| **General Quality** | `coherence`, `fluency`, `output_quality` | Logical flow, grammar, overall clarity |
| **Similarity / Ground Truth** | `similarity`, `f1_score`, `bleu`, `rouge`, `gleu`, `meteor` | Alignment against reference ground-truth answers |
| **RAG Grounding** | `groundedness`, `groundedness_pro`, `relevance`, `retrieval`, `document_retrieval` | Whether answer is faithful to retrieved context (no fabrication) and answers user query |
| **Agent Behavior** | `intent_resolution`, `task_completion`, `task_adherence`, `tool_call_accuracy`, `tool_use_quality`, `deflection_rate` | Did the agent pick the right tool, pass valid arguments, adhere to policy, and solve the user's goal? |
| **Risk & Safety** | `hate_unfairness`, `sexual`, `self_harm`, `violence`, `protected_materials`, `code_vulnerability`, `ungrounded_attributes`, `indirect_attack`, `prohibited_actions`, `sensitive_data_leakage` | Severity (`0–7`) and **defect rate (%)** across safety & agent policy risks |
| **OpenAI Graders & Custom** | String check, text similarity, score/label model, Python code or LLM-judge custom evaluators | Domain-specific pass/fail business rules |

### Advanced Evaluation Workflows
- **Synthetic Conversation Simulation:** Generate multi-turn simulated user conversations (`Seed` personas + `Max turns`) when labeled production data doesn't exist.
- **Continuous Evaluation Rules & Schedules:** Automatically score production agent completions (`EvaluationRuleEventType.RESPONSE_COMPLETED`) or run daily trace evaluations (`Schedule`).
- **Cluster Analysis:** Groups failed evaluation traces by root cause so engineers fix systematic prompt/tool bugs instead of guessing.

### Python: Cloud Evaluation of Agent Traces
```python
import os
from azure.identity import DefaultAzureCredential
from azure.ai.projects import AIProjectClient
from azure.ai.projects.models import TestingCriterionAzureAIEvaluator

project = AIProjectClient(
    endpoint=os.environ["FOUNDRY_PROJECT_ENDPOINT"],
    credential=DefaultAzureCredential(),
)
openai = project.get_openai_client()
judge_model = os.environ["FOUNDRY_JUDGE_MODEL"]  # e.g., gpt-5-mini

# 1. Define evaluation criteria
criteria = [
    TestingCriterionAzureAIEvaluator(
        type="azure_ai_evaluator",
        name="groundedness",
        evaluator_name="builtin.groundedness",
        initialization_parameters={"model": judge_model},
        data_mapping={"messages": "{{item.messages}}"},
    ),
    TestingCriterionAzureAIEvaluator(
        type="azure_ai_evaluator",
        name="tool_call_accuracy",
        evaluator_name="builtin.tool_call_accuracy",
        initialization_parameters={"model": judge_model},
        data_mapping={
            "query": "{{item.query}}",
            "response": "{{item.response}}",
            "tool_calls": "{{item.tool_calls}}",
            "tool_definitions": "{{item.tool_definitions}}",
        },
    ),
]

# 2. Create eval group targeting Application Insights traces
eval_obj = openai.evals.create(
    name="Agent Production Trace Eval",
    data_source_config={"type": "azure_ai_source", "scenario": "traces"},
    testing_criteria=criteria,
)

# 3. Trigger eval run on specific conversation IDs
run = openai.evals.runs.create(
    eval_id=eval_obj.id,
    name="trace-eval-run-1",
    data_source={
        "type": "azure_ai_trace_data_source_preview",
        "trace_source": {
            "type": "conversation_id_source",
            "conversation_ids": ["conv_abc123"],
        },
    },
)
print("Eval run status:", run.status)
```

---

## 4. Distributed Tracing & Observability (OpenTelemetry)

Foundry instruments LLM calls, tool calls, agent steps, token counts, and latencies using **OpenTelemetry** exported to **Azure Monitor Application Insights**.

```python
import os
from azure.identity import DefaultAzureCredential
from azure.ai.projects import AIProjectClient
from azure.monitor.opentelemetry import configure_azure_monitor

project = AIProjectClient(
    endpoint=os.environ["FOUNDRY_PROJECT_ENDPOINT"],
    credential=DefaultAzureCredential(),
)

# Pull App Insights connection string directly from Foundry project
conn_str = project.telemetry.get_application_insights_connection_string()
configure_azure_monitor(connection_string=conn_str)
```

### Tracing Best Practices
1. **Default Off:** Tracing collects zero data until connected to Application Insights.
2. **Privacy & PII:** Never log API keys, bearer tokens, or raw secrets in prompts/span attributes; keep `enable_sensitive_data=True` (in Agent Framework `configure_azure_monitor`) strictly for dev/test, **never production** without PII redaction.
3. **Token & Latency Breakdown:** Inspect spans to separate **retrieval latency** (Foundry IQ / MCP) vs. **LLM TTFT & generation time** vs. **client function execution**.

---

## 5. Quick Check Questions
1. **Your RAG chatbot cites wrong facts because retrieved documents are outdated. Should you fine-tune the LLM or update the Azure AI Search index?**
   - *Answer:* **Update the Azure AI Search index (RAG)**. Fine-tuning teaches style, format, and domain behavior—not real-time or frequently changing factual knowledge.
2. **Which built-in Foundry evaluators specifically detect whether an agent chose the right tool and supplied valid parameters?**
   - *Answer:* `builtin.tool_call_accuracy` and `builtin.tool_use_quality` (alongside `task_completion` and `intent_resolution` for overall trajectory).
3. **What setting in `configure_azure_monitor` should be kept `False` in production to prevent logging user prompt payloads and PII into telemetry spans?**
   - *Answer:* `enable_sensitive_data=False` (only enable sensitive data capture in controlled dev/test debugging, or use PII redaction/protected tables).
