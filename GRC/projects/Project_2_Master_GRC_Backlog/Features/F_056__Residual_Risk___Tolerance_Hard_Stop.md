# F-056  Residual Risk   Tolerance Hard Stop

🔗 **Related Story:** [STRY001056](../Stories/STRY001056.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If an assessment results in a Residual Risk score higher than the defined Corporate Tolerance, block the "Accept" response option via Client Script.

## Technical Details
* **Tables Involved:** `sn_risk_risk`
* **Developer Challenge:** Client-side validation reading server-side RAM configuration limits via GlideAjax.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_risk]
    Actor -->|Executes Action| T0
```
