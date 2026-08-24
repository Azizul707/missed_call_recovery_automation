# 08_Architecture_Principles.md

# ARCHITECTURE PRINCIPLES & PARADIGMS

To build an enterprise-grade automation framework that handles scale and supports seamless multi-client deployment, we enforce five core architectural design patterns throughout the system.

## 1. Separation of Concerns (SoC) & Modular Sub-workflows
A single, massive workflow is highly vulnerable to breaking, difficult to debug, and impossible to maintain.
- **Micro-services Pattern**: Complex operations must be broken down into specialized, self-contained sub-workflows (e.g., separating Contact Creation (`SUB_Create_Contact`) and Opportunity Management (`SUB_Update_Opportunity`) from the main entry flow).
- **Inter-workflow Communication**: Sub-workflows are executed using the native n8n "Execute Workflow" node, accepting and returning predictable JSON payloads.

---

## 2. Stateless Execution & Single Source of Truth
We avoid creating custom local databases for state tracking to keep the infrastructure clean and reduce cost.
- **CRM as the Database**: GoHighLevel (GHL) acts as the absolute single source of truth for contact details, pipeline stages, booking schedules, and interaction history.
- **Stateless n8n Workflows**: Every execution of an n8n workflow is stateless. It queries GHL in real-time to fetch the contact's current active tags or opportunity stage rather than relying on cached n8n memory.

---

## 3. Idempotency & Re-entry Safety
An idempotent workflow guarantees that running the exact same webhook payload multiple times will produce the same outcome without creating duplicate records or sending double text messages.
- **Lookup-Before-Write**: Before creating a contact or opportunity, the system must search GHL for existing matching records (using phone numbers or emails) and perform an update rather than creating a duplicate.
- **Execution Locks**: Check for active workflow execution states to prevent concurrent, racing executions for the same telephone number.

---

## 4. Loose Coupling via REST APIs
Workflows are connected to external services via standardized API interfaces.
- **Decoupled Architecture**: Changes to GHL's internal setup or OpenAI's underlying model versions must not affect the structural integrity of the other. The middle layer (n8n) normalizes input data into uniform formats.
- **Standardized Interfaces**: All internal data communication is mapped through clean JSON structures, decoupling our logic from external vendors.

---

## 5. Graceful Degradation
Our system must prioritize customer communication continuity over complete workflow execution.
- If a secondary service (such as Google Sheets logging or internal Slack notifications) fails, the core customer communication flow (SMS booking) must still complete.
- Failure of non-critical steps must be caught and bypassed, after sending a silent alert to `ERR_Global_Handler`.