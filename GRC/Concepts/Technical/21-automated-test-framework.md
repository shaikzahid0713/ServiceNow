# Technical Concept 21: Automated Test Framework (ATF)

> **Goal of this concept**: After reading this, you will know what ServiceNow's **Automated Test Framework (ATF)** is, how test suites and test cases are structured, and how this project uses ATF to regression-test every phase of the GRC build.

---

## The Big Idea (In One Sentence)

**ATF** is ServiceNow's built-in test automation tool that lets you write repeatable test cases that run automatically against your instance to verify that everything still works after a change.

> **Regression test** = re-running old tests after new changes to make sure nothing broke.
> **Test case** = one specific scenario with steps and an expected outcome.

---

## Picture 1 — ATF Structure

**Mermaid diagram**:

```mermaid
flowchart TD
    SUITE["Test Suite<br/>(Org-GRC Phase 4 Regression)"] --> TC1["Test Case 1<br/>Create engagement — happy path"]
    SUITE --> TC2["Test Case 2<br/>SOD guard fires on same-dept auditor"]
    SUITE --> TC3["Test Case 3<br/>Finding auto-created from failed control test"]
    TC1 --> STEP1["Step: Open form<br/>Step: Fill fields<br/>Step: Assert record saved"]
    TC2 --> STEP2["Step: Assign same-dept auditor<br/>Step: Assert error message"]
```

**ASCII diagram**:

```text
  TEST SUITE: "Org-GRC Phase 4 Audit Regression"
  |
  +-- TEST CASE 1: "Create engagement AUD0001 — happy path"
  |     Step 1: Navigate to sn_audit_engagement.NEW
  |     Step 2: Set name = "WFH Compliance Audit"
  |     Step 3: Save
  |     Assert: Record exists with state = planned
  |
  +-- TEST CASE 2: "SOD guard rejects same-dept auditor"
  |     Step 1: Open AUD0001
  |     Step 2: Add auditor from same department as auditee
  |     Assert: Error message = "Auditor cannot audit own department"
  |
  +-- TEST CASE 3: "Finding created from failed control test"
        Step 1: Create a control test result = Fail
        Step 2: Save
        Assert: sn_audit_finding record created with severity = high
```

---

## ATF Step Types

| Step type | What it does |
|---|---|
| **Navigate to URL** | Open a specific page |
| **Set field value** | Type in a form field |
| **Click element** | Press a button |
| **Assert** | Check that a condition is true |
| **Run server script** | Execute arbitrary GlideRecord code |
| **Impersonate user** | Switch to a different user role for the next steps |

---

## Test Isolation (Data Cleanup)

Every ATF test in this project:
1. **Seeds** its own test data at the start (with clearly marked test record names like `ATF-TEST-*`).
2. **Asserts** the expected outcomes.
3. **Cleans up** all `ATF-TEST-*` records at the end so they don't pollute the instance.

---

## This Project's ATF Suites

| Suite name | Phase | Stories | Test cases |
|---|---|---|---|
| Org-GRC Phase 2 PCM Regression | Phase 2 | STRY0070 | 40 cases |
| Org-GRC Phase 3 Risk Regression | Phase 3 | STRY0110 | 50 cases |
| Org-GRC Phase 4 Audit Regression | Phase 4 | STRY0146 | 50 cases |
| Org-GRC Phase 5 Integration Regression | Phase 5 | STRY0166 | 30 cases |

---

## Scheduled ATF Run

The Phase 5 integration suite runs on a weekly schedule (Monday 03:00 instance time). Results are emailed to the GRC team.

---

## What To Remember

1. ATF lets you write **automated, repeatable tests** inside ServiceNow.
2. **Test Suites** contain **Test Cases**; each test case contains **Steps**.
3. Use **Impersonate** steps to test role-based access.
4. Always **seed → assert → clean up** to keep the instance clean.
5. Mark test records with `ATF-TEST-` prefix so they are easy to identify and delete.
6. ATF results report PASS/FAIL per step; fix the first failing step before looking at later ones.

---

## Where This Concept Is Used

See `CONCEPT-STORY-MAP.md` → row `Technical/21-automated-test-framework.md`. Used in STRY0146 (Phase 4 QA) and STRY0166 (Phase 5 integration test suite).

---

## Want To Test Yourself?

Go to `Interview-Questions/Technical-Interview-Questions.md` → section **21. Automated Test Framework** for questions with answers.
