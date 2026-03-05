# F-090: Engagement Scope Creep Detector

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If >10 Entities are added to the Engagement Scope *after* the "Fieldwork" state has started, require Lead Auditor approval via a generated Approval record.

## Technical Details
* **Tables Involved:** `sn_audit_m2m_engagement_profile`
* **Developer Challenge:** Detecting scope additions based on the parent Engagement's state.

## Acceptance Criteria
* **Tester:** Lead Auditor (`sn_audit.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Lead Auditor (`sn_audit.manager`) or System is executing the workflow, IF >10 ENTITIES ARE ADDED TO THE ENGAGEMENT SCOPE *AFTER* THE "FIELDWORK" STATE HAS STARTED, THEN verify that require Lead Auditor approval via a generated Approval record.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_audit_m2m_engagement_profile`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sn_audit_m2m_engagement_profile]
    Actor -->|Executes Action| T0
```
