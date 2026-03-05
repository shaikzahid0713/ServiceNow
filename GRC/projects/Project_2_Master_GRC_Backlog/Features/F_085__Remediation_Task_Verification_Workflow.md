# F-085: Remediation Task Verification Workflow

## Detailed Input and Output Explanation
**Input / Trigger Condition:** When a manager closes a Remediation Task, it does not close the Issue. It routes to the Auditor for "Verification". If rejected, it re-opens the task.

## Technical Details
* **Tables Involved:** `sn_grc_remediation_task`, `sn_grc_issue`
* **Developer Challenge:** Altering the OOB state flow to insert a QA verification step.

## Acceptance Criteria
* **Tester:** Lead Auditor (`sn_audit.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Lead Auditor (`sn_audit.manager`) or System is executing the workflow, WHEN A MANAGER CLOSES A REMEDIATION TASK, THEN verify that it does not close the Issue. It routes to the Auditor for "Verification". If rejected, it re-opens the task.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_grc_remediation_task`, `sn_grc_issue`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sn_grc_remediation_task]
    Actor -->|Executes Action| T0
    T1[sn_grc_issue]
    T0 -.->|Updates/Triggers| T1
```
