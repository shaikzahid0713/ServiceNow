# F-061  Scenario Analysis Branching Logic Enforcer

🔗 **Related Story:** [STRY001061](../Stories/STRY001061/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** In a Risk Scenario analysis, if the user selects "External Threat", dynamically reveal 5 new factors in the assessment UI.

## Technical Details
* **Tables Involved:** `sn_risk_advanced_assessment_instance`
* **Developer Challenge:** Advanced Risk UI is heavily locked down; requires understanding ARA Factor dependencies.


### 🚨 Advanced Module Requirements (Advanced Risk / ARA)
To fulfill this feature, you MUST strictly utilize the Advanced Risk Assessment (ARA) engine:
1. **Risk Assessment Methodologies (RAMs):** Ensure your solution relies on RAM calculations rather than the legacy Qualitative score.
2. **Risk Factors:** If configuring new metrics, build them as Manual or Automated Risk Factors attached to the RAM.
3. **Risk Events:** Any historical data referenced must utilize the `sn_risk_advanced_risk_event` table.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_advanced_assessment_instance]
    Actor -->|Executes Action| T0
```
