# F-065  Risk Appetite Breach Notification Matrix

🔗 **Related Story:** [STRY001065](../Stories/STRY001065.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Send distinct notifications: Managers get emails for "Moderate" breaches, Directors get SMS (via Integration Hub or Email-to-SMS) for "High", Board gets a dashboard flag for "Critical."

## Technical Details
* **Tables Involved:** `sn_risk_risk`
* **Developer Challenge:** Advanced event firing and audience segmentation.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_risk]
    Actor -->|Executes Action| T0
```
