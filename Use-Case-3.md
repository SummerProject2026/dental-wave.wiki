# Employee Requests Time Off

## Preconditions
* The assistant is logged in with a valid active session (UC1 complete).
* A published schedule exists for the requested date range.
* The assistant does not already have a pending request for the same date(s).

## Postconditions
### Success
A time-off request is created with status Pending, stored in the database, and HR is notified.

### Failure
No request is saved. The assistant sees a validation or system error message.

## Main flow
* From the Personal Calendar (UC2), the assistant clicks/taps "Request Time Off" or selects a date and chooses the request option.
* The system displays the Time-Off Request form with fields: Request Type (Time Off / Emergency), Start Date, End Date, Reason/Notes, and Submit button.
* The assistant selects Request Type: "Time Off".
* The assistant selects the Start Date and End Date for the requested time-off period.
* The assistant enters a reason or note in the Reason field (optional but encouraged).
* The assistant clicks/taps "Submit Request". [[Assistant Cancels the Form]](#Assistant-Cancels-the-Form)
* The system validates all required fields are complete and date range is valid. _[Invalid Date Range Entered]_
* The system checks for duplicate: confirms no existing pending/approved request overlaps the selected dates for this assistant. [[Overlapping Request Already Exists]](#Overlapping-Request-Already-Exists)
* The system saves the request to the database with status = Pending, timestamp, and assistant ID. [[Submission Fails Due to Database Error]](#Submission-Fails-Due-to-Database-Error)
* The system triggers a notification to HR indicating a new time-off request is awaiting review. [[Notification to HR Fails]](#Notification-to-HR-Fails)
* The system updates the assistant's calendar view: requested dates are now marked with a Pending indicator.
* The system displays confirmation to the assistant: "Your time-off request has been submitted and is pending HR review."

## Sub flow
### Request History View
* The assistant can navigate to "My Requests" to see all past and pending requests.
* Each request shows: dates, type (Time Off / Emergency), submission date, status (Pending / Approved / Rejected), and any HR notes.
* The assistant cannot edit a submitted request. To change it, they must submit a new one (if the original is still Pending, HR can also be contacted).

## Alternate flow
### Overlapping Request Already Exists
* The system detects an existing pending or approved request overlapping the selected dates.
* System displays: "You already have a request for one or more of the selected dates. Please review your existing requests."
* The assistant is returned to the form with dates highlighted.
* No duplicate request is saved.

### Invalid Date Range Entered
* The end date is before the start date, or the dates are in the past.
* System highlights the invalid fields and displays: "Please enter a valid date range. Start date must be today or later, and end date must be on or after the start date."
* The form is returned without submission.

### Assistant Cancels the Form
* At any point, the assistant clicks "Cancel" or navigates away.
* No data is saved. The assistant is returned to the calendar view.

### Submission Fails Due to Database Error
* The system cannot write the request to the database.
* Your request could not be submitted due to a system error. Please try again. If the issue persists, contact your administrator."
* The form data is preserved so the assistant does not need to re-enter it.
* The error is logged server-side.

### Notification to HR Fails
* The notification service fails to deliver the alert to HR.
* The request is still saved in the database.
* The system logs the notification failure and retries delivery on a scheduled interval.
* The assistant still receives confirmation; the notification failure is transparent to them.


