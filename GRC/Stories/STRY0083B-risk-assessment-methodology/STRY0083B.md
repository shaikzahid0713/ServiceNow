# STRY0083B

## Name

Risk Assessment Methodology — documented baseline and platform configuration record.

---

## Description

The risk methodology is the formal, board-approved document that says: how we score likelihood and impact, how we compute residual, how we set appetite, who assesses, who approves, how often, and what evidence is required. STRY0077, 0078, 0080, 0082, 0084, and 0085 implement those rules in code; this story consolidates them into a single, versioned methodology record that can be handed to an auditor or a new analyst on day one.

The story produces three artefacts: a `u_org_risk_methodology` table holding the current and historical methodology versions, a published reference document attached to the current version, and a server-side helper that downstream stories (and the heat-map / report stories) call to ask "what version of the methodology was in effect on date X?". Methodology is effective-dated, supersession-based (never overwritten), and tied to every assessment and event so an auditor can always reconstruct which scale applied to which decision.

---

## Prerequisites

| # | Prerequisite | Why |
|---|---|---|
| 1 | STRY0077 + STRY0078 complete | Inherent and residual formulas exist in code (this story documents and version-stamps them). |
| 2 | STRY0080 complete | Appetite model exists (referenced by methodology). |
| 3 | STRY0083 complete | Profile model exists (methodology can be scoped per profile chain). |

---

## Acceptance Criteria

- [ ] **AC1** — Update Set `STRY0083B Risk Assessment Methodology` current.

