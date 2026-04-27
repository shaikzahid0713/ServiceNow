# Technical Concept 04: Scoped Applications

> **Goal of this concept**: After reading this, you will know what **application scope** means in ServiceNow, why this project uses the **global scope**, what scope hygiene is, and how the `u_in_org_grc` flag keeps project records separated from OOB records.

---

## The Big Idea (In One Sentence)

**Application scope** is a boundary in ServiceNow that keeps one app's data and code separate from another app's data and code — like separate lanes on a highway.

> **OOB (out-of-the-box)** = records and configuration that ServiceNow ships with by default.
> **Custom** = records and configuration you create yourself.

---

## Picture 1 — Global vs. Scoped

**ASCII diagram**:

```text
  SCOPED APPLICATION (isolated):
  +------------------------------------------+
  | App: "com.example.my_app"                |
  |  Tables: x_my_app_incident               |
  |  Scripts: only accessible within scope   |
  |  Cross-scope calls need explicit grants  |
  +------------------------------------------+

  GLOBAL APPLICATION (no boundary):
  +------------------------------------------+
  | Global Scope                             |
  |  Tables: u_org_*  (this project)        |
  |  OOB tables: sys_user, cmn_department   |
  |  All scripts can access everything       |
  +------------------------------------------+
```

**Mermaid diagram**:

```mermaid
flowchart LR
    OOB["OOB records<br/>(u_in_org_grc = false)"] --> GUARD{"u_in_org_grc<br/>check"}
    CUSTOM["Org-GRC records<br/>(u_in_org_grc = true)"] --> GUARD
    GUARD -->|"false"| SKIP["Skip — not our record"]
    GUARD -->|"true"| PROCESS["Process — our record"]
```

---

## Why This Project Uses Global Scope

This is a **learning project** on a Personal Developer Instance (PDI). Using global scope removes cross-scope permission complexity, so you can focus on learning GRC logic rather than debugging scope access errors.

In a real enterprise, you would build a proper scoped application.

---

## The `u_in_org_grc` Flag — The Scope Hygiene Solution

Because this project lives in global scope alongside OOB records, every custom table and every extended OOB table gets a Boolean field called `u_in_org_grc`.

| Value | Meaning |
|---|---|
| `true` | This record belongs to the Org-GRC project |
| `false` or empty | This is an OOB or other record — leave it alone |

Every Business Rule, Script Include, Scheduled Job, and ACL in this project starts with:

```text
  if (!current.u_in_org_grc) { return; }  // stop here — not our record
```

This **prevents OOB contamination**: accidentally changing or flagging records that ServiceNow or other apps created.

---

## Scope Hygiene Scan (Weekly)

A weekly Scheduled Job scans all project tables and:
1. Counts records where `u_in_org_grc = true` — these are correct.
2. Counts records where `u_in_org_grc = false` or null on project tables — these are drift (contamination).
3. Logs any drift to `u_org_audit_log` and, if safe, auto-heals by setting the flag.

---

## OOB Contamination — What It Looks Like

```text
  BAD: A Business Rule in this project accidentally modifies
       an OOB sys_user record (not an Org-GRC employee).
  
  WHY: The Business Rule ran on the sn_audit_finding table
       but didn't check u_in_org_grc, so it fired for
       findings created by other apps too.

  FIX: Always check u_in_org_grc at the top of every script.
```

---

## What To Remember

1. **Application scope** is a boundary that isolates one app from another.
2. This project uses **global scope** for simplicity on a PDI.
3. Every project record has `u_in_org_grc = true` to identify it.
4. Every script starts with a `u_in_org_grc` guard to prevent OOB contamination.
5. A weekly **scope hygiene scan** catches and heals drift.

---

## Where This Concept Is Used

See `CONCEPT-STORY-MAP.md` → row `Technical/04-scoped-applications.md`. Used in STRY0149, STRY0151, STRY0165, STRY0168, STRY0169 and implicitly in every story that includes a `u_in_org_grc` guard.

---

## Want To Test Yourself?

Go to `Interview-Questions/Technical-Interview-Questions.md` → section **04. Scoped Applications** for questions with answers.
