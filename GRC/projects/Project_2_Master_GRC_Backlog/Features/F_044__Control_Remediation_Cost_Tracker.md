# F-044  Control Remediation Cost Tracker

🔗 **Related Story:** [STRY001044](../Stories/STRY001044/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Add a "Remediation Cost" field to Controls. Roll up the total cost of all non-compliant controls to the parent Policy.

## Technical Details
* **Tables Involved:** `sn_compliance_control`, `sn_compliance_policy`
* **Developer Challenge:** Currency field rollups and exchange rate handling in Business Rules.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[sn_compliance_control]
    Actor -->|Executes Action| T0
    T1[sn_compliance_policy]
    T0 -.->|Updates/Triggers| T1
```
