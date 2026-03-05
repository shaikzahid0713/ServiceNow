# F-084: Finding Severity Matrix Auto-Assigner

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Calculate Issue severity automatically: `Severity = (Impact of Control) x (Count of related failures)`. Hide the Severity field from manual auditor input.

## Technical Details
* **Tables Involved:** `sn_grc_issue`
* **Developer Challenge:** Data Policy lock down combined with Before Insert/Update calculation scripts.

## Acceptance Criteria
* **Tester:** Lead Auditor (`sn_audit.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Lead Auditor (`sn_audit.manager`) is logged in, WHEN testing the scenario, THEN verify that Calculate Issue severity automatically: `Severity = (Impact of Control) x (Count of related failures)`. Hide the Severity field from manual auditor input.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_grc_issue`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sn_grc_issue]
    Actor -->|Executes Action| T0
```
