# F-068: Dynamic Risk Assessment Frequency

## Detailed Input and Output Explanation
**Input / Trigger Condition:** "Critical" risks are assessed monthly. "Low" risks are assessed annually. Auto-schedule the next assessment date upon completion of the current one based on the score.

## Technical Details
* **Tables Involved:** `sn_risk_advanced_risk_assessment`
* **Developer Challenge:** Manipulating Scheduled Entity Assessment configurations dynamically.

## Acceptance Criteria
* **Tester:** Risk Manager (`sn_risk.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Risk Manager (`sn_risk.manager`) is logged in, WHEN testing the scenario, THEN verify that "Critical" risks are assessed monthly. "Low" risks are assessed annually. Auto-schedule the next assessment date upon completion of the current one based on the score.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_risk_advanced_risk_assessment`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_advanced_risk_assessment]
    Actor -->|Executes Action| T0
```
