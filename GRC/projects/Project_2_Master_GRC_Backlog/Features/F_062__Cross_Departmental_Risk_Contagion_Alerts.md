# F-062  Cross Departmental Risk Contagion Alerts

🔗 **Related Story:** [STRY001062](../Stories/STRY001062/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If IT Risk goes Critical, send a warning to HR Risk Owners, as system outages affect payroll.

## Technical Details
* **Tables Involved:** `sn_risk_risk`
* **Developer Challenge:** Graph mapping business service relationships and traversing them via script.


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
