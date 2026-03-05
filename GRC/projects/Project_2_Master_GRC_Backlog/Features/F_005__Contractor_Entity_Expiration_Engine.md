# F-005  Contractor Entity Expiration Engine

🔗 **Related Story:** [STRY001005](../Stories/STRY001005/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Contractors have contract end dates. Their Entities must auto-retire at 11:59 PM on that date, and pre-emptively close open attestations as "Incomplete."

## Technical Details
* **Tables Involved:** `sn_grc_profile`, `asmt_assessment_instance`
* **Developer Challenge:** Handling timezone conversions between the user's contract date and the system scheduled job execution.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["GRCAdministrator"])
    T0[sn_grc_profile]
    Actor -->|Executes Action| T0
    T1[asmt_assessment_instance]
    T0 -.->|Updates/Triggers| T1
```
