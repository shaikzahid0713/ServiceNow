# F-036: Auto-Draft Controls on Policy Revision

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If an active Policy is checked out and a new major version is published, all existing compliant Controls must revert to "Draft" state to be re-attested under the new rules.

## Technical Details
* **Tables Involved:** `sn_compliance_policy`, `sn_compliance_control`
* **Developer Challenge:** Tracking versioning events and cascading state changes to thousands of records safely.

## Acceptance Criteria
* **Tester:** Compliance Manager (`sn_compliance.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Compliance Manager (`sn_compliance.manager`) or System is executing the workflow, IF AN ACTIVE POLICY IS CHECKED OUT AND A NEW MAJOR VERSION IS PUBLISHED, THEN verify that all existing compliant Controls must revert to "Draft" state to be re-attested under the new rules.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_compliance_policy`, `sn_compliance_control`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[sn_compliance_policy]
    Actor -->|Executes Action| T0
    T1[sn_compliance_control]
    T0 -.->|Updates/Triggers| T1
```
