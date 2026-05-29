UC_12 Employee Receives Schedule Update Notification

Preconditions

* The employee is registered in the system with a valid account.
* The employee has been assigned to at least one day in the published calendar.
* The manager has published or edited the calendar, triggering a schedule notification.

Postconditions

Success

* The employee receives the schedule notification successfully.
* The employee can view their full schedule for the month.
* The notification is marked as read once the employee opens it.

Failure

* The system fails to deliver the notification to the employee.
* The system logs the failed notification and alerts the manager.
* The employee's schedule remains accessible through the calendar view regardless of notification status.

---

Main Flow

1. The system generates a schedule notification for the employee following a calendar publish or a post-publish edit by the manager.
2. The system delivers the notification to the employee through the system's internal notification channel.
3. The employee receives an alert indicating a new schedule notification is available.
4. Employee navigates to the notifications section from the navigation menu.
5. The system displays a list of notifications for the employee. Each notification entry shows:
  * Notification type (New Schedule / Schedule Update)
  * Sent date and time
  * Notification status (Unread / Read)
  * The month the schedule covers
6. Employee selects the notification to open it.
7. The system displays the full notification details including:
  * Notification type (New Schedule / Schedule Update)
  * The month and year the schedule covers
  * The employee's assigned days for that month
  * For each assigned day:
    * Date and time
    * The employee's role for that day
    * If the employee is a doctor the list of assistants assigned to them for that day
    * If the employee is an assistant  the doctor they are assigned to for that day
  * Sent date and time
  * Sent by (the system on behalf of the publishing manager)
8. Employee reviews their schedule details.
9. The system marks the notification as read.
10. Employee may navigate directly to the calendar view for a full monthly overview of their schedule.

---
Sub Flow

Schedule Update Indicator

1. If the notification is of type Schedule Update, meaning the manager edited the calendar after it was published, the system highlights the notification with a Schedule Update indicator.
2. The notification displays a change summary showing:
  * The day or days that were affected by the edit
  * The nature of the change for each affected day (reassignment, addition, or removal)
  * The previous assignment and the updated assignment side by side
3. The indicator remains visible until the employee opens and reads the notification.

Unread Notification Badge

1. While the employee has unread notifications, the system displays an unread badge on the notifications icon in the navigation menu.
2. The badge is cleared once all notifications have been opened and marked as read.

---
Alternate Flows

No Notifications Found

1. Employee navigates to the notifications section but no notifications have been sent.
2. The system displays the message: "You have no schedule notifications at this time."

Notification Delivery Failure

1. At step 2, the system fails to deliver the notification to the employee.
2. The system logs the failed delivery and records the employee and the timestamp of the failure.
3. The system displays a warning to the manager: "Schedule notification could not be delivered to one or more employees."
4. Manager may manually resend the failed notifications from the notification management section.
5. The employee's schedule remains accessible through the calendar view even if the notification was not delivered.

Employee Views Schedule Without Notification

1. Employee navigates directly to the calendar view without opening a notification.
2. The system displays the employee's full schedule for the current published month.
3. The notification remains unread in the notifications section until the employee opens it.

Notification No Longer Relevant

1. Employee opens a notification for a schedule that has since been updated by a newer notification.
2. The system displays the older notification with a note: "A newer schedule update is available. Please refer to the latest notification for your current schedule."
3. Employee is directed to the most recent notification.

----
Business Rules

* An employee receives a New Schedule notification when the calendar is published for the first time each month.
* An employee receives a Schedule Update notification only if they are directly affected by a post-publish edit. Employees whose schedules were not changed do not receive an update notification.
* Notifications are generated and sent automatically by the system. No manual sending is required from the manager unless a delivery failure occurs.
* An employee can access their current schedule at any time through the calendar view regardless of whether they have read their notification.
* The system retains all past notifications so the employee can refer back to previous schedule communications.