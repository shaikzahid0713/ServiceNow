# F-098: Audit Survey Anonymizer for Sensitive Feedback

## Detailed Input and Output Explanation
**Input / Trigger Condition:** When auditing "HR Practices", surveys sent to employees must anonymize the respondent. The system must track who completed it without linking their answers to their identity.

## Technical Details
* **Tables Involved:** `asmt_assessment_instance`, `asmt_metric_result`
* **Developer Challenge:** Decoupling the user reference from the result records post-submission.

## Acceptance Criteria
* **Tester:** Lead Auditor (`sn_audit.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Lead Auditor (`sn_audit.manager`) or System is executing the workflow, WHEN AUDITING "HR PRACTICES", THEN verify that surveys sent to employees must anonymize the respondent. The system must track who completed it without linking their answers to their identity.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`asmt_assessment_instance`, `asmt_metric_result`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[asmt_assessment_instance]
    Actor -->|Executes Action| T0
    T1[asmt_metric_result]
    T0 -.->|Updates/Triggers| T1
```
