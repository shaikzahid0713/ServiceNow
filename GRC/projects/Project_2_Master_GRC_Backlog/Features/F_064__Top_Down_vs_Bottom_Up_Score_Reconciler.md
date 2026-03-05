# F-064  Top Down vs Bottom Up Score Reconciler

🔗 **Related Story:** [STRY001064](../Stories/STRY001064.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If a Department's Top-Down assessment is "Low" but the Bottom-Up aggregation of its employees is "High", generate an Issue for "Risk Misalignment."

## Technical Details
* **Tables Involved:** `sn_risk_risk`, `sn_grc_issue`
* **Developer Challenge:** Comparing aggregate scores against manual assessment scores post-calculation.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_risk]
    Actor -->|Executes Action| T0
    T1[sn_grc_issue]
    T0 -.->|Updates/Triggers| T1
```
