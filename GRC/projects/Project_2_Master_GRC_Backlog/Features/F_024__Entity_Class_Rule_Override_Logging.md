# F-024: Entity Class Rule Override Logging

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If an admin manually changes an Entity's Class, differing from what the Entity Class Rule dictates, log an exception.

## Technical Details
* **Tables Involved:** `sn_grc_profile`, `sn_grc_entity_class_rule`
* **Developer Challenge:** Comparing current field value against rule condition payload via script.

## Acceptance Criteria
* **Tester:** GRC Administrator (`sn_grc.admin`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the GRC Administrator (`sn_grc.admin`) or System is executing the workflow, IF AN ADMIN MANUALLY CHANGES AN ENTITY'S CLASS, THEN verify that differing from what the Entity Class Rule dictates, log an exception.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_grc_profile`, `sn_grc_entity_class_rule`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["GRCAdministrator"])
    T0[sn_grc_profile]
    Actor -->|Executes Action| T0
    T1[sn_grc_entity_class_rule]
    T0 -.->|Updates/Triggers| T1
```
