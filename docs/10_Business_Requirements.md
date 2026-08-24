# 10_Business_Requirements.md

# SYSTEM BUSINESS REQUIREMENTS

This document details the functional and non-functional specifications that the AI Missed Call Recovery & Lead Conversion System must fulfill to be considered production-ready.

## 1. Functional Requirements (What the system must do)

### FR-1: Real-time Missed Call Capture
- The system must capture inbound missed-call webhooks in real-time from GoHighLevel (GHL) phone numbers.
- It must capture the customer's phone number, call direction, call duration, timestamp, and client account identifier.

### FR-2: Immediate Auto-Response (Speed-to-Lead)
- The system must dispatch an automated SMS to the caller within 60 seconds of a missed call detection.
- **Exclusion Rule**: If the contact already has a scheduled appointment or is in an active "booked" stage within the pipeline, the auto-response must be bypassed.

### FR-3: AI-Driven Customer Qualification
- The conversational system must interact with the customer via SMS to collect four essential pieces of information:
  1. Customer's Name
  2. Specific Issue/Problem (e.g., Broken Spring, Opener failure)
  3. Service Location/Address
  4. Emergency Level (Urgent vs. Standard Repair)
- The AI must ask only one clear, concise question at a time to prevent customer cognitive fatigue.

### FR-4: Real-time Calendar Scheduling
- The system must query GHL Calendar APIs to check for real-time technician availability.
- It must propose 2 to 3 available appointment timeslots to the customer over SMS.
- If the customer confirms a slot, the system must book it in GHL and instantly dispatch a booking confirmation message.

### FR-5: Automated Follow-Up Engine
- If a customer stops replying during a conversation, the system must follow up after predefined delays (e.g., 1 hour, 4 hours, 24 hours).
- **Auto-Stop Rule**: The follow-up sequence must immediately terminate if the customer responds, books an appointment, or explicitly requests to opt-out.

### FR-6: Post-Service Google Review Loop
- The system must trigger an automated review collection SMS exactly 24 hours after a job is marked "Completed" in the GHL pipeline.
- It must verify the customer's review status so that a secondary reminder is only sent if they have not completed the review.

---

## 2. Non-Functional Requirements (System Quality & Attributes)

### NFR-1: Response Latency
- **Auto-SMS**: Dispatch within **< 60 seconds** of the missed call trigger.
- **AI Turnaround**: OpenAI API parsing and SMS generation must complete within **< 5 seconds** per message.

### NFR-2: Dynamic Configuration (No Hardcoding)
- System logic must remain completely decoupled from client-specific data. All configurations (business hours, address, SMS templates, review links, OpenAI models) must load dynamically from `Client_Config.md` values.

### NFR-3: Graceful Failover & Human Hand-off
- If the AI confidence score drops below 70%, or if the customer specifically requests a human agent (e.g., "let me talk to a person"), the automation must instantly pause, tag the contact as `mc-needs-manual`, and send an alert notification to GHL.

### NFR-4: Data Validation & Deduplication
- Phone numbers must be normalized to standard E.164 before any pipeline actions are taken to prevent duplicate contact creation.