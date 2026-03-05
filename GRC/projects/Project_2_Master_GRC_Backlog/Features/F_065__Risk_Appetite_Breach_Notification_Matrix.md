# F-065  Risk Appetite Breach Notification Matrix

🔗 **Related Story:** [STRY001065](../Stories/STRY001065/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Send distinct notifications: Managers get emails for "Moderate" breaches, Directors get SMS (via Integration Hub or Email-to-SMS) for "High", Board gets a dashboard flag for "Critical."

## Technical Details
* **Tables Involved:** `sn_risk_risk`
* **Developer Challenge:** Advanced event firing and audience segmentation.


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
