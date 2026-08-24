- **Phase 1: Entry Trigger**: The entry node (e.g., Webhook Trigger, Error Trigger) that initiates the execution [11, 13].
- **Phase 2: Config Initialization**: An "Execute Workflow" node that calls `WF_Config` and returns the global client configuration [12].
- **Phase 3: Core Logic & Routing**: The rest of the workflow where decision nodes and API integrations execute, using only dynamic variables inherited from Phase 2 [11, 14].

---

## 2. Decoupled Sub-Workflow (`SUB_`) Rules
Sub-workflows (e.g., `SUB_Create_Contact`) are utility services and must not rely on the caller's global context. They must follow a strict "Explicit Inputs/Explicit Outputs" contract:

1. **Explicit Input Parameterization**:
   - Sub-workflows must receive their parameters (e.g., `phoneNumber`, `contactName`) explicitly from the parent caller [12].
   - No sub-workflow is allowed to query `WF_Config` independently unless it is a standalone function.

2. **Unified Output Schema**:
   - Every sub-workflow must return a clean, standardized JSON object (e.g., returning only `{ "contactId": "12345" }`) using a "Respond to Webhook" or "Set" node as its final step, preventing complex nested arrays from entering the parent stream [11, 12].

---

## 3. Workflow Settings & Error Boundaries
To ensure that production failures are always caught:
- Every main workflow's **Settings** panel (gear icon on the top right) must have its **Error Workflow** field set to pointing to `ERR_Global_Handler` (which we will configure in Sprint 10).