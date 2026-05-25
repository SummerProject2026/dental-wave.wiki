## HR Reviews Time-Off Requests

___

### Preconditions
 - The user is logged in as HR.
 - The user has selected the Time-Off Requests page from the navigation menu.
 - At least one employee has submitted a time-off request.

### Main Flow
 1. HR navigates to the Time-Off Requests page.
 2. The system displays a list of submitted time-off requests. Each request on the page shows:
    - Employee name
    - Request status
    - Start date
    - End date
    - Submitted date/time
    - Emergency request indicator
 3. HR selects a request to review.
 4. The system displays the full request details. Each full request shows:
    - Employee name
    - Requested start date
    - Requested end date
    - Requested start time, if applicable
    - Requested end time, if applicable
    - Reason/comment
    - Emergency request status
    - Request status
    - Submitted date/time
    - Reviewer information, if previously reviewed
 5. HR reviews the request information.
 6. HR may:
    - Approve the request
    - Reject the request
    - Leave the request pending
 7. If HR approves or rejects the request, the system updates the request status.
 8. If HR approves or rejects the request, the system stores the reviewing HR user as the reviewer.
 9. The system saves any changes.
 10. HR remains on the Time-Off Requests page.

___

### Alternative Flows

#### [No Requests Found]

 - If there are no time-off requests, the system displays a message stating that no requests are currently available.

#### [Request No Longer Exists]

 - If the selected request was deleted or modified by another user, the system displays an error message.
 - The system refreshes the request list.

#### [Request Left Pending]

 - If HR leaves the request pending, the system does not update the status or reviewer.
 - The request remains available for later review.

___

### Permissions

 - HR