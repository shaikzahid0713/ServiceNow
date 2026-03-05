# F-079  Remediation Task Extension Hard Limits

🔗 **Related Story:** [STRY001079](../Stories/STRY001079.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** A business owner can request an extension on a Remediation Task only twice. The third request automatically rejects.

## Technical Details
* **Tables Involved:** `sn_grc_remediation_task`
* **Developer Challenge:** Creating a counter field and validation logic upon state/date change requests.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sn_grc_remediation_task]
    Actor -->|Executes Action| T0
```
