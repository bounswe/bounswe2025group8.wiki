# Neighborhood Assistance Board - Requirements

## **Table of Contents**
1. [Functional Requirements](#functional-requirements)
   - [User Requirements](#user-requirements)
     - [Registration/Login](#registrationlogin)
     - [Guest User](#guest-user)
     - [Registered User](#registered-user)
     - [Administrator](#administrator)
     - [User Interactions](#user-interactions)
     - [Personal Page](#personal-page)
     - [Feed](#feed)
     - [Task Management](#task-management)
   - [System Requirements](#system-requirements)
     - [Notification](#notification)
     - [Search](#search)
     - [Labels](#labels)
     - [Verification](#verification)
2. [Non-Functional Requirements](#non-functional-requirements)
   - [Performance](#performance)
   - [Accessibility/Availability](#accessibilityavailability)
   - [Privacy](#privacy)
   - [UI/UX (Usability)](#uiux-usability)
3. [Glossary](#glossary)

---

<a name="functional-requirements"></a>
## **1. Functional Requirements**

<a name="user-requirements"></a>
### **1.1 User Requirements**

<a name="registrationlogin"></a>
#### **1.1.1 Registration/Login**
- 1.1.1.1 Users shall be able to **register** using their credentials.
- 1.1.1.2 Registered users shall be able to **log in** using their credentials.
- 1.1.1.3 Registered users shall have **password recovery** options available.

<a name="guest-user"></a>
#### **1.1.2 Guest User**
- 1.1.2.1 Guest users shall be able to **view public assistance requests** but cannot interact with them.
- 1.1.2.2 To **post a request** or **volunteer**, users must **register and log in**.

<a name="registered-user"></a>
#### **1.1.3 Registered User**
- 1.1.3.1 Registered users shall be able to **post new assistance requests**.
- 1.1.3.2 Registered users shall be able to **volunteer for available requests**.
- 1.1.3.3 Registered users shall have access to a **dashboard** displaying their current activities and past activities.
- 1.1.3.4 Requesters shall be able to cancel or update their tasks.


<a name="administrator"></a>
#### **1.1.4 Administrator**
- 1.1.4.1 Administrators shall be able to **manage user accounts**.
- 1.1.4.2 Administrators shall be able to **monitor and moderate content** posted on the platform.

<a name="user-interactions"></a>
#### **1.1.5 User Interactions**
- 1.1.5.1 Registered users shall be able to **communicate**.
- 1.1.5.2 Registered users shall be able to **rate and review** each other after task completion.

<a name="personal-page"></a>
#### **1.1.6 Personal Page**
- 1.1.6.1 Each user shall have a **profile page** displaying their information.
- 1.1.6.2 Users shall be able to **edit their personal information**.

<a name="feed"></a>
#### **1.1.7 Feed**
- 1.1.7.1 Users shall have a **personalized feed** displaying relevant assistance requests.
- 1.1.7.2 Users shall be able to **filter** requests.

<a name="task-management"></a>
#### **1.1.8 Task Management**
- 1.1.8.1 Users must be able to create, edit, and delete help requests.
- 1.1.8.2 Tasks must include: description, category, urgency level, time requirements, and location.
- 1.1.8.3 Users must be able to categorize tasks (groceries, tutoring, repairs, etc.).
- 1.1.8.4 Volunteers must be able to browse and search available tasks.
- 1.1.8.5 Users must be able to track task status (posted, assigned, in-progress, completed).
- 1.1.8.6 Users must be able to attach photos to task requests when relevant.

<a name="system-requirements"></a>
## **1.2 System Requirements**

<a name="notification"></a>
### **1.2.1 Notification**
- 1.2.1.1 The system shall send **real-time notifications** when a user’s request is accepted or updated.
- 1.2.1.2 Users shall have the ability to **customize notification settings** (e.g., email, push notifications).

<a name="search"></a>
### **1.2.2 Search**
- 1.2.2.1 The system shall provide a **search function** allowing users to find assistance requests based on keywords, location, and category.
- 1.2.2.2 The search function shall support **auto-suggestions** to improve usability.

<a name="labels"></a>
### **1.2.3 Labels**
- 1.2.3.1 Users shall be able to add **tags/labels** to their assistance requests to improve discoverability.
- 1.2.3.2 The system shall allow filtering based on **popular labels** (e.g., "urgent," "long-term").

<a name="verification"></a>
### **1.2.4 Verification**
- 1.2.4.1 The system shall implement a **verification process** for volunteers to enhance reliability.
- 1.2.4.2 Verified users shall have a **special badge** displayed on their profiles.

---

<a name="non-functional-requirements"></a>
## **2. Non-Functional Requirements**

<a name="performance"></a>
### **2.1 Performance**
- 2.1.1 The system shall aim to provide a **responsive and scalable experience** for users.
- 2.1.2 The system shall handle **varying levels of traffic efficiently**.

<a name="accessibilityavailability"></a>
### **2.2 Accessibility/Availability**
- 2.2.1 The platform shall be **accessible to a diverse range of users**, including those with disabilities.
- 2.2.2 The system should aim for **high availability and minimal downtime**.

<a name="privacy"></a>
### **2.3 Privacy**
- 2.3.1 User data shall be **protected**.

<a name="uiux-usability"></a>
### **2.4 UI/UX (Usability)**
- 2.4.1 The user interface shall prioritize **ease of use and intuitive navigation**.

---

## Glossary

* **Credentials**: Authentication information (e.g., username and password) used to verify a user's identity.

* **Registered Users**: Individuals who have created an account on the platform, allowing them to access personalized features.

* **Register**: The process of creating an account by providing necessary credentials and personal details.

* **Log In**: The action of accessing a registered account by entering valid credentials.

* **Guest User**: An unregistered visitor who can browse public assistance requests but has limited platform interactions.

* **Public Assistance Requests**: Tasks or services posted on the platform that are visible to all users, including guest users.

* **Post a Request**: The action of creating a new assistance request by providing task details and requirements.

*  **Volunteer**: A user who offers to help with an assistance request posted by another user.

* **Dashboard**: A personalized interface displaying user's current activities and past activities.

* **Administrator**: A user with elevated privileges responsible for managing users, monitoring activities, and ensuring platform integrity.

* **Feed**: A dynamic list of relevant assistance requests to users, allowing them to browse and select tasks.

* **Notification**: Alerts or messages informing users about important updates, such as new requests, volunteer sign-ups, or task completions.

* **Tags/Labels**: Keywords or categories assigned to assistance requests for better organization and searchability.

* **Verification**: The process of confirming the authenticity of users or tasks to maintain trust and safety within the platform.
