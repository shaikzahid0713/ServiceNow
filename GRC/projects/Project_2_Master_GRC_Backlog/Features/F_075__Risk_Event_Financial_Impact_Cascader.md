# F-075  Risk Event Financial Impact Cascader

🔗 **Related Story:** [STRY001075](../Stories/STRY001075/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** A $10,000 risk event logged against an Employee Entity should propagate $10,000 up to the Department Entity, and $10,000 to the Enterprise Entity.

## Technical Details
* **Tables Involved:** `sn_risk_advanced_risk_event`, `sn_grc_profile`
* **Developer Challenge:** Recursive querying of the Entity hierarchy.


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
    T1[sn_grc_profile]
    T0 -.->|Updates/Triggers| T1
```
