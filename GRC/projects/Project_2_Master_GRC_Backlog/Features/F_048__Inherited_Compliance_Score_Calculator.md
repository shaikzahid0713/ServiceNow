# F-048: Inherited Compliance Score Calculator

## Detailed Input and Output Explanation
**Input / Trigger Condition:** An Employee's compliance score is a weighted average: 70% their own controls, 30% their department's controls.

## Technical Details
* **Tables Involved:** `sn_grc_profile`
* **Developer Challenge:** Completely overriding the OOB compliance rollup logic with custom calculations.

## Acceptance Criteria
* **Tester:** Compliance Manager (`sn_compliance.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Compliance Manager (`sn_compliance.manager`) is logged in, WHEN testing the scenario, THEN verify that An Employee's compliance score is a weighted average: 70% their own controls, 30% their department's controls.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_grc_profile`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[sn_grc_profile]
    Actor -->|Executes Action| T0
```
