## Use Case 7: HR Manages Employees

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
    - Position/role
    - Email
    - Temporary password(OR FINAL PASSWORD????)
    - Account status
 4. HR submits the form.
 5. The system validates the information.
 6. The system saves the new employee.
 7. The system displays the updated employee list.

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

### Permissions

- HR