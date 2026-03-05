# F-088: Issue Aging Escalation to Board

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Issues open for >180 days automatically trigger a PDF generation of the issue details and email it to the "Board of Directors" group.

## Technical Details
* **Tables Involved:** `sn_grc_issue`
* **Developer Challenge:** Utilizing the Document Template API or PDF generator from a Scheduled Job.

## Acceptance Criteria
* **Tester:** Lead Auditor (`sn_audit.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Lead Auditor (`sn_audit.manager`) is logged in, WHEN testing the scenario, THEN verify that Issues open for >180 days automatically trigger a PDF generation of the issue details and email it to the "Board of Directors" group.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_grc_issue`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sn_grc_issue]
    Actor -->|Executes Action| T0
```
