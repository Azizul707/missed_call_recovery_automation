# 02_Project_Blueprint.md

# MASTER TECHNICAL SPECIFICATION (V2.0)

This master document consolidates all business discovery rules, CRM schemas, data designs, and workflow maps. It serves as the single source of truth for the system's architecture.

---

## 1. CRM SCHEMA & PIPELINE DESIGN (GoHighLevel)

To maintain a standardized contact journey, the GHL sub-account must be configured with the following pipelines, stages, fields, and tags.

### A. Sales Pipeline ("Missed Call Recovery Pipeline")
1. `New Lead` (Initial creation from other sources)
2. `Missed Call` (Call missed, webhook received)
3. `SMS Auto-Response Sent` (Initial SMS dispatched)
4. `AI Conversing / Qualifying` (Active conversation in progress)
5. `Lead Qualified` (All 4 pieces of data collected)
6. `Appointment Booked` (Scheduled on GHL Calendar)
7. `Job Completed` (Service done by technician)
8. `Review Requested` (Post-job SMS sent)
9. `Review Completed` (Google Review submitted)
10. `Lost / Inactive` (No response, opt-out, or manual archive)

### B. Contact Tags (Namespace Prefix: `mc-`)
- `mc-missed-call` : Identifies a lead captured via the missed-call trigger.
- `mc-sms-sent` : Applied when the auto-response SMS is successfully sent.
- `mc-ai-conversing` : Applied when AI is controlling the SMS thread.
- `mc-booked` : Applied once GHL confirms calendar booking.
- `mc-needs-manual` : Applied on human takeover trigger.
- `mc-review-requested` : Applied when the Google review SMS is sent.
- `mc-review-completed` : Applied when review feedback is recorded.

### C. Custom Fields Schema (snake_case API Keys)
| Field Name | API Key | Type | Description |
| :--- | :--- | :--- | :--- |
| **Issue Type** | `issue_type` | Text / Dropdown | Type of garage door issue (e.g., Broken Spring) |
| **Emergency Level**| `emergency_level` | Dropdown | Urgent (stuck car) vs. Standard (tune-up) |
| **Service Address** | `service_address` | Text | Customer's physical location |
| **Preferred Time** | `preferred_time` | Text | General time slot (e.g., Today Afternoon, Tomorrow AM) |

---

## 2. SYSTEM BUSINESS RULES & STATE MACHINE 

## 2. SYSTEM BUSINESS RULES & STATE MACHINE 

[Missed Call Trigger]
│
▼
Check active booked status? ──(Yes)──> [Create Urgent Task & Exit]
│ (No)
▼
Apply Tags (`mc-missed-call`, `mc-ai-conversing`) & Dispatch Auto-SMS ──> Wait for Reply
│ (Customer Replies)
▼
Is `mc-ai-conversing` present AND blocking tags absent? ──(No)──> [Exit/Mute]
│ (Yes)
▼
AI / Manual Path extracts variables ──> Update GHL CRM instantly
│
▼
Are all 4 details gathered? (Lead Qualified)
│ (Yes)
▼
Execute `WF_Booking` (Sequential Check)
├── Time is NULL? ──> Fetch Free Slots ──> Send Options SMS
└── Time Provided? ──> Book Appointment ──> Tag `mc-booked` ──> Execute `SUB_Update_Opportunity` (Stage 6) ──> Exit Loop

### A. Kill Switch & Human Intervention
- **Rule**: AI requires the `mc-ai-conversing` tag to reply. If a human agent removes this tag or applies `mc-needs-manual`, the AI is immediately muted for that contact.
Query GHL Calendar ──> Present Slots ──> [Book Appointment] ──> [Stop Follow-up]
code
Code
### A. Auto-Response Exclusion Rules
- **Rule**: If a contact is already in GHL with an appointment status of "booked" or "confirmed" within the next 48 hours, or resides in the `Appointment Booked` pipeline stage, the missed call trigger must terminate immediately.

### B. Follow-Up Timing Rules
- **Follow-up 1**: Send 1 hour after no response from initial auto-SMS.
- **Follow-up 2**: Send 4 hours after no response from Follow-up 1.
- **Follow-up 3**: Send 24 hours after no response from Follow-up 2.
- **Hard Stop Conditions**: Stop all follow-ups immediately if:
  - Customer replies to any message.
  - An appointment is booked on GHL.
  - Tag `mc-needs-manual` is applied.

### C. AI Conversation Boundaries
- **Pricing**: The AI must never quote exact prices. If pressed, it must fall back to: *"Our technician will provide a free, accurate estimate on-site after inspecting the door."*
- **Scope of Service**: Limit services to garage door, spring, opener, and sensor repairs. Decline other requests (e.g., general construction).

---

## 3. n8n WORKFLOW MAP & MODULAR DATA FLOW

Rather than a single monolithic design, the system utilizes a **hub-and-spoke model** with decoupled sub-workflows.
code
Code
┌──────────────────────┐
              │      WF_Config       │ (Central Environment & SMS Copy)
              └──────────┬───────────┘
                         │
                         ▼
┌─────────────────┐ ┌─────────────┐ ┌─────────────────────────┐
│ WF_Missed_Call ├──>│ SUB_Contact ├──>│ WF_AI_Conversation │
└─────────────────┘ └─────────────┘ └───────────┬─────────────┘
│
▼
┌─────────────────┐ ┌─────────────┐ ┌─────────────────────────┐
│ WF_Booking │<──┤ SUB_Opport. │<──┤ ERR_Global_Handler │
└─────────────────┘ └─────────────┘ └─────────────────────────┘

Code
### A. Sub-Workflow Specifications

#### 1. `CFG_System` (Configuration)
- **Role**: Returns a static JSON object containing client metadata, timezone, dynamic prompt parameters, Google Review URLs, and SMS copy templates. All workflows query this node.

#### 2. `SUB_Create_Contact`
- **Inputs**: `phoneNumber`, `firstName`, `lastName` (optional)
- **Action**: Check if phone exists in GHL. Update if exists, create if not.
- **Output**: `contactId` (standardized GHL Contact ID).

#### 3. `SUB_Update_Opportunity`
- **Inputs**: `contactId`, `stageName`
- **Action**: Locate or create opportunity in the "Missed Call Recovery Pipeline", move to `stageName`.

#### 4. `ERR_Global_Handler`
- **Trigger**: Error Trigger (activated when any node fails in production).
- **Action**: Formats error message, sends internal notification (GHL Task/Internal SMS), and logs execution details.