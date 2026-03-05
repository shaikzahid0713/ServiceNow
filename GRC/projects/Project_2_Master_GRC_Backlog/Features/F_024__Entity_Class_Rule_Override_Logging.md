# F-024  Entity Class Rule Override Logging

🔗 **Related Story:** [STRY001024](../Stories/STRY001024/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If an admin manually changes an Entity's Class, differing from what the Entity Class Rule dictates, log an exception.

## Technical Details
* **Tables Involved:** `sn_grc_profile`, `sn_grc_entity_class_rule`
* **Developer Challenge:** Comparing current field value against rule condition payload via script.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["GRCAdministrator"])
    T0[sn_grc_profile]
    Actor -->|Executes Action| T0
    T1[sn_grc_entity_class_rule]
    T0 -.->|Updates/Triggers| T1
```
