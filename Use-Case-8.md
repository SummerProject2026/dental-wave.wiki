## HR Notifies Manager of Schedule Change

### Preconditions
 - The user is logged in as HR.
 - HR has approved a time-off request.
 - The approved time-off request affects the work schedule.

### Main Flow
 1. HR approves a time-off request.
 2. The system checks whether the approved request affects the employee schedule.
 3. The system creates a schedule change notification.
 4. The system sends the notification to the manager.
 5. The notification includes:
    - Employee name
    - Approved time-off date or date range
    - Reason/comment, if provided
    - Schedule update needed
 6. The manager views the notification.
 7. The manager updates the schedule/calendar as needed.

___

### Permissions

 - HR
 - Manager