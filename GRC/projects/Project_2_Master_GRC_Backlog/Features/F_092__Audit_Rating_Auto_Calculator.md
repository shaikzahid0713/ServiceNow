# F-092  Audit Rating Auto Calculator

🔗 **Related Story:** [STRY001092](../Stories/STRY001092.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** The Engagement Rating is calculated at closure: 0 Critical Issues = "Satisfactory", 1-3 = "Needs Improvement", >3 = "Unsatisfactory".

## Technical Details
* **Tables Involved:** `sn_audit_engagement`
* **Developer Challenge:** Writing the aggregation script that executes upon state change to 'Closed'.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sn_audit_engagement]
    Actor -->|Executes Action| T0
```
