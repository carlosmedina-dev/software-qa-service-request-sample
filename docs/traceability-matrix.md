# Traceability Matrix

## Purpose

The purpose of this matrix is to connect requirements to risks, test cases, evidence, and execution status.

Traceability helps identify gaps such as:

- requirements without tests
- high-risk items without verification evidence
- tests that do not map to a requirement
- release areas that need follow-up before signoff

## Matrix

| Requirement ID | Requirement Summary | Risk ID(s) | Test Case ID(s) | Evidence Placeholder | Status |
| --- | --- | --- | --- | --- | --- |
| REQ-001 | Submit service request | RISK-003 | TC-001 | Screenshot or test run result | Not Executed |
| REQ-002 | Required field validation | RISK-001 | TC-002 | Validation screenshot or test run result | Not Executed |
| REQ-003 | Email format validation | RISK-002 | TC-003 | Validation screenshot or test run result | Not Executed |
| REQ-004 | Phone number handling | RISK-002 | TC-004 | Saved request detail evidence | Not Executed |
| REQ-005 | Request storage | RISK-003, RISK-006 | TC-001, TC-004, TC-007 | Saved request ID and detail evidence | Not Executed |
| REQ-006 | Duplicate submission protection | RISK-004 | TC-005 | Duplicate handling evidence | Not Executed |
| REQ-007 | Notification delivery | RISK-005, RISK-006 | TC-006, TC-007 | Notification log or sandbox message | Not Executed |
| REQ-008 | Internal request queue | RISK-007 | TC-008 | Queue screenshot or test run result | Not Executed |
| REQ-009 | Request status updates | RISK-008 | TC-009, TC-014 | Status update evidence | Not Executed |
| REQ-010 | Audit history | RISK-009 | TC-010, TC-014 | Audit history evidence | Not Executed |
| REQ-011 | Search and filter requests | RISK-010 | TC-011, TC-012 | Search/filter result evidence | Not Executed |
| REQ-012 | Basic availability check | RISK-011 | TC-013 | Health check response | Not Executed |

## Review Notes

Every requirement currently has at least one mapped test case. The highest-risk areas are request storage, notification handling, and audit history; these should have evidence collected before any release decision.
