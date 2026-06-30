# Requirements

## Scope

These requirements describe a generic service request intake system. The system accepts requests from external users and supports internal review by business staff.

## Requirement List

### REQ-001 - Submit Service Request

Description: The system shall allow an external user to submit a service request through a public web form.

Acceptance Criteria:

- User can enter name, email, phone, service category, request details, and preferred contact method.
- User can submit the form after all required fields are valid.
- A confirmation message is displayed after successful submission.

Priority: High  
Risk Level: High

### REQ-002 - Required Field Validation

Description: The system shall prevent submission when required fields are missing.

Acceptance Criteria:

- Required fields are clearly identified.
- Missing required fields produce clear validation messages.
- Invalid submissions are not stored.

Priority: High  
Risk Level: High

### REQ-003 - Email Format Validation

Description: The system shall validate that the email field uses a valid email format.

Acceptance Criteria:

- Invalid email formats are rejected.
- A clear email validation message is displayed.
- Valid email formats are accepted.

Priority: High  
Risk Level: Medium

### REQ-004 - Phone Number Handling

Description: The system shall accept a phone number and store it with the submitted request.

Acceptance Criteria:

- Phone field accepts common US phone formats.
- Phone field does not accept obviously invalid values.
- Stored phone value remains associated with the correct request.

Priority: Medium  
Risk Level: Medium

### REQ-005 - Request Storage

Description: The system shall store each valid service request with the submitted request details.

Acceptance Criteria:

- Valid submissions are saved.
- Saved requests include submitted contact information and request details.
- Each saved request has a unique request ID.
- Submission timestamp is recorded.

Priority: High  
Risk Level: High

### REQ-006 - Duplicate Submission Protection

Description: The system shall reduce accidental duplicate service requests.

Acceptance Criteria:

- Repeated rapid submissions from the same form are prevented or flagged.
- User receives clear feedback if a duplicate submission is detected.
- Legitimate separate requests are still allowed.

Priority: Medium  
Risk Level: Medium

### REQ-007 - Notification Delivery

Description: The system shall notify the business when a new service request is submitted.

Acceptance Criteria:

- A notification is created after a valid request is saved.
- Notification includes request ID and key contact/request details.
- Failure to send a notification does not delete the saved request.

Priority: High  
Risk Level: High

### REQ-008 - Internal Request Queue

Description: The system shall allow an internal user to view submitted service requests in a queue.

Acceptance Criteria:

- Internal user can view request ID, contact name, service category, status, and submitted date.
- Queue can distinguish new requests from reviewed requests.
- Request details can be opened from the queue.

Priority: High  
Risk Level: Medium

### REQ-009 - Request Status Updates

Description: The system shall allow an internal user to update a request status.

Acceptance Criteria:

- Supported statuses include New, Contacted, In Progress, Closed, and Rejected.
- Status changes are saved.
- Updated status displays correctly in the queue.

Priority: Medium  
Risk Level: Medium

### REQ-010 - Audit History

Description: The system shall record important request lifecycle events.

Acceptance Criteria:

- Request creation is recorded.
- Status changes are recorded with timestamp and actor.
- Audit history is viewable for each request.

Priority: High  
Risk Level: High

### REQ-011 - Search And Filter Requests

Description: The system shall allow internal users to search or filter requests.

Acceptance Criteria:

- User can filter by status.
- User can search by contact name, email, or request ID.
- Search/filter results match the selected criteria.

Priority: Medium  
Risk Level: Low

### REQ-012 - Basic Availability Check

Description: The system shall expose a basic health check for operational monitoring.

Acceptance Criteria:

- Health endpoint returns success when the application is available.
- Health endpoint returns enough information for basic smoke testing.
- Health endpoint does not expose sensitive data.

Priority: Medium  
Risk Level: Medium
