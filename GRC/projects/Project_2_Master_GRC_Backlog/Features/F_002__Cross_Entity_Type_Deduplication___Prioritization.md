# F-002  Cross Entity Type Deduplication   Prioritization

🔗 **Related Story:** [STRY001002](../Stories/STRY001002/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** An employee might fall under "All Employees" and "IT Admins" Entity Types. Ensure they only get one generic IT Control, but retain specialized ones.

## Technical Details
* **Tables Involved:** `sn_grc_m2m_profile_profile_type`, `sn_grc_profile`
* **Developer Challenge:** Building a hierarchy/weighting system for Entity Types to decide which type "wins" during control generation.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["GRCAdministrator"])
    T0[sn_grc_m2m_profile_profile_type]
    Actor -->|Executes Action| T0
    T1[sn_grc_profile]
    T0 -.->|Updates/Triggers| T1
```
