# F-001  Cascading Ownership Transfer on Entity Retirement

🔗 **Related Story:** [STRY001001](../Stories/STRY001001/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** When an Employee Entity is retired, identify if they are listed as the `owned_by` on any active Controls, Risks, or Issues. Auto-reassign these to their manager.

## Technical Details
* **Tables Involved:** `sn_grc_profile`, `sn_compliance_control`, `sn_risk_risk`, `sn_grc_issue`, `sys_user`
* **Developer Challenge:** Prevent infinite loops if the manager is also retired. What if the user has no manager? Fall back to a default GRC Admin group.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["GRCAdministrator"])
    T0[sn_grc_profile]
    Actor -->|Executes Action| T0
    T1[sn_compliance_control]
    T0 -.->|Updates/Triggers| T1
    T2[sn_risk_risk]
    T1 -.->|Updates/Triggers| T2
    T3[sn_grc_issue]
    T2 -.->|Updates/Triggers| T3
    T4[sys_user]
    T3 -.->|Updates/Triggers| T4
```
