# F-021  Entity Metadata Enrichment from HR Profile

🔗 **Related Story:** [STRY001021](../Stories/STRY001021/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Sync custom fields (e.g., "Clearance Level") from the `sn_hr_core_profile` to the `sn_grc_profile` for reporting, keeping them in sync daily.

## Technical Details
* **Tables Involved:** `sn_grc_profile`, `sn_hr_core_profile`
* **Developer Challenge:** Cross-scope data access between HRSD and GRC.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["GRCAdministrator"])
    T0[sn_grc_profile]
    Actor -->|Executes Action| T0
    T1[sn_hr_core_profile]
    T0 -.->|Updates/Triggers| T1
```
