## Use Case 5: HR Reviews Time-Off Requests

___

### Preconditions
 - The user is logged in as HR.
 - The user has selected the Time-Off Requests page from the navigation menu.
 - At least one employee has submitted a time-off request.

### Main Flow
 1. HR navigates to the Time-Off Requests page.
 2. The system displays a list of submitted time-off requests.
        Each request on page shows:
            Employee name
            Request status
            Date submitted
 3. HR selects a request to review.
 4. The system displays the full request details.
    Each full request shows:
    Employee name
    Requested date or date range
    Reason/comment
    Request status
    Date submitted
 5. HR reviews the request information.
 6. HR may:
    Approve the request [Approve Request]
    Reject the request [Reject Request]
    Leave the request pending
 7. The system saves any changes.
 8. HR remains on the Time-Off Requests page.

___

### Alternative Flows

#### [No Requests Found]

 - If there are no time-off requests, the system displays a message stating that no requests are currently available.

#### [Request No Longer Exists]

 - If the selected request was deleted or modified by another user, the system displays an error message.
 - The system refreshes the request list.

___

### Permissions

 - HR