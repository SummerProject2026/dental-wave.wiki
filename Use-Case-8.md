## HR Notifies Manager of Schedule Change

### Preconditions

- The HR user is logged in with a valid session.
- HR has approved a time-off request.
- The approved request affects the employee work schedule.
- A manager account exists for the affected office or department.

### Postconditions

#### Success

- The system successfully generates and sends a schedule change notification to the appropriate manager.
- The manager is informed that a schedule update may be required.

#### Failure

- The system informs HR that the notification could not be delivered.
- The approved request remains saved even if the notification fails.

---

### Main Flow

1. HR approves a time-off request.
2. The system checks whether the approved request affects the employee schedule. [No Schedule Impact]
3. The system creates a schedule change notification.
4. The system sends the notification to the appropriate manager. [Notification Delivery Failure]
5. The notification includes:
   - Employee name
   - Approved time-off date or date range
   - Reason/comment, if provided
   - Schedule update needed
6. The manager views the notification.
7. The manager updates the schedule or calendar as needed.

---

### Sub Flow

#### Schedule Change Notification

1. The system generates a notification after the time-off request is approved.
2. The notification is added to the manager’s notification list or dashboard.
3. The notification remains visible until viewed by the manager.

---

### Alternate Flow

#### No Schedule Impact

1. The system determines that the approved time-off request does not affect any scheduled shifts.
2. No notification is sent to the manager.
3. The approved request is saved normally.

#### Notification Delivery Failure

1. The system encounters an error while sending the notification.
2. The system logs the notification failure.
3. The approved request remains saved in the system.
4. HR is informed that the manager notification could not be delivered.

---

### Permissions

- HR
- Manager