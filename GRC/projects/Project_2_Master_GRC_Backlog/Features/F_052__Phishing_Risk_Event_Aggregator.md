# F-052  Phishing Risk Event Aggregator

🔗 **Related Story:** [STRY001052](../Stories/STRY001052/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Instead of logging 100 Risk Events for a massive phishing campaign, group all events occurring within 1 hour into a single "Parent" Risk Event, linking all impacted employees.

## Technical Details
* **Tables Involved:** `sn_risk_advanced_risk_event`
* **Developer Challenge:** Flow Designer correlation logic using date/time bounding.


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
