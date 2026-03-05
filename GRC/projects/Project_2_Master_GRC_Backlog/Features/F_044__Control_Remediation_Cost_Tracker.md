# F-044: Control Remediation Cost Tracker

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Add a "Remediation Cost" field to Controls. Roll up the total cost of all non-compliant controls to the parent Policy.

## Technical Details
* **Tables Involved:** `sn_compliance_control`, `sn_compliance_policy`
* **Developer Challenge:** Currency field rollups and exchange rate handling in Business Rules.

## Acceptance Criteria
* **Tester:** Compliance Manager (`sn_compliance.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Compliance Manager (`sn_compliance.manager`) is logged in, WHEN testing the scenario, THEN verify that Add a "Remediation Cost" field to Controls. Roll up the total cost of all non-compliant controls to the parent Policy.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_compliance_control`, `sn_compliance_policy`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[sn_compliance_control]
    Actor -->|Executes Action| T0
    T1[sn_compliance_policy]
    T0 -.->|Updates/Triggers| T1
```
