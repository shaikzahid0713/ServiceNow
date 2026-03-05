# F-051  Contagion Risk Score Multiplier

🔗 **Related Story:** [STRY001051](../Stories/STRY001051.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If 3 or more employees in the same department have a "High" risk for "Phishing", automatically apply a 1.5x "Contagion Multiplier" to the overall Department Entity risk score.

## Technical Details
* **Tables Involved:** `sn_risk_risk`, `sn_risk_advanced_risk_assessment`
* **Developer Challenge:** Building custom RAM script includes to look at sibling Entities during calculation.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_risk]
    Actor -->|Executes Action| T0
    T1[sn_risk_advanced_risk_assessment]
    T0 -.->|Updates/Triggers| T1
```
