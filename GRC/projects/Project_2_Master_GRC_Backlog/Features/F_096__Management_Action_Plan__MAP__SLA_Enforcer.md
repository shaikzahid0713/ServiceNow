# F-096  Management Action Plan  MAP  SLA Enforcer

🔗 **Related Story:** [STRY001096](../Stories/STRY001096.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Remediation Tasks assigned to Executives (MAPs) have a stricter SLA. If untouched for 3 days, trigger a massive visual indicator on the Audit Workspace.

## Technical Details
* **Tables Involved:** `sn_grc_remediation_task`
* **Developer Challenge:** Combining SLA definitions with custom flags.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sn_grc_remediation_task]
    Actor -->|Executes Action| T0
```
