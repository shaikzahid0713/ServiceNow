# F-054  KRI  Key Risk Indicator  Threshold Breach Auto Assessor

🔗 **Related Story:** [STRY001054](../Stories/STRY001054/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** When a KRI passes its "Red" threshold, automatically spawn a new Advanced Risk Assessment for the Entity, bypassing the usual quarterly schedule.

## Technical Details
* **Tables Involved:** `sn_risk_indicator`, `sn_risk_advanced_risk_assessment`
* **Developer Challenge:** Linking the Indicator Engine to the ARA instantiation API.


### 🚨 Advanced Module Requirements (Advanced Risk / ARA)
To fulfill this feature, you MUST strictly utilize the Advanced Risk Assessment (ARA) engine:
1. **Risk Assessment Methodologies (RAMs):** Ensure your solution relies on RAM calculations rather than the legacy Qualitative score.
2. **Risk Factors:** If configuring new metrics, build them as Manual or Automated Risk Factors attached to the RAM.
3. **Risk Events:** Any historical data referenced must utilize the `sn_risk_advanced_risk_event` table.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_indicator]
    Actor -->|Executes Action| T0
    T1[sn_risk_advanced_risk_assessment]
    T0 -.->|Updates/Triggers| T1
```
