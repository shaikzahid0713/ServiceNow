# F-032: Peer-Reviewed Attestation Routing

## Detailed Input and Output Explanation
**Input / Trigger Condition:** For "High Risk" controls, the attestation cannot be reviewed by a central compliance team; it must be peer-reviewed by another employee in the same department.

## Technical Details
* **Tables Involved:** `sn_compliance_control`, `sys_user`
* **Developer Challenge:** Building dynamic assignment rules based on the Entity's department peers.

## Acceptance Criteria
* **Tester:** Compliance Manager (`sn_compliance.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Compliance Manager (`sn_compliance.manager`) is logged in, WHEN testing the scenario, THEN verify that For "High Risk" controls, the attestation cannot be reviewed by a central compliance team; it must be peer-reviewed by another employee in the same department.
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
