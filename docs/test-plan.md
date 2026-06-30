# Test Plan

## Objective

Validate the core workflows of a service request intake system using structured manual testing and risk-based prioritization.

The testing goal is to verify that valid requests can be submitted, invalid requests are rejected clearly, submitted requests are stored correctly, notifications are created, and internal users can review and update request status.

## In Scope

- public request submission
- required field validation
- email and phone validation
- request storage
- duplicate submission handling
- notification creation behavior
- internal request queue
- request status updates
- audit history
- search and filtering
- health check behavior

## Out Of Scope

- payment processing
- advanced user account management
- third-party CRM integration
- load testing
- penetration testing
- formal regulated validation package
- browser/device matrix beyond the defined test environment

## Test Levels

- Functional testing: verify user-visible workflows.
- Integration-oriented testing: verify submission, storage, and notification handoff behavior.
- Regression testing: verify core workflows still work after changes.
- Smoke testing: verify the app is reachable and core routes respond.

## Test Types

- Positive path tests
- Negative/validation tests
- Boundary and edge case tests
- Role/access behavior tests
- Data integrity checks
- Basic operational readiness checks

## Environment Assumptions

| Field | Assumption |
| --- | --- |
| Browser | Chrome latest stable |
| OS | Windows |
| Test data | Synthetic sample request data |
| Database | Test database or local development storage |
| Notifications | Test/sandbox notification destination |
| Network | Normal internet connection |

## Entry Criteria

- Requirements have been reviewed.
- Test cases have been drafted and mapped to requirements.
- Test environment is available.
- Test data is available.
- Known blockers have been documented.

## Exit Criteria

- High-priority test cases have been executed.
- Critical and high defects are resolved or explicitly accepted with rationale.
- High-risk requirements have test evidence.
- Traceability matrix has no unexplained gaps.
- Release readiness checklist is reviewed.

## Defect Severity Definitions

| Severity | Definition | Example |
| --- | --- | --- |
| Critical | Prevents core workflow or risks major data loss/security issue | Valid request cannot be submitted or stored |
| High | Major workflow defect with significant business impact | Notification never created for saved requests |
| Medium | Important issue with workaround or limited scope | Search does not filter correctly by status |
| Low | Minor usability, copy, or cosmetic issue | Validation message wording is unclear |

## Risk-Based Testing Approach

Higher-risk workflows receive deeper testing because failure could affect data integrity, business response time, or customer follow-up.

Highest-priority areas:

- required field validation
- request storage
- notification handoff
- status updates
- audit history
- access to internal request data

Lower-risk areas such as display formatting and convenience filtering are still tested, but they receive less depth than workflows that affect saved customer requests or release readiness.
