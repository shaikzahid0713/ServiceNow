# F-063  Risk Ownership Challenge Workflow

🔗 **Related Story:** [STRY001063](../Stories/STRY001063/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Allow an employee to click "Challenge Ownership" on a Risk. Routes to GRC Admin, suspending the risk SLA until resolved.

## Technical Details
* **Tables Involved:** `sn_risk_risk`
* **Developer Challenge:** Adding custom states and SLA pause conditions to the Risk table.


### 🚨 Advanced Module Requirements (Advanced Risk / ARA)
To fulfill this feature, you MUST strictly utilize the Advanced Risk Assessment (ARA) engine:
1. **Risk Assessment Methodologies (RAMs):** Ensure your solution relies on RAM calculations rather than the legacy Qualitative score.
2. **Risk Factors:** If configuring new metrics, build them as Manual or Automated Risk Factors attached to the RAM.
3. **Risk Events:** Any historical data referenced must utilize the `sn_risk_advanced_risk_event` table.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_risk]
    Actor -->|Executes Action| T0
```
