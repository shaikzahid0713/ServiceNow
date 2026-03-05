# F-074  Emerging Risk Horizon Scanner

🔗 **Related Story:** [STRY001074](../Stories/STRY001074/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** "Emerging" risks do not impact current scores. Build a scheduled job that automatically converts "Emerging" risks to "Active" on their horizon date.

## Technical Details
* **Tables Involved:** `sn_risk_risk`
* **Developer Challenge:** Extending the OOB state machine to support an "Emerging" state and automated transition.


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
```
