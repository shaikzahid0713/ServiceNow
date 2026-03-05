# F-058  Risk Event Near Miss Escalation Logic

🔗 **Related Story:** [STRY001058](../Stories/STRY001058/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If a Risk Event is categorized as a "Near Miss", do not calculate financial loss, but trigger an automated Audit Observation.

## Technical Details
* **Tables Involved:** `sn_risk_advanced_risk_event`, `sn_audit_observation`
* **Developer Challenge:** Bridging the Advanced Risk and Advanced Audit modules programmatically.


### 🚨 Advanced Module Requirements (Advanced Risk / ARA)
To fulfill this feature, you MUST strictly utilize the Advanced Risk Assessment (ARA) engine:
1. **Risk Assessment Methodologies (RAMs):** Ensure your solution relies on RAM calculations rather than the legacy Qualitative score.
2. **Risk Factors:** If configuring new metrics, build them as Manual or Automated Risk Factors attached to the RAM.
3. **Risk Events:** Any historical data referenced must utilize the `sn_risk_advanced_risk_event` table.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_advanced_risk_event]
    Actor -->|Executes Action| T0
    T1[sn_audit_observation]
    T0 -.->|Updates/Triggers| T1
```
