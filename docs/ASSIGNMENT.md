# Order Support Agent for BrightThread Apparel

## Background

BrightThread is a B2B apparel company that sells custom-branded swag (t-shirts, sweatshirts, hats) in bulk to businesses. Customers already use a self-serve web portal to:
- Create an account  
- Upload logos/artwork  
- Configure bulk orders (products, colors, sizes, quantities)  
- Choose shipping addresses and requested delivery dates  
- Place and pay for orders  

After placing orders, customers frequently need to make changes such as adjusting quantities or sizes, updating shipping addresses, switching artwork, or asking for deadline-sensitive increases (e.g., “Add 50 hoodies if they still arrive before the original delivery date).

Today, these changes are handled manually via email/tickets by a CX team that has to interpret fuzzy requests, check internal policies, coordinate with operations, and update multiple systems.

---

## Business goal

BrightThread wants to add an **agentic conversational assistant** to the customer portal to assist with order changes. Logged-in customers should be able to chat about an existing order and request changes in natural language.

At a high level, the CX agent should:

- Understand the customer’s free-form request. For example:  
  > “Change 20 of the medium shirts in order #1234 to large and update the shipping address to our SF office.”
- Check relevant information in the company data stores:
  - Order details and current status (e.g., `CREATED`, `APPROVED`, `IN_PRODUCTION`, `READY_TO_SHIP`, `SHIPPED`)  
  - Inventory / production constraints  
  - Change policies (what’s allowed at which stage, and with what tradeoffs)
- Decide what is allowed, what is not, and what options exist. For example:  
  - “We can do X with no delay.”  
  - “We can do Y with a 2-day delay and extra cost.”  
  - “A member of our support team will be in contact with you shortly.”  
- Communicate options back to the user in natural language  
- When confirmed, execute the chosen change by updating the appropriate backend systems  

Human CX agents must still be “in the loop”, but the long-term goal is to automate most routine post-order changes.

---

## What exists today (base assumptions)

You can assume BrightThread already has:

- A production web portal with authenticated business users and basic order history pages  
- A relational database with **simple tables** for:
  - Companies and users  
  - Orders and order line items  
  - Inventory (by product / size / color)  
  - Artwork/assets linked to companies and orders  
- Order statuses that reflect where an order is in the lifecycle (before production, in production, ready to ship, shipped)  
- Internal **“Order Change & Cancellation” policies** documented in natural language (e.g., changes before production are mostly allowed, changes during production are limited, and changes after shipment are mostly disallowed with a few exceptions).

Feel free to make and clearly state any additional reasonable assumptions you need in the architecture and design document.

---

## Your task

Your primary goal is to **propose a realistic architecture** for this CX Order Support Agent and explain the reasoning for your technology solutions and any tradeoffs you’re making.

You are encouraged (but not strictly required) to implement a small proof-of-concept for any part of your design. For example:

- An agent that can handle a few simple order-change scenarios end-to-end against a small toy orders/inventory dataset.  
- A working MCP server that exposes a handful of order-related tools (e.g., check inventory, update inventory, modify order, etc) and can be invoked from an MCP-compatible agent runtime.  
- Infrastructure-as-code (Python CDK or Docker Compose + LocalStack + Postgres) that stands up a subset of your architecture.

---

## Constraints & tools

- Design as if deploying on **AWS**.  
  - **Preferred**: use **Python CDK** for Infrastructure as Code to define any backend resources.
  - If you cannot use an AWS account, you may model the infra using CDK and/or **Docker Compose + LocalStack + Postgres** to simulate backend components locally.  

- We **ENCOURAGE you to use AI** to assist in any stage of this assignment.  
  - We will provide you with an Anthropic API key with no restrictions that will expire on **Tuesday, 12/23/2025**.  
  - Please do not share this key with anyone.

- Target effort: roughly **5 hours**, and for your own sanity, please **do not exceed ~10**.

---

## Deliverables

The final stage of your interview will involve **presenting the following deliverables to our CTO**:

- An **architecture diagram** (image or diagramming tool export).  
- A short **design document** (1–2 pages) describing:
  - The high-level design and major components  
  - Key assumptions and non-functional considerations  
  - The most important tradeoffs and why you made them  
- (Optional but encouraged) A link to a **GitHub code repository** with any POC implementation plus a README.

---

## Ownership & IP

This assignment is for interview and evaluation purposes only.

- You retain all right, title, and interest in and to any code, designs, documentation, or other materials you create as part of this exercise.  
- Stretto is granted a limited, non-exclusive right to view and use these materials solely for the purpose of evaluating your candidacy.  
- Stretto will not use, reproduce, distribute, or commercialize your materials in any product or service, nor incorporate them into its production systems.