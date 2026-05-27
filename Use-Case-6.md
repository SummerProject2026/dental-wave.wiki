## HR Approves/Rejects Time-Off Requests

### Preconditions

- The HR user is logged in with a valid session.
- The HR user is viewing a submitted time-off request.
- The selected request is currently pending review.

### Postconditions

#### Success

- The selected request is successfully approved or rejected.
- The request status is updated in the system.
- Reviewer information and decision details are saved.
- The employee is notified of the updated request status.

#### Failure

- The system informs HR that the request decision could not be saved.
- The request remains in its previous state.

---

### Main Flow

1. HR selects a pending time-off request.
2. The system displays the full request details including:
   - Employee name
   - Requested date or date range
   - Requested start/end time, if applicable
   - Reason/comment
   - Emergency request status
   - Submitted date/time
3. HR reviews the request information.
4. HR chooses to either approve or reject the request.
5. The system prompts HR to confirm the selected action. [Decision Cancelled]
6. HR confirms the decision.
7. The system updates the request status to approved or rejected. [System Error]
8. The system stores the reviewing HR user as the reviewer.
9. The system saves the approval or rejection decision.
10. The system notifies the employee of the status update.
11. If the approved request affects scheduling availability, the system notifies the manager that a schedule update may be required.
12. HR remains on the Time-Off Requests page.

---

#### Sub Flow

#### Employee Notification

1. After the request status is updated, the system generates a notification for the employee.
2. The notification includes:
   - Request status
   - Approved or rejected decision
   - Reviewed date/time

---

### Alternate Flow

#### Decision Cancelled

1. HR selects approve or reject but cancels the confirmation prompt.
2. The system closes the confirmation window.
3. The request remains pending with no status changes.

#### System Error

1. The system encounters an error while saving the approval or rejection decision.
2. The system displays an error message to HR.
3. The request status remains unchanged.
4. HR may attempt the action again later.

---

### Permissions

- HR