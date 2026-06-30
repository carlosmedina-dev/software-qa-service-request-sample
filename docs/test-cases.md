# Test Cases

Status values: Not Executed, Pass, Fail, Blocked, Needs Review.

## TC-001 - Submit Valid Service Request

Related Requirement: REQ-001, REQ-005  
Priority: High  
Status: Not Executed

Preconditions:

- User is on the public request form.

Steps:

1. Enter valid name, email, phone, service category, request details, and preferred contact method.
2. Submit the form.

Expected Result:

- Request submits successfully.
- Confirmation message is displayed.
- Request is saved with a unique request ID and timestamp.

## TC-002 - Required Fields Are Enforced

Related Requirement: REQ-002  
Priority: High  
Status: Not Executed

Preconditions:

- User is on the public request form.

Steps:

1. Leave all required fields blank.
2. Submit the form.

Expected Result:

- Submission is blocked.
- Clear validation messages are displayed.
- No request is saved.

## TC-003 - Invalid Email Format Is Rejected

Related Requirement: REQ-003  
Priority: High  
Status: Not Executed

Preconditions:

- User is on the public request form.

Steps:

1. Enter valid data in all fields except email.
2. Enter invalid email value `test-email`.
3. Submit the form.

Expected Result:

- Submission is blocked.
- Clear email validation message is displayed.
- No request is saved.

## TC-004 - Valid Phone Number Is Stored

Related Requirement: REQ-004, REQ-005  
Priority: Medium  
Status: Not Executed

Preconditions:

- User is on the public request form.

Steps:

1. Submit a valid request with phone number `(555) 123-4567`.
2. Open the saved request in the internal queue.

Expected Result:

- Phone number is saved and associated with the correct request.

## TC-005 - Accidental Duplicate Submission Is Prevented Or Flagged

Related Requirement: REQ-006  
Priority: Medium  
Status: Not Executed

Preconditions:

- User has completed a valid request form.

Steps:

1. Submit the request.
2. Immediately attempt to submit the same request again.

Expected Result:

- Duplicate submission is prevented or clearly flagged.
- User receives clear feedback.

## TC-006 - Notification Is Created After Valid Submission

Related Requirement: REQ-007  
Priority: High  
Status: Not Executed

Preconditions:

- Notification destination is configured for test/sandbox mode.

Steps:

1. Submit a valid service request.
2. Check notification output.

Expected Result:

- Notification is created after request is saved.
- Notification contains request ID and key request details.

## TC-007 - Notification Failure Does Not Delete Request

Related Requirement: REQ-005, REQ-007  
Priority: High  
Status: Not Executed

Preconditions:

- Notification service can be disabled or simulated as failing.

Steps:

1. Simulate notification failure.
2. Submit a valid request.
3. Check saved requests.

Expected Result:

- Request remains saved.
- Notification failure is logged or visible for follow-up.

## TC-008 - Internal Queue Displays New Requests

Related Requirement: REQ-008  
Priority: High  
Status: Not Executed

Preconditions:

- At least one request has been submitted.
- Internal user has access to the request queue.

Steps:

1. Open the internal request queue.
2. Review visible request fields.

Expected Result:

- Queue displays request ID, contact name, service category, status, and submitted date.
- New request is distinguishable from reviewed requests.

## TC-009 - Internal User Updates Request Status

Related Requirement: REQ-009  
Priority: Medium  
Status: Not Executed

Preconditions:

- A request exists in New status.
- Internal user is viewing request details.

Steps:

1. Change status from New to Contacted.
2. Save the change.
3. Return to the request queue.

Expected Result:

- Status update is saved.
- Updated status displays correctly in the queue and detail view.

## TC-010 - Audit History Records Status Change

Related Requirement: REQ-010  
Priority: High  
Status: Not Executed

Preconditions:

- A request exists.
- Internal user can update request status.

Steps:

1. Change the request status.
2. Open the request audit history.

Expected Result:

- Audit history records the status change.
- Audit entry includes timestamp and actor.

## TC-011 - Filter Requests By Status

Related Requirement: REQ-011  
Priority: Medium  
Status: Not Executed

Preconditions:

- Request queue contains requests with multiple statuses.

Steps:

1. Apply status filter `New`.
2. Review displayed results.

Expected Result:

- Only requests with New status are displayed.

## TC-012 - Search Request By Email

Related Requirement: REQ-011  
Priority: Medium  
Status: Not Executed

Preconditions:

- Request queue contains at least one request with known email.

Steps:

1. Search for the known email.
2. Review displayed results.

Expected Result:

- Matching request is displayed.
- Unrelated requests are excluded.

## TC-013 - Health Check Returns Success

Related Requirement: REQ-012  
Priority: Medium  
Status: Not Executed

Preconditions:

- Application is running.

Steps:

1. Call the health check endpoint.

Expected Result:

- Health check returns success.
- Response does not expose sensitive data.

## TC-014 - Regression: Edit Status Without Changing Request Details

Related Requirement: REQ-009, REQ-010  
Priority: Medium  
Status: Not Executed

Preconditions:

- Existing request has contact details and request details saved.

Steps:

1. Change only the request status.
2. Save the change.
3. Reopen the request.

Expected Result:

- Status is updated.
- Contact details and original request details remain unchanged.
- Audit history records the status change.
