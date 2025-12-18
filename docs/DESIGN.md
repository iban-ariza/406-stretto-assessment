Here is the comprehensive Architecture & Design Document for the **BrightThread Order Support Agent (BOSA)**. This document is designed to be presented to the CTO, showcasing your ability to design modern, scalable, and safe AI systems.

---

# Architecture & Design Document: BrightThread Order Support Agent (BOSA)

**Date:** December 17, 2025

**Author:** Principal Architect

**Status:** Proposed Design

## 1. Executive Summary

BOSA is an intelligent, agentic system designed to automate post-purchase order modifications for BrightThread’s B2B customers. Unlike simple chatbots, BOSA is a **transactional agent** capable of reasoning about business rules, querying real-time inventory, and safely executing database writes.

The system is architected as a **Cloud-Native Microservice** on **AWS**, leveraging **Event-Driven Architecture** to decouple the agent from downstream fulfillment operations. It prioritizes safety via "Human-in-the-Loop" guardrails and strict tenant isolation.

---

## 2. High-Level Architecture

The system follows a modern **Hexagonal Architecture** (Ports and Adapters), separating the core domain logic (Agent/Orders) from external interfaces (API, Database, Event Bus).

### System Context Diagram

```mermaid
graph TD
    subgraph "Client Layer"
        User((B2B User))
        Portal[Next.js 16 Web Portal]
    end

    subgraph "AWS Cloud (VPC)"
        LB[Application Load Balancer]
        
        subgraph "Compute (ECS Fargate)"
            API[FastAPI Backend]
            Agent[LangGraph Runtime]
        end
        
        subgraph "Data Layer (Aurora Serverless v2)"
            SQL[(PostgreSQL Transactional)]
            Vector[(pgvector Policy Store)]
        end
        
        subgraph "Event Bus"
            EB[Amazon EventBridge]
        end
    end

    subgraph "External Systems"
        Ops[Shipping/Warehouse Service]
        Slack[CX Support Channel]
    end

    User -->|HTTPS/WSS| Portal
    Portal -->|Server Actions| LB
    LB --> API
    API --> Agent
    
    Agent -->|Read/Write| SQL
    Agent -->|RAG Retrieval| Vector
    
    Agent -->|Publish 'OrderUpdated'| EB
    EB -->|Rule Match| Ops
    EB -->|Escalation| Slack

```

### Core Components

1. **Frontend (The Interface):**
* Built with **Next.js 16 (App Router)** and **React 19**.
* Uses **React Server Actions** for secure backend communication.
* Leverages `useOptimistic` hooks for a zero-latency chat experience.
* Styled with **Tailwind CSS 4**.


2. **Backend (The Orchestrator):**
* **Python 3.12+** using **FastAPI**.
* Hosts the Agent Runtime and exposes REST/WebSocket endpoints.
* Implements **Tenant Isolation Middleware** (injects `customer_id` from auth tokens into every tool call).


3. **The Brain (Agent Runtime):**
* Powered by **LangGraph** and **OpenAI GPT-4o**.
* **State Machine:** Uses a graph-based flow to enforce logic (e.g., *Check Policy* \rightarrow *Check Inventory* \rightarrow *Propose Change*).
* **Memory:** Persists conversation state to Postgres (via LangGraph Checkpointer) to support long-running threads.


4. **Infrastructure (AWS CDK):**
* **Compute:** AWS ECS Fargate (Serverless Containers) for auto-scaling.
* **Database:** Amazon Aurora Serverless v2 (PostgreSQL). Handles both relational data (Orders) and vector embeddings (`pgvector` for Policies).
* **Events:** Amazon EventBridge for decoupling.



---

## 3. Detailed Agent Design

The core of BOSA is the **ReAct (Reasoning + Acting)** loop managed by LangGraph. We treat conversation as a Finite State Machine (FSM).

### The Agent Graph Flow

