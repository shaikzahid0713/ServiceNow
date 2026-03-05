# F-094  Out of Office Audit Task Re router

🔗 **Related Story:** [STRY001094](../Stories/STRY001094.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If an Auditor is marked OOO, their open Control Tests are automatically distributed round-robin to other auditors on the engagement.

## Technical Details
* **Tables Involved:** `sn_audit_task`, `sn_audit_engagement`
* **Developer Challenge:** Writing a round-robin assignment algorithm using arrays of available users.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sn_audit_task]
    Actor -->|Executes Action| T0
    T1[sn_audit_engagement]
    T0 -.->|Updates/Triggers| T1
```
