# NovaMart Multi-Agent Customer Support System

An enterprise-grade multi-agent customer support system built with the **Strands Agents SDK**, **Amazon Bedrock**, and **Amazon Bedrock AgentCore**. The system routes customer inquiries across specialized AI agents, retrieves grounded policy knowledge via **parallel multi-agent RAG** backed by **S3 Vectors**, enforces **Bedrock Guardrails**, and persists shared workflow state in **DynamoDB** with full **CloudWatch** and **AWS X-Ray** observability.

---

## Architecture

```mermaid
flowchart LR
    Req["Customer Request"] --> GR["Bedrock Guardrails"]
    GR --> Orch["OrchestratorAgent<br/>Claude Haiku 4.5"]

    Orch --> Inv["InventoryAgent<br/>Claude Sonnet 4.5"]
    Orch --> Pol["PolicyAgent<br/>Claude Sonnet 4.5"]
    Orch --> Ref["RefundAgent<br/>Claude Sonnet 4.5"]
    Orch --> Comm["CommunicationAgent<br/>Claude Sonnet 4.5"]

    Inv --> DDB[("DynamoDB<br/>Orders & Customers")]
    Ref --> DDB
    Orch <--> State[("DynamoDB<br/>WorkflowState")]
    Comm --> State

    Pol --> R1["ReturnsRetriever"]
    Pol --> R2["ShippingRetriever"]
    Pol --> R3["WarrantyRetriever"]
    R1 & R2 & R3 --> S3V[("Bedrock KBs<br/>S3 Vectors")]
```

See [docs/architecture.md](docs/architecture.md) for the full system topology, sequence diagram, and state-locking details.

---

## Key Capabilities

- **Hierarchical Multi-Agent Orchestration**: `OrchestratorAgent` (`Claude Haiku 4.5`, `temperature=0.0`) classifies intent and routes across four `Claude Sonnet 4.5` specialist agents, always delegating final response composition to `CommunicationAgent`.
- **Parallel Multi-Agent RAG**: `PolicyAgent` fans out concurrently (`ThreadPoolExecutor(max_workers=3)`) to three specialized retriever sub-agents querying separate Bedrock Knowledge Bases (`Returns`, `Shipping`, `Warranty`) backed by **S3 Vectors**.
- **Optimistic-Locking Shared State**: `WorkflowState` in DynamoDB uses versioned conditional writes (`version = :expected_version`) with automatic retry on conflict.
- **Enterprise Guardrails**: Amazon Bedrock Guardrails enforce content filtering (`SEXUAL`, `VIOLENCE`, `HATE`, `INSULTS`, `MISCONDUCT`), PII redaction/blocking (`EMAIL`, `PHONE`, `CREDIT_DEBIT_CARD_NUMBER`, `US_SOCIAL_SECURITY_NUMBER`), `STANDARD`-tier denied topics (`competitor products`, `pricing negotiations`, `legal threats`), and profanity filtering.
- **AgentCore Runtime, Memory & Observability**: Deployed via **AgentCore CLI (`@aws/agentcore@0.30.0`)** with `SESSION_SUMMARY` memory (7-day retention), CloudWatch Logs (`INFO`), and AWS X-Ray distributed tracing (`100%` sampling).

---

## Agent Roles

| Agent | Model | Temp | Responsibility | Tools |
|---|---|---|---|---|
| **OrchestratorAgent** | Claude Haiku 4.5 | `0.0` | Intent routing & `WorkflowState` management | `initialize_session`, `route_to_inventory_agent`, `route_to_policy_agent`, `route_to_refund_agent`, `route_to_communication_agent` |
| **InventoryAgent** | Claude Sonnet 4.5 | `0.1` | Factual order & tier lookups in DynamoDB | `check_order_status`, `get_customer_tier`, `list_customer_orders` |
| **PolicyAgent** | Claude Sonnet 4.5 | `0.2` | Parallel RAG coordination across 3 KBs | `search_all_policies` (fans out to 3 `temp=0.0` retrievers) |
| **RefundAgent** | Claude Sonnet 4.5 | `0.1` | Return eligibility (30-day Standard / 60-day Premium) | `get_inventory_context`, `initiate_refund` |
| **CommunicationAgent** | Claude Sonnet 4.5 | `0.3` | Composes final customer-facing response | `get_full_workflow_context` |

