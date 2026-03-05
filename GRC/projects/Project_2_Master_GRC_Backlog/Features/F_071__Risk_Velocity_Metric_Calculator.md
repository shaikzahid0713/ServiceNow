# F-071  Risk Velocity Metric Calculator

🔗 **Related Story:** [STRY001071](../Stories/STRY001071/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Calculate the "Velocity" of a risk (How fast an incident occurs after identification) based on the time diff between Risk creation and the first Risk Event.

## Technical Details
* **Tables Involved:** `sn_risk_risk`, `sn_risk_advanced_risk_event`
* **Developer Challenge:** Date/Time math and storing results in custom fields safely.


### 🚨 Advanced Module Requirements (Advanced Risk / ARA)
To fulfill this feature, you MUST strictly utilize the Advanced Risk Assessment (ARA) engine:
1. **Risk Assessment Methodologies (RAMs):** Ensure your solution relies on RAM calculations rather than the legacy Qualitative score.
2. **Risk Factors:** If configuring new metrics, build them as Manual or Automated Risk Factors attached to the RAM.
3. **Risk Events:** Any historical data referenced must utilize the `sn_risk_advanced_risk_event` table.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_risk]
    Actor -->|Executes Action| T0
    T1[sn_risk_advanced_risk_event]
    T0 -.->|Updates/Triggers| T1
```
