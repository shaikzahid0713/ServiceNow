# F-006   Toxic Combination  Role Assessor on Entity Creation

🔗 **Related Story:** [STRY001006](../Stories/STRY001006/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If an employee Entity is created, evaluate their ServiceNow roles. If they hold both `user_admin` and `grc_admin`, flag the Entity with a "Segregation of Duties (SoD) Violation" custom field.

## Technical Details
* **Tables Involved:** `sn_grc_profile`, `sys_user_has_role`
* **Developer Challenge:** Efficiently querying user roles without heavily taxing the platform during mass Item Generation.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["GRCAdministrator"])
    T0[sn_grc_profile]
    Actor -->|Executes Action| T0
    T1[sys_user_has_role]
    T0 -.->|Updates/Triggers| T1
```
