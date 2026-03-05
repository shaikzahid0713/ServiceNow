# F-066: Vendor-Induced Employee Risk Tagging

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If an employee's primary hardware is from a Vendor with a "High" Vendor Risk rating, increase the employee's hardware risk score.

## Technical Details
* **Tables Involved:** `alm_hardware`, `vdr_risk_assessment`, `sn_risk_risk`
* **Developer Challenge:** Cross-referencing VRM (Vendor Risk), ITSM (Asset), and IRM.

## Acceptance Criteria
* **Tester:** Risk Manager (`sn_risk.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Risk Manager (`sn_risk.manager`) or System is executing the workflow, IF AN EMPLOYEE'S PRIMARY HARDWARE IS FROM A VENDOR WITH A "HIGH" VENDOR RISK RATING, THEN verify that increase the employee's hardware risk score.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`alm_hardware`, `vdr_risk_assessment`, `sn_risk_risk`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[alm_hardware]
    Actor -->|Executes Action| T0
    T1[vdr_risk_assessment]
    T0 -.->|Updates/Triggers| T1
    T2[sn_risk_risk]
    T1 -.->|Updates/Triggers| T2
```
