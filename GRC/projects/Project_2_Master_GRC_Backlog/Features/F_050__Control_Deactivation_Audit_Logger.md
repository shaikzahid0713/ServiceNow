# F-050: Control Deactivation Audit Logger

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If a user manually retires a Control without retiring the Entity, force them to input a PIN and log a high-priority security event.

## Technical Details
* **Tables Involved:** `sn_compliance_control`, `sysevent`
* **Developer Challenge:** UI Action custom scripting with GlideDialogWindow and Event Registry.

## Acceptance Criteria
* **Tester:** Compliance Manager (`sn_compliance.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Compliance Manager (`sn_compliance.manager`) or System is executing the workflow, IF A USER MANUALLY RETIRES A CONTROL WITHOUT RETIRING THE ENTITY, THEN verify that force them to input a PIN and log a high-priority security event.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_compliance_control`, `sysevent`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[sn_compliance_control]
    Actor -->|Executes Action| T0
    T1[sysevent]
    T0 -.->|Updates/Triggers| T1
```
