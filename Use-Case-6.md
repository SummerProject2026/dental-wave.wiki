## HR Approves/Rejects Time-Off Requests

___

### Preconditions
 - The user is logged in as HR.
 - The user is viewing a submitted time-off request.
 - The selected request is currently pending.

### Main Flow
 1. HR selects a pending time-off request.
 2. The system displays the full request details, including:
    - Employee name
    - Requested date or date range
    - Requested start/end time, if applicable
    - Reason/comment
    - Emergency request status
    - Submitted date/time
 3. HR reviews the request information.
 4. HR chooses to either approve or reject the request.
 5. The system prompts HR to confirm the action.
 6. HR confirms the decision.
 7. The system updates the request status to approved or rejected.
 8. The system stores the reviewing HR user as the reviewer.
 9. The system saves the approval/rejection decision.
 10. The system notifies the employee of the status update.
 11. If the request is approved and affects the schedule, the system notifies the manager that a schedule update may be needed.
 12. HR remains on the Time-Off Requests page.

___

### Alternative Flows

#### [Decision Cancelled]

 - If HR cancels the confirmation prompt, the request remains pending.

#### [System Error]

 - If the system cannot save the decision, an error message is displayed.
 - The request status remains unchanged.

___

### Permissions

 - HR