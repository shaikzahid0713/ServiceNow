# F-070: Loss Event Data Scrubbing for Anonymization

## Detailed Input and Output Explanation
**Input / Trigger Condition:** When an employee leaves, their name must be scrubbed from all past Risk Events (replaced with "Redacted") for privacy, but the financial loss data must remain.

## Technical Details
* **Tables Involved:** `sn_risk_advanced_risk_event`
* **Developer Challenge:** Writing a Business Rule on `sys_user` deletion/deactivation that updates historical GRC records.

## Acceptance Criteria
* **Tester:** Risk Manager (`sn_risk.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Risk Manager (`sn_risk.manager`) or System is executing the workflow, WHEN AN EMPLOYEE LEAVES, THEN verify that their name must be scrubbed from all past Risk Events (replaced with "Redacted") for privacy, but the financial loss data must remain.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_risk_advanced_risk_event`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_advanced_risk_event]
    Actor -->|Executes Action| T0
```
