# F-031: Evidence Validity Window Enforcer

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Attached evidence on a Control is only "valid" for 90 days. A Scheduled Job must mark Controls as "Non-Compliant" if the youngest attachment is older than 90 days.

## Technical Details
* **Tables Involved:** `sn_compliance_control`, `sys_attachment`
* **Developer Challenge:** Querying the `sys_attachment` table efficiently without causing memory bloat.

## Acceptance Criteria
* **Tester:** Compliance Manager (`sn_compliance.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Compliance Manager (`sn_compliance.manager`) is logged in, WHEN testing the scenario, THEN verify that Attached evidence on a Control is only "valid" for 90 days. A Scheduled Job must mark Controls as "Non-Compliant" if the youngest attachment is older than 90 days.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_compliance_control`, `sys_attachment`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[sn_compliance_control]
    Actor -->|Executes Action| T0
    T1[sys_attachment]
    T0 -.->|Updates/Triggers| T1
```
