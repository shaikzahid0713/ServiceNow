# F-041  Department Level Compliance Threshold Alerts

🔗 **Related Story:** [STRY001041](../Stories/STRY001041/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If a Department's overall compliance drops below 80%, auto-generate an incident for the Department Head.

## Technical Details
* **Tables Involved:** `sn_compliance_control`, `incident`
* **Developer Challenge:** Listening to the dynamic compliance score recalculations.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[sn_compliance_control]
    Actor -->|Executes Action| T0
    T1[incident]
    T0 -.->|Updates/Triggers| T1
```
