# F-053: RAM Methodology Drift Detector

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If a RAM configuration is modified, identify all existing Risk Assessments evaluated under the old version and flag them with a UI indicator: "Calculated with Deprecated Methodology."

## Technical Details
* **Tables Involved:** `sn_risk_advanced_ram`, `sn_risk_advanced_risk_assessment`
* **Developer Challenge:** Version tracking for methodologies which isn't natively robust in OOB.

## Acceptance Criteria
* **Tester:** Risk Manager (`sn_risk.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Risk Manager (`sn_risk.manager`) or System is executing the workflow, IF A RAM CONFIGURATION IS MODIFIED, THEN verify that identify all existing Risk Assessments evaluated under the old version and flag them with a UI indicator: "Calculated with Deprecated Methodology."
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_risk_advanced_ram`, `sn_risk_advanced_risk_assessment`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_advanced_ram]
    Actor -->|Executes Action| T0
    T1[sn_risk_advanced_risk_assessment]
    T0 -.->|Updates/Triggers| T1
```
