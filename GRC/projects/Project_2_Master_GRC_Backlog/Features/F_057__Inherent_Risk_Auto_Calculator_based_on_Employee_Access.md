# F-057  Inherent Risk Auto Calculator based on Employee Access

🔗 **Related Story:** [STRY001057](../Stories/STRY001057.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Calculate Inherent Risk based on AD groups. If an employee has "Domain Admin", their Inherent Risk is statically locked to "Critical".

## Technical Details
* **Tables Involved:** `sys_user_grmember`, `sn_risk_risk`
* **Developer Challenge:** Mapping core platform ITSM access levels directly into ARA factor inputs.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sys_user_grmember]
    Actor -->|Executes Action| T0
    T1[sn_risk_risk]
    T0 -.->|Updates/Triggers| T1
```
