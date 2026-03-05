# F-077: Audit Task Prerequisite Enforcer

## Detailed Input and Output Explanation
**Input / Trigger Condition:** A "Control Test" Audit Task cannot be started until the "Walkthrough" Audit Task for the same control is marked "Closed Complete."

## Technical Details
* **Tables Involved:** `sn_audit_task`
* **Developer Challenge:** Building dependency logic between tasks similar to ITBM Project Tasks.

## Acceptance Criteria
* **Tester:** Lead Auditor (`sn_audit.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Lead Auditor (`sn_audit.manager`) is logged in, WHEN testing the scenario, THEN verify that A "Control Test" Audit Task cannot be started until the "Walkthrough" Audit Task for the same control is marked "Closed Complete."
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
