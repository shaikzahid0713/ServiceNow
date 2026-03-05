# F-017  M2M Relationship Audit Trail  Snapshotting

🔗 **Related Story:** [STRY001017](../Stories/STRY001017/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** ServiceNow does not track history well on M2M tables. Build a custom log table that captures exactly when an Entity was added or removed from an Entity Type.

## Technical Details
* **Tables Involved:** `sn_grc_m2m_profile_profile_type`
* **Developer Challenge:** Capturing `sys_m2m` deletions before the record is destroyed.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["GRCAdministrator"])
    T0[sn_grc_m2m_profile_profile_type]
    Actor -->|Executes Action| T0
```
