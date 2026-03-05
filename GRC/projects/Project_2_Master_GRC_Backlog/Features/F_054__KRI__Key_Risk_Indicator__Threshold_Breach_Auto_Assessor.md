# F-054  KRI  Key Risk Indicator  Threshold Breach Auto Assessor

🔗 **Related Story:** [STRY001054](../Stories/STRY001054.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** When a KRI passes its "Red" threshold, automatically spawn a new Advanced Risk Assessment for the Entity, bypassing the usual quarterly schedule.

## Technical Details
* **Tables Involved:** `sn_risk_indicator`, `sn_risk_advanced_risk_assessment`
* **Developer Challenge:** Linking the Indicator Engine to the ARA instantiation API.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_indicator]
    Actor -->|Executes Action| T0
    T1[sn_risk_advanced_risk_assessment]
    T0 -.->|Updates/Triggers| T1
```
