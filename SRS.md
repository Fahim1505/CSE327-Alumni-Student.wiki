[Student Alumni Management System(SRS).docx](https://github.com/user-attachments/files/22991716/Student.Alumni.Management.System.SRS.docx)


# **Software Requirements Specification (SRS) for Student Alumni Management System**
***

## **Chapter 1: Introduction**

### **1.1 Purpose**
The **Student Alumni Management System** aims to enable smooth communication and collaboration between alumni and current students of an academic institution.  
This document defines the system’s goals, requirements, and overall functionalities.  
It serves as a reference for **developers**, **testers**, and **stakeholders** throughout the development and maintenance process.

---

### **1.2 Intended Audience**
This document is intended for:

* **Developers:** To understand functionality, architecture, and database integration.  
* **Testers:** To verify that the software meets all defined requirements.  
* **Project Supervisors & Evaluators:** To assess correctness, completeness, and alignment with objectives.  
* **End Users:** Including students and alumni, to understand the purpose and scope of the system.

---

### **1.3 Intended Use**
The system facilitates data sharing and interaction between alumni and students.  
Users will be able to:

* Register and log in using separate credentials.  
* Add and view **events**, **announcements**, and **job opportunities**.  
* Alumni can **edit or delete events**.  
* Both alumni and students can post **achievements** and make **donations**.  
* Alumni can share their **current profiles** for better networking.

---

### **1.4 Product Scope**
This project is a **web-based application** built with **PHP** and **MySQL**.  
It includes user authentication, role-based access, content management, and data-viewing features.  

**Main Goals:**
* Bridge the communication gap between alumni and students.  
* Provide an organized digital platform for engagement.  
* Encourage knowledge sharing, job networking, and event participation.

---

### **1.5 Risk Definitions**
**Potential Risks:**
* **Data Security Risk:** Unauthorized access to private data.  
* **Server Downtime Risk:** Temporary unavailability due to server or network issues.  
* **Database Corruption Risk:** Possible data loss or inconsistency.

**Mitigation Strategies:**
Implement secure authentication, validation, regular backups, and use reliable hosting infrastructure.

---

## **Chapter 2: Overall Description**

### **2.1 User Classes and Characteristics**
* **Alumni:** Register, log in, edit profile, add events, announcements, achievements, donations, and job postings.  
* **Students:** Register, log in, view announcements, events, alumni achievements, and job listings.

---

### **2.2 User Needs**
* **Alumni:** Need an efficient platform to contribute and stay connected.  
* **Students:** Need easy access to alumni achievements, events, and job opportunities.

---

### **2.3 Operating Environment**
* **Frontend:** HTML, CSS, JavaScript  
* **Backend:** PHP  
* **Database:** MySQL  
* **Server Environment:** Apache/XAMPP  
* **Operating System:** Windows or Linux  
* **Browser Compatibility:** Chrome, Firefox, Edge

---

### **2.4 Constraints**
* Requires a stable internet connection and browser.  
* Dependent on local or remote MySQL server.  
* Limited scalability for very large alumni networks.  
* Must comply with institutional security policies.

---

### **2.5 Assumptions and Dependencies**
* Users have basic computer knowledge.  
* Internet access is reliable.  
* Institutional email IDs are used for authentication.  
* Database schema (`alumni.sql`) remains consistent across updates.

---

## **Chapter 3: Requirements**

### **3.1 Functional Requirements**

#### **FR1. User Registration and Login**
* **Description:** Users (students and alumni) must register and log in with valid credentials.  
* **Confirmation:** Successful login redirects to respective dashboards.

#### **FR2. Profile Management**
* **Description:** Users can edit personal and academic data.  
* **Confirmation:** Updated data saved in the database and visible after next login.

#### **FR3. Announcement Module**
* **Description:** Alumni can post announcements visible to all.  
* **Confirmation:** Displayed on dashboards of both alumni and students.

#### **FR4. Event Management**
* **Description:** Alumni can create, edit, and delete events.  
* **Confirmation:** All users can view event details and schedules.

#### **FR5. Job Posting and Viewing**
* **Description:** Alumni can share job openings.  
* **Confirmation:** Users can browse and apply to jobs.

#### **FR6. Achievement Sharing**
* **Description:** Alumni and students can post achievements with images.  
* **Confirmation:** Shown under “Achievements” for all users.

#### **FR7. Donation Management**
* **Description:** Alumni can create donation cards and view total contributions.  
* **Confirmation:** All users can donate and view donation history.

#### **FR8. Data Viewing and Search**
* **Description:** Search announcements, events, or job opportunities.  
* **Confirmation:** Results retrieved dynamically from the database.

#### **FR9. Session and Database Management**
* **Description:** Maintain secure sessions and database connections via `db.php`.  
* **Confirmation:** Invalid sessions auto-logout.

#### **FR10. Photo Gallery Management**
* **Description:** Upload, view, and delete profile/gallery images.  
* **Confirmation:** Uploaded images appear instantly; deleted ones removed permanently.

---

### **3.2 Non-Functional Requirements**

#### **NFR1. Performance**
* System should load all pages within **3 seconds** under normal conditions.

#### **NFR2. Security**
* Passwords must be stored in **encrypted form**.  
* Input validation must prevent **SQL injection** and **XSS**.

#### **NFR3. Reliability**
* Perform weekly database backups.

#### **NFR4. Usability**
* Simple, intuitive, and accessible interface.

#### **NFR5. Maintainability**
* Code must be modular and easy to debug.

#### **NFR6. Availability**
* Maintain **99% uptime** during institutional hours.

#### **NFR7. Portability**
* Compatible across modern browsers and desktop platforms.

---

## **Chapter 4: Conclusion**
The **Student Alumni Management System** provides a digital bridge between students and alumni.  
By combining communication, job networking, and contribution features, it strengthens institutional relationships and engagement.  
This SRS serves as a guide for developers, testers, and evaluators for successful **implementation, testing, and deployment**.

---

[Student Alumni Management System (SRS).docx](https://github.com/user-attachments/files/22991716/Student.Alumni.Management.System.SRS.docx)

