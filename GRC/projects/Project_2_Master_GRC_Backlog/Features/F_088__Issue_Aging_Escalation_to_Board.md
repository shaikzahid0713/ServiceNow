# F-088  Issue Aging Escalation to Board

🔗 **Related Story:** [STRY001088](../Stories/STRY001088.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Issues open for >180 days automatically trigger a PDF generation of the issue details and email it to the "Board of Directors" group.

## Technical Details
* **Tables Involved:** `sn_grc_issue`
* **Developer Challenge:** Utilizing the Document Template API or PDF generator from a Scheduled Job.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sn_grc_issue]
    Actor -->|Executes Action| T0
```
