# F-072  Control Failure to Risk Score Ingester

🔗 **Related Story:** [STRY001072](../Stories/STRY001072.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Map Control compliance percentage directly into a RAM Factor. E.g., 50% compliance = Factor score of 5.

## Technical Details
* **Tables Involved:** `sn_compliance_control`, `sn_risk_advanced_ram`
* **Developer Challenge:** Writing the custom script logic inside the RAM configuration UI.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_compliance_control]
    Actor -->|Executes Action| T0
    T1[sn_risk_advanced_ram]
    T0 -.->|Updates/Triggers| T1
```
