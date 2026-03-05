# F-048  Inherited Compliance Score Calculator

🔗 **Related Story:** [STRY001048](../Stories/STRY001048/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** An Employee's compliance score is a weighted average: 70% their own controls, 30% their department's controls.

## Technical Details
* **Tables Involved:** `sn_grc_profile`
* **Developer Challenge:** Completely overriding the OOB compliance rollup logic with custom calculations.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[sn_grc_profile]
    Actor -->|Executes Action| T0
```
