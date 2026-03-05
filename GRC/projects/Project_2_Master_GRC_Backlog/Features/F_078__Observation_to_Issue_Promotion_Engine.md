# F-078  Observation to Issue Promotion Engine

🔗 **Related Story:** [STRY001078](../Stories/STRY001078.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If an Observation receives 3 identical occurrences across different engagements, automatically promote it to a severe Issue and link the historical observations.

## Technical Details
* **Tables Involved:** `sn_audit_observation`, `sn_grc_issue`
* **Developer Challenge:** Analyzing text or category matches across distinct engagement silos.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sn_audit_observation]
    Actor -->|Executes Action| T0
    T1[sn_grc_issue]
    T0 -.->|Updates/Triggers| T1
```
