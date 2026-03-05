# F-084  Finding Severity Matrix Auto Assigner

🔗 **Related Story:** [STRY001084](../Stories/STRY001084.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Calculate Issue severity automatically: `Severity = (Impact of Control) x (Count of related failures)`. Hide the Severity field from manual auditor input.

## Technical Details
* **Tables Involved:** `sn_grc_issue`
* **Developer Challenge:** Data Policy lock down combined with Before Insert/Update calculation scripts.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sn_grc_issue]
    Actor -->|Executes Action| T0
```
