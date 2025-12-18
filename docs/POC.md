Here is the updated **Architecture & Implementation Strategy** document. This version creates a clear distinction between the **Target Production State** (what you are designing) and the **POC Implementation** (what you are building today), highlighting your ability to deliver high value under tight constraints.

---

# Architecture & Design Document: BrightThread Order Support Agent (BOSA)

**Date:** December 17, 2025

**Author:** Principal Architect

**Status:** Approved for Implementation

## 1. Executive Summary

BOSA is an intelligent agent designed to automate post-purchase order modifications for BrightThread’s B2B customers. The system utilizes a **ReAct (Reasoning + Acting)** cognitive architecture to interpret intent, validate requests against rigid business policies, and safely execute database transactions.

To maximize ROI within the constraints (5-10 hours), this proposal adopts a **"Dual-Fidelity" Strategy**:

1. **Production Design:** A fully decoupled, event-driven microservice architecture on AWS.
2. **POC Implementation:** A high-fidelity backend/infrastructure core (AWS CDK, LangGraph, FastAPI) paired with a low-fidelity frontend (Streamlit) to focus effort on the high-risk "Agentic" logic.

---

## 2. Target Production Architecture

The long-term vision is a serverless, cloud-native microservice.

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
        
        subgraph "Async Event Bus"
            Process[Outbox Worker]
            EB[Amazon EventBridge]
        end
    end

    User -->|HTTPS| Portal
    Portal -->|Server Actions| LB
    LB --> API
    API --> Agent
    
    Agent -->|Atomic Transaction| SQL
    SQL -->|CDC / Polling| Process
    Process -->|Order.Updated| EB

```

### Key Production Patterns

* **Transactional Outbox:** To guarantee consistency between the Postgres DB and EventBridge, we write events to an `outbox` table in the same transaction as the order update.
* **Tenant Isolation:** `customer_id` is injected into the Agent context via the API Gateway/JWT, never by the LLM.

---

## 3. POC Implementation Strategy (Optimized ROI)

For this assessment, we prioritize the **Backend Logic** and **Infrastructure-as-Code** over frontend polish.

### The "Winning" Stack

| Component          | Choice                    | Rationale for POC                                                                                                      |
| ------------------ | ------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| **Infrastructure** | **AWS CDK (Python)**      | **Non-Negotiable.** Demonstrates the specific "Cloud Architect" skill set required.                                    |
| **Backend**        | **FastAPI + LangGraph**   | **High Fidelity.** Demonstrates complex Agentic state management and tool routing.                                     |
| **Database**       | **Postgres (Dockerized)** | **Speed.** Simulates Aurora locally without incurring AWS costs during dev.                                            |
| **Frontend**       | **Streamlit**             | **High ROI.** Replaces 20 hours of Next.js/React work with 1 hour of Python. Proves the backend works without UI bugs. |

### POC Architecture Diagram

```mermaid
graph LR
    User((Evaluator)) -->|Browser| UI[Streamlit (Python)]
    UI -->|HTTP POST| API[FastAPI]
    
    subgraph "Agent Service"
        API --> Graph[LangGraph State Machine]
        Graph --> Tools[Tools: Inventory, Policy, SQL]
        Tools --> DB[(Postgres Container)]
    end
    
    Tools -->|Direct Dispatch| EB[Mock EventBridge Log]

```

---

## 4. Detailed Component Design

### A. The Agent Brain (LangGraph)

We move away from "chains" to a **State Graph** to handle loops and human confirmation.

* **State 1: Disambiguation.** If `search_orders()` returns >1 result, the graph transitions to a `Clarification` node, preventing the Agent from guessing.
* **State 2: Deterministic Calculation.** We do *not* ask the LLM "What is the date 2 days from now?" We provide a tool `calculate_new_delivery_date(current_date, delay_days)` that runs Python code.
* **State 3: Human-in-the-Loop.** The graph explicitly pauses at the `requires_confirmation` node. The state is persisted in Postgres, allowing the user to resume the session later.

### B. Data Model (Schema)

We use a unified schema to simplify the POC.

* `orders`: Stores status and delivery dates.
* `order_items`: Line items (FK to Orders).
* `inventory`: Tracks SKU quantities.
* `policies`: (Vector Store) Stores embeddings of the "Order Change Policy" text.

### C. Infrastructure (CDK)

The CDK code will define:

1. **VPC:** A clean network with public/private subnets.
2. **ECS Cluster:** Fargate capacity providers.
3. **Task Definition:** The container spec for the FastAPI service.
4. **Aurora Cluster:** Serverless v2 configuration.

---

## 5. Critical Tradeoffs & Analysis

### 1. Streamlit vs. React (Time vs. Polish)

* **Tradeoff:** Streamlit is blocking and less responsive than a React 19 app with optimistic UI updates.
* **Justification:** The prompt emphasizes **backend/cloud architecture**. Spending 50% of the time debugging CSS is a poor allocation of resources. Streamlit is sufficient to "prove" the Agent works.

### 2. Direct Event Dispatch vs. Outbox Pattern

* **Tradeoff:** The POC dispatches events to EventBridge directly from the API handler. If the DB commits but the event call fails, the system is inconsistent.
* **Justification:** Implementing a reliable Polling Publisher or CDC pipeline takes days. We acknowledge the risk but choose simplicity for the prototype.

### 3. Synchronous vs. Async API

* **Tradeoff:** The API waits for the LLM to finish generation before responding.
* **Justification:** Simplifies the POC client. In production, we would use Server-Sent Events (SSE) to stream tokens to the user to reduce perceived latency.

---

## 6. Security & Safety "Guardrails"

1. **Context Injection:** The `customer_id` is hardcoded in the POC header (mocking Auth), but the *Tools* are written to accept it as a hidden argument, preventing IDOR attacks.
2. **ReadOnly by Default:** The Agent starts with only `Read` tools. It only gains access to `Write` tools after specific policy checks pass.

---

### **Next Steps for Evaluator**

1. Review `infra/` to see the AWS CDK definitions.
2. Review `app/graph.py` to see the Agent State Machine.
3. Run `docker-compose up` to test the agent locally via Streamlit.