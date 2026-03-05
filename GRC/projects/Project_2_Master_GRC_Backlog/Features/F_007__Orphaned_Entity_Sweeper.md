# F-007: Orphaned Entity Sweeper

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Detect Entities that have no related Controls, Risks, or Engagements for >365 days and auto-archive them to save database space.

## Technical Details
* **Tables Involved:** `sn_grc_profile` and all related M2M tables.
* **Developer Challenge:** Using GlideAggregate to efficiently identify zero-relationship records across millions of rows.

## Acceptance Criteria
* **Tester:** GRC Administrator (`sn_grc.admin`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the GRC Administrator (`sn_grc.admin`) is logged in, WHEN testing the scenario, THEN verify that Detect Entities that have no related Controls, Risks, or Engagements for >365 days and auto-archive them to save database space.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_grc_profile` and all related M2M tables.] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["GRCAdministrator"])
    T0[sn_grc_profile and all related M2M tables.]
    Actor -->|Executes Action| T0
```
