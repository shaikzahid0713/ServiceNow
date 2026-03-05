# F-009: Entity Name Normalization & Formatting Rule

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Standardize Entity names to "LastName, FirstName - [Department]" to differentiate them from raw user records in reports.

## Technical Details
* **Tables Involved:** `sn_grc_profile`
* **Developer Challenge:** Keeping the Entity name in sync dynamically if the user changes departments or gets married/changes names.

## Acceptance Criteria
* **Tester:** GRC Administrator (`sn_grc.admin`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the GRC Administrator (`sn_grc.admin`) is logged in, WHEN testing the scenario, THEN verify that Standardize Entity names to "LastName, FirstName - [Department]" to differentiate them from raw user records in reports.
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