```mermaid
stateDiagram-v2
    [*] --> Router
    
    Router --> RetrievePolicy: Intent = "Change Order"
    Router --> GeneralChat: Intent = "Q&A"
    
    RetrievePolicy --> CheckInventory: Policy Passed
    RetrievePolicy --> ExplainDenial: Policy Failed
    
    CheckInventory --> CalculateImpact: Inventory Available
    CheckInventory --> ExplainDenial: Out of Stock
    
    CalculateImpact --> ProposeSolution: Lead Time Calculated
    
    ProposeSolution --> HumanReview: User Must Confirm
    
    HumanReview --> ExecuteTransaction: User Says "Yes"
    HumanReview --> Router: User Says "No/Modify"
    
    ExecuteTransaction --> PublishEvent
    PublishEvent --> [*]

```

### Safety & Guardrails

* **Strict Tool Scoping:** The LLM cannot invent a `customer_id`. The API layer extracts the user's ID from the JWT and forcibly injects it into the SQL query context.
* **Disambiguation State:** If a user says "Change the blue shirts," and multiple orders match, the Agent enters a "Clarification Mode" rather than guessing.
* **Deterministic Write:** The LLM does *not* write SQL. It calls a semantic tool (`update_order_line_item`), which runs a pre-validated parameterized query.

---

## 4. Data Model

We utilize a hybrid data model within a single Aurora instance to reduce operational overhead.

### Entity Relationship Diagram (ERD)

```mermaid
erDiagram
    COMPANIES ||--o{ USERS : has
    COMPANIES ||--o{ ORDERS : places
    ORDERS ||--|{ ORDER_ITEMS : contains
    PRODUCTS ||--o{ ORDER_ITEMS : includes
    PRODUCTS ||--o{ INVENTORY : stocked_as
    
    ORDERS {
        uuid id PK
        uuid company_id FK
        string status "CREATED|APPROVED|IN_PRODUCTION|SHIPPED"
        timestamp expected_delivery
    }
    
    INVENTORY {
        uuid product_id FK
        string size
        string color
        int quantity_on_hand
    }
    
    POLICY_DOCUMENTS {
        uuid id PK
        text content
        vector embedding "Used for RAG"
    }

```

---

## 5. Technology Decisions & Tradeoffs

| Decision            | Choice                     | Rationale                                                                                                            | Tradeoff                                                                            |
| ------------------- | -------------------------- | -------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| **Frontend**        | **Next.js 16 + React 19**  | Bleeding edge. Server Actions reduce API boilerplate. `useOptimistic` makes chat feel instant.                       | Newer API surface area requires up-to-date team knowledge.                          |
| **Agent Framework** | **LangGraph**              | Provides **Cyclic Graphs** (loops) and persistence, unlike linear chains. Essential for "Human-in-the-loop."         | Higher learning curve than simple prompt chaining.                                  |
| **Database**        | **Aurora Serverless v2**   | "Scale to zero" capability saves costs in dev/staging. Supports `pgvector` natively.                                 | Slightly higher unit cost at constant high load compared to provisioned instances.  |
| **Vectors**         | **pgvector (in Postgres)** | Eliminates the need for a separate Vector DB (Pinecone/Milvus). Keeps transactional data and vectors ACID-compliant. | Performance may degrade at massive scale (100M+ vectors), but fine for policy docs. |
| **Infra as Code**   | **AWS CDK (Python)**       | Allows us to define infra in the same language as the app. Type-safe and modular.                                    | CloudFormation deployment times can be slow compared to Terraform.                  |

---

## 6. Deployment & Operations

### Infrastructure as Code (CDK)

The entire stack is defined in Python CDK.

* **Stack A (Network):** VPC, Subnets, Security Groups.
* **Stack B (Data):** Aurora Cluster, Secrets Manager.
* **Stack C (Service):** ECR Repo, Fargate Task Definition, ALB, EventBridge Rules.

### Observability

* **Tracing:** AWS X-Ray enabled on the FastAPI service to trace latency from Request \rightarrow LLM \rightarrow DB.
* **Audit Logging:** Every successful `ExecuteTransaction` tool call is logged to CloudWatch Logs with the `session_id`, `input_prompt`, and `sql_query_executed`.

### Local Development

* **Docker Compose:** Replicates the AWS environment locally.
* **Postgres:** Standard container (replacing Aurora).
* **LocalStack:** Mocks EventBridge and Secrets Manager for offline dev.