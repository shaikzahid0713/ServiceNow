# F-077  Audit Task Prerequisite Enforcer

🔗 **Related Story:** [STRY001077](../Stories/STRY001077.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** A "Control Test" Audit Task cannot be started until the "Walkthrough" Audit Task for the same control is marked "Closed Complete."

## Technical Details
* **Tables Involved:** `sn_audit_task`
* **Developer Challenge:** Building dependency logic between tasks similar to ITBM Project Tasks.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sn_audit_task]
    Actor -->|Executes Action| T0
```
