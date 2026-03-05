# F-025: Self-Service Entity Profiling

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Allow employees to fill out a Catalog Item that dynamically updates their Entity's criticality based on their self-reported access to sensitive systems.

## Technical Details
* **Tables Involved:** `sc_req_item`, `sn_grc_profile`
* **Developer Challenge:** Parsing variable payloads in a Flow to update the GRC Profile securely.

## Acceptance Criteria
* **Tester:** GRC Administrator (`sn_grc.admin`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the GRC Administrator (`sn_grc.admin`) is logged in, WHEN testing the scenario, THEN verify that Allow employees to fill out a Catalog Item that dynamically updates their Entity's criticality based on their self-reported access to sensitive systems.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sc_req_item`, `sn_grc_profile`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["GRCAdministrator"])
    T0[sc_req_item]
    Actor -->|Executes Action| T0
    T1[sn_grc_profile]
    T0 -.->|Updates/Triggers| T1
```
