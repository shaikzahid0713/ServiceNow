# F-003: Temporary Leave (FMLA) Entity Suspension State

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Instead of retiring entities when users go on temporary leave, introduce a "Suspended" state. Pause all SLA timers for their assigned GRC tasks.

## Technical Details
* **Tables Involved:** `sn_grc_profile`, `task_sla`
* **Developer Challenge:** ServiceNow OOB does not have a 'Suspended' state for entities. You must add the state and intercept all background engine scripts that check for active profiles.

## Acceptance Criteria
* **Tester:** GRC Administrator (`sn_grc.admin`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the GRC Administrator (`sn_grc.admin`) is logged in, WHEN testing the scenario, THEN verify that Instead of retiring entities when users go on temporary leave, introduce a "Suspended" state. Pause all SLA timers for their assigned GRC tasks.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_grc_profile`, `task_sla`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["GRCAdministrator"])
    T0[sn_grc_profile]
    Actor -->|Executes Action| T0
    T1[task_sla]
    T0 -.->|Updates/Triggers| T1
```
