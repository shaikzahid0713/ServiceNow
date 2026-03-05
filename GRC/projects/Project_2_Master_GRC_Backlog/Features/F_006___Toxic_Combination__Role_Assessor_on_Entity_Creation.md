# F-006: "Toxic Combination" Role Assessor on Entity Creation

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If an employee Entity is created, evaluate their ServiceNow roles. If they hold both `user_admin` and `grc_admin`, flag the Entity with a "Segregation of Duties (SoD) Violation" custom field.

## Technical Details
* **Tables Involved:** `sn_grc_profile`, `sys_user_has_role`
* **Developer Challenge:** Efficiently querying user roles without heavily taxing the platform during mass Item Generation.

## Acceptance Criteria
* **Tester:** GRC Administrator (`sn_grc.admin`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the GRC Administrator (`sn_grc.admin`) or System is executing the workflow, IF AN EMPLOYEE ENTITY IS CREATED, THEN verify that evaluate their ServiceNow roles. If they hold both `user_admin` and `grc_admin`, flag the Entity with a "Segregation of Duties (SoD) Violation" custom field.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_grc_profile`, `sys_user_has_role`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["GRCAdministrator"])
    T0[sn_grc_profile]
    Actor -->|Executes Action| T0
    T1[sys_user_has_role]
    T0 -.->|Updates/Triggers| T1
```
