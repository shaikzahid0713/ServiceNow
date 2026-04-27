# Technical Concept 19: Roles and Groups

> **Goal of this concept**: After reading this, you will know what a **Role** is, what a **Group** is, how they differ, and how this project uses them to control who can see and do what in the GRC system.

---

## The Big Idea (In One Sentence)

A **Role** is a label on a user that gives them powers; a **Group** is a team of users that can be assigned work together.

---

## Picture 1 — Role vs. Group

**ASCII diagram**:

```text
  ROLE = "sn_org_grc.auditor"
  +-----------------------------+
  | Alice  --> has this role   |  Alice can READ findings, WRITE workpapers
  | Bob    --> has this role   |  Bob can READ findings, WRITE workpapers
  | Carol  --> NO this role    |  Carol gets "Access Denied" on finding form
  +-----------------------------+

  GROUP = "Org-GRC Audit Team Alpha"
  +-----------------------------+
  | Alice  --> member          |  This group is assigned to Engagement AUD0001
  | Bob    --> member          |  Bob and Alice are responsible for that audit
  | David  --> member          |  David is also on the team
  +-----------------------------+
```

**Mermaid diagram**:

```mermaid
flowchart LR
    USER["User: Alice"] --> ROLE["Role: sn_org_grc.auditor<br/>(gives powers)"]
    USER --> GROUP["Group: Audit Team Alpha<br/>(receives assignments)"]
    ROLE --> ACL["ACL checks pass<br/>(can read/write findings)"]
    GROUP --> ASSIGN["Assigned to AUD0001<br/>(workload routing)"]
```

---

## How Roles Are Assigned

Roles can be given to a user in two ways:

| Method | Example | Notes |
|---|---|---|
| **Direct** | Alice → `sn_org_grc.auditor` | The role is set directly on the user record |
| **Via Group** | Audit Team Alpha → `sn_org_grc.auditor` | All group members inherit the group's roles |

> **Inherit** = automatically receive. If a group has a role, every member of that group automatically has that role too.

---

## Roles in This Project

| Role | Abbreviation used | Who gets it | What it allows |
|---|---|---|---|
| `sn_org_grc.auditor` | auditor | Internal auditors | Read engagements; create/edit workpapers and findings |
| `sn_org_grc.audit_manager` | audit_manager | CAE, Audit Manager | All auditor powers + approve findings + close engagements |
| `sn_org_grc.auditee` | auditee | Department managers being audited | Read their own engagements; submit management responses |
| `sn_org_grc.compliance_analyst` | compliance_analyst | PCM team, Risk team | Full access to PCM, Risk, and cross-module dashboards |
| `sn_org_grc.risk_committee` | risk_committee | Risk committee members | Read-only on risk register and risk dashboards |
| `sn_org_grc.executive` | executive | C-suite, Board members | Read-only on executive dashboard only |
| `sn_org_grc.user` | user | All 500 employees | Self-service: view own attestations, request WFH |

---

## Groups in This Project

| Group | Members | Used for |
|---|---|---|
| `Org-GRC Audit Team Alpha` | 3 auditors | Assigned to WFH Compliance audit (AUD0001) |
| `Org-GRC Audit Team Beta` | 3 auditors | Assigned to I-9 audit (AUD0002) |
| `Org-GRC Risk Owners` | Risk owners per company | Receive risk appetite breach alerts |
| `Org-GRC Compliance Managers` | Compliance analysts | Receive linkage gap notifications |

---

## Role Inheritance (Role Contains Role)

A role can contain another role. Example:

```text
  sn_org_grc.audit_manager
    CONTAINS: sn_org_grc.auditor

  So an audit_manager automatically has ALL auditor permissions too.
```

---

## Checking Roles in a Script

```text
  // Check if the current user has a specific role:
  if (gs.hasRole("sn_org_grc.auditor")) {
      // do auditor-specific logic
  }

  // Check multiple roles (any one of them):
  if (gs.hasRole("sn_org_grc.auditor,sn_org_grc.audit_manager")) {
      // do logic
  }
```

---

## What To Remember

1. A **Role** gives a user **powers** (what they can see/do).
2. A **Group** groups users for **assignment** (who does the work).
3. Groups can have roles — members **inherit** those roles.
4. Roles can **contain** other roles (hierarchy of permissions).
5. Use `gs.hasRole("role_name")` to check in a script.
6. Always assign roles via groups in production — never to individual users directly (makes offboarding cleaner).

---

## Where This Concept Is Used

See `CONCEPT-STORY-MAP.md` → row `Technical/19-roles-and-groups.md`. Used in STRY0141, STRY0161, STRY0163 and underpins every ACL and access decision across all 171 stories.

---

## Want To Test Yourself?

Go to `Interview-Questions/Technical-Interview-Questions.md` → section **19. Roles and Groups** for questions with answers.
