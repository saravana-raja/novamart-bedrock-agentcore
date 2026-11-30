# System Architecture

This document details the multi-agent architecture, parallel Retrieval-Augmented Generation (RAG) pipeline, shared workflow state management, and AWS service topology for the **NovaMart Multi-Agent Customer Service System**.

## High-Level Architecture

```mermaid
flowchart TD
    User["Customer Request"] --> Guardrail["Amazon Bedrock Guardrails<br/>(Content, PII, Topics, Profanity)"]
    Guardrail --> Runtime["Amazon Bedrock AgentCore Runtime<br/>(HTTP / PUBLIC)"]
    Runtime --> Orchestrator["OrchestratorAgent<br/>Claude Haiku 4.5 | temp 0.0"]

    Orchestrator -->|"initialize_session + optimistic lock"| State[("DynamoDB<br/>WorkflowStateTable")]

    Orchestrator -->|"route_to_inventory_agent"| Inventory["InventoryAgent<br/>Claude Sonnet 4.5 | temp 0.1"]
    Orchestrator -->|"route_to_policy_agent"| Policy["PolicyAgent<br/>Claude Sonnet 4.5 | temp 0.2"]
    Orchestrator -->|"route_to_refund_agent"| Refund["RefundAgent<br/>Claude Sonnet 4.5 | temp 0.1"]
    Orchestrator -->|"route_to_communication_agent"| Comm["CommunicationAgent<br/>Claude Sonnet 4.5 | temp 0.3"]

    Inventory -->|"check_order_status / list_customer_orders"| Orders[("DynamoDB<br/>OrdersTable")]
    Inventory -->|"get_customer_tier"| Customers[("DynamoDB<br/>CustomersTable")]

    Refund -->|"get_inventory_context"| State
    Refund -->|"initiate_refund"| Orders

    Policy -->|"ThreadPoolExecutor (max_workers=3)"| RetKB["ReturnsPolicyRetriever<br/>temp 0.0"]
    Policy -->|"ThreadPoolExecutor (max_workers=3)"| ShipKB["ShippingPolicyRetriever<br/>temp 0.0"]
    Policy -->|"ThreadPoolExecutor (max_workers=3)"| WarKB["WarrantyPolicyRetriever<br/>temp 0.0"]

    RetKB --> KB1[("Bedrock KB: Returns<br/>S3 Vectors")]
    ShipKB --> KB2[("Bedrock KB: Shipping<br/>S3 Vectors")]
    WarKB --> KB3[("Bedrock KB: Warranty<br/>S3 Vectors")]

    Comm -->|"get_full_workflow_context"| State

    Runtime --> Memory["AgentCore Memory<br/>SESSION_SUMMARY (7-day TTL)"]
    Runtime --> CW["CloudWatch Logs<br/>(INFO)"]
    Runtime --> XRay["AWS X-Ray<br/>(100% Trace Sampling)"]
```

## Request Routing & Optimistic Locking Flow

Every request follows a deterministic state-machine pattern backed by DynamoDB conditional writes (`version = :expected_version`) to prevent concurrent write conflicts:

```mermaid
sequenceDiagram
    autonumber
    actor Customer
    participant Orch as OrchestratorAgent (Haiku 4.5)
    participant DDB as WorkflowState (DynamoDB)
    participant Inv as InventoryAgent (Sonnet 4.5)
    participant Ref as RefundAgent (Sonnet 4.5)
    participant Comm as CommunicationAgent (Sonnet 4.5)

    Customer->>Orch: "I want to return order ORD-27176"
    Orch->>DDB: initialize_session (version = 0)
    Orch->>Inv: route_to_inventory_agent(session_id, customer_id, request)
    Inv-->>Orch: Order delivered + Premium tier (60-day window)
    Orch->>DDB: update inventory_agent (version 0 -> 1)
    Orch->>Ref: route_to_refund_agent(session_id, customer_id, request)
    Ref->>DDB: get_inventory_context(session_id)
    Ref-->>Orch: Eligible -> initiate_refund (RET-XXXXXXXX)
    Orch->>DDB: update refund_agent (version 1 -> 2)
    Orch->>Comm: route_to_communication_agent(session_id, customer_id, request)
    Comm->>DDB: get_full_workflow_context(session_id)
    Comm-->>Orch: Empathetic customer-facing response
    Orch->>DDB: update communication_agent (version 2 -> 3)
    Orch-->>Customer: Final response
```

## Parallel Multi-Agent RAG Pipeline

When a customer asks a policy question, `PolicyAgent` fans out to three specialized retriever sub-agents concurrently via `ThreadPoolExecutor(max_workers=3)` and `as_completed()`. Each retriever queries a dedicated **Amazon Bedrock Knowledge Base** backed by **S3 Vectors** (`amazon.titan-embed-text-v2:0`, 1024 dimensions, cosine similarity).

## Visual Diagrams

- [Architecture Overview](images/architecture-overview.png)
- [Agents and Tools Reference](images/agents-and-tools-reference.png)
- [Request Flow Scenarios](images/request-flow-scenarios.png)
