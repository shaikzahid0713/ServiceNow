# HR-GRC Concept 01: What Is HR-GRC?

> **Goal of this concept**: After reading this, you will know what **HR-GRC** means, why it exists, how it is different from regular GRC, and what the three pillars (PCM, Risk, Audit) look like when applied to **people and the organization**.

---

## The Big Idea (In One Sentence)

**HR-GRC** is the practice of applying **Governance, Risk, and Compliance** to the people side of an organization — employees, departments, companies — so that the organization stays safe, fair, and follows the law.

> **Governance** = the rules that decide how an organization is run.
> **Risk** = things that could go wrong.
> **Compliance** = following rules and laws.
> **HR (Human Resources)** = the team that handles employees — hiring, paying, training, and letting them go.

---

## Why "HR-GRC" And Not Just "GRC"?

Regular GRC often talks about risks in a general way: "data breach," "system outage," "regulatory fine." HR-GRC is different because every rule, every risk, and every audit is about **a person, a team, or a company in the group**.

| Regular GRC example | HR-GRC example |
|---|---|
| Risk: "System might go down" | Risk: "A key engineer might quit suddenly" |
| Policy: "Encrypt customer data" | Policy: "An employee can Work From Home only 2 days per month" |
| Audit: "Review our firewall config" | Audit: "Check that all payroll records match US labor law" |
| Control: "Firewall blocks port 22" | Control: "Every new hire finishes anti-harassment training in 30 days" |

> **Payroll** = the record of who gets paid, how much, and when.
> **Anti-harassment training** = lessons that teach employees what kinds of behavior are not allowed at work.

---

## Picture 1 — Where HR-GRC Sits

**Mermaid diagram**:

```mermaid
flowchart TD
    ORG["The Organization<br/>(3 companies, 30 departments, 500 employees)"]
    ORG --> HR["HR Operations<br/>(hiring, pay, training, leave)"]
    ORG --> HRGRC["HR-GRC<br/>(policies, risks, audits of the people side)"]
    HRGRC --> PCM["Pillar 1: PCM<br/>Policy & Compliance Management"]
    HRGRC --> RISK["Pillar 2: Risk + Advanced Risk"]
    HRGRC --> AUDIT["Pillar 3: Audit + Advanced Audit"]
```

**ASCII diagram**:

```text
                    THE ORGANIZATION
              (3 companies, 30 depts, 500 employees)
                          |
              +-----------+------------+
              |                        |
       HR OPERATIONS               HR-GRC
       (day-to-day HR)     (governance of the people side)
                                      |
                     +----------------+------------------+
                     |                |                  |
                   PCM              RISK               AUDIT
             (Policy & Compliance)  (+ Advanced)    (+ Advanced)
```

So HR-GRC **does not replace HR Operations**. HR handles day-to-day things (hiring, payslips, leave). HR-GRC makes sure those things follow the rules, manage risks, and pass audits.

---

## The Three Pillars In Plain English

### Pillar 1 — PCM (Policy & Compliance Management)

PCM answers: **"What rules do our employees have to follow, and are they actually following them?"**

PCM has four main pieces:

| Piece | What it is | Example in this project |
|---|---|---|
| Authority Document | A big, outside rulebook | "US Fair Labor Standards Act (FLSA)" |
| Citation | One specific rule inside a rulebook | "FLSA §207 — overtime pay rules" |
| HR Policy | An internal rule the company writes | "Work From Home Policy — max 2 WFH days per month" |
| Control | A concrete step the company takes to follow a rule | "Block WFH approval requests beyond 2 per month" |
| Attestation | An employee saying "yes, I read and will follow" a policy | Alice signs the Code of Conduct every January |

> **Code of Conduct** = a written list of how the company expects employees to behave.

### Pillar 2 — Risk + Advanced Risk

Risk answers: **"What could go wrong with our people, and how bad would it be?"**

Examples of **HR-specific risks**:

- **Turnover risk** — Too many employees are quitting. (`Turnover` means "employees leaving.")
- **Key-person dependency** — If one specific person quits, a whole project stops.
- **Misconduct risk** — An employee might harass or harm others.
- **Wage-hour violation risk** — The company might pay less than the law requires.
- **Discrimination claim risk** — An employee might claim they were treated unfairly.
- **Insider threat risk** — An employee might steal data or sabotage systems.
- **Background check failure risk** — A new hire might have lied about their past.

"Advanced Risk" adds things like:

- **Scenario analysis** — "What if 30% of our engineers quit in one quarter?"
- **Risk aggregation** — Rolling many small risks up to a single company-level number.
- **KRIs (Key Risk Indicators)** — Numbers that warn you a risk is getting worse. Example: "Monthly attrition rate > 5%."

