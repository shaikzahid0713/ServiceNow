# F-056  Residual Risk   Tolerance Hard Stop

🔗 **Related Story:** [STRY001056](../Stories/STRY001056/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If an assessment results in a Residual Risk score higher than the defined Corporate Tolerance, block the "Accept" response option via Client Script.

## Technical Details
* **Tables Involved:** `sn_risk_risk`
* **Developer Challenge:** Client-side validation reading server-side RAM configuration limits via GlideAjax.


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
