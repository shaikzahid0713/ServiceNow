# F-057  Inherent Risk Auto Calculator based on Employee Access

🔗 **Related Story:** [STRY001057](../Stories/STRY001057/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Calculate Inherent Risk based on AD groups. If an employee has "Domain Admin", their Inherent Risk is statically locked to "Critical".

## Technical Details
* **Tables Involved:** `sys_user_grmember`, `sn_risk_risk`
* **Developer Challenge:** Mapping core platform ITSM access levels directly into ARA factor inputs.


### 🚨 Advanced Module Requirements (Advanced Risk / ARA)
To fulfill this feature, you MUST strictly utilize the Advanced Risk Assessment (ARA) engine:
1. **Risk Assessment Methodologies (RAMs):** Ensure your solution relies on RAM calculations rather than the legacy Qualitative score.
2. **Risk Factors:** If configuring new metrics, build them as Manual or Automated Risk Factors attached to the RAM.
3. **Risk Events:** Any historical data referenced must utilize the `sn_risk_advanced_risk_event` table.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sys_user_grmember]
    Actor -->|Executes Action| T0
    T1[sn_risk_risk]
    T0 -.->|Updates/Triggers| T1
```
