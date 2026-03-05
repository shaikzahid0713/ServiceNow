# F-090  Engagement Scope Creep Detector

🔗 **Related Story:** [STRY001090](../Stories/STRY001090.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If >10 Entities are added to the Engagement Scope *after* the "Fieldwork" state has started, require Lead Auditor approval via a generated Approval record.

## Technical Details
* **Tables Involved:** `sn_audit_m2m_engagement_profile`
* **Developer Challenge:** Detecting scope additions based on the parent Engagement's state.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sn_audit_m2m_engagement_profile]
    Actor -->|Executes Action| T0
```
