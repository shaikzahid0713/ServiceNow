# F-018  Ghost Entity Prevention

🔗 **Related Story:** [STRY001018](../Stories/STRY001018/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If a `sys_user` record is hard-deleted (which is bad practice, but happens), the related Entity must be immediately retired with the work note "Source record hard-deleted."

## Technical Details
* **Tables Involved:** `sys_user`, `sn_grc_profile`
* **Developer Challenge:** Setting up a cascade-delete restriction and converting it into a soft-retire workflow for GRC.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["GRCAdministrator"])
    T0[sys_user]
    Actor -->|Executes Action| T0
    T1[sn_grc_profile]
    T0 -.->|Updates/Triggers| T1
```
