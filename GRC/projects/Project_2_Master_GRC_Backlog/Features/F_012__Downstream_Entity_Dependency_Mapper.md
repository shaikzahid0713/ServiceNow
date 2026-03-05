# F-012  Downstream Entity Dependency Mapper

🔗 **Related Story:** [STRY001012](../Stories/STRY001012/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If an employee owns a Business Service, automatically create a dependency record linking the Employee Entity to the Service Entity.

## Technical Details
* **Tables Involved:** `sn_grc_m2m_profile_dependency`
* **Developer Challenge:** Listening to CMDB relationship changes to build GRC dependencies on the fly.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["GRCAdministrator"])
    T0[sn_grc_m2m_profile_dependency]
    Actor -->|Executes Action| T0
```
