# Technical Concept 06: GlideRecord API

> **Goal of this concept**: After reading this, you will know how to read, create, update, and delete records using the **GlideRecord** API — the most important server-side tool in ServiceNow.

---

## The Big Idea (In One Sentence)

**GlideRecord** is a JavaScript object that lets your server-side scripts talk to any ServiceNow table — like a conversation between your code and the database.

---

## Picture 1 — GlideRecord Is a Cursor

**ASCII diagram**:

```text
  Table: sn_audit_finding (30 rows)
  +---------+---------------+-----------+
  | number  | short_desc    | u_state   |
  +---------+---------------+-----------+
  | FND0001 | Missing sign-off | open    |  <-- cursor here (row 1)
  | FND0002 | No training   | closed    |
  | FND0003 | WFH cap breach| open      |
  | ...     | ...           | ...       |
  +---------+---------------+-----------+

  GlideRecord.next() moves cursor to next row.
  GlideRecord.getValue("short_desc") reads the column in the current row.
```

---

## The Four Core Operations

### 1. READ — Query records

```text
  var gr = new GlideRecord("sn_audit_finding");
  gr.addQuery("u_in_org_grc", true);
  gr.addQuery("u_state", "open");
  gr.query();                   // send the query to the database
  while (gr.next()) {           // loop through each matching row
      gs.log(gr.getValue("number"));   // print the finding number
  }
```

### 2. CREATE — Insert a new record

```text
  var gr = new GlideRecord("u_org_audit_log");
  gr.initialize();              // prepare a blank new record
  gr.setValue("u_action", "Risk profile changed");
  gr.setValue("u_table", "sn_risk_risk");
  gr.setValue("u_record_id", riskSysId);
  gr.insert();                  // save to database; returns the new sys_id
```

### 3. UPDATE — Change an existing record

```text
  var gr = new GlideRecord("sn_audit_finding");
  if (gr.get(findingSysId)) {   // get one record by sys_id
      gr.setValue("u_state", "overdue");
      gr.setValue("u_overdue_days", dayCount);
      gr.update();              // save changes
  }
```

### 4. DELETE — Remove a record

```text
  var gr = new GlideRecord("u_org_kri_observation");
  gr.addQuery("u_indicator", indicatorSysId);
  gr.addQuery("u_observed_month", thisMonth);
  gr.query();
  while (gr.next()) {
      gr.deleteRecord();        // remove each matched row
  }
```

---

## addQuery vs. addEncodedQuery

| Method | Use when | Example |
|---|---|---|
| `addQuery(field, value)` | Simple equality | `gr.addQuery("u_state", "open")` |
| `addQuery(field, operator, value)` | Comparison | `gr.addQuery("u_due_date", "<", today)` |
| `addEncodedQuery(string)` | Complex query from URL | `gr.addEncodedQuery("u_in_org_grc=true^u_stateINopen,overdue")` |

---

## getValue vs. Direct Field Access

| Style | Example | When to use |
|---|---|---|
| `gr.getValue("field")` | Returns a **String** | Always safe; use in scripts |
| `gr.field_name` | Returns a GlideElement object | Avoid in scripts — can give unexpected types |

> **Rule**: always use `gr.getValue("field_name")` in scripts. Only use `gr.field_name` in display Business Rules where you need to set `g_form` values.

---

## Idempotency Pattern

Before creating a record, check if it already exists:

```text
  var existing = new GlideRecord("u_org_kri_observation");
  existing.addQuery("u_indicator", indicatorSysId);
  existing.addQuery("u_observed_month", thisYearMonth);
  existing.query();
  if (existing.next()) {
      // already exists — skip
      return;
  }
  // safe to insert now
  var newRec = new GlideRecord("u_org_kri_observation");
  newRec.initialize();
  // ... set fields ...
  newRec.insert();
```

---

## What To Remember

1. `new GlideRecord("table_name")` opens a connection to a table.
2. `addQuery()` adds WHERE conditions; `query()` executes.
3. `next()` moves to the next matching row — use in a `while` loop.
4. Use `getValue()` to read fields; `setValue()` to change them.
5. `insert()` = create; `update()` = save changes; `deleteRecord()` = remove.
6. Always check for existing records before inserting (idempotency).

---

## Where This Concept Is Used

See `CONCEPT-STORY-MAP.md` → row `Technical/06-gliderecord.md`. Used explicitly in STRY0168 and implicitly in every script across all 171 stories.

---

## Want To Test Yourself?

Go to `Interview-Questions/Technical-Interview-Questions.md` → section **06. GlideRecord API** for questions with answers.
