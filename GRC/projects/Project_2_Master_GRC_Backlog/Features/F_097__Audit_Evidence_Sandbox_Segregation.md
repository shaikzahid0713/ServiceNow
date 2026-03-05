# F-097  Audit Evidence Sandbox Segregation

🔗 **Related Story:** [STRY001097](../Stories/STRY001097.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Evidence uploaded to Audit Tasks must be restricted via ACL so only the assigned Auditor and Lead Auditor can view the attachments.

## Technical Details
* **Tables Involved:** `sys_attachment`
* **Developer Challenge:** Writing complex `sys_attachment` read ACLs based on parent record assignments.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sys_attachment]
    Actor -->|Executes Action| T0
```
