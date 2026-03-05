# F-062  Cross Departmental Risk Contagion Alerts

🔗 **Related Story:** [STRY001062](../Stories/STRY001062.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If IT Risk goes Critical, send a warning to HR Risk Owners, as system outages affect payroll.

## Technical Details
* **Tables Involved:** `sn_risk_risk`
* **Developer Challenge:** Graph mapping business service relationships and traversing them via script.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_risk]
    Actor -->|Executes Action| T0
```
