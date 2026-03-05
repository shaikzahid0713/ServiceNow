# F-011: Rehire Entity Reactivation & History Stitching

## Detailed Input and Output Explanation
**Input / Trigger Condition:** When a user is rehired (new `sys_user` record but same Employee ID), find their old retired Entity, reactivate it, and remap it to the new `sys_user` to preserve historical audit data.

## Technical Details
* **Tables Involved:** `sn_grc_profile`, `sys_user`
* **Developer Challenge:** Bypassing the OOB restriction that strictly binds an Entity to a specific `sys_id` via the `applies_to` field.

## Acceptance Criteria
* **Tester:** GRC Administrator (`sn_grc.admin`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the GRC Administrator (`sn_grc.admin`) or System is executing the workflow, WHEN A USER IS REHIRED (NEW `SYS_USER` RECORD BUT SAME EMPLOYEE ID), THEN verify that find their old retired Entity, reactivate it, and remap it to the new `sys_user` to preserve historical audit data.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_grc_profile`, `sys_user`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["GRCAdministrator"])
    T0[sn_grc_profile]
    Actor -->|Executes Action| T0
    T1[sys_user]
    T0 -.->|Updates/Triggers| T1
```
