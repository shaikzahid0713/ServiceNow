# F-081: Cross-Engagement Issue Deduplicator

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If an Auditor attempts to create an Issue for John Doe's "Training Control," abort if an identical open Issue exists from a separate audit engagement.

## Technical Details
* **Tables Involved:** `sn_grc_issue`
* **Developer Challenge:** Querying existing issues globally based on the Control/Entity reference fields before insert.

## Acceptance Criteria
* **Tester:** Lead Auditor (`sn_audit.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Lead Auditor (`sn_audit.manager`) or System is executing the workflow, IF AN AUDITOR ATTEMPTS TO CREATE AN ISSUE FOR JOHN DOE'S "TRAINING CONTROL, THEN verify that " abort if an identical open Issue exists from a separate audit engagement.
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
