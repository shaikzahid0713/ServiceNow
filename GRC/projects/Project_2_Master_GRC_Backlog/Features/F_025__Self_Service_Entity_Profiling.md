# F-025  Self Service Entity Profiling

🔗 **Related Story:** [STRY001025](../Stories/STRY001025/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Allow employees to fill out a Catalog Item that dynamically updates their Entity's criticality based on their self-reported access to sensitive systems.

## Technical Details
* **Tables Involved:** `sc_req_item`, `sn_grc_profile`
* **Developer Challenge:** Parsing variable payloads in a Flow to update the GRC Profile securely.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["GRCAdministrator"])
    T0[sc_req_item]
    Actor -->|Executes Action| T0
    T1[sn_grc_profile]
    T0 -.->|Updates/Triggers| T1
```
