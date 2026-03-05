# F-017: M2M Relationship Audit Trail (Snapshotting)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** ServiceNow does not track history well on M2M tables. Build a custom log table that captures exactly when an Entity was added or removed from an Entity Type.

## Technical Details
* **Tables Involved:** `sn_grc_m2m_profile_profile_type`
* **Developer Challenge:** Capturing `sys_m2m` deletions before the record is destroyed.

## Acceptance Criteria
* **Tester:** GRC Administrator (`sn_grc.admin`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the GRC Administrator (`sn_grc.admin`) is logged in, WHEN testing the scenario, THEN verify that ServiceNow does not track history well on M2M tables. Build a custom log table that captures exactly when an Entity was added or removed from an Entity Type.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_grc_m2m_profile_profile_type`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["GRCAdministrator"])
    T0[sn_grc_m2m_profile_profile_type]
    Actor -->|Executes Action| T0
```
