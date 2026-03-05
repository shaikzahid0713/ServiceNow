# F-037: Cross-Border Data Policy Conflict Detector

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If an employee Entity is tagged "EU" and is assigned a Control linking to "US Data Storage", abort the Control creation and log an Issue.

## Technical Details
* **Tables Involved:** `sn_compliance_control`, `sn_grc_issue`
* **Developer Challenge:** Using a Business Rule to intercept Item Generation and divert to Issue generation.

## Acceptance Criteria
* **Tester:** Compliance Manager (`sn_compliance.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Compliance Manager (`sn_compliance.manager`) or System is executing the workflow, IF AN EMPLOYEE ENTITY IS TAGGED "EU" AND IS ASSIGNED A CONTROL LINKING TO "US DATA STORAGE", THEN verify that abort the Control creation and log an Issue.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_compliance_control`, `sn_grc_issue`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[sn_compliance_control]
    Actor -->|Executes Action| T0
    T1[sn_grc_issue]
    T0 -.->|Updates/Triggers| T1
```
