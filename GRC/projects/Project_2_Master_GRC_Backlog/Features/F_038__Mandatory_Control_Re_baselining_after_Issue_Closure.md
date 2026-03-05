# F-038  Mandatory Control Re baselining after Issue Closure

🔗 **Related Story:** [STRY001038](../Stories/STRY001038/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** When an Issue against a Control is closed, force the Control into the "Attest" state immediately, bypassing the normal frequency schedule.

## Technical Details
* **Tables Involved:** `sn_grc_issue`, `sn_compliance_control`
* **Developer Challenge:** Triggering state flows programmatically using the OOB GRC API.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[sn_grc_issue]
    Actor -->|Executes Action| T0
    T1[sn_compliance_control]
    T0 -.->|Updates/Triggers| T1
```
