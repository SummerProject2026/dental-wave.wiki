# HR Views Universal Calendar

## Preconditions
* HR personnel is logged in with a valid active session (UC1 complete, role = HR).
* At least one schedule exists in the system.
* At least one employee record exists in the system.

## Postconditions
### Success
HR views the complete multi-employee schedule for the selected month with overlaid time-off and emergency request statuses.

### Failure
HR sees the calendar grid with an informational message that no schedule or employees are found for the selected filters.

## Main flow
* After login, the system detects role = HR and redirects to the HR Dashboard.
* The HR selects "Universal Calendar" from the dashboard navigation menu.
* The system defaults to the current month view and queries the database for all employee schedules for that month. [[No Published Schedule Exists]](#No-Published-Schedule-Exists) [[Calendar Data Load Timeout]](#Calendar-Data-Load-Timeout)
* The system renders the Universal Calendar: each cell indicating employee name, shift details, request status for that day (if any), and HR notes. [[No Employees in the System]](#No-Employees-in-the-System)
* Navigates to the previous or next month using the calendar navigation controls.

## Sub flow
### Filter by Employee Status
* HR selects filter options from a dropdown: filter by individual employee or by request status (Pending / Approved / All).
* The system re-renders the calendar grid applying the selected filter.
* HR can combine multiple filters (e.g., show only Pending requests for a specific employee).
* A "Clear Filters" button resets the view to all employees / all statuses.

### Pending Request Highlight and Quick Action
* Dates with pending time-off or emergency requests are highlighted on the universal calendar with a distinct visual badge (e.g., yellow for pending, red for emergency).
* HR can click a pending badge directly from the calendar to open the request detail inline.
* From the inline detail, HR can navigate directly to UC6 (Approve/Reject).

### Coverage Gap Detection
* The system automatically scans the calendar for dates where approved time-off or emergencies reduce staffing below a defined minimum threshold.
* These dates are flagged with a warning indicator on the universal calendar.
* HR can hover/tap the indicator to see how many staff are scheduled vs. required on that date.

## Alternate flows
### No Published Schedule Exists
* No published schedule is found for the current or selected month.
* System displays: "No published schedule found for this month. The schedule may still be in draft. Contact the Scheduling Manager."
* The calendar grid renders empty. HR can still navigate to other months.

### No Employees in the System
* At Step 4, the employee database returns no records.
* System displays: "No employee records found. Please add employees through Employee Management."
* HR is presented with a link to the HR Manages Employees screen (UC7).

### Viewing a Past Month
* HR navigates to a past month.
* The system renders the historical schedule as read-only.
* No action buttons (Approve, Edit) are available for past entries; all data is view-only.

### Calendar Data Load Timeout
* The system does not receive schedule data within 5 seconds (per NFR1).
* System displays: "The calendar is taking longer than expected to load. Please wait..."
* After a second 5-second timeout, the system shows: "Unable to load the schedule. Please refresh the page."
* A refresh/retry button is presented.




