# F-087: Walkthrough Script Version Controller

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Attach a standard "Walkthrough Questionnaire" to a task. If the template is updated mid-audit, do not update existing in-flight tasks.

## Technical Details
* **Tables Involved:** `sn_audit_task`
* **Developer Challenge:** Deep copying data instead of using reference fields to prevent dynamic updates.

## Acceptance Criteria
* **Tester:** Lead Auditor (`sn_audit.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Lead Auditor (`sn_audit.manager`) or System is executing the workflow, ATTACH A STANDARD "WALKTHROUGH QUESTIONNAIRE" TO A TASK. IF THE TEMPLATE IS UPDATED MID-AUDIT, THEN verify that do not update existing in-flight tasks.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_audit_task`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sn_audit_task]
    Actor -->|Executes Action| T0
```
