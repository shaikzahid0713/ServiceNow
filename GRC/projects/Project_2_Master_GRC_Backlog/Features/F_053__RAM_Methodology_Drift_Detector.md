# F-053  RAM Methodology Drift Detector

🔗 **Related Story:** [STRY001053](../Stories/STRY001053/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If a RAM configuration is modified, identify all existing Risk Assessments evaluated under the old version and flag them with a UI indicator: "Calculated with Deprecated Methodology."

## Technical Details
* **Tables Involved:** `sn_risk_advanced_ram`, `sn_risk_advanced_risk_assessment`
* **Developer Challenge:** Version tracking for methodologies which isn't natively robust in OOB.


### 🚨 Advanced Module Requirements (Advanced Risk / ARA)
To fulfill this feature, you MUST strictly utilize the Advanced Risk Assessment (ARA) engine:
1. **Risk Assessment Methodologies (RAMs):** Ensure your solution relies on RAM calculations rather than the legacy Qualitative score.
2. **Risk Factors:** If configuring new metrics, build them as Manual or Automated Risk Factors attached to the RAM.
3. **Risk Events:** Any historical data referenced must utilize the `sn_risk_advanced_risk_event` table.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_advanced_ram]
    Actor -->|Executes Action| T0
    T1[sn_risk_advanced_risk_assessment]
    T0 -.->|Updates/Triggers| T1
```
