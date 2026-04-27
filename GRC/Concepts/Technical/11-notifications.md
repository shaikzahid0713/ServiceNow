# Technical Concept 11: Notifications

> **Goal of this concept**: After reading this, you will know what a ServiceNow **Notification** is, how it decides who receives it, what an email template is, and how this project uses notifications for attestation reminders, overdue findings, and escalation alerts.

---

## The Big Idea (In One Sentence)

A **Notification** is a rule that tells ServiceNow to send an email (or SMS, push) automatically when a specific thing happens on a specific table.

> **Automatically** = no human presses Send; the platform fires it.
> **Rule** = a record stored in `sysevent_email_action` that says "when X happens on table Y, send to Z."

---

## Picture 1 — Notification Trigger Chain

**Mermaid diagram**:

```mermaid
flowchart LR
    SAVE["Record saved<br/>(e.g. finding overdue)"] --> EVENT["Event fired<br/>org.grc.finding.overdue"]
    EVENT --> NOTIF["Notification rule<br/>matches event"]
    NOTIF --> WHO["Who receives?<br/>(field value / group / role)"]
    NOTIF --> WHAT["Email template<br/>(subject + body)"]
    WHO --> EMAIL["Email sent to recipient"]
    WHAT --> EMAIL
```

**ASCII diagram**:

```text
  Record saved (state → overdue)
       |
       v
  Event fired: "org.grc.finding.overdue"
       |
       v
  Notification rule looks for:
    - Table: sn_audit_finding
    - Event: org.grc.finding.overdue
    - Active: true
       |
       +--> WHO?  field: assigned_to
       |          group: Audit Team
       |
       +--> WHAT? Subject: "[Org-GRC] Finding ${number} is overdue"
                  Body:    "Finding ${short_description} due on ${u_due_date}..."
       |
       v
  Email delivered to inbox
```

---

## Notification Record: Key Fields

| Field | What it means |
|---|---|
| **Name** | Friendly label for the notification |
| **Table** | Which table triggers this notification |
| **When to send** | "Event is fired" or "Record inserted/updated" |
| **Event name** | Which `sys_event` key to listen for (e.g. `org.grc.finding.overdue`) |
| **Condition** | Extra filter so it only fires for the right records |
| **Send to** | Who gets the email: a field reference, a group, a role |
| **Email template** | The reusable subject + body template |

---

## Email Templates vs. Inline Content

| Approach | When to use |
|---|---|
| **Email template** (reusable) | When multiple notifications share the same layout |
| **Inline content** (in the notification itself) | For one-off, simple messages |

In this project, all notifications reference a shared **email template** so that look-and-feel changes (company logo, footer) only need to happen in one place.

---

## Template Variables

Inside a template body, you reference record fields using `${field_name}`:

```text
  Subject: [Org-GRC] Finding ${number} is OVERDUE

  Body:
  Dear ${assigned_to.first_name},

  Finding ${number}: ${short_description}
  Original due date: ${u_due_date}
  Overdue by: ${u_overdue_days} day(s)

  Please take action immediately.
  -- Org-GRC Automated Notification
```

---

## Sub-Production Guard

All notifications in this project have a condition that redirects email to a test address on non-production instances:

```text
  if (gs.getProperty("glide.installation.production") != "true") {
      // route to: org-grc-test@nebula-tech.example.com
  }
```

---

## Notification Naming Convention in This Project

All notifications use the prefix `[Org-GRC]` in the subject so users can filter them easily in their inbox.

---

## What To Remember

1. A Notification is a **rule**, not code — you configure it through a form.
2. It fires when an **event** is raised OR when a record changes.
3. **Who receives** it is controlled by field references, groups, or roles.
4. **What they get** is controlled by an email template with `${field}` variables.
5. Always guard non-production instances so real users are not emailed during testing.

---

## Where This Concept Is Used

See `CONCEPT-STORY-MAP.md` → row `Technical/11-notifications.md`. Used in 18 stories across Phases 2–5 for reminders, escalations, and status alerts.

---

## Want To Test Yourself?

Go to `Interview-Questions/Technical-Interview-Questions.md` → section **11. Notifications** for questions with answers.
