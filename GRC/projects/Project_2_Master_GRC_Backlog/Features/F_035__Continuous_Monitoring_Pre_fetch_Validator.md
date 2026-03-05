# F-035  Continuous Monitoring Pre fetch Validator

🔗 **Related Story:** [STRY001035](../Stories/STRY001035/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Before a scheduled Indicator runs against an employee control, check if the employee's `sys_user` account is locked. If locked, skip the indicator execution to prevent false positives.

## Technical Details
* **Tables Involved:** `sn_comp_indicator`, `sys_user`
* **Developer Challenge:** Modifying the OOB Indicator Engine execution script.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[sn_comp_indicator]
    Actor -->|Executes Action| T0
    T1[sys_user]
    T0 -.->|Updates/Triggers| T1
```
