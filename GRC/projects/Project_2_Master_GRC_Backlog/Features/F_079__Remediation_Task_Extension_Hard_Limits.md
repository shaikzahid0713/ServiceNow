# F-079: Remediation Task Extension Hard Limits

## Detailed Input and Output Explanation
**Input / Trigger Condition:** A business owner can request an extension on a Remediation Task only twice. The third request automatically rejects.

## Technical Details
* **Tables Involved:** `sn_grc_remediation_task`
* **Developer Challenge:** Creating a counter field and validation logic upon state/date change requests.

## Acceptance Criteria
* **Tester:** Lead Auditor (`sn_audit.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Lead Auditor (`sn_audit.manager`) is logged in, WHEN testing the scenario, THEN verify that A business owner can request an extension on a Remediation Task only twice. The third request automatically rejects.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_grc_remediation_task`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sn_grc_remediation_task]
    Actor -->|Executes Action| T0
```
