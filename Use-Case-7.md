## HR Manages Employees

### Preconditions
 - The user is logged in as HR.
 - The user has selected the Employees option from the navigation menu.

### Main Flow
 1. HR navigates to the Employees page.
 2. The system displays a list of employees.
    Each employee shows:
    - Employee name
    - Role/position
    - Employment status
 3. HR may:
    - Add a new employee [Add Employee]
    - Edit an existing employee [Edit Employee]
    - Deactivate an employee [Deactivate Employee]
    - View employee details [View Employee Details]
 4. The system performs the selected action.
 5. The system updates the employee list.
 6. HR remains on the Employees page.

___

### Subflows

#### [Add Employee]

 1. HR selects “Add Employee.”
 2. The system displays the Add Employee form.
 3. HR enters the employee information.
    This may include:
    - First name
    - Last name
    - Phone number
    - Email
    - Temporary password
    - Position/role
    - Assigned office(s)
    - Responsibilities
    - Hire date
    - Available time-off balance
    - Employment status
    - Account enabled/disabled status
 4. HR submits the form.
 5. The system validates the information.
 6. The system creates the employee profile.
 7. The system creates the linked user account.
 8. The system assigns the selected role(s).
 9. The system saves the employee and user information.
 10. The system displays the updated employee list.

#### [Edit Employee]

 1. HR selects an employee to edit.
 2. The system displays the employee’s current information.
 3. HR updates the necessary information.
 4. HR submits the changes.
 5. The system validates the information.
 6. The system saves the updated employee information.
 7. The system displays the updated employee list.

#### [Deactivate Employee]

 1. HR selects an employee to deactivate.
 2. The system prompts HR to confirm the action.
 3. HR confirms the deactivation.
 4. The system updates the employee’s status to inactive.
 5. The employee is no longer available for future scheduling.

#### [View Employee Details]

 1. HR selects an employee.
 2. The system displays the employee’s full profile details, including history of time-off requests

___

### Alternative Flows

#### [Missing Required Information]

 - If HR submits the form without required information, the system displays an error message.
 - The system asks HR to complete the missing fields.

#### [Invalid Email Format]

 - If HR enters an invalid email address, the system displays an error message.
 - The employee is not saved until the email is corrected.

#### [Duplicate Email]

 - If the email is already connected to another user account, the system displays an error message.
 - The system asks HR to enter a different email.

#### [Invalid Time-Off Balance]

 - If HR enters a negative time-off balance, the system displays an error message.
 - The system asks HR to enter a valid amount.

#### [No Office Selected]

 - If HR does not assign an office, the system displays an error message.
 - The system asks HR to select at least one office.

#### [Deactivate Cancelled]

 - If HR cancels the deactivation confirmation, the employee remains active.

___

### Permissions

- HR