# F-069: Automated Risk Retirement on Control Deactivation

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If all controls mitigating a specific Risk are retired, flag the Risk as "Unmitigated" and block retirement until a new control is proposed.

## Technical Details
* **Tables Involved:** `sn_risk_m2m_risk_control`
* **Developer Challenge:** Validating M2M relationships before allowing state changes.

## Acceptance Criteria
* **Tester:** Risk Manager (`sn_risk.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Risk Manager (`sn_risk.manager`) or System is executing the workflow, IF ALL CONTROLS MITIGATING A SPECIFIC RISK ARE RETIRED, THEN verify that flag the Risk as "Unmitigated" and block retirement until a new control is proposed.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_risk_m2m_risk_control`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_m2m_risk_control]
    Actor -->|Executes Action| T0
```
