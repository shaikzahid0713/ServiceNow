# F-037  Cross Border Data Policy Conflict Detector

🔗 **Related Story:** [STRY001037](../Stories/STRY001037/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If an employee Entity is tagged "EU" and is assigned a Control linking to "US Data Storage", abort the Control creation and log an Issue.

## Technical Details
* **Tables Involved:** `sn_compliance_control`, `sn_grc_issue`
* **Developer Challenge:** Using a Business Rule to intercept Item Generation and divert to Issue generation.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[sn_compliance_control]
    Actor -->|Executes Action| T0
    T1[sn_grc_issue]
    T0 -.->|Updates/Triggers| T1
```
