# F-004  VIP Dynamic Risk Baseline Adjustment

🔗 **Related Story:** [STRY001004](../Stories/STRY001004/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If an employee's `sys_user` record becomes a VIP, their related Entity must automatically cascade a "Criticality = High" update, forcing a re-evaluation of all attached Risks.

## Technical Details
* **Tables Involved:** `sys_user`, `sn_grc_profile`, `sn_risk_risk`
* **Developer Challenge:** Triggering an update on a GRC record from a core platform table asynchronously to avoid slowing down user updates.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["GRCAdministrator"])
    T0[sys_user]
    Actor -->|Executes Action| T0
    T1[sn_grc_profile]
    T0 -.->|Updates/Triggers| T1
    T2[sn_risk_risk]
    T1 -.->|Updates/Triggers| T2
```
