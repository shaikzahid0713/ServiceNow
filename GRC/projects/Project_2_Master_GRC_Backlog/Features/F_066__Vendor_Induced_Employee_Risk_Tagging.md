# F-066  Vendor Induced Employee Risk Tagging

🔗 **Related Story:** [STRY001066](../Stories/STRY001066/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If an employee's primary hardware is from a Vendor with a "High" Vendor Risk rating, increase the employee's hardware risk score.

## Technical Details
* **Tables Involved:** `alm_hardware`, `vdr_risk_assessment`, `sn_risk_risk`
* **Developer Challenge:** Cross-referencing VRM (Vendor Risk), ITSM (Asset), and IRM.


### 🚨 Advanced Module Requirements (Advanced Risk / ARA)
To fulfill this feature, you MUST strictly utilize the Advanced Risk Assessment (ARA) engine:
1. **Risk Assessment Methodologies (RAMs):** Ensure your solution relies on RAM calculations rather than the legacy Qualitative score.
2. **Risk Factors:** If configuring new metrics, build them as Manual or Automated Risk Factors attached to the RAM.
3. **Risk Events:** Any historical data referenced must utilize the `sn_risk_advanced_risk_event` table.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[alm_hardware]
    Actor -->|Executes Action| T0
    T1[vdr_risk_assessment]
    T0 -.->|Updates/Triggers| T1
    T2[sn_risk_risk]
    T1 -.->|Updates/Triggers| T2
```
