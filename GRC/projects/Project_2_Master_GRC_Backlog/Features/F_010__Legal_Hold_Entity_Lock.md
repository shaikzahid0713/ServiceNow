# F-010: Legal Hold Entity Lock

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If an employee is under "Legal Hold", their Entity cannot be retired, deleted, or modified, even if their `sys_user` record is deactivated.

## Technical Details
* **Tables Involved:** `sn_grc_profile`
* **Developer Challenge:** Overriding the OOB Item Generation background jobs that forcibly retire entities when filters no longer match.

## Acceptance Criteria
* **Tester:** GRC Administrator (`sn_grc.admin`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the GRC Administrator (`sn_grc.admin`) or System is executing the workflow, IF AN EMPLOYEE IS UNDER "LEGAL HOLD", THEN verify that their Entity cannot be retired, deleted, or modified, even if their `sys_user` record is deactivated.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_grc_profile`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["GRCAdministrator"])
    T0[sn_grc_profile]
    Actor -->|Executes Action| T0
```
