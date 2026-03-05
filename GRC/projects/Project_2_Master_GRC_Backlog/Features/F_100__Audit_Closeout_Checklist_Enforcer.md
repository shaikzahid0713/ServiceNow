# F-100  Audit Closeout Checklist Enforcer

🔗 **Related Story:** [STRY001100](../Stories/STRY001100.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Prevent closing an Engagement unless: All Issues have Remediation Tasks, Timecards are approved, and the Final Report attachment exists.

## Technical Details
* **Tables Involved:** `sn_audit_engagement`
* **Developer Challenge:** A massive `onBefore` update Business Rule performing multiple aggregate checks across 4 different tables.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sn_audit_engagement]
    Actor -->|Executes Action| T0
```
