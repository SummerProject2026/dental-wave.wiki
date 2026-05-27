## HR Reviews Time-Off Requests

### Preconditions

- The HR user is logged in with a valid session.
- The HR user has permission to manage employee time-off requests.
- At least one employee has submitted a time-off request.

### Postconditions

#### Success

- The selected time-off request is reviewed successfully.
- The request status is updated if HR approves or rejects the request.
- Reviewer information and review updates are saved to the system.

#### Failure

- The system informs HR that the request could not be reviewed or no requests are available.

---

### Main Flow

1. HR navigates to the Time-Off Requests page from the navigation menu.
2. The system displays a list of submitted time-off requests. Each request displays:
   - Employee name
   - Request status
   - Start date
   - End date
   - Submitted date/time
   - Emergency request indicator
3. HR selects a request to review.
4. The system displays the full request details including:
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
8. The system stores the reviewing HR user as the reviewer. [Request Left Pending]
9. The system saves the updated request information.
10. HR remains on the Time-Off Requests page.

---

### Sub Flow

#### Emergency Request Indicator

1. If a request is marked as an emergency request, the system highlights the request in the request list.
2. The emergency indicator remains visible while the request is pending review.

---

### Alternate Flow

#### No Requests Found

1. The system finds no submitted time-off requests.
2. The system displays the message: "No time-off requests are currently available."

#### Request No Longer Exists

1. The selected request was deleted or modified by another user before review completion.
2. The system displays an error message informing HR that the request is no longer available.
3. The system refreshes the request list.

#### Request Left Pending

1. HR reviews the request but chooses not to approve or reject it.
2. The request status remains pending.
3. Reviewer information is not updated.
4. The request remains available for future review.

---

### Permissions

- HR