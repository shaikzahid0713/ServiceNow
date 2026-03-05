# F-099  Control Test Effectiveness Trend Analyzer

🔗 **Related Story:** [STRY001099](../Stories/STRY001099.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** A scheduled job that analyzes all passed/failed Control Tests over 3 years and creates a predictive metric: "Likelihood of Failure for Next Audit."

## Technical Details
* **Tables Involved:** `sn_audit_task`
* **Developer Challenge:** Time-series data analysis using GlideScript.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sn_audit_task]
    Actor -->|Executes Action| T0
```
