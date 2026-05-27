## HR Manages Employees

### Preconditions

- The HR user is logged in with a valid session.
- The HR user has permission to manage employee accounts and information.
- The HR user has selected the Employees option from the navigation menu.

### Postconditions

#### Success

- The selected employee management action is completed successfully.
- Employee information is created, updated, viewed, or deactivated in the system.
- The employee list is updated to reflect the changes.

#### Failure

- The system informs HR that the requested action could not be completed.
- No invalid employee information is saved.

---

### Main Flow

1. HR navigates to the Employees page.
2. The system displays a list of employees. Each employee displays:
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

---

### Sub Flow

#### Add Employee

1. HR selects “Add Employee.”
2. The system displays the Add Employee form.
3. HR enters the employee information including:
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
4. HR submits the form. [Missing Required Information] [Invalid Email Format] [Duplicate Email] [Invalid Time-Off Balance] [No Office Selected]
5. The system validates the entered information.
6. The system creates the employee profile.
7. The system creates the linked user account.
8. The system assigns the selected role(s).
9. The system saves the employee and user information.
10. The system displays the updated employee list.

#### Edit Employee

1. HR selects an employee to edit.
2. The system displays the employee’s current information.
3. HR updates the necessary employee information.
4. HR submits the changes. [Missing Required Information] [Invalid Email Format] [Duplicate Email]
5. The system validates the updated information.
6. The system saves the updated employee information.
7. The system displays the updated employee list.

#### Deactivate Employee

1. HR selects an employee to deactivate.
2. The system prompts HR to confirm the action. [Deactivate Cancelled]
3. HR confirms the deactivation.
4. The system updates the employee’s status to inactive.
5. The employee is no longer available for future scheduling.
6. The system displays the updated employee list.

#### View Employee Details

1. HR selects an employee from the employee list.
2. The system displays the employee’s full profile details including:
   - Contact information
   - Position/role
   - Assigned office(s)
   - Employment status
   - Available time-off balance
   - History of time-off requests

---

### Alternate Flow

#### Missing Required Information

1. HR submits the employee form with missing required fields.
2. The system displays an error message identifying the missing information.
3. The system requests HR to complete the required fields before saving.

#### Invalid Email Format

1. HR enters an invalid email address.
2. The system displays an error message indicating the email format is invalid.
3. The employee information is not saved until the email is corrected.

#### Duplicate Email

1. HR enters an email address already associated with another user account.
2. The system displays an error message indicating the email is already in use.
3. The system requests HR to enter a different email address.

#### Invalid Time-Off Balance

1. HR enters a negative or invalid time-off balance.
2. The system displays an error message.
3. The system requests HR to enter a valid time-off balance amount.

#### No Office Selected

1. HR submits the employee form without assigning at least one office.
2. The system displays an error message.
3. The system requests HR to select at least one office before saving.

#### Deactivate Cancelled

1. HR cancels the employee deactivation confirmation prompt.
2. The employee remains active in the system.
3. No employee information is changed.

---

### Permissions

- HR