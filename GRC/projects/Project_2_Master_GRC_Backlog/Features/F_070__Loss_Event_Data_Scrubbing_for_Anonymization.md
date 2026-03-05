# F-070  Loss Event Data Scrubbing for Anonymization

🔗 **Related Story:** [STRY001070](../Stories/STRY001070.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** When an employee leaves, their name must be scrubbed from all past Risk Events (replaced with "Redacted") for privacy, but the financial loss data must remain.

## Technical Details
* **Tables Involved:** `sn_risk_advanced_risk_event`
* **Developer Challenge:** Writing a Business Rule on `sys_user` deletion/deactivation that updates historical GRC records.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_advanced_risk_event]
    Actor -->|Executes Action| T0
```
