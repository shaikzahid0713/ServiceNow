# Technical Concept 10: Events and the Event Registry

> **Goal of this concept**: After reading this, you will know what a ServiceNow **Event** is, how events decouple (separate) the thing that happens from the reaction to it, and how this project uses events for cross-module integration flows.

---

## The Big Idea (In One Sentence)

An **Event** is a named signal that one part of the platform fires to say "something happened" — and other parts (notifications, script actions) listen and react.

> **Decouple** = "separate." The code that fires the event does not know or care what happens next. The listeners handle the rest.

---

## Picture 1 — Event Is Like a Loudspeaker Announcement

**ASCII diagram**:

```text
  WITHOUT events (tight coupling — bad):
  Business Rule fires notification + creates record + updates score
  = one script doing three different jobs = hard to change

  WITH events (loose coupling — good):
  Business Rule says: gs.eventQueue("org.grc.policy.violation.raised", current, ...)
       |
       +---> Notification listener: sends email to Risk Manager
       +---> Script Action listener: creates risk event record
       +---> Script Action listener: logs to u_org_audit_log
```

**Mermaid diagram**:

```mermaid
flowchart LR
    BR["Business Rule<br/>fires event"] --> EQ["Event Queue<br/>(sysevent table)"]
    EQ --> N["Notification<br/>(email to risk manager)"]
    EQ --> SA1["Script Action<br/>(create risk event)"]
    EQ --> SA2["Script Action<br/>(audit log entry)"]
```

---

## How To Fire an Event

Inside any server script (Business Rule, Script Include, Scheduled Job):

```text
  gs.eventQueue(
      "org.grc.finding.overdue",   // event name (must exist in Event Registry)
      current,                      // the record that triggered it (current GlideRecord)
      current.assigned_to,          // parm1 (optional extra data)
      current.u_due_date            // parm2 (optional extra data)
  );
```

---

## The Event Registry

Before firing an event, its name must be registered in the **Event Registry** (`sys_event_registry`). Registration gives the event a:
- **Name** (e.g. `org.grc.policy.violation.raised`)
- **Description** (human-readable)
- **Fired from** table

**This project's event naming pattern**: `org.grc.<module>.<thing>.<past-tense-verb>`

Examples:
| Event name | Fired when |
|---|---|
| `org.grc.policy.violation.raised` | A compliance issue reaches Critical severity |
| `org.grc.attestation.campaign.refusal.breach` | An attestation campaign refusal rate passes threshold |
| `org.grc.finding.overdue` | An audit finding passes its due date |
| `org.grc.risk.appetite.breach` | A risk's residual score crosses the appetite threshold |
| `org.grc.employee.activated` | An employee record moves to Active status |
| `org.grc.employee.terminated` | An employee record moves to Terminated |

---

## Script Actions — The Listeners

A **Script Action** (`sys_script_action`) listens for a specific event name and runs a script when it fires.

```text
  Script Action: "Create risk event on policy violation"
  +-------------------------------------------+
  | Event name: org.grc.policy.violation.raised|
  | Script:                                   |
  |   var current = event.data;               |
  |   // create u_org_risk_event record ...   |
  +-------------------------------------------+
```

---

## Key Difference: Event vs. Business Rule

| | Business Rule | Event + Script Action |
|---|---|---|
| **When** | Synchronous — same transaction | Asynchronous — next available run |
| **Coupling** | Tight (one script does everything) | Loose (separated by event name) |
| **Best for** | Immediate data changes on the same record | Cross-table, cross-module reactions |

---

## What To Remember

1. An Event is a **named signal** fired with `gs.eventQueue(...)`.
2. Events are **asynchronous** — listeners run later, not in the same database transaction.
3. Register every event name in the **Event Registry** before using it.
4. **Notifications** and **Script Actions** are the two types of listeners.
5. Events keep different modules **loosely coupled** — PCM fires an event; Risk listens.

---

## Where This Concept Is Used

See `CONCEPT-STORY-MAP.md` → row `Technical/10-events.md`. Used in STRY0140, STRY0151, STRY0153, STRY0154 for cross-module integration flows in Phase 5.

---

## Want To Test Yourself?

Go to `Interview-Questions/Technical-Interview-Questions.md` → section **10. Events** for questions with answers.
