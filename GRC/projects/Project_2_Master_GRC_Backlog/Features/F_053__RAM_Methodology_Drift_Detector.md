# F-053  RAM Methodology Drift Detector

🔗 **Related Story:** [STRY001053](../Stories/STRY001053.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If a RAM configuration is modified, identify all existing Risk Assessments evaluated under the old version and flag them with a UI indicator: "Calculated with Deprecated Methodology."

## Technical Details
* **Tables Involved:** `sn_risk_advanced_ram`, `sn_risk_advanced_risk_assessment`
* **Developer Challenge:** Version tracking for methodologies which isn't natively robust in OOB.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_advanced_ram]
    Actor -->|Executes Action| T0
    T1[sn_risk_advanced_risk_assessment]
    T0 -.->|Updates/Triggers| T1
```
