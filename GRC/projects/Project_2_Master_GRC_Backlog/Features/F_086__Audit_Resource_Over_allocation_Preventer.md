# F-086  Audit Resource Over allocation Preventer

🔗 **Related Story:** [STRY001086](../Stories/STRY001086.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If an auditor is booked for 40 hours on Engagement A, abort the resource plan if Engagement B tries to book them for 20 hours in the same week.

## Technical Details
* **Tables Involved:** `resource_plan`, `sn_audit_engagement`
* **Developer Challenge:** Hooking into the SPM Resource Management APIs.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[resource_plan]
    Actor -->|Executes Action| T0
    T1[sn_audit_engagement]
    T0 -.->|Updates/Triggers| T1
```
