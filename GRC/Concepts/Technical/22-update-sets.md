# Technical Concept 22: Update Sets

> **Goal of this concept**: After reading this, you will know what an **Update Set** is, how it packages your changes so you can move them from one ServiceNow instance to another, and how this project organizes Update Sets per story.

---

## The Big Idea (In One Sentence)

An **Update Set** is a container that records every configuration change you make so you can export it and import it into another ServiceNow instance.

> **Configuration change** = anything you create or change in ServiceNow's system tables (Business Rules, Notifications, Fields, Forms, ACLs, etc.). NOT your data records.
> **Instance** = one installation of ServiceNow. You usually have: Dev → Test → Production.

---

## Picture 1 — The Moving Box Model

**ASCII diagram**:

```text
  DEV instance                                PROD instance
  +--------------------------+                +---------------------------+
  | You create:              |                |                           |
  |  - Business Rule "X"     |                |                           |
  |  - Notification "Y"      |  Export XML    |  Import XML               |
  |  - ACL "Z"               | +-----------> | Business Rule "X" exists  |
  |                          |                | Notification "Y" exists   |
  | UPDATE SET holds all     |                | ACL "Z" exists            |
  | changes like a box       |                |                           |
  +--------------------------+                +---------------------------+
```

**Mermaid diagram**:

```mermaid
flowchart LR
    DEV["Dev Instance"] --> US["Update Set<br/>(container)"]
    US --> XML["Export as XML"]
    XML --> TEST["Test Instance"]
    TEST --> PROD["Production Instance"]
```

---

## Update Set Lifecycle

| State | Meaning |
|---|---|
| **In Progress** | You are actively making changes captured into this set |
| **Complete** | You have finished; no more changes will be captured |
| **Ignore** | Mark changes to skip (e.g. personal experiments) |

> You can only have **one** default Update Set active at a time. All changes go into the current default set.

---

## What IS and IS NOT Captured

| Captured (configuration) | NOT captured (data) |
|---|---|
| Business Rules | Your actual GRC records (risks, findings, etc.) |
| Notifications | Employee data |
| ACLs | Import Set staging tables |
| Fields added to tables | Scheduled Job run history |
| Forms / Views | Audit log entries |
| Script Includes | |
| Scheduled Job definitions | |

---

## This Project's Update Set Naming Convention

Every story creates its own Update Set:

```text
  Format: STRY#### <short-description>
  
  Examples:
    STRY0141 Audit ACLs
    STRY0147 Audit Update Sets Packaging
    STRY0167 Full Project Update Set Packaging
```

When a story's acceptance criteria are all passing, mark its Update Set **Complete**.

---

## Batch Update Sets (Phase-Level)

At the end of each phase, story-level Update Sets are consolidated into a phase batch:

```text
  Org-GRC Phase 4 Audit Batch
    ├── STRY0111 Audit Plugin Review
    ├── STRY0112 Audit Entities
    ├── ...
    └── STRY0150 Phase 4 End-to-End Test

  Org-GRC Master Batch (all 5 phases)
    ├── Org-GRC Phase 1 Foundation Batch
    ├── Org-GRC Phase 2 PCM Batch
    ├── Org-GRC Phase 3 Risk Batch
    ├── Org-GRC Phase 4 Audit Batch
    └── Org-GRC Phase 5 Integration Batch
```

---

## Promotion Order (Dependencies)

Update Sets must be promoted in dependency order. A set that uses a Script Include must be promoted AFTER the set that creates that Script Include.

```text
  STRY0026 OrgHierarchyUtil   -->  must arrive BEFORE  -->  STRY0083 Risk Register Scoped
  (creates Script Include)                               (calls that Script Include)
```

---

## What To Remember

1. An Update Set is a **container for configuration changes** — not for data.
2. One Update Set is **active** (default) at a time; mark it Complete when done.
3. Each story gets **its own Update Set** named `STRY#### <description>`.
4. Export the XML, import on the target instance, then **Preview** (check conflicts) and **Commit**.
5. Always promote in **dependency order** — foundations first, features second.

---

## Where This Concept Is Used

See `CONCEPT-STORY-MAP.md` → rows `Technical/22-update-sets.md` and `Technical/26-update-sets.md`. Every story in the project uses an Update Set. Packaging is formally covered in STRY0147 and STRY0167.

---

## Want To Test Yourself?

Go to `Interview-Questions/Technical-Interview-Questions.md` → section **22. Update Sets** for questions with answers.
