# Technical Concept 07: Business Rules

> **Goal of this concept**: After reading this, you will know what a **Business Rule** is, when it runs, what it can do, and how this project uses it to enforce data rules and trigger automated actions.

---

## The Big Idea (In One Sentence)

A **Business Rule** is a server-side script that runs automatically **before or after** a record is saved, to check or change data.

> **Server-side** = runs on the ServiceNow server, not in the user's browser. The user never sees it happen.
> **Script** = a short program written in JavaScript.

---

## Picture 1 — When Does a Business Rule Run?

**Mermaid diagram**:

```mermaid
flowchart LR
    U["User clicks Save"] --> DB["Database"]
    BR_B["Business Rule<br/>(Before Insert/Update)"] -->|"Can change or reject the record"| DB
    DB --> BR_A["Business Rule<br/>(After Insert/Update)"]
    BR_A -->|"Can trigger other things"| OTHER["Send email, create another record, etc."]
    U --> BR_B
```

**ASCII diagram**:

```text
  USER CLICKS SAVE
       |
       v
  [BEFORE Business Rule]  <-- can change field values or abort the save
       |
       v
  [DATABASE writes the record]
       |
       v
  [AFTER Business Rule]   <-- can send emails, create related records, etc.
```

---

## The Four Timing Options

| Timing | When it runs | Typical use |
|---|---|---|
| **Before Insert** | Just before a NEW record is saved | Set defaults, validate required fields |
| **Before Update** | Just before an EXISTING record is changed | Check if the change is allowed |
| **After Insert** | Just after a NEW record is saved | Create related records, send a notification |
| **After Update** | Just after an EXISTING record is changed | Update other tables, trigger events |

> **Insert** = creating a new record.
> **Update** = changing an existing record.

---

## Picture 2 — Business Rule Anatomy

**ASCII diagram**:

```text
  BUSINESS RULE: "Auto-flag overdue finding"
  +--------------------------------------------------+
  | Table:     sn_audit_finding                      |
  | When:      Before Update                         |
  | Condition: u_due_date < today AND u_state != closed |
  |                                                  |
  | Script:                                          |
  |   current.u_overdue = true;                      |
  |   current.u_overdue_days = daysBetween(          |
  |       current.u_due_date, new GlideDateTime());  |
  +--------------------------------------------------+
```

Every business rule has:
1. **Table** — which table does it watch?
2. **When** — before or after; insert or update?
3. **Condition** — a filter so it only fires when needed.
4. **Script** — the JavaScript that runs.

---

## Key Variables in a Business Rule Script

| Variable | Meaning |
|---|---|
| `current` | The record being saved right now. You can read and change its fields. |
| `previous` | The record's old values (only available on Update). |
| `gs` | GlideSystem — the ServiceNow helper (`gs.log()`, `gs.getUser()`, etc.). |

```text
  Example:
  current.u_status = "active";   // change the status field
  current.u_owner = gs.getUserID();  // set owner to current user
```

---

## Scope Hygiene Rule (Used Throughout This Project)

Every business rule in this project checks `current.u_in_org_grc == true` before doing anything. This stops it from accidentally touching records that don't belong to this project.

```text
  if (!current.u_in_org_grc) { return; }  // stop here for non-project records
  // ... rest of the logic
```

---

## Idempotency Rule

> **Idempotent** = "running it twice produces the same result as running it once."

Business rules that create or update related records always check first: "does this related record already exist?" If yes — skip. If no — create. This prevents duplicates.

---

## What To Remember

1. A Business Rule is a **server-side script** on a table that runs at a specific **timing** (before/after insert/update).
2. Use `current` to read or change the record being saved.
3. Use `previous` to see what the record looked like before this change.
4. Always check `u_in_org_grc` to stay in project scope.
5. Always check for existing records before creating new ones (idempotency).
6. **Before** rules can stop a save (call `current.setAbortAction(true)`). **After** rules cannot.

---

## Where This Concept Is Used

See `CONCEPT-STORY-MAP.md` → row `Technical/07-business-rules.md`. Used in 33+ stories across all five phases wherever data validation, auto-population, or cascade-creation is needed.

---

## Want To Test Yourself?

Go to `Interview-Questions/Technical-Interview-Questions.md` → section **07. Business Rules** for questions with answers.
