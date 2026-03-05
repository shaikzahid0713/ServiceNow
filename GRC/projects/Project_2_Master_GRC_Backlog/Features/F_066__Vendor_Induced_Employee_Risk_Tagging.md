# F-066  Vendor Induced Employee Risk Tagging

🔗 **Related Story:** [STRY001066](../Stories/STRY001066.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If an employee's primary hardware is from a Vendor with a "High" Vendor Risk rating, increase the employee's hardware risk score.

## Technical Details
* **Tables Involved:** `alm_hardware`, `vdr_risk_assessment`, `sn_risk_risk`
* **Developer Challenge:** Cross-referencing VRM (Vendor Risk), ITSM (Asset), and IRM.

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
