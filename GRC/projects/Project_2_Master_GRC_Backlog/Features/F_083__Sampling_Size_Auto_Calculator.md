# F-083  Sampling Size Auto Calculator

🔗 **Related Story:** [STRY001083](../Stories/STRY001083.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If auditing an Entity Type with 10,000 entities, automatically generate exactly 100 Control Test tasks using a randomized sample script.

## Technical Details
* **Tables Involved:** `sn_audit_task`, `sn_grc_profile`
* **Developer Challenge:** Writing a randomization algorithm using GlideRecord queries.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sn_audit_task]
    Actor -->|Executes Action| T0
    T1[sn_grc_profile]
    T0 -.->|Updates/Triggers| T1
```
