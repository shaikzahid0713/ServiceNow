# F-027: Attestation Fatigue Preventer

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If an employee receives more than 5 control attestations in a week, bundle them into a single custom task, suspending the individual attestations until the bundle is complete.

## Technical Details
* **Tables Involved:** `asmt_assessment_instance`, `sn_compliance_control`
* **Developer Challenge:** Intercepting the baseline Assessment engine before it sends the emails.

## Acceptance Criteria
* **Tester:** Compliance Manager (`sn_compliance.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Compliance Manager (`sn_compliance.manager`) or System is executing the workflow, IF AN EMPLOYEE RECEIVES MORE THAN 5 CONTROL ATTESTATIONS IN A WEEK, THEN verify that bundle them into a single custom task, suspending the individual attestations until the bundle is complete.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`asmt_assessment_instance`, `sn_compliance_control`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[asmt_assessment_instance]
    Actor -->|Executes Action| T0
    T1[sn_compliance_control]
    T0 -.->|Updates/Triggers| T1
```
