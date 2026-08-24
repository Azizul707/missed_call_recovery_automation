# 06_Naming_Conventions.md

# SYSTEM NAMING CONVENTIONS

To maintain clean architecture, simplify cross-system debugging, and guarantee modularity, all components of the AI Missed Call Recovery & Lead Conversion System must follow these naming standards.

## 1. n8n Workflows
Every workflow must start with a uppercase prefix defining its category, followed by `_` (underscore) and Upper_Snake_Case for the functional name.

| Prefix | Category | Example |
| :--- | :--- | :--- |
| **`WF_`** | Main Process Workflows | `WF_Missed_Call`, `WF_AI_Conversation` |
| **`SUB_`** | Reusable Sub-workflows | `SUB_Create_Contact`, `SUB_Update_Opportunity` |
| **`CFG_`** | Configuration Workflows | `CFG_System` |
| **`ERR_`** | Centralized Error Handlers | `ERR_Global_Handler` |

---

## 2. n8n Node Naming Pattern
Avoid using default node names (e.g., "Webhook", "HTTP Request"). Nodes must be named using the standard pattern:  
`[Service Name]: [Action Description]`

- *Webhook Input*: `Webhook: Inbound Missed Call`
- *GHL API Request*: `GHL: Fetch Contact By Phone`
- *OpenAI Node*: `OpenAI: Generate SMS Reply`
- *Code Execution*: `JS: Format Phone Number`
- *Conditional Branch*: `Switch: Check Business Hours`
- *Internal Variable*: `Set: Client Metadata`

---

## 3. GoHighLevel (GHL) Contact Tags
Tags must use lowercase letters, separated by hyphens. A system-specific prefix `mc-` (Missed Call) will be used to distinguish these tags from other agency workflows inside the same GHL sub-account.

| Tag | Stage / Meaning |
| :--- | :--- |
| `mc-missed-call` | Applied immediately when a call is missed. |
| `mc-sms-sent` | Applied when the initial auto-response is dispatched. |
| `mc-ai-conversing` | Applied during an active AI-guided conversation. |
| `mc-booked` | Applied when an appointment is successfully booked. |
| `mc-lost` | Applied if the contact is marked as inactive or unresponsive. |

---

## 4. GHL Custom Fields (API Keys)
To maintain consistent variable mapping between GHL webhooks and n8n JSON payloads, custom field internal names (API keys) must follow `snake_case`.

- `issue_type` (e.g., Broken Spring, Opener Repair)
- `emergency_level` (e.g., High, Normal)
- `service_address` (e.g., Street, City)
- `preferred_appointment_time` (e.g., Evening, Morning)
- `lead_source_detail` (e.g., Google LSA, Organic)

---

## 5. JavaScript & JSON Variable Naming
Inside all custom JS script blocks and JSON payloads passed between nodes, follow standard `camelCase` for variables.

- `contactId`
- `phoneNumber`
- `customerName`
- `isBusinessHours`
- `retryCount`