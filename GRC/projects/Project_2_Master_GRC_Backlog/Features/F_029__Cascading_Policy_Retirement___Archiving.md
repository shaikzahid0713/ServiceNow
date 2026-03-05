# F-029  Cascading Policy Retirement   Archiving

🔗 **Related Story:** [STRY001029](../Stories/STRY001029/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** When a Policy is retired, auto-retire all child Control Objectives and their generated Controls *unless* the Control Objective is shared by another active Policy.

## Technical Details
* **Tables Involved:** `sn_compliance_policy`, `sn_compliance_m2m_policy_policy_statement`, `sn_compliance_control`
* **Developer Challenge:** Navigating M2M relationships to ensure no orphaned active records remain.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[sn_compliance_policy]
    Actor -->|Executes Action| T0
    T1[sn_compliance_m2m_policy_policy_statement]
    T0 -.->|Updates/Triggers| T1
    T2[sn_compliance_control]
    T1 -.->|Updates/Triggers| T2
```
