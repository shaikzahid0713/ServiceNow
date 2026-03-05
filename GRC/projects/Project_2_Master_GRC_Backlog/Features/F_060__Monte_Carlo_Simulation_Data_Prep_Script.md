# F-060  Monte Carlo Simulation Data Prep Script

🔗 **Related Story:** [STRY001060](../Stories/STRY001060.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Export the last 5 years of Employee Risk Events into a specific JSON format payload, storing it in a custom table for external Monte Carlo simulation tools to pull.

## Technical Details
* **Tables Involved:** `sn_risk_advanced_risk_event`
* **Developer Challenge:** Constructing complex JSON payloads systematically via a Scheduled Job.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_advanced_risk_event]
    Actor -->|Executes Action| T0
```
