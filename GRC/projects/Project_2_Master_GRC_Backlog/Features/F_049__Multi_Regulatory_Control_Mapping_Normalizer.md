# F-049  Multi Regulatory Control Mapping Normalizer

🔗 **Related Story:** [STRY001049](../Stories/STRY001049/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If a single control satisfies HIPAA, SOC2, and ISO, the attestation UI must display exactly which regulations this satisfies to the user.

## Technical Details
* **Tables Involved:** `sn_compliance_control`, `sn_grc_document`
* **Developer Challenge:** Querying deep M2M relationships and passing them to a UI page/Client Script.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[sn_compliance_control]
    Actor -->|Executes Action| T0
    T1[sn_grc_document]
    T0 -.->|Updates/Triggers| T1
```
