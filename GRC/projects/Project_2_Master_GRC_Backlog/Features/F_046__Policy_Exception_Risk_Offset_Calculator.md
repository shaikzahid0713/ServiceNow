# F-046: Policy Exception Risk Offset Calculator

## Detailed Input and Output Explanation
**Input / Trigger Condition:** When an exception is granted, automatically increase the related Risk's inherent score by 10%.

## Technical Details
* **Tables Involved:** `sn_compliance_policy_exception`, `sn_risk_risk`
* **Developer Challenge:** Cross-module automation ensuring the Risk Engine recalculates properly.

## Acceptance Criteria
* **Tester:** Compliance Manager (`sn_compliance.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Compliance Manager (`sn_compliance.manager`) or System is executing the workflow, WHEN AN EXCEPTION IS GRANTED, THEN verify that automatically increase the related Risk's inherent score by 10%.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_compliance_policy_exception`, `sn_risk_risk`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[sn_compliance_policy_exception]
    Actor -->|Executes Action| T0
    T1[sn_risk_risk]
    T0 -.->|Updates/Triggers| T1
```
