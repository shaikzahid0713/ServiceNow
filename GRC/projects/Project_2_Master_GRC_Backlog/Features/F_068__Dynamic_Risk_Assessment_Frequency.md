# F-068  Dynamic Risk Assessment Frequency

🔗 **Related Story:** [STRY001068](../Stories/STRY001068/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** "Critical" risks are assessed monthly. "Low" risks are assessed annually. Auto-schedule the next assessment date upon completion of the current one based on the score.

## Technical Details
* **Tables Involved:** `sn_risk_advanced_risk_assessment`
* **Developer Challenge:** Manipulating Scheduled Entity Assessment configurations dynamically.


### 🚨 Advanced Module Requirements (Advanced Risk / ARA)
To fulfill this feature, you MUST strictly utilize the Advanced Risk Assessment (ARA) engine:
1. **Risk Assessment Methodologies (RAMs):** Ensure your solution relies on RAM calculations rather than the legacy Qualitative score.
2. **Risk Factors:** If configuring new metrics, build them as Manual or Automated Risk Factors attached to the RAM.
3. **Risk Events:** Any historical data referenced must utilize the `sn_risk_advanced_risk_event` table.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_advanced_risk_assessment]
    Actor -->|Executes Action| T0
```
