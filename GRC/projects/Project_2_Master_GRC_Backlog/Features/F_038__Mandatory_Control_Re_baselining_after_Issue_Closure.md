# F-038: Mandatory Control Re-baselining after Issue Closure

## Detailed Input and Output Explanation
**Input / Trigger Condition:** When an Issue against a Control is closed, force the Control into the "Attest" state immediately, bypassing the normal frequency schedule.

## Technical Details
* **Tables Involved:** `sn_grc_issue`, `sn_compliance_control`
* **Developer Challenge:** Triggering state flows programmatically using the OOB GRC API.

## Acceptance Criteria
* **Tester:** Compliance Manager (`sn_compliance.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Compliance Manager (`sn_compliance.manager`) or System is executing the workflow, WHEN AN ISSUE AGAINST A CONTROL IS CLOSED, THEN verify that force the Control into the "Attest" state immediately, bypassing the normal frequency schedule.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_grc_issue`, `sn_compliance_control`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[sn_grc_issue]
    Actor -->|Executes Action| T0
    T1[sn_compliance_control]
    T0 -.->|Updates/Triggers| T1
```
