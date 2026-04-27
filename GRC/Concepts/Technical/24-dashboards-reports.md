# Technical Concept 24: Dashboards and Reports

> **Goal of this concept**: After reading this, you will know what a ServiceNow **Report** is, what a **Dashboard** is, how they are built from table data, and how this project uses them for audit progress, findings summaries, and executive KPI views.

---

## The Big Idea (In One Sentence)

A **Report** turns table data into a chart or table you can read easily; a **Dashboard** puts several reports together on one screen.

---

## Picture 1 — From Data to Dashboard

**Mermaid diagram**:

```mermaid
flowchart LR
    TABLE["Table<br/>(e.g. sn_audit_finding)"] --> RPT1["Report: Findings by Severity<br/>(Bar chart)"]
    TABLE --> RPT2["Report: Overdue Findings<br/>(List)"]
    TABLE2["Table<br/>(sn_audit_engagement)"] --> RPT3["Report: Engagement Status<br/>(Donut)"]
    RPT1 --> DASH["Dashboard: Audit Findings"]
    RPT2 --> DASH
    RPT3 --> DASH
```

**ASCII diagram**:

```text
  sn_audit_finding table (data)
       |
       +---> Report A: Bar chart — findings by severity
       +---> Report B: List — all overdue findings
       |
  sn_audit_engagement table (data)
       |
       +---> Report C: Donut — engagements by status

  DASHBOARD: Audit Findings
  +---------------------------+
  | [Report A bar chart]      |
  | [Report B list view]      |
  | [Report C donut]          |
  +---------------------------+
```

---

## Report Types This Project Uses

| Report type | Shape | Best for |
|---|---|---|
| **List** | Table of rows | Overdue items, items needing action |
| **Bar / Column** | Vertical bars | Compare counts by category |
| **Donut / Pie** | Circle slices | Show proportions (e.g. % by status) |
| **Single score** | One big number | KPI tiles (e.g. "12 open findings") |
| **Time series** | Line over time | Trend charts (KRI observations) |

---

## Dashboard Anatomy

```text
  DASHBOARD: Org-GRC Audit Progress
  +------------------------------------------------------+
  | HEADER: "Audit Progress Dashboard"  [Export PDF]     |
  |                                                      |
  | KPI ROW:                                             |
  | [Engagements: 5] [Active: 3] [Open Findings: 12]    |
  |                                                      |
  | ROW 2:                                               |
  | [Bar: Findings by Severity]  [Donut: Eng. Status]   |
  |                                                      |
  | ROW 3:                                               |
  | [List: Overdue Findings (sorted by due date)]        |
  +------------------------------------------------------+
```

Key dashboard properties:
- **Widgets** — each report is placed in a widget slot.
- **Filters** — users can filter the entire dashboard by date range, department, etc.
- **Role visibility** — the dashboard is only visible to users with the right role.
- **Refresh** — data refreshes on page load; some dashboards auto-refresh on a schedule.

---

## Report Filters (Conditions)

Every report has a built-in condition (filter) that limits which records it counts:

```text
  Report: Open Findings
  Table: sn_audit_finding
  Filter: u_in_org_grc = true  AND  u_state != closed
  Grouping: u_severity
  Chart type: Bar
```

---

## Performance Rules in This Project

| Requirement | Value |
|---|---|
| Single-chart render time | < 1 second |
| Full dashboard load (all widgets) | < 3 seconds |
| Dashboard with 30 indicators (KRI trend) | < 3 seconds |

To keep dashboards fast:
- Reports read from **persisted records** (pre-computed observations), not live aggregates.
- Dashboards have **index-friendly** conditions (filtering on indexed fields).

---

## Role-Based Visibility

| Role | Can see |
|---|---|
| `sn_org_grc.auditor` | Audit-module dashboards |
| `sn_org_grc.compliance_analyst` | Unified compliance + risk dashboard |
| `sn_org_grc.executive` | Executive KPI dashboard only (read-only) |
| `sn_org_grc.risk_committee` | Risk dashboards |

---

## What To Remember

1. A **Report** reads a table, applies filters, and shows the result as a chart.
2. A **Dashboard** is a page that holds multiple reports side by side.
3. Reports are built in **Reports → Create New** (or via the homepage editor).
4. Use **Single Score** widgets for KPI tiles.
5. Always add a **role condition** to dashboards so only the right people see them.
6. Keep dashboards fast by reading pre-computed data, not running live aggregates.

---

## Where This Concept Is Used

See `CONCEPT-STORY-MAP.md` → row `Technical/24-dashboards-reports.md`. Used in STRY0100, STRY0143, STRY0144, STRY0145, STRY0160, STRY0161, STRY0162.

---

## Want To Test Yourself?

Go to `Interview-Questions/Technical-Interview-Questions.md` → section **24. Dashboards and Reports** for questions with answers.
