# Orvion — Lean CRM Pipeline & Workflow Rules

**Document Identifier**: ORV-CRM-001  
**Version**: 1.1  
**Status**: Active  
**Operational Target**: Simple CRM Workflow for 2 Appointment Setters & 1 Founder  

---

## 1. Role Purpose & System Scope

This document defines the simplified CRM pipeline structure for Orvion. It is engineered specifically for a 3-person team to track leads clearly without administrative clutter.

> **CRM Philosophy**: Keep it simple. Every lead card must have a clear status, a short note, and a next action date.

---

## 2. Standard Pipeline Stages

The pipeline consists of 7 linear stages:

```
[1. New Lead] ──► [2. Audit Done] ──► [3. Outreach Active] ──► [4. Meeting Booked] ──► [5. Proposal Sent] ──► [6. Closed Won]
                                                                                                    └─► [7. Closed Lost]
```

| Stage | Purpose | Entry Criteria | Exit Criteria |
| :--- | :--- | :--- | :--- |
| **1. New Lead** | Unqualified raw lead. | Added from maps/directories. | Pre-call audit complete. |
| **2. Audit Done** | Pre-call audit complete. | Audit notes filled (`ORV-AUD-001`). | First call attempted. |
| **3. Outreach Active** | Active outbound calls. | Call logged. | Meeting booked OR Lead disqualified. |
| **4. Meeting Booked** | Review call scheduled. | Agreement reached; calendar invite sent. | Discovery call completed. |
| **5. Proposal Sent** | Proposal delivered. | Discovery done; proposal sent. | Deposit paid OR Rejected. |
| **6. Closed Won** | Deal closed. | Advance payment cleared. | Handoff to project build. |
| **7. Closed Lost** | Disqualified or lost lead. | Below budget floor or explicit refusal. | Archived. |

---

## 3. Mandatory CRM Data Fields

Every lead record must have these 9 essential fields updated:

1. **Company Name** (e.g., *Shreeji Engineering Works*)
2. **Decision Maker Name & Title** (e.g., *Rajesh Shah - Owner*)
3. **Phone & WhatsApp Number**
4. **Industry & Location** (e.g., *Industrial Valves - Odhav*)
5. **Lead Status** (Status tag)
6. **Website Condition** (1-line audit summary)
7. **Main Opportunity** (Target site type)
8. **Main Objection** (Primary objection raised)
9. **Next Step Task** (Next action + due date)

---

## 4. Activity Logging Types

Log all prospect interactions using these standard activity types:
* 📞 **Outbound Call**: Dial attempt (Logged as *No Answer*, *Busy*, or *Connected*).
* 🗣️ **DM Conversation**: Call with actual decision maker.
* 💬 **WhatsApp Sent**: Standard WhatsApp template message dispatched.
* 📅 **Meeting Conducted**: Discovery call completed by Founder.
* 📄 **Proposal Sent**: Proposal document delivered.

---

## 5. Follow-Up & Response Guidelines

* **Multiple Call Rule**: Default process is up to 4 call attempts across different days/times before archiving an unanswered lead.
* **WhatsApp Response Target**: Respond to prospect WhatsApp replies during business hours.
* **Proposal Delivery Target**: Founder aims to deliver proposals within 1 business day of completing discovery.
* **No Floating Leads Rule**: EVERY active lead MUST have a scheduled next step date.

---

## 6. Lead Statuses & Lost Reasons

### Standard Lead Statuses
`New`, `Called`, `Interested`, `Meeting Booked`, `Follow-Up`, `Not Interested`, `No Answer`, `Wrong Number`, `Closed Lost`.

### Standardized Lost Reasons
1. 💸 **Budget Below Floor (< ₹20k)**
2. 🚫 **Unreachable Decision Maker**
3. ❌ **No Visible Need / Site New**
4. 🥊 **Lost to Low-Cost Freelancer**
5. ⏳ **Bad Timing / Deferred**
6. ⛔ **Out of Scope Service Demand**

---

## 7. Meeting Outcome Categories

Log discovery call results under one of these 3 categories:
- **Category A: Proposal Requested (Hot Lead)** → Move stage to `Proposal Sent`.
- **Category B: Follow-Up / Nurture (Warm Lead)** → Keep stage in `Outreach Active` with next call date.
- **Category C: Disqualified / Closed Lost (Cold Lead)** → Move to `Closed Lost`.

---

## 8. Starting Metrics & Daily Routine

### Starting Benchmarks (Initial Operating Targets — Subject to Optimization with Company Data)
- **Daily Dial Volume**: Starting operating target to maintain consistent pipeline flow.
- **DM Connections & Bookings**: Starting benchmark to track daily outreach quality.
- **Meeting Show-Up & Win Rates**: Evaluated monthly to refine targets using real company data.

### Daily & Weekly Pipeline Routine
- **End of Day Review**: 10 minutes at shift end to clear tasks and update call statuses.
- **Weekly Pipeline Cleanup**: End-of-week review to clear inactive leads older than 14 days without progress.
