[Student Alumni Management System(SRS).docx](https://github.com/user-attachments/files/22991716/Student.Alumni.Management.System.SRS.docx)


Software Requirements Specification (SRS) for Student Alumni Management System
1. Introduction

1.1 Purpose
The purpose of this Software Requirements Specification (SRS) document is to describe the requirements, objectives, and overall functionalities of the Student Alumni Management System. This document defines how the system enables communication and collaboration between alumni and current students of an academic institution. It serves as a guide for developers, testers, and stakeholders throughout the system’s development and maintenance phases.
[text](url)

1.2 Intended Audience

This document is intended for:

●	Developers: To understand system functionality, architecture, and database integration.

●	Testers: To verify that the software meets specified requirements.

●	Project Supervisors and Evaluators: To assess design correctness, completeness, and alignment with project objectives.

●	End Users: Including students, alumni, to understand the purpose and scope of the system.

1.3 Intended Use

The system facilitates seamless communication and data sharing between alumni and students. It enables users to:

●	Separate register and login to their accounts.

●	Add and view events, announcements and job opportunities.

●	Alumni will have the access to edit any event.

●	Alumni and students both can add achievements and make donations to institutional causes.

●	Strengthen alumni-student networking for mentoring, fundraising, and knowledge exchange.

●	Alumni will add their current profile for networking and better connection.

1.4 Product Scope

The Student Alumni Management System is a dynamic, database-driven web application developed using PHP and MySQL. The system’s scope includes user authentication, role-based access control, content management, and data viewing modules for both alumni and students.

 The system’s primary goals are to:

●	Bridge the communication gap between alumni and current students.

●	Provide an organized digital platform for alumni - student engagement.

●	Encourage knowledge sharing, event participation, job help and institutional development.

1.5 Risk Definitions

Potential project risks include:

●	Data Security Risk: Unauthorized access to personal and institutional data.

●	Server Downtime Risk: Unavailability due to hosting or network failure.

●	Database Corruption Risk: Loss of stored alumni and student information.

 Mitigation strategies include implementing input validation, secure authentication, regular data backups, and reliable hosting infrastructure.


2. Overall Description

2.1 User Classes and Characteristics

The system identifies the following user classes:

●	Alumni: Register then login, update profiles, add events, give announcements, post achievements, make donations, and share job opportunities.

●	Student: Register then login, view announcements, events, alumni achievements, and job postings.

2.2 User Needs

●	Alumni: Require an efficient medium to contribute to the institution and stay updated about events.

●	Students: Need access to alumni achievements, job opportunities, and events for career guidance.

2.3 Operating Environment

●	Frontend: HTML, CSS, JavaScript

●	Backend: PHP (server-side scripting)

●	Database: MySQL

●	Server Environment: Apache/XAMPP

●	Operating System: Windows or Linux

●	Browser Compatibility: Chrome, Firefox, Edge

2.4 Constraints

●	Requires an active internet connection and web browser.

●	Dependent on local or remote MySQL server connectivity.

●	Limited scalability for large alumni networks unless optimized.

●	Security measures must comply with institutional policies.

2.5 Assumptions and Dependencies

●	Users have basic computer literacy.

●	Internet access is stable and reliable.

●	Institutional email IDs are used for authentication.

●	The database schema provided in alumni.sql remains consistent during system updates.

3. Requirements

3.1 Functional Requirements

FR1. User Registration and Login

●	Description: Users (students and alumni) must register and log in using valid credentials.

●	Confirmation: Successful login redirects to respective separate dashboards.

FR2. Profile Management

●	Description: Users can update and edit their personal and academic information.

●	Confirmation: Updated data is stored in the database and viewable upon next login.

FR3. Announcement Module

●	Description: Alumni can post announcements visible to all users.

●	Confirmation: Students and alumni both can view announcements on their dashboards.

FR4. Event Management

●	Description: Alumni can create new events also as an admin they will have the right to edit and delete events.

●	Confirmation: All users can view event details and schedules.

FR5. Job Posting and Viewing

●	Description: Alumni can share job opportunities for all users.

●	Confirmation: Other users can check the job opportunities and also can apply according to their basis.

FR6. Achievement Sharing

●	Description: Alumni and students can post their achievements with details and images.

●	Confirmation: Entries appear under “Achievements” for all users.

FR7. Donation Management

●	Description: Alumni can add a donation card with details and view total contributions.

●	Confirmation: All users are able to donate .

FR8. Data Viewing and Search

●	Description: Students and alumni can search announcements, events, or jobs.

●	Confirmation: Search results dynamically retrieved from the database.

FR9. Session and Database Management

●	Description: System maintains session tracking and secure database access through db.php.

●	Confirmation: Invalid or expired sessions automatically logged out.

FR10. Photo Gallery Management

●       Description: System allows users to upload, view, and delete images in the photo gallery. Uploaded images are stored securely in the server and linked to the user’s profile. These will be visible for all users as a user profile.

●       Confirmation: Uploaded photos are displayed instantly in the gallery, and deleted images are permanently removed from the database. Also users will be able to reupload or edit action.

FR11. User Profile Management
●       Description: System enables users to view and update their personal information, including name, current work place, contact, email, social link. The profile data is securely stored and updated in the database.

●      Confirmation: Updated profile details are reflected immediately upon saving, and changes are verified through a success message.

3.2 Non-Functional Requirements

NFR1. Performance

●	The system should load all dashboard pages within 3 seconds under normal conditions.

NFR2. Security

●	Passwords must be stored in encrypted form. Passwords must be 8 characters or more using upper case, lower case and numbers.

●	All form inputs should undergo validation to prevent SQL injection and cross-site scripting (XSS).

NFR3. Reliability

●	Data backups should be taken weekly to prevent information loss.

NFR4. Usability

●	The interface should be simple, intuitive, and accessible for all user categories.

NFR5. Maintainability

●	The PHP and MySQL code should be modular, allowing easy updates or debugging.

NFR6. Availability

●	The system should maintain 99% uptime during institutional hours.

NFR7. Portability

●	The system should run seamlessly on standard browsers and across desktop devices.


4. Conclusion:

The Student Alumni Management System provides an efficient digital solution to foster alumni-student interaction. By integrating communication, career, and contribution modules, it enhances institutional connectivity and engagement. The specifications detailed in this document serve as a comprehensive guide for developers and evaluators to ensure successful implementation, testing, and deployment.
