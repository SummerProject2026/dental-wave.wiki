# Purpose
This document defines the functional and non-functional requirements for the Assistant Scheduler system. The document serves as the authoritative reference for development, testing, and stakeholder review for the SummerProject2026 team.

# Project Overview
Assistant Scheduler is a cross-platform scheduling and employee management application designed specifically for dental offices. It enables dental assistants to view schedules and submit time-off requests, allows HR personnel to manage and approve requests, and empowers scheduling managers to create, edit, and publish monthly calendars. The platform is delivered as both a web application and a mobile app.

# Scope
The system encompasses the following capabilities:
* Monthly schedule creation and publication
* Employee availability and time-off request management
* HR review and approval workflows
* Automated schedule updates and staff notifications
* Printable schedule output

# Definition and Roles
Role | Description
-- | --
Assistant | Dental assistant employees who view schedules and submit requests
HR | Human Resources personnel who review, approve, or reject time-off requests and manage employees
Manager | Scheduling manager responsible for creating, editing, and publishing monthly schedules
Admin | System administrator with full access

# Functional Requirements
## Authentication
 Feature | Actor | Description
 -- | -- | --
User Login | All roles | The system shall provide a secure login screen requiring username and password authentication.
Role-Based Access | All roles | The system shall enforce role-based access control distinguishing Assistant, HR, and manager permissions.

## Schedule Management
Feature | Actor | Description
-- | -- | --
View Monthly Schedule | Assistant | Employees shall be able to view the published monthly schedule in a calendar format.
Create Monthly Schedule | Manager | The scheduling manager shall be able to draft and create a monthly schedule.
Edit Draft Calendar | Manager | The scheduling manager shall be able to edit a draft calendar before publishing.
Publish Calendar | Manager | The scheduling manager shall be able to publish the finalized monthly schedule, making it visible to all staff.
Print Monthly Schedule | Manager | The system shall support printing the monthly schedule in a formatted, print-ready layout.
Automatic Schedule Update | System | Upon HR approval of a time-off request or emergency, the affected schedule shall be automatically updated to reflect the change.

## Time-Off & Emergency Requests
Feature | Actor | Description
-- | -- | --
Submit Time-Off Request | Assistant | Employees shall be able to submit a time-off request specifying date(s) and reason.
Submit Emergency Request | Assistant | Employees shall be able to submit an emergency absence notification with urgency flagging.
HR Review Requests | HR | HR personnel shall be able to view all pending time-off and emergency requests in a unified queue.
HR Approve / Reject Requests | HR | HR personnel shall be able to approve or reject individual time-off and emergency requests with optional notes.

## Notifications & Communication
Feature | Actor | Description
-- | -- | --
Alert HR of New Requests | System | The system shall automatically alert HR when a new time-off request or emergency is submitted by an employee.
Employee Schedule Update Notification | System | Employees shall receive a notification when the published schedule is updated or a new schedule is published.
HR Sends Schedule Change Notes | HR | HR shall be able to send notes or memos to employees regarding schedule changes.
Manager Reviews HR Notes | Manager | The scheduling manager shall be able to view notes sent by HR.

## Employee Management
Feature | Actor | Description
-- | -- | --
HR Manages Employees | HR | HR shall be able to add, deactivate, or update employee records within the system.
View Personal Calendar | Assistant | Employees shall be able to view their own personal schedule and shift assignments.

# Non functional requirements
Category | Requirement
-- | --
Performance | The schedule view shall load within 5 seconds under normal operating conditions. Schedule computation complexity is bounded by O(n²) where n is the number of staff entries.
Printability | Monthly schedules shall be formatted and exportable for physical printing in a clear, readable layout.
Usability | The user interface shall be intuitive for non-technical dental office staff, requiring minimal training to navigate.
Security | All data shall be transmitted over HTTPS. User authentication shall enforce secure password storage and session management.
Availability | The system should target 99% uptime during business hours (Mon–Fri, 7 AM–7 PM).
Scalability | The system shall be deployable on AWS infrastructure and support scaling to accommodate multiple dental office locations.

# Use Cases
The following table summarizes the primary system use cases, the associated actors, and a brief description of each interaction. For detailed uses cases, click [here](

UC # | Use Case | Actor | Description
-- | -- | -- | --
UC-01 | User Logs In | All Roles | Any user authenticates with credentials to access their role-specific dashboard.
UC-02 | Employee Views Personal Calendar | Assistant | Employee views their own assigned schedules for the month.
UC-03 | Employee Requests Time Off | Assistant | Employee submits a formal time-off requests.
UC-04 | HR Views Universal Calendar | HR | HR views the complete staff schedule showing all employees and schedules.
UC-05 | HR Reviews Time-Off Requests | HR | HR reviews the list of pending time-off and emergency requests.
UC-06 | HR Approves/Rejects Time-Off Requests | HR | HR makes a decision on a pending request; system updates schedule accordingly.
UC-07 | HR Manages Employees | HR | HR adds new employees, deactivates accounts, or edits employee profiles.
UC-08 | HR Sends Schedule Change Notes | HR | HR sends memos or notes to employees about schedule modifications.
UC-09 | Manager Edits Draft Calendar | Manager | Scheduling manager edits and adjusts the draft monthly calendar.
UC-10 | Manager Reviews HR Notes | Manager | Scheduling manager reads HR-sent notes related to scheduling.
UC-11 | Manager Publishes Calendar | Manager | Scheduling manager finalizes and publishes the monthly schedule to all staff.
UC-12 | Employee Receives Schedule Update Notification | Assistant | Employee is notified when the schedule changes or a new schedule is published.

# Technology Stack & Constraints
All development must adhere to the following technology decisions established for SummerProject2026:
Category | Technology | Notes
-- | -- | --
Language | Java | Core backend programming language
IDE | IntelliJ IDEA | Primary development environment
Database | PostgreSQL | Relational database for all persistent data
ORM | Hibernate | Database management and object-relational mapping
Build Tool | Maven | Dependency management and build automation
Backend Framework | Spring Boot | REST API and application framework
Web Frontend | Angular | Browser-based web application
Mobile App | React Native | iOS and Android mobile application
Cloud / Hosting | AWS | Deployment and infrastructure
Version Control | GitHub | Source code management and collaboration
UI Design | Figma | UI/UX mockups and design specifications
Diagram Tool | UMLetino | UML diagrams and system modeling

# Assumptions & Dependencies
* All users will have access to a device with a modern web browser or a mobile device running iOS or Android.
* AWS infrastructure and credentials will be provisioned prior to deployment.
* GitHub will be used for all version control; team members are expected to follow agreed branching conventions.
* Figma designs are finalized and approved before frontend development begins.
* UML diagrams in UMLetino serve as the authoritative reference for system design.
* PostgreSQL will be hosted on AWS RDS or equivalent managed service.

# Out of Scope
* Payroll processing or integration with payroll systems
* Patient appointment scheduling (this system is for staff only)
* Real-time chat or messaging between employees

# Revision History
Version | Date | Description | Author
-- | -- | -- | --
1.0 | May 25, 2026 | Initial draft | Kristika
