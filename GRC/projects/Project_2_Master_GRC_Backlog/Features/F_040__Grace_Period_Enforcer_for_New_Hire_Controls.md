# F-040: Grace Period Enforcer for New Hire Controls

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Controls generated for employees with a start date < 30 days ago are marked "Exempt - Grace Period" automatically.

## Technical Details
* **Tables Involved:** `sn_compliance_control`, `sys_user`
* **Developer Challenge:** Syncing HR start dates with the GRC item generation engine.

## Acceptance Criteria
* **Tester:** Compliance Manager (`sn_compliance.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Compliance Manager (`sn_compliance.manager`) is logged in, WHEN testing the scenario, THEN verify that Controls generated for employees with a start date < 30 days ago are marked "Exempt - Grace Period" automatically.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_compliance_control`, `sys_user`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[sn_compliance_control]
    Actor -->|Executes Action| T0
    T1[sys_user]
    T0 -.->|Updates/Triggers| T1
```
