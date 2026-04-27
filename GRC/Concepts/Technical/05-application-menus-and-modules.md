# Technical Concept 05: Application Menus and Modules

> **Goal of this concept**: After reading this, you will know what an **Application Menu** is, what a **Module** is, and how this project structures its navigation so every role sees only the right screens.

---

## The Big Idea (In One Sentence)

An **Application Menu** is a top-level group in the ServiceNow left navigation bar; a **Module** is a clickable link inside that group that opens a list, form, or URL.

---

## Picture 1 — Navigation Structure

**ASCII diagram**:

```text
  LEFT NAVIGATION BAR
  |
  +-- [Application Menu] Org-GRC
  |     |
  |     +-- [Module] Employees          --> sys_user.LIST (filtered to Org-GRC)
  |     +-- [Module] Departments        --> cmn_department.LIST
  |     +-- [Module] Companies          --> core_company.LIST
  |     +-- [Module] GRC Profiles       --> sn_grc_profile.LIST
  |
  +-- [Application Menu] Org-GRC Audit
  |     |
  |     +-- [Module] Engagements        --> sn_audit_engagement.LIST
  |     +-- [Module] Findings           --> sn_audit_finding.LIST
  |     +-- [Module] Workpapers         --> u_org_audit_workpaper.LIST
  |     +-- [Module] Dashboards         --> /org-grc-audit-progress
  |
  +-- [Application Menu] Org-GRC Risk
        |
        +-- [Module] Risk Register      --> sn_risk_risk.LIST
        +-- [Module] KRI Indicators     --> sn_risk_advanced_indicator.LIST
        +-- [Module] Risk Events        --> u_org_risk_event.LIST
```

---

## Module Target Types

| Target type | What it opens |
|---|---|
| **List** | A list view of a table (`table.LIST`) |
| **Form** | A blank form for a new record (`table.NEW`) |
| **URL** | Any absolute or relative URL |
| **Separator** | A visual divider line (no link) |

---

## Role-Based Visibility

Modules and Application Menus have **Roles** that control who sees them:

```text
  Module: "Findings" in Org-GRC Audit
  Roles: sn_org_grc.auditor, sn_org_grc.audit_manager, sn_org_grc.auditee

  Module: "Executive Dashboard" in Org-GRC Executive
  Roles: sn_org_grc.executive, admin

  An employee with only sn_org_grc.user role will NOT see these modules.
```

---

## Where to Configure

1. Navigate to **System UI → Application Menus**.
2. Open (or create) the Application Menu for "Org-GRC".
3. Click **Modules** related list → **New**.
4. Set: Title, Table or URL, Roles, Order (display sequence).

---

## Naming Convention

| Type | Naming pattern | Example |
|---|---|---|
| Application Menu | `Org-GRC <Module Group>` | `Org-GRC Audit` |
| Module | `<Friendly plural noun>` | `Engagements`, `Findings`, `KRI Indicators` |

---

## What To Remember

1. **Application Menu** = the top-level group in the nav bar.
2. **Module** = one clickable link inside a group.
3. Modules can open a list, a new-form, or any URL.
4. Use **Roles** on modules to show them only to the right users.
5. Use **Order** to control which modules appear first.

---

## Where This Concept Is Used

See `CONCEPT-STORY-MAP.md` → row `Technical/05-application-menus-and-modules.md`. Used in STRY0001 and STRY0022 (application menu setup for the Org-GRC project).

---

## Want To Test Yourself?

Go to `Interview-Questions/Technical-Interview-Questions.md` → section **05. Application Menus and Modules** for questions with answers.
