# F-063  Risk Ownership Challenge Workflow

🔗 **Related Story:** [STRY001063](../Stories/STRY001063.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Allow an employee to click "Challenge Ownership" on a Risk. Routes to GRC Admin, suspending the risk SLA until resolved.

## Technical Details
* **Tables Involved:** `sn_risk_risk`
* **Developer Challenge:** Adding custom states and SLA pause conditions to the Risk table.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_risk]
    Actor -->|Executes Action| T0
```
