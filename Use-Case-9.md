UC_9 Manager Edits Calendar

Preconditions

* The manager is logged in with a valid session.
* The manager has permission to edit the scheduling calendar.
* The calendar exists with at least one day entry.

Postconditions

Success

* The selected day schedule is updated successfully.
* Doctor and assistant assignments are saved to the calendar.
* Changes are persisted to the system.

Failure

* The system informs the manager that changes could not be saved.
* The calendar remains unchanged from its prior state.

---
Main Flow

1. Manager navigates to the Calendar module from the navigation menu.
2. The system displays the calendar of the  desired month with all scheduled days. Each day entry shows:
  - Date
  - Day status (open / closed)
  - Number of doctors assigned
  - Each doctor has one Tc assistant and  at least one assistant
3. The manager selects a specific day to edit.
4. The system displays the full day schedule, including:
  - Date and day status
  - List of assigned doctors
  - each doctor with  their linked tc assistant and assistants
5. Manager reviews the current schedule for the day.
6. Manager may:
  - Add a doctor to the day
  - Assign an assistant to a doctor on that day
  - Remove a doctor from the day
 - Remove an assistant from a doctor on that day
7. The system validates that the selected staff member has no scheduling conflict on that day.
8. Manager confirms the changes. 
9. The system saves the updated calendar and records the manager as the last editor.
10. Manager remains on the Calendar page with the updated schedule visible.

---
Sub Flow

Incomplete Day Indicator

1. If a doctor on a given day has no assistant assigned, the system highlights that doctor's entry with an incomplete indicator.
2. The indicator remains visible until at least one assistant is assigned to that doctor for that day.

---
Alternate Flows

Scheduling Conflict Detected

1. At step 7, the system detects that the doctor or assistant is already assigned to another schedule on that day.
2. The system displays a conflict warning and prevents the duplicate assignment.
3. Manager may select a different staff member or cancel the action.

No Available Staff

1. At step 6, no unassigned doctors or assistants are available for the selected day.
2. The system displays the message: "No available staff to assign for this day."
3. Manager may return to the calendar view without making changes.


Day Is Closed / Past Date

1. Manager selects a past or closed day.
2. The system displays the schedule in read-only mode.
3. Edit controls are disabled. The system displays: "This day is closed and cannot be edited."