# F-031  Evidence Validity Window Enforcer

🔗 **Related Story:** [STRY001031](../Stories/STRY001031/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Attached evidence on a Control is only "valid" for 90 days. A Scheduled Job must mark Controls as "Non-Compliant" if the youngest attachment is older than 90 days.

## Technical Details
* **Tables Involved:** `sn_compliance_control`, `sys_attachment`
* **Developer Challenge:** Querying the `sys_attachment` table efficiently without causing memory bloat.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[sn_compliance_control]
    Actor -->|Executes Action| T0
    T1[sys_attachment]
    T0 -.->|Updates/Triggers| T1
```
