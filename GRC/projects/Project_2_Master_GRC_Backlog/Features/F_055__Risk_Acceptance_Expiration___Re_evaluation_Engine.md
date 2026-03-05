# F-055  Risk Acceptance Expiration   Re evaluation Engine

🔗 **Related Story:** [STRY001055](../Stories/STRY001055/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Risk Acceptances expire after 1 year. 30 days prior, force a new Risk Assessment. If the score increased, the system denies the ability to accept the risk again.

## Technical Details
* **Tables Involved:** `sn_risk_risk_response`, `sn_risk_advanced_risk_assessment`
* **Developer Challenge:** Complex state machine logic crossing multiple tables.


### 🚨 Advanced Module Requirements (Advanced Risk / ARA)
To fulfill this feature, you MUST strictly utilize the Advanced Risk Assessment (ARA) engine:
1. **Risk Assessment Methodologies (RAMs):** Ensure your solution relies on RAM calculations rather than the legacy Qualitative score.
2. **Risk Factors:** If configuring new metrics, build them as Manual or Automated Risk Factors attached to the RAM.
3. **Risk Events:** Any historical data referenced must utilize the `sn_risk_advanced_risk_event` table.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_risk_response]
    Actor -->|Executes Action| T0
    T1[sn_risk_advanced_risk_assessment]
    T0 -.->|Updates/Triggers| T1
```
