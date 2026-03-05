# F-018: Ghost Entity Prevention

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If a `sys_user` record is hard-deleted (which is bad practice, but happens), the related Entity must be immediately retired with the work note "Source record hard-deleted."

## Technical Details
* **Tables Involved:** `sys_user`, `sn_grc_profile`
* **Developer Challenge:** Setting up a cascade-delete restriction and converting it into a soft-retire workflow for GRC.

## Acceptance Criteria
* **Tester:** GRC Administrator (`sn_grc.admin`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the GRC Administrator (`sn_grc.admin`) or System is executing the workflow, IF A `SYS_USER` RECORD IS HARD-DELETED (WHICH IS BAD PRACTICE, THEN verify that but happens), the related Entity must be immediately retired with the work note "Source record hard-deleted."
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sys_user`, `sn_grc_profile`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["GRCAdministrator"])
    T0[sys_user]
    Actor -->|Executes Action| T0
    T1[sn_grc_profile]
    T0 -.->|Updates/Triggers| T1
```
