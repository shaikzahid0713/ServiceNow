# F-021: Entity Metadata Enrichment from HR Profile

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Sync custom fields (e.g., "Clearance Level") from the `sn_hr_core_profile` to the `sn_grc_profile` for reporting, keeping them in sync daily.

## Technical Details
* **Tables Involved:** `sn_grc_profile`, `sn_hr_core_profile`
* **Developer Challenge:** Cross-scope data access between HRSD and GRC.

## Acceptance Criteria
* **Tester:** GRC Administrator (`sn_grc.admin`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the GRC Administrator (`sn_grc.admin`) is logged in, WHEN testing the scenario, THEN verify that Sync custom fields (e.g., "Clearance Level") from the `sn_hr_core_profile` to the `sn_grc_profile` for reporting, keeping them in sync daily.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_grc_profile`, `sn_hr_core_profile`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["GRCAdministrator"])
    T0[sn_grc_profile]
    Actor -->|Executes Action| T0
    T1[sn_hr_core_profile]
    T0 -.->|Updates/Triggers| T1
```
