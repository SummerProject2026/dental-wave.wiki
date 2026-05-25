## Use Case 6: HR Approves/Rejects Time-Off Requests

___

### Preconditions
 - The user is logged in as HR.
 - The user is viewing a submitted time-off request.
 - The selected request is currently pending.

### Main Flow
 1. HR selects a pending time-off request.
 2. The system displays the full request details.
 3. HR reviews the request information.
 4. HR chooses to either approve or reject the request.
 5. The system prompts HR to confirm the action.
 6. HR confirms the decision.
 7. The system updates the request status.
 8. The system stores the approval/rejection decision.
 9. The system notifies the employee and manager of the status update.
 10. HR remains on the Time-Off Requests page.

___

### Alternative Flows

#### [System Error]

 - If the system cannot save the decision, an error message is displayed.
 - The request status remains unchanged.

___

### Permissions
 - HR