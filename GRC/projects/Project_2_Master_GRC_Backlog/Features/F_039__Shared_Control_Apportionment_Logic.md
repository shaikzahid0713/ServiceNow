# F-039  Shared Control Apportionment Logic

🔗 **Related Story:** [STRY001039](../Stories/STRY001039/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If a Control applies to a Department Entity, any compliance failure distributes a 5% penalty to all Employee Entities within that department.

## Technical Details
* **Tables Involved:** `sn_compliance_control`, `sn_grc_profile`
* **Developer Challenge:** Writing a complex mathematical engine to distribute compliance scores hierarchically.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[sn_compliance_control]
    Actor -->|Executes Action| T0
    T1[sn_grc_profile]
    T0 -.->|Updates/Triggers| T1
```
