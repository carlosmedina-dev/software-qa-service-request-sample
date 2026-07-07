# QA Workflow Walkthrough

## Purpose

This walkthrough shows how one requirement moves through a structured QA process:

```text
Requirement -> Risk -> Test Case -> Bug/Evidence -> Release Decision
```

The goal is to demonstrate practical QA thinking, not just separate documents.

## Example Workflow: Required Field Validation

### 1. Requirement

Related file: [requirements.md](requirements.md)

Requirement:

```text
REQ-002 - Required Field Validation
```

The system must prevent submission when required fields are missing.

Acceptance criteria:

- Required fields are clearly identified.
- Missing required fields produce clear validation messages.
- Invalid submissions are not stored.

Why this matters:

If the system accepts incomplete requests, the business may not have enough information to contact the requester or understand what service is needed.

### 2. Risk

Related file: [risk-assessment.md](risk-assessment.md)

Risk:

```text
RISK-001 - Required fields are not enforced
```

Failure mode:

Required fields are not enforced.

Potential impact:

Empty or unusable requests are saved, causing missed follow-up.

Risk control:

Required field validation should exist on both the client and server.

Verification method:

```text
TC-002 - Required Fields Are Enforced
```

QA thinking:

This is a high-priority test because it protects data quality. A request intake system is only useful if it captures enough information for the business to act.

### 3. Test Case

Related file: [test-cases.md](test-cases.md)

Test case:

```text
TC-002 - Required Fields Are Enforced
```

Precondition:

User is on the public request form.

Steps:

1. Leave all required fields blank.
2. Submit the form.

Expected result:

- Submission is blocked.
- Clear validation messages are displayed.
- No request is saved.

QA thinking:

The test checks both the user-facing behavior and the data integrity behavior. It is not enough for the page to show an error if the invalid request is still stored behind the scenes.

### 4. Defect Example

Related file: [bug-report-examples.md](bug-report-examples.md)

Bug:

```text
BUG-001 - Required Field Validation Allows Blank Request Details
```

Expected result:

Submission should be blocked and a clear validation message should indicate that request details are required.

Actual result:

The form submits successfully even though request details are blank.

Impact:

The business may receive incomplete requests and may not know what service the requester needs.

Suggested next step:

Add required field validation for request details on both client and server. Add regression coverage for blank required fields.

QA thinking:

A good bug report should not just say "it does not work." It should explain the requirement, the expected behavior, what actually happened, how to reproduce it, and why it matters.

### 5. Traceability

Related file: [traceability-matrix.md](traceability-matrix.md)

Traceability row:

| Requirement ID | Risk ID | Test Case ID | Example Bug | Evidence | Status |
| --- | --- | --- | --- | --- | --- |
| REQ-002 | RISK-001 | TC-002 | BUG-001 | Validation screenshot or test run result | Not Executed |

QA thinking:

Traceability helps answer:

- What requirement are we testing?
- What risk does this test reduce?
- What evidence proves the behavior was checked?
- Are there any important gaps before release?

### 6. Release Decision

Related file: [release-readiness-checklist.md](release-readiness-checklist.md)

If `BUG-001` is still open, the release decision should consider:

- Severity is High.
- The issue affects required field validation.
- The defect can allow incomplete business-critical data to be stored.
- The fix should be verified with regression testing.

Release recommendation:

Do not release until the required field validation defect is fixed or formally accepted with a clear business rationale.

QA thinking:

QA is not only about finding bugs. It is also about giving the team clear information for release decisions.

## How To Explain This Out Loud

A concise explanation:

> I start with the requirement and acceptance criteria, then ask what could go wrong if that requirement fails. From there, I create a test case that verifies the expected behavior and protects against the risk. If the test fails, I write a bug report with steps to reproduce, expected result, actual result, impact, and suggested next step. Before release, I use traceability and the release checklist to make sure high-risk workflows have evidence and unresolved defects are understood.

Shorter version:

> I think of QA as connecting requirements to risks, tests, evidence, defects, and release decisions. That helps make testing structured instead of only testing ad hoc.

## Key Takeaway

This sample shows one practical QA chain:

```text
REQ-002 Required Field Validation
-> RISK-001 Required fields are not enforced
-> TC-002 Required Fields Are Enforced
-> BUG-001 Required Field Validation Allows Blank Request Details
-> Release should wait until fixed or formally accepted
```

That same pattern can be repeated for other features such as request storage, notification delivery, status updates, audit history, and search/filter behavior.
