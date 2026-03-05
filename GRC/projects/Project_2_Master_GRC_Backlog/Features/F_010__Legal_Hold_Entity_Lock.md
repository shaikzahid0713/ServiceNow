# F-010  Legal Hold Entity Lock

🔗 **Related Story:** [STRY001010](../Stories/STRY001010/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If an employee is under "Legal Hold", their Entity cannot be retired, deleted, or modified, even if their `sys_user` record is deactivated.

## Technical Details
* **Tables Involved:** `sn_grc_profile`
* **Developer Challenge:** Overriding the OOB Item Generation background jobs that forcibly retire entities when filters no longer match.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["GRCAdministrator"])
    T0[sn_grc_profile]
    Actor -->|Executes Action| T0
```
