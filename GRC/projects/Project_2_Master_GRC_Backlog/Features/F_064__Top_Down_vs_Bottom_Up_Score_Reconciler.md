# F-064  Top Down vs Bottom Up Score Reconciler

🔗 **Related Story:** [STRY001064](../Stories/STRY001064/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If a Department's Top-Down assessment is "Low" but the Bottom-Up aggregation of its employees is "High", generate an Issue for "Risk Misalignment."

## Technical Details
* **Tables Involved:** `sn_risk_risk`, `sn_grc_issue`
* **Developer Challenge:** Comparing aggregate scores against manual assessment scores post-calculation.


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
    T1[sn_grc_issue]
    T0 -.->|Updates/Triggers| T1
```
