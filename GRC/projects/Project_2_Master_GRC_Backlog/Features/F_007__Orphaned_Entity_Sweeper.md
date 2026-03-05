# F-007  Orphaned Entity Sweeper

🔗 **Related Story:** [STRY001007](../Stories/STRY001007/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Detect Entities that have no related Controls, Risks, or Engagements for >365 days and auto-archive them to save database space.

## Technical Details
* **Tables Involved:** `sn_grc_profile` and all related M2M tables.
* **Developer Challenge:** Using GlideAggregate to efficiently identify zero-relationship records across millions of rows.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["GRCAdministrator"])
    T0[sn_grc_profile and all related M2M tables.]
    Actor -->|Executes Action| T0
```