---

## Project Structure

```text
.
├── agentcore/                  # AgentCore CLI & CDK deployment definition
├── docs/
│   ├── architecture.md         # Mermaid architecture & sequence diagrams
│   └── images/                 # Reference architecture diagrams
├── infrastructure/
│   ├── starter_stack.yaml      # CloudFormation stack (DynamoDB, S3, S3 Vectors, IAM, Logs)
│   ├── seed_data.py            # Deterministic customer, order & policy seeding
│   └── cleanup.py              # Full dependency-ordered AWS teardown script
├── src/
│   ├── agent_orchestrator.py   # Multi-agent graph, Guardrail, Runtime, Memory & Observability
│   ├── agent_observability.py  # X-Ray tracing & CloudWatch logging layer
│   ├── agent_utils.py          # Terminal trace formatting utilities
│   ├── agentcore_cli.py        # AgentCore CLI staging & deployment wrapper
│   ├── bedrock_kb_retrieval.py # Bedrock Knowledge Base retrieval helper
│   └── demo.py                 # Interactive demo runner
├── tests/
│   └── test_agent.py           # 120-point automated verification suite
├── config.py                   # Lazy CloudFormation export & env configuration
├── requirements.txt            # Python dependencies
└── .env.example                # Environment variable template
```

---

## Prerequisites

- **Python 3.12+**
- **Node.js 20+** and **[uv](https://docs.astral.sh/uv/getting-started/installation/)**
- **AgentCore CLI**:
  ```bash
  npm install -g @aws/agentcore@0.30.0
  agentcore --version
  ```
- AWS credentials configured for `us-east-1` with Bedrock model access enabled for:
  - `us.anthropic.claude-haiku-4-5-20251001-v1:0`
  - `us.anthropic.claude-sonnet-4-5-20250929-v1:0`
  - `amazon.titan-embed-text-v2:0`

---

## Setup & Deployment

1. **Install Python dependencies & configure environment:**
   ```bash
   pip install -r requirements.txt
   cp .env.example .env
   ```

2. **Deploy foundation infrastructure & seed data:**
   ```bash
   aws cloudformation deploy \
     --template-file infrastructure/starter_stack.yaml \
     --stack-name udacity-agentcore \
     --capabilities CAPABILITY_NAMED_IAM \
     --region us-east-1

   python infrastructure/seed_data.py
   python config.py
   ```

3. **Create & sync the 3 Bedrock Knowledge Bases** (`policies/returns/`, `policies/shipping/`, `policies/warranty/` using `amazon.titan-embed-text-v2:0` and the S3 Vectors indexes created by the stack), then set `RETURNS_KB_ID`, `SHIPPING_KB_ID`, and `WARRANTY_KB_ID` in `.env`.

4. **Deploy Guardrail, AgentCore Runtime, Memory & Observability:**
   ```bash
   python src/agent_orchestrator.py deploy
   ```
   Add the printed `AGENTCORE_RUNTIME_ARN`, `GUARDRAIL_ID`, and `GUARDRAIL_VERSION` to `.env`.

---

## Testing & Verification

```bash
# Run the full 120-point automated verification suite
python tests/test_agent.py all

# Run live end-to-end scenarios (publishes X-Ray traces)
python src/agent_orchestrator.py test

# Invoke the deployed AgentCore Runtime
python src/agent_orchestrator.py invoke "What is the return policy for premium customers?" CUST-002
```

---

## Cleanup

Remove all AWS resources created by the project:

```bash
python infrastructure/cleanup.py        # Dry run
python infrastructure/cleanup.py --yes  # Delete resources
```
