# F-059  Historical Risk Event Decay Factor

🔗 **Related Story:** [STRY001059](../Stories/STRY001059/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** A Risk Event from 3 years ago should impact today's RAM calculations 75% less than a Risk Event from yesterday.

## Technical Details
* **Tables Involved:** `sn_risk_advanced_risk_event`, `sn_risk_advanced_ram`
* **Developer Challenge:** Implementing custom time-decay calculus in a RAM Scripting Factor.


### 🚨 Advanced Module Requirements (Advanced Risk / ARA)
To fulfill this feature, you MUST strictly utilize the Advanced Risk Assessment (ARA) engine:
1. **Risk Assessment Methodologies (RAMs):** Ensure your solution relies on RAM calculations rather than the legacy Qualitative score.
2. **Risk Factors:** If configuring new metrics, build them as Manual or Automated Risk Factors attached to the RAM.
3. **Risk Events:** Any historical data referenced must utilize the `sn_risk_advanced_risk_event` table.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_advanced_risk_event]
    Actor -->|Executes Action| T0
    T1[sn_risk_advanced_ram]
    T0 -.->|Updates/Triggers| T1
```
