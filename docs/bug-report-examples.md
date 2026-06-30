# Bug Report Examples

These are sample bug reports for the service request intake system. They demonstrate defect writing style, not actual defects found in a production system.

## BUG-001 - Required Field Validation Allows Blank Request Details

Severity: High  
Priority: High  
Related Requirement: REQ-002  
Related Test Case: TC-002  
Environment: Chrome on Windows, test environment

### Steps To Reproduce

1. Open the public service request form.
2. Enter valid name, email, phone, service category, and preferred contact method.
3. Leave request details blank.
4. Submit the form.

### Expected Result

Submission should be blocked and a clear validation message should indicate that request details are required.

### Actual Result

The form submits successfully even though request details are blank.

### Impact

The business may receive incomplete requests and may not know what service the requester needs. This can delay follow-up and reduce data quality.

### Suggested Next Step

Add required field validation for request details on both client and server. Add regression coverage for blank required fields.

## BUG-002 - Notification Failure Removes Saved Request

Severity: Critical  
Priority: High  
Related Requirement: REQ-005, REQ-007  
Related Test Case: TC-007  
Environment: Chrome on Windows, test environment with notification service disabled

### Steps To Reproduce

1. Disable or simulate failure in the notification service.
2. Submit a valid service request.
3. Open the internal request queue.

### Expected Result

The request should remain saved even if notification delivery fails. Notification failure should be logged or visible for follow-up.

### Actual Result

The request does not appear in the internal queue after notification delivery fails.

### Impact

A customer request can be lost because notification delivery is coupled to request persistence. This creates a high business risk.

### Suggested Next Step

Save the request before attempting notification delivery. Treat notification delivery as a separate job with retry/failure tracking.

## BUG-003 - Status Change Does Not Appear In Audit History

Severity: High  
Priority: Medium  
Related Requirement: REQ-010  
Related Test Case: TC-010  
Environment: Chrome on Windows, test environment

### Steps To Reproduce

1. Open an existing request in New status.
2. Change status to Contacted.
3. Save the request.
4. Open the request audit history.

### Expected Result

Audit history should show the status change with previous status, new status, timestamp, and actor.

### Actual Result

Request status changes successfully, but no audit history entry is created.

### Impact

The team cannot reliably review who changed a request or when the lifecycle changed. This weakens accountability and investigation capability.

### Suggested Next Step

Add audit event creation when request status changes. Include regression testing for status changes and audit history.