- [ ] **AC2 — Methodology table.** `u_org_risk_methodology` (label `Risk Assessment Methodology`, Global scope, no parent) with columns:
  - `number` — auto, prefix `RAM`, padding 4.
  - `u_version` — String 20 (mandatory; semantic version like `1.0.0`).
  - `u_state` — Choice: `draft`, `approved`, `superseded`. Default `draft`.
  - `u_effective_from`, `u_effective_to` — Date. `u_effective_from` mandatory; `u_effective_to` empty = current.
  - `u_likelihood_scale_weights` — String 60 (snapshot of `sn_org_grc.likelihood_scale_weights` at approval time).
  - `u_impact_scale_weights` — String 60 (snapshot of `sn_org_grc.impact_scale_weights`).
  - `u_inherent_band_thresholds` — String 60 (snapshot of `sn_org_grc.inherent_band_amber_min` + `sn_org_grc.inherent_band_red_min`).
  - `u_residual_band_thresholds` — String 60 (snapshot of `sn_org_grc.residual_band_amber_min` + `sn_org_grc.residual_band_red_min`).
  - `u_control_factor_map` — String 200 (snapshot of STRY0078 AC3 effectiveness-to-factor map).
  - `u_default_appetite_threshold` — Integer (snapshot of `sn_org_grc.appetite_default_threshold`).
  - `u_assessment_review_cadence_days` — Integer (snapshot of `sn_org_grc.risk_review_default_days`; default 365).
  - `u_assessment_due_days` — Integer (snapshot of STRY0085's 45-day default).
  - `u_proposed_by` — Reference to `sys_user`. Defaults to `gs.getUserID()` on insert.
  - `u_approved_by` — Reference to `sys_user`. Stamped on `draft → approved`.
  - `u_approved_at` — Date/Time. Stamped on `draft → approved`.
  - `u_notes` — String 4000.

- [ ] **AC3 — Document attachment.** Each row must carry at least one PDF or DOCX attachment when `u_state = approved`. Save to `approved` is rejected with: `An approved methodology must have at least one attached document.` if no attachment is present.

- [ ] **AC4 — Snapshot on approval.** On `draft → approved`, the platform must:
  - Read every property listed in AC2 from `sys_properties` and copy the live value into the corresponding `u_*` field. The methodology row is the immutable record of what the property values were at that moment.
  - Set `u_approved_by`, `u_approved_at`.
  - Find any other row with `u_state = approved` and `u_effective_to IS NULL` and supersede it: set its state to `superseded` and `u_effective_to = today - 1`.
  - Audit-log entry `Risk methodology approved`.

- [ ] **AC5 — Uniqueness.** At most one row may have `u_state = approved` AND `u_effective_to IS NULL` at any time. Violations rejected with: `Another approved methodology version is already current.`

- [ ] **AC6 — Effective-from validation.** On insert, `u_effective_from >= today`. On update of an approved row, the field is read-only.

- [ ] **AC7 — Approval role.** Only `sn_org_grc.risk_committee` or `sn_org_grc.admin` may transition `draft → approved`. Other roles rejected with: `Methodology approval requires the risk_committee role.`

- [ ] **AC8 — Approved-row immutability.** Once `u_state = approved`, ALL fields except `u_effective_to` and `u_state` are read-only for everyone except `sn_org_grc.admin`. Edit attempts rejected with: `Approved methodology fields are locked. Submit a new version to change them.`

- [ ] **AC9 — Cross-stamp on every assessment + event.** Two new fields, populated by the platform (read-only on the form):
  - `sn_risk_risk_assessment.u_methodology_version` — String 20.
  - `u_org_risk_event.u_methodology_version` — String 20.
  Stamped on insert from the current approved methodology's `u_version`. If no current approved row exists at insert time, the field is set to `unknown` and one warning per record is logged. Stamps are immutable after insert.

- [ ] **AC10 — Reusable helper.** Server-side helper `getMethodologyAt(date)` returns the methodology row whose `u_state = approved` AND `u_effective_from <= date` AND (`u_effective_to IS NULL` OR `u_effective_to >= date`). Returns `null` and logs a warning if no row matches. Bad input (non-date) returns `null` without throwing.

- [ ] **AC11 — UI.** A list view + form for `u_org_risk_methodology` is available under Org-GRC → Risk → Methodology. Drafts are editable; approved rows are read-only per AC8.

- [ ] **AC12 — Seed.** A one-time data load (attached to the Update Set, idempotent) inserts a `1.0.0` row in `approved` state with `u_effective_from = today`, snapshotting current property values. The accompanying methodology document is attached.

- [ ] **AC13 — Audit.** Every insert, transition, and edit writes `u_org_audit_log` with reason `Risk methodology <action>`. Audit failures must not block the operation.

- [ ] **AC14 — Resilience.** Helper failures or missing seed must not break STRY0084 / STRY0086 inserts; they fall back to the documented `unknown` stamp.

- [ ] **AC15 — Scope.** OOB risk assessment / risk event records (`u_in_org_grc = false`) do not get `u_methodology_version` stamped.

- [ ] **AC16** — Update Set marked **Complete** containing the table, fields, snapshot logic, helper, seed `1.0.0` row + document, audit, UI.

---

## Estimated Hours

**Complexity**: Medium
**Hours**: 3h–4h.

---

## Testing Steps

| # | Behaviour under test | Step | Expected | Pass/Fail |
|---|---|---|---|---|
| 1  | AC2 | Inspect dictionary. | All fields exist. | |
| 2  | AC12 | Inspect rows after seed. | One `1.0.0` row in `approved`. Attached document visible. | |
| 3  | AC3 (negative) | Create a draft `1.1.0`, no attachment, try to approve. | Rejected with the AC3 message. | |
| 4  | AC4 | Attach a document and approve. | Snapshot fields populated from current property values; previous `1.0.0` superseded; `u_effective_to = today - 1`. | |
| 5  | AC5 | Try to approve another draft while `1.1.0` is current. | Rejected with the AC5 message. | |
| 6  | AC6 | Try to insert a draft with `u_effective_from = yesterday`. | Rejected. | |
| 7  | AC7 (negative) | Impersonate compliance_analyst. Try to approve. | Rejected with the AC7 message. | |
| 8  | AC8 | As compliance_analyst, edit `u_likelihood_scale_weights` on the approved row. | Rejected with the AC8 message. | |
| 9  | AC9 | Insert a new in-scope risk assessment after step 4. | `u_methodology_version = 1.1.0`. | |
| 10 | AC9 | Insert a new in-scope risk event. | `u_methodology_version = 1.1.0`. | |
| 11 | AC9 (immutable) | Try to edit `u_methodology_version` on the assessment. | Rejected (read-only). | |
| 12 | AC9 (no current) | Set the current row's `u_state = superseded` manually as admin. Insert a new assessment. | `u_methodology_version = unknown`; warning logged. (Restore.) | |
| 13 | AC10 | Call helper for `today + 7`. | Returns the current approved row. | |
| 14 | AC10 | Call helper for a date 5 years in the past. | Returns `null` + warning. | |
| 15 | AC11 | Open the methodology list view. | Both rows visible (current + superseded). | |
| 16 | AC13 | Filter audit log on `Risk methodology`. | Entries for insert, approve, supersede. | |
| 17 | AC15 | Insert an OOB assessment. | `u_methodology_version` not stamped. | |
| 18 | AC16 | Mark Update Set **Complete**. | State = Complete. | |

---

## Applicable Concepts

| Concept | File |
|---|---|
| Tables and Fields | `Concepts/Technical/02-tables-and-fields.md` |
| Approval Workflows | `Concepts/Technical/23-approval-workflows.md` |
| Risk Methodology | `Concepts/HR-GRC/20-risk-methodology.md` |

---

## Business Requirement (the "Why")

The first thing an external auditor asks is "show me your risk methodology." Pointing them at half a dozen system properties and a few business rules is not an answer. A versioned, board-approved methodology record — with a snapshot of every numeric input it relied on, an attached human-readable document, and a stamp on every downstream assessment and event — is the difference between "we have controls" and "we can prove we have controls." Effective-dating means past assessments remain interpretable even as the methodology evolves.
