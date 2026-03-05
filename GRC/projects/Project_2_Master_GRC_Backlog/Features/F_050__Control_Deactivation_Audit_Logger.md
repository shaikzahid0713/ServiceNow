# F-050  Control Deactivation Audit Logger

🔗 **Related Story:** [STRY001050](../Stories/STRY001050/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If a user manually retires a Control without retiring the Entity, force them to input a PIN and log a high-priority security event.

## Technical Details
* **Tables Involved:** `sn_compliance_control`, `sysevent`
* **Developer Challenge:** UI Action custom scripting with GlideDialogWindow and Event Registry.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[sn_compliance_control]
    Actor -->|Executes Action| T0
    T1[sysevent]
    T0 -.->|Updates/Triggers| T1
```
