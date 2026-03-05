# F-052  Phishing Risk Event Aggregator

🔗 **Related Story:** [STRY001052](../Stories/STRY001052.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Instead of logging 100 Risk Events for a massive phishing campaign, group all events occurring within 1 hour into a single "Parent" Risk Event, linking all impacted employees.

## Technical Details
* **Tables Involved:** `sn_risk_advanced_risk_event`
* **Developer Challenge:** Flow Designer correlation logic using date/time bounding.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_advanced_risk_event]
    Actor -->|Executes Action| T0
```
