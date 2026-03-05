# F-022  Subsidiary Context Switching for Shared Employees

🔗 **Related Story:** [STRY001022](../Stories/STRY001022/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** For employees working across two company codes, duplicate their Entities but append the company code to the name.

## Technical Details
* **Tables Involved:** `sn_grc_profile`
* **Developer Challenge:** Overriding the OOB 1:1 rule for `applies_to` records to allow 1-to-Many mappings.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["GRCAdministrator"])
    T0[sn_grc_profile]
    Actor -->|Executes Action| T0
```
