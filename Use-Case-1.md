# User Logs In

## Preconditions
* The system is running and accessible via web browser or mobile app.
* The user has a valid account.
* The user has a working internet connection.
* The user is not currently logged in (no active session exists).

## Postconditions
### Success
The user is authenticated, a session token is created, and the user is redirected to their role-specific dashboard.

### Failure 
No session is created. The user remains on the login screen with an appropriate error message.

## Main flow
* The user navigates to the Assistant Scheduler login page via web browser or opens the mobile app.
* The system displays the login form with Username and Password fields and a Login button.
* The user enters their registered username into the Username field.
* The user enters their password into the Password field.
* The user clicks/taps the Login button to submit credentials.
* The system validates that both fields are non-empty and meet minimum format requirements.
* The system sends credentials to the authentication service; verifies username and password against the PostgreSQL database using secure hashed comparison. [_[Incorrect Credentials]_](#incorrect-credentials)
* The system determines the user's assigned role (Assistant, HR, or Manager)
* The system creates a secure session token and stores it for the session duration.
* The system redirects the user to their role-specific home dashboard.

## Sub flows
### Role-Based Dashboard Redirect
* After authentication, the system reads the user's role field from the database.
* If role = Assistant -> redirect to Personal Calendar View (UC2).
* If role = HR -> redirect to Universal Calendar and Request Queue (UC4 / UC5).
* If role = Manager -> redirect to Draft Calendar Editor (UC9).

### Session Timeout Handling
* The system sets an inactivity session timeout (e.g., 30 minutes).
* If the user is idle past the timeout, the session token is invalidated.
* On the next action, the system redirects to the login page with a message: "Your session has expired. Please log in again."

## Alternate flows
### Incorrect Credentials
* The authentication service finds no matching record or password hash does not match.
* The system displays: "Invalid username or password. Please try again."
* The user is returned to the login form to retry.