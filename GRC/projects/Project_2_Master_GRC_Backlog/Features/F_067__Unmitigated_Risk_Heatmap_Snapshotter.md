# F-067  Unmitigated Risk Heatmap Snapshotter

🔗 **Related Story:** [STRY001067](../Stories/STRY001067/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Take a snapshot of the Risk Heatmap data at 11:59 PM on the last day of the quarter and store it for historical trend reporting.

## Technical Details
* **Tables Involved:** `sn_risk_risk`
* **Developer Challenge:** Custom snapshot tables and data preservation scripts.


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
