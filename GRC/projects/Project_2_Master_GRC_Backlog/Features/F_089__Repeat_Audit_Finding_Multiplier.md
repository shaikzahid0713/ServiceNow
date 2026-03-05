# F-089  Repeat Audit Finding Multiplier

🔗 **Related Story:** [STRY001089](../Stories/STRY001089.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If a Control fails in 2023 and fails again in the 2024 Audit, the resulting Issue must automatically be flagged "Repeat Finding" and severity bumped to Critical.

## Technical Details
* **Tables Involved:** `sn_grc_issue`, `sn_audit_engagement`
* **Developer Challenge:** Querying historical engagements to match Entity/Control pairs.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sn_grc_issue]
    Actor -->|Executes Action| T0
    T1[sn_audit_engagement]
    T0 -.->|Updates/Triggers| T1
```
