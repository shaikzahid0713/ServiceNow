# F-060  Monte Carlo Simulation Data Prep Script

🔗 **Related Story:** [STRY001060](../Stories/STRY001060/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Export the last 5 years of Employee Risk Events into a specific JSON format payload, storing it in a custom table for external Monte Carlo simulation tools to pull.

## Technical Details
* **Tables Involved:** `sn_risk_advanced_risk_event`
* **Developer Challenge:** Constructing complex JSON payloads systematically via a Scheduled Job.


### 🚨 Advanced Module Requirements (Advanced Risk / ARA)
To fulfill this feature, you MUST strictly utilize the Advanced Risk Assessment (ARA) engine:
1. **Risk Assessment Methodologies (RAMs):** Ensure your solution relies on RAM calculations rather than the legacy Qualitative score.
2. **Risk Factors:** If configuring new metrics, build them as Manual or Automated Risk Factors attached to the RAM.
3. **Risk Events:** Any historical data referenced must utilize the `sn_risk_advanced_risk_event` table.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_advanced_risk_event]
    Actor -->|Executes Action| T0
```
