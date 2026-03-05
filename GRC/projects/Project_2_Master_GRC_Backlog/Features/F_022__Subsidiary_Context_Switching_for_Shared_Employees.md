# F-022: Subsidiary Context Switching for Shared Employees

## Detailed Input and Output Explanation
**Input / Trigger Condition:** For employees working across two company codes, duplicate their Entities but append the company code to the name.

## Technical Details
* **Tables Involved:** `sn_grc_profile`
* **Developer Challenge:** Overriding the OOB 1:1 rule for `applies_to` records to allow 1-to-Many mappings.

## Acceptance Criteria
* **Tester:** GRC Administrator (`sn_grc.admin`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the GRC Administrator (`sn_grc.admin`) is logged in, WHEN testing the scenario, THEN verify that For employees working across two company codes, duplicate their Entities but append the company code to the name.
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
