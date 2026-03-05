# F-068  Dynamic Risk Assessment Frequency

🔗 **Related Story:** [STRY001068](../Stories/STRY001068.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** "Critical" risks are assessed monthly. "Low" risks are assessed annually. Auto-schedule the next assessment date upon completion of the current one based on the score.

## Technical Details
* **Tables Involved:** `sn_risk_advanced_risk_assessment`
* **Developer Challenge:** Manipulating Scheduled Entity Assessment configurations dynamically.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_advanced_risk_assessment]
    Actor -->|Executes Action| T0
```
