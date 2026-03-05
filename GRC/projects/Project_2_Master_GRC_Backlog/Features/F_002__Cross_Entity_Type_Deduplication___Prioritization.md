# F-002: Cross-Entity Type Deduplication & Prioritization

## Detailed Input and Output Explanation
**Input / Trigger Condition:** An employee might fall under "All Employees" and "IT Admins" Entity Types. Ensure they only get one generic IT Control, but retain specialized ones.

## Technical Details
* **Tables Involved:** `sn_grc_m2m_profile_profile_type`, `sn_grc_profile`
* **Developer Challenge:** Building a hierarchy/weighting system for Entity Types to decide which type "wins" during control generation.

## Acceptance Criteria
* **Tester:** GRC Administrator (`sn_grc.admin`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the GRC Administrator (`sn_grc.admin`) is logged in, WHEN testing the scenario, THEN verify that An employee might fall under "All Employees" and "IT Admins" Entity Types. Ensure they only get one generic IT Control, but retain specialized ones.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_grc_m2m_profile_profile_type`, `sn_grc_profile`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["GRCAdministrator"])
    T0[sn_grc_m2m_profile_profile_type]
    Actor -->|Executes Action| T0
    T1[sn_grc_profile]
    T0 -.->|Updates/Triggers| T1
```
