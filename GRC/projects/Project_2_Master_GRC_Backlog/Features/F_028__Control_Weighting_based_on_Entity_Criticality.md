# F-028  Control Weighting based on Entity Criticality

🔗 **Related Story:** [STRY001028](../Stories/STRY001028/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** A non-compliant control on a "High Criticality" VIP entity should penalize the overarching Policy Compliance Score 3x more than a standard employee.

## Technical Details
* **Tables Involved:** `sn_compliance_control`, `sn_compliance_policy`
* **Developer Challenge:** Rewriting the OOB compliance percentage calculator script include.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[sn_compliance_control]
    Actor -->|Executes Action| T0
    T1[sn_compliance_policy]
    T0 -.->|Updates/Triggers| T1
```
