# F-085  Remediation Task Verification Workflow

🔗 **Related Story:** [STRY001085](../Stories/STRY001085.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** When a manager closes a Remediation Task, it does not close the Issue. It routes to the Auditor for "Verification". If rejected, it re-opens the task.

## Technical Details
* **Tables Involved:** `sn_grc_remediation_task`, `sn_grc_issue`
* **Developer Challenge:** Altering the OOB state flow to insert a QA verification step.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sn_grc_remediation_task]
    Actor -->|Executes Action| T0
    T1[sn_grc_issue]
    T0 -.->|Updates/Triggers| T1
```
