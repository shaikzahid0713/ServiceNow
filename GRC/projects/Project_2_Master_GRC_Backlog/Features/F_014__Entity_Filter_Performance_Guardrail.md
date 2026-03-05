# F-014  Entity Filter Performance Guardrail

🔗 **Related Story:** [STRY001014](../Stories/STRY001014/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Abort the creation of an Entity Filter (`sn_grc_enrichment_query`) if the preview count exceeds 50,000 records, logging a warning event.

## Technical Details
* **Tables Involved:** `sn_grc_enrichment_query`
* **Developer Challenge:** Executing a background `GlideAggregate` count asynchronously before allowing the record save to commit.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["GRCAdministrator"])
    T0[sn_grc_enrichment_query]
    Actor -->|Executes Action| T0
```
