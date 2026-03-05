# F-052: Phishing Risk Event Aggregator

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Instead of logging 100 Risk Events for a massive phishing campaign, group all events occurring within 1 hour into a single "Parent" Risk Event, linking all impacted employees.

## Technical Details
* **Tables Involved:** `sn_risk_advanced_risk_event`
* **Developer Challenge:** Flow Designer correlation logic using date/time bounding.

## Acceptance Criteria
* **Tester:** Risk Manager (`sn_risk.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Risk Manager (`sn_risk.manager`) is logged in, WHEN testing the scenario, THEN verify that Instead of logging 100 Risk Events for a massive phishing campaign, group all events occurring within 1 hour into a single "Parent" Risk Event, linking all impacted employees.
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
