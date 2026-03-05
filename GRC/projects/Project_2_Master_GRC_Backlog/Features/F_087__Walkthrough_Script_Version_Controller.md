# F-087  Walkthrough Script Version Controller

🔗 **Related Story:** [STRY001087](../Stories/STRY001087.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Attach a standard "Walkthrough Questionnaire" to a task. If the template is updated mid-audit, do not update existing in-flight tasks.

## Technical Details
* **Tables Involved:** `sn_audit_task`
* **Developer Challenge:** Deep copying data instead of using reference fields to prevent dynamic updates.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sn_audit_task]
    Actor -->|Executes Action| T0
```
