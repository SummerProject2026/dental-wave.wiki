UC_11 Manager Publishes Calendar


Preconditions

* The manager is logged in with a valid session.
* The manager has permission to publish the scheduling calendar.
* The calendar exists and contains at least one scheduled day.
* Each scheduled day has at least one doctor assigned with at least one assistant linked to that doctor.
* The calendar for the current month has not already been published.

Postconditions

Success

* The calendar is published successfully for the current month.
* All doctors and assistants included in the calendar are notified of their schedules.
* The calendar status is updated to published and the publishing manager is recorded in the system.

Failure

* The system informs the manager that the calendar could not be published.
* The calendar status remains unchanged.

---

Main Flow

1. Manager navigates to the Calendar module from the navigation menu.
2. The system displays the current monthly calendar with all scheduled days and their statuses.
3. Manager reviews the calendar to confirm all days are complete and ready for publishing.
4. The system displays a summary of the calendar including:
  * Total number of scheduled days for the month
  * Total number of doctors assigned across all days
  * Total number of assistants assigned across all days
  * Any incomplete days (doctors with no assigned assistant)
  * Current calendar status (Draft / Ready / Published)
5. Manager selects the option to publish the calendar.
6. The system validates the calendar before publishing by checking:
  * Every scheduled day has at least one doctor assigned
  * Every doctor on every day has at least one assistant assigned
  * There are no unresolved scheduling conflicts
  * The calendar has not already been published for the current month
7. The system asks the manager to confirm the publish action.
8. Manager confirms the publish action. [Manager Cancels Publish]
9. The system publishes the calendar and updates the calendar status to Published.
10. The system notifies all assigned doctors and assistants of their respective schedules.
11. The system records the publishing manager and the publish date and time.
12. Manager remains on the Calendar page and the calendar is displayed as Published.

---
Sub Flow

Incomplete Day Warning

1. During validation at step 6, if the system detects a day where a doctor has no assigned assistant, the system flags that day with an incomplete warning.
2. The system displays the list of incomplete days to the manager before allowing the publish action to proceed.
3. Manager must resolve all incomplete days before the calendar can be published.

Staff Notification

1. Upon successful publishing at step 10, the system generates a schedule notification for each assigned doctor and assistant.
2. Each notification includes:
  * The employee's assigned days for the month
  * Their assigned role for each day
  * The doctor's linked assistants, visible to the doctor
  * The assistant's assigned doctor, visible to the assistant
3. Notifications are sent through the system's internal messaging or notification channel.

Post-Publish Edit Notification

1. If the manager edits the calendar after it has been published, the system generates a change notification for each staff member affected by the edit.
2. Each change notification includes:
  * The affected day
  * The nature of the change (reassignment, addition, or removal)
  * The updated schedule details for that staff member
3. Notifications are sent through the system's internal messaging or notification channel.
 ---
Alternate Flows

Manager Cancels Publish

1. At step 8, the manager chooses to cancel the publish action.
2. The system discards the publish request.
3. The calendar status remains unchanged.
4. Manager returns to the Calendar page.

Calendar Fails Validation

1. At step 6, the system detects one or more of the following issues:
  * A scheduled day has no doctors assigned
  * A doctor on a scheduled day has no assistant assigned
  * An unresolved scheduling conflict exists
2. The system blocks the publish action and displays a validation error message listing all issues found.
3. Manager must resolve all listed issues before the calendar can be published.
4. Manager returns to the calendar editing view to correct the issues.

Calendar Already Published

1. At step 6, the system detects that a calendar for the current month has already been published.
2. The system blocks the publish action and displays the message: "A calendar for this month has already been published."
3. The system offers the manager the option to edit the published calendar instead.
4. Manager is redirected to the post-publish editing flow.

Manager Edits Published Calendar

1. Manager navigates to the published calendar for the current month.
2. The system displays the calendar with a Published status indicator and notifies the manager that the calendar has already been published.
3. Manager selects the option to edit the published calendar.
4. The system unlocks the calendar for editing and displays a warning: "You are editing a published calendar. Affected staff will be notified of any changes."
5. Manager makes the necessary changes to the schedule such as reassigning a doctor, swapping an assistant, or modifying a day.
6. The system validates the changes following the same rules applied during the original publish.
7. Manager confirms the changes.
8. The system saves the updated schedule and updates the published calendar.
9. The system sends a change notification to all staff members affected by the edit informing them of their updated schedule.
10. The calendar status remains Published and the system records the edit date, time, and the manager who made the changes.

No Scheduled Days Found

1. At step 6, the system finds that the calendar contains no scheduled days.
2. The system blocks the publish action and displays the message: "The calendar cannot be published because it contains no scheduled days."
3. Manager returns to the calendar to add scheduled days before attempting to publish again.

----

Business Rules

* The calendar is published once per month. Each published calendar covers the schedule for a single calendar month.
* Once the calendar is published it is locked for general editing.
* The manager may still edit the published calendar after publishing if a schedule change is required. Any edits made after publishing trigger a re-notification to all affected staff members.
* Only one calendar can be active and published at a time per month.
* A new calendar for the following month cannot be published until the current month's calendar has been finalized and the new month's calendar has been fully prepared.