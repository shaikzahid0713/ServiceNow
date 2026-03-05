# F-005: Contractor Entity Expiration Engine

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Contractors have contract end dates. Their Entities must auto-retire at 11:59 PM on that date, and pre-emptively close open attestations as "Incomplete."

## Technical Details
* **Tables Involved:** `sn_grc_profile`, `asmt_assessment_instance`
* **Developer Challenge:** Handling timezone conversions between the user's contract date and the system scheduled job execution.

## Acceptance Criteria
* **Tester:** GRC Administrator (`sn_grc.admin`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the GRC Administrator (`sn_grc.admin`) is logged in, WHEN testing the scenario, THEN verify that Contractors have contract end dates. Their Entities must auto-retire at 11:59 PM on that date, and pre-emptively close open attestations as "Incomplete."
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_grc_profile`, `asmt_assessment_instance`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["GRCAdministrator"])
    T0[sn_grc_profile]
    Actor -->|Executes Action| T0
    T1[asmt_assessment_instance]
    T0 -.->|Updates/Triggers| T1
```