> **Attrition rate** = the percentage of employees who leave in a given time period.

### Pillar 3 — Audit + Advanced Audit

Audit answers: **"Can we prove to someone outside that our HR rules are really being followed?"**

An **audit engagement** is one project where auditors do the checking. Every engagement produces:

- **Workpapers** — the evidence collected (like screenshots of payroll reports).
- **Findings** — things the auditor found wrong.
- **Issues** — items that must be fixed.

Examples of **HR-specific audits**:

- **Payroll audit** — Do the payroll records match the hours worked and the law?
- **I-9 audit** — Do all employees have valid work authorization documents? (I-9 is a US form.)
- **Benefits audit** — Are retirement, health, and leave benefits administered correctly?
- **Code of Conduct audit** — Has everyone attested? Are complaints being handled?

"Advanced Audit" adds things like:

- **Control testing** — Actually trying a control and recording whether it passed.
- **Quality review** — An extra check by a senior auditor on the auditor's work.
- **Risk-based scoping** — Starting the audit where the risks are highest.

---

## Picture 2 — How The Three Pillars Connect

**Mermaid diagram**:

```mermaid
flowchart LR
    POL["HR Policy<br/>(WFH max 2/month)"]
    CTRL["Control<br/>(block 3rd WFH)"]
    RSK["Risk<br/>(burnout, fraud)"]
    KRI["KRI<br/>(overtime hours)"]
    AUD["Audit Engagement<br/>(WFH policy audit)"]
    FND["Finding<br/>(some employees >2 WFH)"]
    ISU["Issue<br/>(fix control)"]

    POL --> CTRL
    CTRL -- "mitigates" --> RSK
    RSK --> KRI
    AUD -- "tests" --> CTRL
    AUD --> FND
    FND --> ISU
    ISU -- "fixes" --> CTRL
```

**ASCII diagram**:

```text
  HR POLICY ----> CONTROL -----mitigates----> RISK -----> KRI
  (WFH <=2/mo)   (block 3rd)                 (burnout)  (overtime hrs)
                    ^                                        
                    |                                        
                    |                                        
              AUDIT ENGAGEMENT ---> FINDING ---> ISSUE ---> FIX CONTROL
              (tests the control)  (some >2)   (must fix)   (cycle)
```

Notice the loop: Controls defend against Risks. Audits test Controls. Findings create Issues. Issues fix Controls. It is a continuous improvement cycle.

---

## The Three Lines Of Defense (Very Short Version)

HR-GRC uses a model called the **Three Lines of Defense**. It tells you **who does what**:

| Line | Who | Job |
|---|---|---|
| 1st | Operations (HR, managers) | They take risks and run day-to-day. They own the first layer of controls. |
| 2nd | Risk & Compliance teams | They oversee the 1st line — write policies, monitor risk. |
| 3rd | Internal Audit | They independently check both 1st and 2nd line. |

In this project, the **3 companies** have 1st line HR teams. The parent company has the 2nd line (Risk & Compliance department) and 3rd line (Internal Audit department). You will set this up in Phase 1.

---

## Why HR-GRC Matters (The "Why")

Without HR-GRC, a company often has these problems:

- **Fines** from governments because of labor law violations.
- **Lawsuits** from employees who claim discrimination or harassment.
- **Bad press** when a scandal becomes public.
- **Loss of trust** from customers, investors, and employees.
- **Operational breakdown** when key people quit unexpectedly.

HR-GRC is not paperwork. It is the system that keeps the organization alive, fair, and trusted.

---

## What To Remember

1. **HR-GRC** = GRC applied to **people and the organization**.
2. It has **three pillars**: PCM, Risk+Advanced Risk, Audit+Advanced Audit.
3. PCM is **policies, controls, attestations**. Risk is **what could go wrong**. Audit is **proving controls really work**.
4. The pillars connect in a **continuous loop**: Policy → Control → Risk → Audit → Finding → Issue → fix Control.
5. The **Three Lines of Defense** tells you **who is responsible** at each step.

---

## Where This Concept Is Used

See `CONCEPT-STORY-MAP.md` → row `HR-GRC/01-what-is-hr-grc`. Almost every story in the project uses this idea in some way. The first story that practices it is **STRY0001** (Load Company Data), which builds the **organization** that HR-GRC sits on top of.

---

## Want To Test Yourself?

Go to `Interview-Questions/HR-GRC-Interview-Questions.md` → section **01. What Is HR-GRC** for questions with answers.
