# Technical Concept 12: Scheduled Jobs

> **Goal of this concept**: After reading this, you will know what a **Scheduled Job** is, how ServiceNow runs it automatically on a time schedule, and how this project uses scheduled jobs for daily scans, weekly hygiene checks, and monthly KRI calculations.

---

## The Big Idea (In One Sentence)

A **Scheduled Job** (also called a Scheduled Script Execution) is a script that ServiceNow runs automatically at a set time — like an alarm clock for code.

> **Automatically** = no human presses a button; the platform does it by itself.

---

## Picture 1 — The Alarm Clock Model

**Mermaid diagram**:

```mermaid
flowchart LR
    CLOCK["System Clock<br/>(checks every minute)"] --> CHECK{"Is it time<br/>to run?"}
    CHECK -->|"No"| WAIT["Wait"]
    CHECK -->|"Yes"| RUN["Run the Script"]
    RUN --> LOG["Write to Audit Log"]
    RUN --> ACTION["Take Action<br/>(create records, send emails, etc.)"]
```

**ASCII diagram**:

```text
  EVERY MINUTE:
    Platform checks: "Is a scheduled job due right now?"
    |
    +-- No  --> sleep and check again next minute
    |
    +-- Yes --> run the script
                  |
                  +--> create/update records
                  +--> send notifications
                  +--> write audit log entries
```

---

## Repeat Intervals This Project Uses

| Interval | Example jobs in this project |
|---|---|
| Daily (e.g. 02:00 AM) | Overdue finding scan, compliance score recompute, CM alert evaluation |
| Weekly (e.g. Monday 01:00) | Scope hygiene scan, data integrity check, linkage gap scan |
| Monthly (1st of month, 02:30) | KRI observation inserts, executive snapshot |
| Annual (first weekday of new year) | Annual GRC report auto-generation |

---

## Picture 2 — Scheduled Job Record

**ASCII diagram**:

```text
  Scheduled Job: "Org-GRC Daily Overdue Scan"
  +---------------------------------------------------+
  | Name:      Org-GRC Daily Overdue Scan             |
  | Run as:    System (admin-level permissions)       |
  | Run:       Daily                                  |
  | Time:      02:00 instance time                    |
  | Active:    true                                   |
  | Script:    --- see script field ---               |
  +---------------------------------------------------+

  Script (inside the job):
    var gr = new GlideRecord("sn_audit_finding");
    gr.addQuery("u_in_org_grc", true);
    gr.addQuery("u_state", "!=", "closed");
    gr.addQuery("u_due_date", "<", gs.nowDateTime());
    gr.query();
    while (gr.next()) {
        gr.u_overdue = true;
        gr.update();
    }
```

---

## Sub-Production Safety Rule

In this project, all scheduled jobs that send notifications check:

```text
  if (gs.getProperty("glide.installation.production") != "true") {
      // redirect email to test recipient; do not send real emails
  }
```

This stops test jobs on development or staging instances from emailing real users.

---

## Idempotency Rule

> **Idempotent** = running it twice produces the same result as running it once.

Every scheduled job in this project checks: "Has this job already processed this record today (or this week, or this month)?" If yes — skip it. This prevents:
- Duplicate observation rows for KRIs.
- Duplicate overdue flags being re-set.
- Duplicate notifications being sent.

The check is usually: "Does a record already exist with today's date AND this source record's sys_id?"

---

## What To Remember

1. A Scheduled Job is a **script on a timer** — it runs without any human pressing a button.
2. It runs **server-side** under elevated permissions (system user).
3. Always make jobs **idempotent** so re-running them doesn't create duplicates.
4. Always guard with `u_in_org_grc = true` to stay in project scope.
5. Always guard sub-production instances against sending real emails.
6. The `sys_trigger` table in ServiceNow stores all scheduled jobs.

---

## Where This Concept Is Used

See `CONCEPT-STORY-MAP.md` → row `Technical/12-scheduled-jobs.md`. Used in 31 stories across Phases 2-5 wherever time-based automation is needed.

---

## Want To Test Yourself?

Go to `Interview-Questions/Technical-Interview-Questions.md` → section **12. Scheduled Jobs** for questions with answers.
