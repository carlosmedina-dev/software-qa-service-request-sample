# Risk Assessment

This is a lightweight software risk assessment for a generic service request intake system. It is not a formal regulated risk file, but it uses practical quality thinking: identify what can fail, estimate impact, define controls, and verify the controls through testing.

## Risk Table

| Risk ID | Related Requirement | Failure Mode | Potential Impact | Severity | Likelihood | Risk Control / Mitigation | Verification Method |
| --- | --- | --- | --- | --- | --- | --- | --- |
| RISK-001 | REQ-002 | Required fields are not enforced | Empty or unusable requests are saved, causing missed follow-up | High | Medium | Required field validation on client and server | TC-002 |
| RISK-002 | REQ-003 | Invalid email is accepted | Business cannot contact requester by email | Medium | Medium | Email format validation | TC-003 |
| RISK-003 | REQ-005 | Valid request is not stored | Customer request is lost | High | Medium | Save request before notification; verify saved request ID | TC-001 |
| RISK-004 | REQ-006 | Duplicate request is created accidentally | Internal queue contains repeated work and noisy records | Medium | Medium | Duplicate protection or duplicate flagging | TC-005 |
| RISK-005 | REQ-007 | Notification is not created after submission | Business does not respond promptly to request | High | Medium | Notification job after save; failure logging | TC-006, TC-007 |
| RISK-006 | REQ-007 | Notification failure deletes or rolls back saved request | Customer request is lost due to notification dependency | High | Low | Decouple request storage from notification delivery | TC-007 |
| RISK-007 | REQ-008 | Internal queue does not show new requests | Staff may not see pending customer requests | High | Medium | Queue display verification and smoke testing | TC-008 |
| RISK-008 | REQ-009 | Status update is not saved | Team cannot track request progress accurately | Medium | Medium | Save confirmation and queue/detail verification | TC-009 |
| RISK-009 | REQ-010 | Audit history does not record status changes | Poor accountability and weak investigation trail | High | Medium | Audit event creation for important lifecycle events | TC-010, TC-014 |
| RISK-010 | REQ-011 | Search/filter returns incorrect records | Internal user may act on wrong request or miss request | Medium | Medium | Filter/search verification with known data | TC-011, TC-012 |
| RISK-011 | REQ-012 | Health check exposes sensitive data | Operational endpoint leaks internal details | High | Low | Minimal health check response | TC-013 |

## Highest Priority Risks

The highest priority risks are request loss, missing notification, missing audit history, and invalid data being saved. These areas should receive deeper testing because they affect business operations and trust in the request workflow.
