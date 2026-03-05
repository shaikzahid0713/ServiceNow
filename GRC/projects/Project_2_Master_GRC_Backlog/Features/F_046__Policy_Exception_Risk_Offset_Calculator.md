# F-046  Policy Exception Risk Offset Calculator

🔗 **Related Story:** [STRY001046](../Stories/STRY001046/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** When an exception is granted, automatically increase the related Risk's inherent score by 10%.

## Technical Details
* **Tables Involved:** `sn_compliance_policy_exception`, `sn_risk_risk`
* **Developer Challenge:** Cross-module automation ensuring the Risk Engine recalculates properly.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[sn_compliance_policy_exception]
    Actor -->|Executes Action| T0
    T1[sn_risk_risk]
    T0 -.->|Updates/Triggers| T1
```
