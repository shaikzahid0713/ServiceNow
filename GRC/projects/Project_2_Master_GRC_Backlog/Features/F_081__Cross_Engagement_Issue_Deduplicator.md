# F-081  Cross Engagement Issue Deduplicator

🔗 **Related Story:** [STRY001081](../Stories/STRY001081.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If an Auditor attempts to create an Issue for John Doe's "Training Control," abort if an identical open Issue exists from a separate audit engagement.

## Technical Details
* **Tables Involved:** `sn_grc_issue`
* **Developer Challenge:** Querying existing issues globally based on the Control/Entity reference fields before insert.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sn_grc_issue]
    Actor -->|Executes Action| T0
```
