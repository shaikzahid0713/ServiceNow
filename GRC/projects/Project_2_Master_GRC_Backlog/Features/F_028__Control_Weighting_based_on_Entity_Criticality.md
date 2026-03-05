# F-028: Control Weighting based on Entity Criticality

## Detailed Input and Output Explanation
**Input / Trigger Condition:** A non-compliant control on a "High Criticality" VIP entity should penalize the overarching Policy Compliance Score 3x more than a standard employee.

## Technical Details
* **Tables Involved:** `sn_compliance_control`, `sn_compliance_policy`
* **Developer Challenge:** Rewriting the OOB compliance percentage calculator script include.

## Acceptance Criteria
* **Tester:** Compliance Manager (`sn_compliance.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Compliance Manager (`sn_compliance.manager`) is logged in, WHEN testing the scenario, THEN verify that A non-compliant control on a "High Criticality" VIP entity should penalize the overarching Policy Compliance Score 3x more than a standard employee.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_compliance_control`, `sn_compliance_policy`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[sn_compliance_control]
    Actor -->|Executes Action| T0
    T1[sn_compliance_policy]
    T0 -.->|Updates/Triggers| T1
```
