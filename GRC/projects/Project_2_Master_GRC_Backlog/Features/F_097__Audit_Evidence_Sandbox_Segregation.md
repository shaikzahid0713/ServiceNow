# F-097: Audit Evidence Sandbox Segregation

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Evidence uploaded to Audit Tasks must be restricted via ACL so only the assigned Auditor and Lead Auditor can view the attachments.

## Technical Details
* **Tables Involved:** `sys_attachment`
* **Developer Challenge:** Writing complex `sys_attachment` read ACLs based on parent record assignments.

## Acceptance Criteria
* **Tester:** Lead Auditor (`sn_audit.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Lead Auditor (`sn_audit.manager`) is logged in, WHEN testing the scenario, THEN verify that Evidence uploaded to Audit Tasks must be restricted via ACL so only the assigned Auditor and Lead Auditor can view the attachments.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sys_attachment`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sys_attachment]
    Actor -->|Executes Action| T0
```
