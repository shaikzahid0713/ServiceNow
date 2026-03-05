# F-003  Temporary Leave  FMLA  Entity Suspension State

🔗 **Related Story:** [STRY001003](../Stories/STRY001003/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Instead of retiring entities when users go on temporary leave, introduce a "Suspended" state. Pause all SLA timers for their assigned GRC tasks.

## Technical Details
* **Tables Involved:** `sn_grc_profile`, `task_sla`
* **Developer Challenge:** ServiceNow OOB does not have a 'Suspended' state for entities. You must add the state and intercept all background engine scripts that check for active profiles.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["GRCAdministrator"])
    T0[sn_grc_profile]
    Actor -->|Executes Action| T0
    T1[task_sla]
    T0 -.->|Updates/Triggers| T1
```
