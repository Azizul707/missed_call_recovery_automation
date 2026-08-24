# 07_Development_Rules.md

# DEVELOPMENT RULES & DESIGN GUIDELINES

To ensure that the automation system operates reliably under real-world conditions (such as API dropouts, concurrent triggers, or malformed data), we must adhere to these strict Development Rules during implementation.

## 1. Input Validation Standards
No raw webhook payload or external API response should be trusted blindly.
- **Presence Check**: Every trigger must verify that critical fields (e.g., `contactPhone`, `contactId`) are present and not null or empty before routing.
- **Normalization**: Phone numbers must be normalized to standard E.164 format (e.g., `+1XXXYYYZZZZ`) before performing lookups or initiating SMS.
- **Graceful Rejection**: If mandatory parameters are missing, the workflow must log the validation error and terminate immediately, avoiding unnecessary API or AI calls.

---

## 2. Dynamic Configuration Principle
Hardcoding is strictly prohibited.
- **Centralized Variables**: Brand name, working hours, active calendar IDs, SMS copy templates, and OpenAI prompts must reside in a dedicated configuration file (`Client_Config.md` or a config node) and loaded dynamically.
- **Multi-Tenant Friendly**: Custom workflows must query this configuration relative to the specific client ID or environment.

---

## 3. Duplicate Execution & Race Condition Prevention
Missed calls or customer SMS replies can sometimes trigger rapid, near-simultaneous webhook events, leading to double-texting or overwriting active states.
- **Status Checking**: The workflow must inspect the contact's current status (e.g., check for active GHL tags like `mc-sms-sent` or state fields) before running the SMS or AI loop.
- **Concurrency Control**: Avoid concurrent active runs for the exact same contact phone number where execution states overlap.

---

## 4. Error Handling and API Resiliency
External APIs are prone to transient issues (timeouts, 502/503 errors, rate limits).
- **Retry Mechanism**: Critical external requests (such as OpenAI queries or GHL contact creation) must be configured with a retry policy (e.g., 3 retries, exponential backoff).
- **Centralized Failure Logging**: Any critical node failure must trigger a routing path to the centralized `ERR_Global_Handler` rather than crashing the execution.
- **Fail-Safe Recovery**: If the AI engine fails to respond, the system must fall back to a standard, human-approved default text message (e.g., "We are checking our schedule and will text you back shortly") to maintain the customer thread.