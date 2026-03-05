# F-072  Control Failure to Risk Score Ingester

🔗 **Related Story:** [STRY001072](../Stories/STRY001072/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Map Control compliance percentage directly into a RAM Factor. E.g., 50% compliance = Factor score of 5.

## Technical Details
* **Tables Involved:** `sn_compliance_control`, `sn_risk_advanced_ram`
* **Developer Challenge:** Writing the custom script logic inside the RAM configuration UI.


### 🚨 Advanced Module Requirements (Advanced Risk / ARA)
To fulfill this feature, you MUST strictly utilize the Advanced Risk Assessment (ARA) engine:
1. **Risk Assessment Methodologies (RAMs):** Ensure your solution relies on RAM calculations rather than the legacy Qualitative score.
2. **Risk Factors:** If configuring new metrics, build them as Manual or Automated Risk Factors attached to the RAM.
3. **Risk Events:** Any historical data referenced must utilize the `sn_risk_advanced_risk_event` table.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_compliance_control]
    Actor -->|Executes Action| T0
    T1[sn_risk_advanced_ram]
    T0 -.->|Updates/Triggers| T1
```
