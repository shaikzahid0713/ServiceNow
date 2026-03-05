# F-026: Policy Exception SLA Escalation Matrix

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If a Policy Exception is awaiting approval for >5 days, auto-escalate it to the approver's manager. If >10 days, escalate to the CISO.

## Technical Details
* **Tables Involved:** `sn_compliance_policy_exception`, `sysapproval_approver`
* **Developer Challenge:** Dynamically shifting approval records without breaking the workflow context.

## Acceptance Criteria
* **Tester:** Compliance Manager (`sn_compliance.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Compliance Manager (`sn_compliance.manager`) or System is executing the workflow, IF A POLICY EXCEPTION IS AWAITING APPROVAL FOR >5 DAYS, THEN verify that auto-escalate it to the approver's manager. If >10 days, escalate to the CISO.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_compliance_policy_exception`, `sysapproval_approver`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[sn_compliance_policy_exception]
    Actor -->|Executes Action| T0
    T1[sysapproval_approver]
    T0 -.->|Updates/Triggers| T1
```
