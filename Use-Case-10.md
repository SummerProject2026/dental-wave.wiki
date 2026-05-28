UC_10 Manager Reviews HR Notes

Preconditions

* The manager is logged in with a valid session.
* The manager has permission to view HR notes.
* At least one HR note has been submitted regarding an employee hire, termination, or promotion.

Postconditions

Success

* The selected HR note is reviewed successfully by the manager.
* The manager can take scheduling action based on the note content.
* The note is marked as reviewed and the reviewing manager is recorded in the system.

Failure

* The system informs the manager that the note could not be retrieved or no notes are available.
* No scheduling changes are made.

--
Main Flow

1. Manager navigates to the HR Notes section from the navigation menu.
2. The system displays a list of HR notes submitted by HR staff. Each note entry shows:
  * Employee name
  * Note type (New Hire / Termination / Promotion)
  * Submitted date and time
  * Submitted by (HR user)
  * Review status (Reviewed / Pending)
3. Manager selects a note to review.
4. The system displays the full note details including:
  * Employee name
  * Employee role or title
  * Note type (New Hire / Termination / Promotion)
  * Note content and any additional comments from HR
  * Submitted date and time
  * Submitted by (HR user)
  * Reviewer information, if previously reviewed
5. Manager reads the note and its details.
6. Manager may:
  * Proceed to the calendar to add the new hire to a schedule
  * Proceed to the calendar to remove the terminated employee from all future schedules
  * Proceed to the calendar to update the promoted employee's role and schedule
  * Leave the note as pending for later action
7. If the manager takes action, the system updates the note status to reviewed and records the manager as the reviewer.
8. The system saves the updated note information. [Note Left Pending]
9. Manager remains on the HR Notes page with the updated list visible.

---
Sub Flow

New Hire Indicator

1. If the HR note is of type New Hire, the system highlights the note in the list with a new hire indicator.
2. The indicator remains visible while the note is pending review.
3. Once reviewed, the manager may proceed to assign the new employee to the scheduling calendar.

Termination Indicator

1. If the HR note is of type Termination, the system highlights the note with a termination indicator.
2. Once reviewed, the manager may proceed to remove the employee from all upcoming calendar schedules.

Promotion Indicator

1. If the HR note is of type Promotion, the system highlights the note with a promotion indicator.
2. Once reviewed, the manager may proceed to update the employee's role and adjust their schedule accordingly.

---
Alternate Flows

No Notes Found

1. The system finds no submitted HR notes.
2. The system displays the message: "No HR notes are currently available."



Note Left Pending

1. Manager reviews the note but chooses not to take immediate scheduling action.
2. The note status remains pending.
3. Reviewer information is not updated.
4. The note remains available for future review.

Employee Already Removed from Calendar

1. At step 6, the manager attempts to remove a terminated employee from the calendar but the employee has no upcoming schedule assignments.
2. The system displays the message: "This employee has no upcoming schedule assignments."
3. The note is still marked as reviewed.