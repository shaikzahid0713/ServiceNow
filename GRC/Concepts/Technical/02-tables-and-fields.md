# Technical Concept 02: Tables and Fields

> **Goal of this concept**: After reading this, you will know what a **table** is, what a **field** is, how ServiceNow stores your data, and how every other ServiceNow feature sits on top of tables.

---

## The Big Idea (In One Sentence)

A **table** in ServiceNow is like a spreadsheet: every **row** is one record, and every **column** is one field.

> **Record** = one row of data (like one employee).
> **Field** = one piece of information about that record (like the employee's email).

---

## Picture 1 — A Table Is A Spreadsheet

**Mermaid diagram** (renders in GitHub, VS Code, most modern markdown viewers):

```mermaid
flowchart LR
    T["Table: u_org_employee"]
    T --> R1["Row 1: EMP0001 (Alice)"]
    T --> R2["Row 2: EMP0002 (Bob)"]
    T --> R3["Row 3: EMP0003 (Charlie)"]
    R1 --> F1["Field: first_name = Alice"]
    R1 --> F2["Field: email = alice@nebula.com"]
    R1 --> F3["Field: department = DEPT0005"]
```

**ASCII diagram** (works everywhere):

```text
  TABLE:  u_org_employee
  +---------+------------+--------------------+-------------+
  | number  | first_name | email              | department  |
  +---------+------------+--------------------+-------------+
  | EMP0001 | Alice      | alice@nebula.com   | DEPT0005    |   <-- Row 1 (a record)
  | EMP0002 | Bob        | bob@nebula.com     | DEPT0007    |   <-- Row 2 (a record)
  | EMP0003 | Charlie    | charlie@nebula.com | DEPT0005    |   <-- Row 3 (a record)
  +---------+------------+--------------------+-------------+
     ^          ^             ^                   ^
     |          |             |                   |
     +----------+-------------+-------------------+------- These are FIELDS (columns)
```

---

## What ServiceNow Stores About Every Table

When you create a table, ServiceNow automatically adds some **system fields** you did not ask for. You will see them on every table.

| Field name | Label | What it means |
|---|---|---|
| `sys_id` | Sys ID | A unique 32-character code for this row. Like a fingerprint. |
| `sys_created_on` | Created | The date and time the record was created. |
| `sys_created_by` | Created by | The username of the person who created it. |
| `sys_updated_on` | Updated | The last date and time it was changed. |
| `sys_updated_by` | Updated by | Who changed it last. |
| `sys_mod_count` | Mod count | How many times the record has been saved. |

> **Sys ID** is the most important one. Every record has a unique Sys ID. Reference fields (see below) store the Sys ID of the record they point to.

---

## Field Types You Will Use Most

Every field has a **type**. The type decides what kind of data the field can hold.

| Type | What it holds | Example |
|---|---|---|
| String | Short text | "Alice" |
| Integer | A whole number | 42 |
| Decimal | A number with a dot | 3.75 |
| Boolean | True or false | true |
| Date | A date only | 2026-04-23 |
| Date/Time | A date **and** a time | 2026-04-23 14:30:00 |
| Choice | A value picked from a short fixed list | "Active" / "Inactive" |
| Reference | A pointer to a record in **another** table | `DEPT0005` (pointing to u_org_department) |
| HTML | Rich text (with formatting) | "Hello **world**" |
| Journal Input | A field that keeps a history of comments | "2026-04-23 Alice: fixed" |

---

## Reference Fields — The Most Important Thing To Understand

A **reference field** is a field whose value is "the sys_id of another record." It turns flat data into a tree.

**Mermaid diagram**:

```mermaid
flowchart LR
    EMP["u_org_employee<br/>EMP0001 (Alice)"]
    DEPT["u_org_department<br/>DEPT0005 (HR)"]
    COMP["u_org_company<br/>COMP0001 (Nebula Tech Holdings)"]
    EMP -- "department field<br/>(Reference)" --> DEPT
    DEPT -- "company field<br/>(Reference)" --> COMP
```

**ASCII diagram**:

```text
  u_org_employee              u_org_department            u_org_company
  +---------+                 +----------+                +----------+
  | EMP0001 |--department---->| DEPT0005 |---company----->| COMP0001 |
  +---------+                 +----------+                +----------+
   (Alice)                       (HR)                  (Nebula Tech Holdings)

  Alice's record has a "department" field that POINTS TO HR.
  HR's record has a "company" field that POINTS TO Nebula Tech Holdings.
```

---

## OOB First, Custom Only When Needed

ServiceNow already ships with many useful tables. Creating a new table when one already exists causes pain later (other platform features will not recognize your new table). **Rule**: if an OOB table describes the real-world thing, **extend** it with custom fields instead of creating a new table.

| Real-world thing | OOB table we use | Add custom fields? |
|---|---|---|
| Company | `core_company` | Yes — a few `u_*` fields like `u_short_name`, `u_company_type`, `u_in_org_grc` |
| Department | `cmn_department` | Yes — a few `u_*` fields |
| Employee / user | `sys_user` | Yes — a few `u_*` fields |
| GRC scope record | `sn_grc_profile` | Rarely; already flexible |
| Policy | `sn_compliance_policy` | Rarely |
| Control | `sn_compliance_control` | Rarely |
| Risk | `sn_risk_risk` | Rarely |
| Audit engagement | `sn_audit_engagement` | Rarely |

**Custom tables** (prefix `u_org_*`) are only used when no OOB fit exists — for example `u_org_position` (job roles), `u_org_wfh_request`, `u_org_policy_violation`, `u_org_investigation`.

### Naming Rules

| What | Example | Meaning |
|---|---|---|
| Custom table | `u_org_position` | `u_` = custom; `org_` = this project's prefix |
| Custom field on OOB table | `u_short_name` on `core_company` | `u_` = custom field added to OOB table |
| OOB table (do not invent a copy) | `sys_user`, `core_company`, `cmn_department` | No `u_` — ServiceNow made it |
| OOB field (use as-is) | `name`, `email`, `active`, `parent` | No `u_` — already there |

> **OOB (out-of-the-box)** = "comes with ServiceNow by default; you did not add it."
> **Extend (with custom fields)** = "add new columns to an existing OOB table via the Dictionary." Do *not* confuse this with table inheritance (where a new child table inherits all parent fields) — both are called "extending" but they are different.

---

## Auto-Number Fields — Why Records Look Like `EMP0001`

ServiceNow can generate a short ID for every new record. The format comes from a record in the `sys_number` table.

**ASCII diagram**:

```text
  sys_number record for u_org_employee
  +--------------+-----------+--------+----------+
  | table        | prefix    | number | padding  |
  +--------------+-----------+--------+----------+
  | u_org_employee | EMP     | 1      | 4        |
  +--------------+-----------+--------+----------+
                        |       |         |
                        |       |         +--> 4 digits of zero-padding
                        |       +----> starts at 1 and goes up
                        +-------------> prefix letters for every ID

  First record  -> EMP0001
  Second record -> EMP0002
  Third record  -> EMP0003
  ...
```

In this project the prefixes are fixed. The full list lives in `GLOSSARY.md` and in Technical concept `30-number-maintenance.md`.

---

## How Tables Connect To Everything Else

Almost every ServiceNow feature is built on top of tables:

```mermaid
flowchart TD
    T["Table + Fields<br/>(the foundation)"]
    T --> F["Form<br/>(how you view and edit 1 record)"]
    T --> L["List<br/>(how you view many records)"]
    T --> BR["Business Rule<br/>(server script triggered on a table)"]
    T --> CS["Client Script<br/>(browser script on a table's form)"]
    T --> ACL["ACL<br/>(who can see/edit this table)"]
    T --> R["Report / Dashboard<br/>(charts built from the table)"]
    T --> IS["Import Set<br/>(loads data into the table)"]
```

**ASCII version**:

```text
                      +---------------------+
                      |  TABLE + FIELDS     |
                      |   (foundation)      |
                      +----------+----------+
                                 |
       +---------+---------+-----+-----+---------+---------+
       |         |         |           |         |         |
     FORM      LIST      BR          CS         ACL    REPORT / DASHBOARD
   (1 record)(many)   (server)    (browser)  (security)
                                                          \
                                                           IMPORT SET (loads data)
```

So — if you understand tables and fields, every other ServiceNow lesson becomes easier.

---

## Small Hands-On Preview

This is not a story — just a preview. Don't do the steps yet.

1. Go to **System Definition → Tables**.
2. Click **New**.
3. Name the table `Org Employee`. ServiceNow will suggest the internal name `u_org_employee`.
4. Add fields: `first_name` (String), `email` (String), `department` (Reference to `u_org_department`), `active` (Boolean).
5. Save.

That's it — you just built a table with five fields (plus six free system fields).

---

## What To Remember

1. A **table** is a spreadsheet inside ServiceNow.
2. A **field** is one column of that spreadsheet.
3. Every record has a unique **sys_id** (and often an auto-number like `EMP0001`).
4. A **reference field** points to a record in another table — that is how hierarchies are built.
5. Custom names start with `u_` and in this project with `u_org_`.
6. Every other ServiceNow feature (forms, lists, ACLs, reports, imports) sits on top of a table.

---

## Where This Concept Is Used

See `CONCEPT-STORY-MAP.md` → row `Technical/02-tables-and-fields`. The first story that practices this concept is **STRY0001** (Load Company Data).

---

## Want To Test Yourself?

Go to `Interview-Questions/Technical-Interview-Questions.md` → section **02. Tables and Fields** for 15+ questions with answers.
