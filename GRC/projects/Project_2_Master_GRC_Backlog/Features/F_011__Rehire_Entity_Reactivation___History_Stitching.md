# F-011  Rehire Entity Reactivation   History Stitching

🔗 **Related Story:** [STRY001011](../Stories/STRY001011/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** When a user is rehired (new `sys_user` record but same Employee ID), find their old retired Entity, reactivate it, and remap it to the new `sys_user` to preserve historical audit data.

## Technical Details
* **Tables Involved:** `sn_grc_profile`, `sys_user`
* **Developer Challenge:** Bypassing the OOB restriction that strictly binds an Entity to a specific `sys_id` via the `applies_to` field.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["GRCAdministrator"])
    T0[sn_grc_profile]
    Actor -->|Executes Action| T0
    T1[sys_user]
    T0 -.->|Updates/Triggers| T1
```
