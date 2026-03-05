# F-032  Peer Reviewed Attestation Routing

🔗 **Related Story:** [STRY001032](../Stories/STRY001032/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** For "High Risk" controls, the attestation cannot be reviewed by a central compliance team; it must be peer-reviewed by another employee in the same department.

## Technical Details
* **Tables Involved:** `sn_compliance_control`, `sys_user`
* **Developer Challenge:** Building dynamic assignment rules based on the Entity's department peers.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[sn_compliance_control]
    Actor -->|Executes Action| T0
    T1[sys_user]
    T0 -.->|Updates/Triggers| T1
```
