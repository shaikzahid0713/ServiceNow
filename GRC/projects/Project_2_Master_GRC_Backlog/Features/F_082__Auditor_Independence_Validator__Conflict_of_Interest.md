# F-082  Auditor Independence Validator  Conflict of Interest

🔗 **Related Story:** [STRY001082](../Stories/STRY001082.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Prevent an auditor from being assigned an Engagement if their own `sn_grc_profile` belongs to the Department being audited.

## Technical Details
* **Tables Involved:** `sn_audit_engagement`, `sys_user`
* **Developer Challenge:** Comparing the assigned_to's HR data against the Engagement's scoped Entities.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sn_audit_engagement]
    Actor -->|Executes Action| T0
    T1[sys_user]
    T0 -.->|Updates/Triggers| T1
```
