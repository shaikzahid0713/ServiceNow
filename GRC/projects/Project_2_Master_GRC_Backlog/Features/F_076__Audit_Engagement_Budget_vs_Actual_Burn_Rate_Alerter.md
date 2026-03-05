# F-076  Audit Engagement Budget vs Actual Burn Rate Alerter

🔗 **Related Story:** [STRY001076](../Stories/STRY001076.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If the sum of Time Card hours * Auditor Hourly Rate exceeds the Engagement Budget before the Fieldwork phase is 50% complete, send an alert.

## Technical Details
* **Tables Involved:** `time_card`, `sn_audit_engagement`
* **Developer Challenge:** Calculating burn rates dynamically using financial rollups.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[time_card]
    Actor -->|Executes Action| T0
    T1[sn_audit_engagement]
    T0 -.->|Updates/Triggers| T1
```
