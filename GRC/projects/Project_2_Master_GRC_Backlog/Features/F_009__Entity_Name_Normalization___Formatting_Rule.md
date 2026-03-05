# F-009  Entity Name Normalization   Formatting Rule

🔗 **Related Story:** [STRY001009](../Stories/STRY001009/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Standardize Entity names to "LastName, FirstName - [Department]" to differentiate them from raw user records in reports.

## Technical Details
* **Tables Involved:** `sn_grc_profile`
* **Developer Challenge:** Keeping the Entity name in sync dynamically if the user changes departments or gets married/changes names.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["GRCAdministrator"])
    T0[sn_grc_profile]
    Actor -->|Executes Action| T0
```
