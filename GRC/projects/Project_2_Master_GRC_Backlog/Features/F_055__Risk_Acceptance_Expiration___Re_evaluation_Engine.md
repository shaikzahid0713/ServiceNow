# F-055  Risk Acceptance Expiration   Re evaluation Engine

🔗 **Related Story:** [STRY001055](../Stories/STRY001055.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Risk Acceptances expire after 1 year. 30 days prior, force a new Risk Assessment. If the score increased, the system denies the ability to accept the risk again.

## Technical Details
* **Tables Involved:** `sn_risk_risk_response`, `sn_risk_advanced_risk_assessment`
* **Developer Challenge:** Complex state machine logic crossing multiple tables.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_risk_response]
    Actor -->|Executes Action| T0
    T1[sn_risk_advanced_risk_assessment]
    T0 -.->|Updates/Triggers| T1
```
