# F-071  Risk Velocity Metric Calculator

🔗 **Related Story:** [STRY001071](../Stories/STRY001071.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Calculate the "Velocity" of a risk (How fast an incident occurs after identification) based on the time diff between Risk creation and the first Risk Event.

## Technical Details
* **Tables Involved:** `sn_risk_risk`, `sn_risk_advanced_risk_event`
* **Developer Challenge:** Date/Time math and storing results in custom fields safely.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_risk]
    Actor -->|Executes Action| T0
    T1[sn_risk_advanced_risk_event]
    T0 -.->|Updates/Triggers| T1
```
