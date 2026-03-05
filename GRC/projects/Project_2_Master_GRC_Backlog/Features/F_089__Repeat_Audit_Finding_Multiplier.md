# F-089  Repeat Audit Finding Multiplier

🔗 **Related Story:** [STRY001089](../Stories/STRY001089/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If a Control fails in 2023 and fails again in the 2024 Audit, the resulting Issue must automatically be flagged "Repeat Finding" and severity bumped to Critical.

## Technical Details
* **Tables Involved:** `sn_grc_issue`, `sn_audit_engagement`
* **Developer Challenge:** Querying historical engagements to match Entity/Control pairs.


### 🚨 Advanced Module Requirements (Advanced Audit)
To fulfill this feature, you MUST strictly utilize the Advanced Audit Management capabilities:
1. **Milestones:** Track engagement progress using the `sn_audit_milestone` table.
2. **Observations:** Log minor findings as Observations (`sn_audit_observation`) before escalating to full Issues.
3. **Resource Management / Time Cards:** Any financial or hourly tracking must hook into the `time_card` and SPM resource tables natively integrated into Advanced Audit.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sn_grc_issue]
    Actor -->|Executes Action| T0
    T1[sn_audit_engagement]
    T0 -.->|Updates/Triggers| T1
```
