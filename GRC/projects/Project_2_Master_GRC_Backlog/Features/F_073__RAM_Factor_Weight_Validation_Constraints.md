# F-073  RAM Factor Weight Validation Constraints

🔗 **Related Story:** [STRY001073](../Stories/STRY001073/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Ensure that when admins configure a RAM, the sum of all Factor Weights equals exactly 100%. Abort save if not.

## Technical Details
* **Tables Involved:** `sn_risk_advanced_factor`
* **Developer Challenge:** Cross-record validation Business Rules on configuration tables.


### 🚨 Advanced Module Requirements (Advanced Risk / ARA)
To fulfill this feature, you MUST strictly utilize the Advanced Risk Assessment (ARA) engine:
1. **Risk Assessment Methodologies (RAMs):** Ensure your solution relies on RAM calculations rather than the legacy Qualitative score.
2. **Risk Factors:** If configuring new metrics, build them as Manual or Automated Risk Factors attached to the RAM.
3. **Risk Events:** Any historical data referenced must utilize the `sn_risk_advanced_risk_event` table.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_advanced_factor]
    Actor -->|Executes Action| T0
```
