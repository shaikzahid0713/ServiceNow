# F-074  Emerging Risk Horizon Scanner

🔗 **Related Story:** [STRY001074](../Stories/STRY001074.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** "Emerging" risks do not impact current scores. Build a scheduled job that automatically converts "Emerging" risks to "Active" on their horizon date.

## Technical Details
* **Tables Involved:** `sn_risk_risk`
* **Developer Challenge:** Extending the OOB state machine to support an "Emerging" state and automated transition.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_risk]
    Actor -->|Executes Action| T0
```
