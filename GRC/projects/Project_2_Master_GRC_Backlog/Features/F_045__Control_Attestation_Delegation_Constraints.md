# F-045: Control Attestation Delegation Constraints

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Prevent managers from delegating Attestations "downward" to their direct reports. Delegation is only allowed laterally or upward.

## Technical Details
* **Tables Involved:** `sys_user_delegate` (intercepted for GRC tasks)
* **Developer Challenge:** Writing a glide query to validate the managerial hierarchy tree on insert.

## Acceptance Criteria
* **Tester:** Compliance Manager (`sn_compliance.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Compliance Manager (`sn_compliance.manager`) is logged in, WHEN testing the scenario, THEN verify that Prevent managers from delegating Attestations "downward" to their direct reports. Delegation is only allowed laterally or upward.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sys_user_delegate` (intercepted for GRC tasks)] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[sys_user_delegate (intercepted for GRC tasks)]
    Actor -->|Executes Action| T0
```
