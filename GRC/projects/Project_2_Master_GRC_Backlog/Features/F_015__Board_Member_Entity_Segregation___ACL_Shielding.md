# F-015  Board Member Entity Segregation   ACL Shielding

🔗 **Related Story:** [STRY001015](../Stories/STRY001015/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Entities classified as "Board Members" can only be viewed by the `grc_executive` role. Hide them from standard `grc_user` roles.

## Technical Details
* **Tables Involved:** `sn_grc_profile` (ACLs)
* **Developer Challenge:** Ensuring Item Generation scripts running as 'System' can still read and process these restricted entities.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["GRCAdministrator"])
    T0[sn_grc_profile (ACLs)]
    Actor -->|Executes Action| T0
```
