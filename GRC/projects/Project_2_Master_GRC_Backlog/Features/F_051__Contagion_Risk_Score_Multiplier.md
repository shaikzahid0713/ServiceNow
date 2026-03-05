# F-051  Contagion Risk Score Multiplier

🔗 **Related Story:** [STRY001051](../Stories/STRY001051/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If 3 or more employees in the same department have a "High" risk for "Phishing", automatically apply a 1.5x "Contagion Multiplier" to the overall Department Entity risk score.

## Technical Details
* **Tables Involved:** `sn_risk_risk`, `sn_risk_advanced_risk_assessment`
* **Developer Challenge:** Building custom RAM script includes to look at sibling Entities during calculation.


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
    T1[sn_risk_advanced_risk_assessment]
    T0 -.->|Updates/Triggers| T1
```
