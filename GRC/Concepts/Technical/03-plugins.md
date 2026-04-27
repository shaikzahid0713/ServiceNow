# Technical Concept 03: Plugin Activation

> **Goal of this concept**: After reading this, you will know what a **plugin** is in ServiceNow, how to activate one, and which plugins this project requires.

---

## The Big Idea (In One Sentence)

A **plugin** is a pre-built bundle of tables, scripts, and configuration that adds a new feature set to ServiceNow — like installing an app on your phone.

---

## Picture 1 — Plugin Is a Pre-Built Box

**ASCII diagram**:

```text
  BASE ServiceNow (no GRC)
  +----------------------------+
  | sys_user, cmn_department   |
  | Incident, Change, Problem  |
  | (no GRC tables at all)     |
  +----------------------------+

  AFTER activating GRC plugins:
  +----------------------------+
  | sn_compliance_policy       |  <-- PCM plugin
  | sn_compliance_control      |  <-- PCM plugin
  | sn_risk_risk               |  <-- Risk plugin
  | sn_risk_advanced_indicator |  <-- Advanced Risk plugin
  | sn_audit_engagement        |  <-- Audit plugin
  | sn_audit_finding           |  <-- Audit plugin
  +----------------------------+
```

---

## How To Activate a Plugin

1. Go to **System Definition → Plugins** (or search "Plugins" in the nav bar).
2. Search for the plugin name.
3. Click **Activate / Upgrade**.
4. Wait — activation can take several minutes for large plugins.
5. Verify by checking that the plugin's tables now appear in System Definition → Tables.

> **PDI limitation**: Some premium plugins are not available on a free Personal Developer Instance. Check the ServiceNow Store or your instance's plugin list before starting.

---

## Plugins Required by This Project

| Plugin name | Plugin ID | What it adds |
|---|---|---|
| GRC: Policy and Compliance Management | `com.sn_compliance` | Policies, controls, attestations, citations |
| GRC: Risk Management | `com.sn_risk` | Risk register, risk appetite, risk events |
| GRC: Advanced Risk | `com.sn_risk_advanced` | KRI indicators, observations, scenarios |
| GRC: Audit Management | `com.sn_audit` | Engagements, workpapers, findings |
| GRC: Advanced Audit | `com.sn_audit_advanced` | Continuous monitoring, quality review |

---

## Dependency Order

```text
  Must activate in this order:
  1. GRC: Policy and Compliance Management
  2. GRC: Risk Management
  3. GRC: Advanced Risk         (requires Risk plugin)
  4. GRC: Audit Management
  5. GRC: Advanced Audit        (requires Audit plugin)
```

---

## Verification After Activation (STRY0002)

After activating all plugins, verify:
- [ ] `sn_compliance_policy` table exists and has records from demo data (or is empty).
- [ ] `sn_risk_risk` table exists.
- [ ] `sn_risk_advanced_indicator` table exists.
- [ ] `sn_audit_engagement` table exists.
- [ ] Application navigator shows GRC module groups.

---

## What To Remember

1. A plugin is a **pre-built feature bundle** — don't create these tables manually.
2. Activate plugins in **dependency order** (foundations first).
3. After activation, **verify** the tables exist before building on top of them.
4. On a PDI, check which plugins are available — not all premium ones are free.
5. Plugin activation is usually **not reversible** — think before activating.

---

## Where This Concept Is Used

See `CONCEPT-STORY-MAP.md` → row `Technical/03-plugins.md`. Used in STRY0131 (continuous monitoring configuration requires Advanced Audit plugin).

---

## Want To Test Yourself?

Go to `Interview-Questions/Technical-Interview-Questions.md` → section **03. Plugins** for questions with answers.
