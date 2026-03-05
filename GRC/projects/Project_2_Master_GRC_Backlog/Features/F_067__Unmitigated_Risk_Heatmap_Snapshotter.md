# F-067  Unmitigated Risk Heatmap Snapshotter

🔗 **Related Story:** [STRY001067](../Stories/STRY001067.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Take a snapshot of the Risk Heatmap data at 11:59 PM on the last day of the quarter and store it for historical trend reporting.

## Technical Details
* **Tables Involved:** `sn_risk_risk`
* **Developer Challenge:** Custom snapshot tables and data preservation scripts.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_risk]
    Actor -->|Executes Action| T0
```
