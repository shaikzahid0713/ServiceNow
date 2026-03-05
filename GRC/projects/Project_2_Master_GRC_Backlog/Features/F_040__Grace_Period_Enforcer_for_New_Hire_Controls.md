# F-040  Grace Period Enforcer for New Hire Controls

🔗 **Related Story:** [STRY001040](../Stories/STRY001040/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Controls generated for employees with a start date < 30 days ago are marked "Exempt - Grace Period" automatically.

## Technical Details
* **Tables Involved:** `sn_compliance_control`, `sys_user`
* **Developer Challenge:** Syncing HR start dates with the GRC item generation engine.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[sn_compliance_control]
    Actor -->|Executes Action| T0
    T1[sys_user]
    T0 -.->|Updates/Triggers| T1
```
