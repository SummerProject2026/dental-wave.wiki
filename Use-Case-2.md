# Employee Views Personal Calendar

## Preconditions
* The assistant is logged in with a valid session (UC1 completed successfully).
* At least one published monthly schedule exists in the system.
* The assistant has at least one schedule assigned to them in the current or upcoming month.

## Postconditions
### Success
The assistant can see their personal schedule assignments for the selected month in a readable calendar format.

### Failure 
The system informs the assistant that no published schedule is available for the selected period.

## Main flow
* After successful login, the system redirects the assistant to the Personal Calendar view defaulting to the current month.
* The system queries the database for all schedule assigned to the logged-in assistant for the current month. [[No Published Schedule for Selected Month]](#No-Published-Schedule-for-Selected-Month)
* The system renders the monthly calendar grid with assigned dates highlighted. [[Assistant Has No Assigned Shifts]](#Assistant-Has-No-Assigned-Shifts)
* The assistant clicks/taps on a specific date to view details such as shift time, location, and any schedule notes for each assigned day.
* The assistant reviews their schedule for the month on the calendar view.

## Sub flow
### Notification Badge on Calendar
* If a schedule change has occurred since the assistant last viewed the calendar, a notification badge appears.
* The badge clears when the assistant opens the calendar view.

## Alternate flow
### No Published Schedule for Selected Month
* The database returns no published schedule for the selected month.
* The system displays the calendar grid empty with the message: "No published schedule available for this month. Check back later."
* Navigation controls remain functional so the assistant can switch months.

### Assistant Has No Assigned Shifts
* A schedule/calendar exists but the assistant has no shifts assigned for the selected month.
* The calendar renders with no highlighted dates.
* System shows: "You have no shifts scheduled for this month."

### Navigating to a Future Unpublished Month
* The assistant navigates to a future month whose schedule has been drafted but not published.
* The system shows no schedule data (drafts are not visible to assistants).
* System displays: "The schedule for this month has not been published yet."



