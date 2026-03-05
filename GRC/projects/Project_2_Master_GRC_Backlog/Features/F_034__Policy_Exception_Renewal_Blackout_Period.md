# F-034: Policy Exception Renewal Blackout Period

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If an employee's Policy Exception expires, they cannot request a new exception for the exact same Control for 30 days.

## Technical Details
* **Tables Involved:** `sn_compliance_policy_exception`
* **Developer Challenge:** Validating historical exception records during the creation of a new one.

## Acceptance Criteria
* **Tester:** Compliance Manager (`sn_compliance.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Compliance Manager (`sn_compliance.manager`) or System is executing the workflow, IF AN EMPLOYEE'S POLICY EXCEPTION EXPIRES, THEN verify that they cannot request a new exception for the exact same Control for 30 days.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_compliance_policy_exception`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[sn_compliance_policy_exception]
    Actor -->|Executes Action| T0
```
