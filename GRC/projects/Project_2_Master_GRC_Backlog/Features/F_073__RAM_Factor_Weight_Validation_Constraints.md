# F-073  RAM Factor Weight Validation Constraints

🔗 **Related Story:** [STRY001073](../Stories/STRY001073.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Ensure that when admins configure a RAM, the sum of all Factor Weights equals exactly 100%. Abort save if not.

## Technical Details
* **Tables Involved:** `sn_risk_advanced_factor`
* **Developer Challenge:** Cross-record validation Business Rules on configuration tables.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_advanced_factor]
    Actor -->|Executes Action| T0
```
