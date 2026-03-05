# F-042: Policy Acknowledgment Escalation to Manager

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If an employee does not acknowledge a new Policy within 14 days, auto-assign the acknowledgment task to their manager.

## Technical Details
* **Tables Involved:** `sn_compliance_policy_acknowledgement`
* **Developer Challenge:** Reassigning assessment tasks requires modifying the underlying `asmt_assessment_instance`.

## Acceptance Criteria
* **Tester:** Compliance Manager (`sn_compliance.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Compliance Manager (`sn_compliance.manager`) or System is executing the workflow, IF AN EMPLOYEE DOES NOT ACKNOWLEDGE A NEW POLICY WITHIN 14 DAYS, THEN verify that auto-assign the acknowledgment task to their manager.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_compliance_policy_acknowledgement`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[sn_compliance_policy_acknowledgement]
    Actor -->|Executes Action| T0
```
