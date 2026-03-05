# F-020  Location Based Entity Regulatory Mapping

🔗 **Related Story:** [STRY001020](../Stories/STRY001020/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If an employee moves to the EU (Location change), automatically attach their Entity to the "GDPR Employees" Entity Type.

## Technical Details
* **Tables Involved:** `sys_user`, `sn_grc_profile`, `sn_grc_m2m_profile_profile_type`
* **Developer Challenge:** Triggering Entity Type evaluations dynamically based on user location changes.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["GRCAdministrator"])
    T0[sys_user]
    Actor -->|Executes Action| T0
    T1[sn_grc_profile]
    T0 -.->|Updates/Triggers| T1
    T2[sn_grc_m2m_profile_profile_type]
    T1 -.->|Updates/Triggers| T2
```
