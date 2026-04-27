# Technical Concept 15: ACLs and Security Rules

> **Goal of this concept**: After reading this, you will know what an **ACL** is, how ServiceNow decides if a user can read, write, create, or delete a record, and how this project uses ACLs to keep GRC data safe.

---

## The Big Idea (In One Sentence)

An **ACL (Access Control List)** is a rule that answers: "Can user X do action Y on record Z?"

> **Access Control** = controlling who can get in (or do something).
> **List** = a list of those rules, checked one by one.

---

## Picture 1 — The Bouncer Model

**ASCII diagram**:

```text
  USER tries to READ a finding record
       |
       v
  ServiceNow checks the ACL list:
  +--------------------------------------+
  | ACL Rule 1: table=sn_audit_finding  |
  |             operation=read          |
  |             roles=sn_org_grc.auditor|
  |             OR sn_org_grc.audit_manager |
  |  Does the user have one of these roles? |
  |  YES --> ALLOW read                 |
  |  NO  --> DENY read (403 error)      |
  +--------------------------------------+
```

**Mermaid diagram**:

```mermaid
flowchart LR
    USER["User: Alice<br/>(role: auditor)"] --> REQ["Requests: READ<br/>sn_audit_finding.FND0001"]
    REQ --> ACL{"ACL check:<br/>role = auditor?"}
    ACL -->|"Yes"| ALLOW["Access GRANTED"]
    ACL -->|"No"| DENY["Access DENIED (403)"]
```

---

## The Four ACL Operations

| Operation | What it controls |
|---|---|
| **read** | Can the user see the record or field? |
| **write** | Can the user change the record or field? |
| **create** | Can the user create a new record? |
| **delete** | Can the user delete the record? |

---

## ACL Levels — Table vs. Field

| Level | Example | What it protects |
|---|---|---|
| **Table ACL** | `sn_audit_finding` read | The whole record row |
| **Field ACL** | `sn_audit_finding.u_auditor_notes` read | One specific column |

> Field ACLs are more specific. If a field ACL denies read, the user sees `**********` even if the table ACL allows read.

---

## ACL Evaluation Order

```text
  1. Is the user Admin? --> SKIP all ACLs (admin sees everything)
  2. Check the table-level ACL for the operation.
       If it DENIES --> stop. Access denied.
       If it ALLOWS --> continue.
  3. Check field-level ACLs for each field requested.
       If any field ACL DENIES --> that field shows as restricted.
  4. If no ACL exists for the table/operation --> DENY by default.
```

> **Default deny** = if no ACL matches, ServiceNow blocks access. This is a security-first design.

---

## Roles Used in This Project

| Role | What they can do |
|---|---|
| `sn_org_grc.auditor` | Read engagements, create/edit workpapers and findings |
| `sn_org_grc.audit_manager` | Everything auditor can do + approve/close engagements |
| `sn_org_grc.auditee` | Read their own engagements; submit management responses |
| `sn_org_grc.compliance_analyst` | Full access to PCM and Risk module records |
| `sn_org_grc.risk_committee` | Read-only on Risk dashboard and reports |
| `sn_org_grc.executive` | Read-only on executive dashboard only |

---

## ACL Condition Scripts

An ACL can have a **condition script** for complex logic:

```text
  Example: Allow auditors to read a finding ONLY if they are
           a member of that engagement's audit team.

  Script:
    answer = (current.u_engagement.u_audit_team.contains(gs.getUserID()));
```

---

## Scope Hygiene and ACLs

All ACLs in this project have an extra condition: `current.u_in_org_grc == true`. This prevents the ACLs from accidentally blocking access to OOB records on the same table.

---

## What To Remember

1. An ACL controls **who can do what** on which record or field.
2. The four operations are: **read, write, create, delete**.
3. ACLs are **deny by default** — if no rule matches, access is blocked.
4. **Admin** bypasses all ACLs.
5. Field ACLs are more specific than table ACLs.
6. Use **condition scripts** for row-level security (e.g., "only if you're the assigned auditor").

---

## Where This Concept Is Used

See `CONCEPT-STORY-MAP.md` → row `Technical/15-acls.md`. Used in STRY0141, STRY0149, STRY0163 and implicitly underpins all role-based access across the project.

---

## Want To Test Yourself?

Go to `Interview-Questions/Technical-Interview-Questions.md` → section **15. ACLs and Security** for questions with answers.
