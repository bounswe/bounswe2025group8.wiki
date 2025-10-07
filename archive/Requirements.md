# Neighborhood Assistance Board - Requirements

## **Table of Contents**
- [Revision History](#revision-history)
- [Introduction](#intro)
- [1. Functional Requirements](#functional-requirements)
   - [User Requirements](#user-requirements)
     - [Registration/Login](#registrationlogin)
     - [Guest User](#guest-user)
     - [Registered User](#registered-user)
     - [Administrator](#administrator)
     - [Registered User Interactions](#registered-user-interactions)
     - [Personal Page](#personal-page)
     - [Feed](#feed)
     - [Task Creation & Management](#task-creation-and-management)
     - [Task Assignment & Completion](#task-assignment-and-completion)
   - [System Requirements](#system-requirements)
     - [Communication & Notifications](#notifications)
     - [Search](#search)
     - [Labels](#labels)
     - [Review & Rating System](#review-and-rating-system)
     - [Admin & Moderation Features](#admin-and-moderation-features)
     - [Payments & Monetization](#payments-and-monetization)
     - [Bookmarking](#bookmarking)
- [2. Non-Functional Requirements](#non-functional-requirements)
   - [Performance](#performance)
   - [Accessibility/Availability](#accessibilityavailability)
   - [Privacy](#privacy)
   - [UI/UX (Usability)](#uiux-usability)
- [Glossary](#glossary)

---
<a name="revision-history"></a>
## **Revision History**

| **Date**     | **Description**                                                                                                                                                     | **Author**             | **Commit ID** |
|--------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------|----------------|
| Sep 28       | correction in the 1.2.1 communication & notifications parts.                                                                                                                  | musakaangny            | [0d27474](https://github.com/bounswe/bounswe2025group8/wiki/Requirements/0d274741bc9d79d21964f0ffefaef81091384628)       |
| Sep 28       | Update sections 1.2.2 to 1.2.6 of the requirements document according to W3C standards                                                                                                                  | aahmeterenasl| [f2a0169](https://github.com/bounswe/bounswe2025group8/wiki/Requirements/f2a0169e7842af54b766047177483ff5988fef9b)      |
| Sep 28       | Update sections 1.1.6 to 1.2.1 of the requirements document according to W3C standards                                                                                                                  | musakaangny            | [3e2f9c7](https://github.com/bounswe/bounswe2025group8/wiki/Requirements/3e2f9c76abcc0edb2486f5d96731d13566d3493d)       |
| Sep 27       | Update sections 1.1.1 to 1.1.5 of the requirements document according to W3C standards                                                                                                                  | sonwezali              | [0070150](https://github.com/bounswe/bounswe2025group8/wiki/Requirements/0070150956845da3efcdcd07909adc5bfe34c7ee)        |
| Sep 27       | Update sections 1.2.7 to 2.4 of the requirements document according to W3C standards                                                                                                                  | uveysaydemir              | [63c35cd](https://github.com/bounswe/bounswe2025group8/wiki/Requirements/63c35cd4e3b0cb38ad4d54c10d4fe8f238bd7702)        |
| Apr 22       | Ambiguity related to User/ Registered user/ Guest user is solved                                                                                                                      | erayyuklu              | [155c848](https://github.com/bounswe/bounswe2025group8/wiki/Requirements/155c84882358d5db079e8cdb08045ce8ac40677f)         |
| Apr 19       | Add Revision History Table and an Introduction subsection                                                                                                                      | sonwezali              | [c70a417](https://github.com/bounswe/bounswe2025group8/wiki/Requirements/c70a4178b0dccbf89c95cf4ef1f82cca220ad02d)         |
| Mar 17       | Update the requirements according to feedback                                                                                                                      | sonwezali              | [d5ef63b](https://github.com/bounswe/bounswe2025group8/wiki/Requirements/d5ef63b016e7553888240d5b733411ceae07356d)         |
| Mar 17       | Updated Requirements (markdown)                                                                                                                                     | musakaangny            | [89e42ac](https://github.com/bounswe/bounswe2025group8/wiki/Requirements/89e42ac0913466129daed1b8dcb96904d0fb975f)         |
| Mar 17       | Some correction in functional requirements                                                                                                                          | musakaangny            | [871ed6e](https://github.com/bounswe/bounswe2025group8/wiki/Requirements/871ed6eeb70f2c3fafe73713f71e834a02c72b7e)         |
| Mar 17       | All changes in functional requirement are completed.                                                                                                                | musakaangny            | [636b18b](https://github.com/bounswe/bounswe2025group8/wiki/Requirements/636b18b44b9579ed026d6b6ae1805547a1b1d5ad)         |
| Mar 15       | "Review & Rating System", "Admin & Moderation Features", "Payments & Monetization" and "Bookmarking" parts are added under section 1.2.                           | ebruozcaki             | [923b0a2](https://github.com/bounswe/bounswe2025group8/wiki/Requirements/923b0a2810aff52d0eab1921d234fd1bd71c2d24)         |
| Mar 13       | Changes made in 1.1 and 2.2.                                                                                                                                        | musakaangny            | [1107cf9](https://github.com/bounswe/bounswe2025group8/wiki/Requirements/1107cf971e626355cda9f988f1e88093dc1c14c3)         |
| Mar 9        | Change non-functional requirements                                                                                                                                   | uveysyademir           | [1f298ed](https://github.com/bounswe/bounswe2025group8/wiki/Requirements/1f298ed6062af9e8af8c82028f82d12270949e93)         |
| Mar 7        | Additions and edits according to customer meeting                                                                                                                   | erayyuklu              | [cc8e6f6](https://github.com/bounswe/bounswe2025group8/wiki/Requirements/cc8e6f661c233581ecbc6b4186db4306aea9b19c)         |
| Mar 4        | Updated Requirements (markdown)                                                                                                                                     | musakaangny            | [ce491bc](https://github.com/bounswe/bounswe2025group8/wiki/Requirements/ce491bc2fca30150c3dde9312dcc568dd8a67ddf)         |
| Mar 4        | Added the first draft of the glossary                                                                                                                               | aahmeterensal          | [868bb8f](https://github.com/bounswe/bounswe2025group8/wiki/Requirements/868bb8fed4b04db3761f0b8ea06ab6852de442c2)         |
| Feb 28       | Edits on User Requirements                                                                                                                                          | erayyuklu              | [6b258ea](https://github.com/bounswe/bounswe2025group8/wiki/Requirements/6b258ea01324f89c86e1bcd7f6409ca36f63482a)         |
| Feb 28       | Added the draft version of requirements                                                                                                                             | sonwezali              | [f45aecd](https://github.com/bounswe/bounswe2025group8/wiki/Requirements/f45aecde60de0fc400305c14e86465acf29d9d20)         |
| Oct 7        | Updated requirements after customer meeting                                                                                                                           | erdkocak              | [116ca67](https://github.com/bounswe/bounswe2025group8/wiki/Requirements/116ca6739f47a295a0ecdb5b1f7ba1078eac4d6b)         |

<a name="intro"></a>
## Introduction

The **Neighborhood Assistance Board** is a community-driven web and mobile platform designed to connect individuals who need help with those willing to offer assistance. It empowers registered users to post and manage various types of assistance requests—such as grocery shopping, tutoring, or minor repairs—and enables volunteers to browse, accept, and complete tasks based on their availability and location.

The platform prioritizes accessibility, trust, and usability, with features like personalized feeds, volunteer tracking, ratings and reviews, and privacy-preserving communication. It also supports community-based moderation and task categorization to enhance safety and relevance.

This document outlines the complete set of functional and non-functional requirements that guide the development of the system. 

<a name="functional-requirements"></a>
## **1. Functional Requirements**

<a name="user-requirements"></a>
### **1.1 User Requirements**

<a name="registrationlogin"></a>
#### **1.1.1 Registration/Login**
- 1.1.1.1 Guest users shall be able to **register** using their credentials. These credentials are: Name, surname, username, e-mail address and phone number.
- 1.1.1.2 Registered users shall be able to **log in** using their e-mail address and password.
- 1.1.1.3 Registered users shall have **password recovery** options available. Password reset links shall be **single-use** and **valid for one day**.
- 1.1.1.4 Account activation shall require **e-mail verification**.
- 1.1.1.5 Passwords shall meet **minimum strength as defined in the glossary**, without any additional complexity rules.
- 1.1.1.6 Credentials shall be **stored with strong one-way hashing**.
- 1.1.1.7 **2FA** shall be available as an optional control. 
- 1.1.1.8 Registration shall include **explicit consent to the privacy policy**, which shall clearly explain what happens when an account or data is deleted. The system shall collect minimum necessary data only.
- 1.1.1.9 Login/register forms shall support **internationalized input**, **standard language tags (BCP 47)**, **RTL (Right-to-Left)** where applicable, and **locale-aware** dates/numbers.
- 1.1.1.10 All form fields shall have **clear error messages** (announced to assistive tech), **keyboard operability**, **sufficient color contrast**, and **scalable text**.

<a name="guest-user"></a>
#### **1.1.2 Guest User**
- 1.1.2.1 Guest users shall be able to **view public assistance requests** but cannot interact with them.
- 1.1.2.2 To **post a request** or **volunteer**, guest users shall **register and log in**.
- 1.1.2.3 Public pages shall maintain **sufficient color contrast**, **text scalability**, and **full keyboard navigation**.
- 1.1.2.4 Where interaction is disabled for guests, the UI shall **clearly explain why** and how to enable access (register/login).

<a name="registered-user"></a>
#### **1.1.3 Registered User**
- 1.1.3.1 Registered users shall be able to create, edit, and delete assistance requests.
- 1.1.3.2 Registered users shall be able to **volunteer for available requests**.
- 1.1.3.3 Registered users shall have access to a **dashboard** displaying their current activities and past activities.
- 1.1.3.4 Requesters shall be able to cancel or update their tasks.
- 1.1.3.5 Registered users shall be able to enter location for tasks manually.
- 1.1.3.6 Users shall be able to **view and export** their own activity history; an **activity feed** shall be **exportable in Activity Streams 2.0** where applicable. *(Activity Streams 2.0; Portability)*
- 1.1.3.7 Users shall have **data rights controls**: view/download their data, **withdraw consent**, and **request deletion** via the UI.
- 1.1.3.8 Location entry shall support **locale formats**; exact location is **hidden from public by default**. 
- 1.1.3.9 The dashboard shall show **community impact indicators** (e.g., fulfilled requests, hours contributed) in **accessible visual and textual forms**.
- 1.1.3.10 Create/edit flows shall be **WCAG-conformant** (labels, focus order, contrast, keyboard operability).

<a name="administrator"></a>
#### **1.1.4 Administrator**
- 1.1.4.1 Administrators shall be able to **manage registered user accounts**.
- 1.1.4.2 Administrators shall be able to **monitor and moderate content** posted on the platform.
- 1.1.4.3 Administrators shall have **reporting, triage, escalation, and resolution** tools for harmful behavior with **auditable logs** and **transparent outcomes**.
- 1.1.4.4 Administrative capabilities shall follow **role-based access control** and **least-privilege**.

<a name="registered-user-interactions"></a>
#### **1.1.5 Registered User Interactions**
- 1.1.5.1 Registered users shall be able to **communicate via a private channel**.
- 1.1.5.2 Registered users shall be able to **rate and review** each other after task completion.
- 1.1.5.3 Users shall be able to **report**, **block**, and **mute** other users or content.
- 1.1.5.4 Rating/review features shall include **guidelines**, **dispute/appeal** mechanisms, and checks that **discourage harassment or bias** (e.g., rate-limits, flagging).
- 1.1.5.5 Communication UIs shall support **multiple languages**, **alt text** for non-text content, and **keyboard navigation**.

<a name="personal-page"></a>
#### **1.1.6 Personal Page**
- 1.1.6.1 The system shall display each registered user’s essential information -including name, past and active tasks, average rating, total completed tasks, and reviews- without revealing the registered user’s location.
- 1.1.6.2 Registered users shall be able to edit their personal information.
- 1.1.6.3 Sensitive data (e.g. phone, exact location) shall not be public by default.
- 1.1.6.4 Personal page content shall be accessible: text alternatives for images (e.g., profile pictures), keyboard navigation, and screen-reader-friendly structure.
- 1.1.6.5 Personal information editing shall support internationalization (Unicode, BCP 47 tags, locale-aware formatting).


<a name="feed"></a>
#### **1.1.7 Feed**
- 1.1.7.1 Registered users shall have a personalized feed displaying relevant assistance requests.
- 1.1.7.2 All users shall be able to filter assistance requests based on relevant criteria (e.g., category, location, urgency) to facilitate easy discovery.
- 1.1.7.3 The feed shall support Activity Streams 2.0 representation for interoperability and portability.
- 1.1.7.4 Filters and sorting controls shall be fully accessible (keyboard operable, assistive technology compatible, with sufficient contrast).
- 1.1.7.5 Feed ranking or personalization algorithms shall be transparent, with explanations provided to users on why items appear. **Tasks of interest, deadlines, and location shall be considered in ranking.**


<a name="task-creation-and-management"></a>
#### **1.1.8 Task Creation & Management**
- 1.1.8.1 Tasks shall include: title, description, category, location, deadline, requirements, urgency level and volunteer number.
- 1.1.8.2 All users shall be able to categorize tasks (groceries, tutoring, repairs, etc.).
- 1.1.8.3 Volunteers shall be able to browse and search available tasks.
- 1.1.8.4 All users shall be able to track task status (posted, assigned, in-progress, completed).
- 1.1.8.5 Registered users shall be able to attach **multiple** photos (up to 4) to task requests when relevant. Supported formats are left to the team’s discretion, and a reasonable maximum file size limit shall be applied.
- 1.1.8.6 Registered users shall be able to use auto-creation option for recurring tasks.
- 1.1.8.7 Recurring tasks should not be re-created if no volunteers were assigned. Non-recurring tasks should expire on the deadline. **Recurring task deadlines shall remain the same unless manually edited by the user.**
- 1.1.8.8 Task creation/editing forms shall comply with WCAG (labels, focus order, error identification) and support multilingual input.
- 1.1.8.9 Uploaded photos shall require alt text for accessibility, and metadata (e.g., GPS location in EXIF) shall be stripped or anonymized by default.
- 1.1.8.10 Task recurrence and deadlines shall respect locale-aware date/time formats. (i18n)
- 1.1.8.11 Task data shall be stored securely and only shared with authorized users (e.g., assignee, requester). (Security & Protection)

<a name="task-assignment-and-completion"></a>
#### **1.1.9 Task Assignment & Completion**
- 1.1.9.1 Registered users shall only be able to see the exact location and phone number once they are assigned to the task.
- 1.1.9.2 Requesters shall be able to confirm task completion.
- 1.1.9.3 Requesters shall be able to select the assignee among volunteers. **Both one-by-one and group selection approaches shall be supported.**
- 1.1.9.4 Requesters shall be able to change the assignee for a task after it was assigned to a volunteer.
- 1.1.9.5 Registered users shall not be able to volunteer for a task once it has been assigned. However, if the assignment is canceled, the task shall become available for new volunteers.
- 1.1.9.6 Communication of sensitive details (phone, address) shall be encrypted in transit and access-logged.
- 1.1.9.7 Task completion workflows shall provide accessible confirmation dialogs and feedback messages.
- 1.1.9.8 Assignment and completion activities shall be available for export in Activity Streams 2.0 format where relevant.


<a name="system-requirements"></a>
## **1.2 System Requirements**

<a name="notifications"></a>
### **1.2.1 Communication & Notifications**
- 1.2.1.1 The system shall send real-time notifications when a registered user’s request is accepted or updated.
- 1.2.1.2 Registered users shall have the ability to customize notification settings (e.g., email, push notifications).
- 1.2.1.3 Registered users shall be allowed to share their phone numbers only after a task has been assigned. A built-in chat feature is not required.
- 1.2.1.4 Notifications shall be sent for updates related to users, bookmarked users, tasks, and potentially specific categories.
- 1.2.1.5 Notifications shall respect user privacy: they shall not include sensitive personal data (e.g., phone number, exact address) unless explicitly authorized.
- 1.2.1.6 Notification delivery shall support multiple languages and locale-specific date/time formatting.
- 1.2.1.7 Notifications shall be delivered in accessible formats (screen-reader friendly, distinguishable from background, actionable via keyboard where relevant).
- 1.2.1.8 All notification events shall be logged securely to provide traceability and accountability.


<a name="search"></a>
### **1.2.2 Search**
- 1.2.2.1 The system shall provide a **search function** allowing all users to find assistance requests based on keywords, location, and category.
- 1.2.2.2 Registered user profiles shall be accessed through searching and filtering. Location and rating shall be used as filters.
- 1.2.2.3 The engagement metrics, including the number of created tasks, completed tasks, completion rate, and average rating, shall be incorporated into the default task sorting criteria.
- 1.2.2.4 There shall be an option to filter tasks by rating and a sorting feature.
- 1.2.2.5 The task titles shall be searchable.
- 1.2.2.6 The default sorting shall be based on a combination of criteria, including deadline, location, and the registered user's past activity. However, all users shall have the flexibility to customize the sorting criteria according to their preferences.
- 1.2.2.7 The search and filtering functions shall be **accessible** with keyboard navigation, text alternatives, predictable focus order, and compatibility with assistive technologies.
- 1.2.2.8 The system shall support **multilingual search** using **standard language tags (BCP 47)** and handle **RTL (Right-to-Left)** scripts where applicable.

<a name="labels"></a>
### **1.2.3 Labels**
- 1.2.3.1 Registered users shall be able to add tags/labels to their assistance requests to improve discoverability. **Users may propose custom tags, and moderators can create tags upon request.**
- 1.2.3.2 The system shall allow filtering based on **labels**.
- 1.2.3.3 Labels shall support **multiple languages and scripts** (LTR and RTL).

<a name="review-and-rating-system"></a>
### **1.2.4 Review & Rating System**
- 1.2.4.1 Reviews shall consist of a score and a comment, no categories. **Reviews shall be two-way between requesters and volunteers.**
- 1.2.4.2 Registered users shall be able to dispute or appeal negative reviews through the reporting system including report type and description.
- 1.2.4.3 There shall be reporting system to prevent fake reviews.
- 1.2.4.4 Reviews shall not be anonymous.
- 1.2.4.5 Registered users shall be able to see their improvement over time through badges (5 tasks completed, 10 tasks completed etc.; graphs are optional).
- 1.2.4.6 User activities related to reviews and ratings shall be represented in **Activity Streams 2.0** format to support interoperability and social engagement.
- 1.2.4.7 Review and rating information shall be available to **assistive technologies** to ensure inclusivity. 

<a name="admin-and-moderation-features"></a>
### **1.2.5 Admin & Moderation Features**
- 1.2.5.1 There could be admins selected from registered users of the communities (optional).
- 1.2.5.2 Community admins shall be able to close tasks with a comment, delete tasks, suspend accounts, but not have control over privacy-related matters.
- 1.2.5.3 Foul language or inappropriate content shall be reported by registered users; there shall be **no automatic filtering**, and inappropriate content shall be handled **through user reports**.
- 1.2.5.4 Admin moderation actions (task closures, suspensions, deletions) shall be **logged** and represented in **Activity Streams 2.0** format.
- 1.2.5.5 Moderation features shall follow **fairness and non-discrimination principles**, ensuring equal treatment across demographics, cultures, and abilities.

<a name="payments-and-monetization"></a>
### **1.2.6 Payments & Monetization**
- 1.2.6.1 There shall not be any kind of payment system.
- 1.2.6.2 Voluntary donations would sustain the app.
- 1.2.6.3 If donation tracking is implemented, donation-related activities shall be represented in **Activity Streams 2.0** format for interoperability. 
- 1.2.6.4 Donation data shall follow **privacy by design principles**: collect only minimal necessary information, ensure anonymization/pseudonymization where possible, and provide clear transparency to users.

<a name="bookmarking"></a>
### 1.2.7 Bookmarking

- 1.2.7.1 Registered users shall be able to bookmark tasks, and follow each other.  
- 1.2.7.2 Bookmarked items shall be organized using predefined tags provided by community admins, allowing users to select these tags for searching.  
- 1.2.7.3 Registered users shall receive notifications when a bookmarked task is updated.  
- 1.2.7.4 Bookmarks shall be kept private.  
- 1.2.7.5 The system shall represent bookmarking and following activities in a standardized format (e.g., Activity Streams 2.0) to enable interoperability and data portability.  

---

<a name="non-functional-requirements"></a>
## **2. Non-Functional Requirements**

<a name="performance"></a>
### **2.1 Performance and Scalability**

- 2.1.1 The system shall provide a responsive experience with page load times of under 2 seconds for 95% of user requests, ensuring smooth interactions across devices.  
- 2.1.2 The system shall efficiently handle varying levels of traffic by supporting up to 5,000 concurrent users and processing up to 500 requests per second during peak hours.  
- 2.1.3 The system shall continuously monitor performance metrics—including average response time, server load, and downtime—to maintain optimal operation, targeting a minimum uptime of 99.9%.  

---

<a name="accessibilityavailability"></a>
### **2.2 Accessibility/Availability**

- 2.2.1 The platform shall conform to WCAG 2.1 Level AA standards and ensure that at least 95% of its pages are designed to be highly accessible to all users, including those with disabilities.  
- 2.2.1.1 This includes providing text alternatives for non-text content, ensuring sufficient color contrast, scalable text, keyboard navigation support, and compatibility with assistive technologies.  
- 2.2.2 The system shall maintain an availability target of 99.9% uptime, which translates to no more than approximately 8.77 hours of downtime per year.  
- 2.2.3 The platform shall support internationalization (i18n) by using BCP 47 language tags, handling left-to-right and right-to-left scripts, and applying locale-appropriate formats for dates, numbers, and currencies.  

---

<a name="privacy"></a>
### **2.3 Privacy and Security**

- 2.3.1 The platform shall comply with the General Data Protection Regulation (GDPR), ensuring that all personal data is processed in a lawful, transparent, and purpose-specific manner.  
- 2.3.2 The platform shall adhere to the Turkish Law on the Protection of Personal Data (KVKK) by enforcing data minimization, ensuring data accuracy, and implementing robust security measures to prevent unauthorized access and data breaches.  
- 2.3.3 The platform shall present clear and comprehensive privacy policies that detail how user data is collected, stored, processed, and shared, ensuring transparency and user awareness.  
- 2.3.4 Privacy by Design shall be applied: collect only minimum necessary data, support anonymization/pseudonymization where possible, and provide users with clear consent and control over their data.  
- 2.3.5 All sensitive data shall be encrypted both in transit and at rest, with strong authentication and access control mechanisms.  

---

<a name="uiux-usability"></a>
### **2.4 UI/UX (Usability)**

- 2.4.1 The user interface shall be designed for maximum usability, featuring intuitive navigation and a clear presentation of critical information (such as task details and user ratings) to facilitate a seamless user experience.  
- 2.4.2 The interface shall follow consistent and predictable navigation patterns, adapting to different devices and contexts (responsive/adaptive design).  
- 2.4.3 The system shall support inclusive design principles, ensuring equitable access across abilities, cultures, and demographics, and avoiding discriminatory patterns.  
- 2.4.4 The system shall provide feedback and recognition mechanisms (e.g., likes, badges, or acknowledgments) to encourage participation and highlight contributions.  
---

## Glossary

* **Credentials**: Authentication information (e.g., username and password) used to verify a user's identity.

* **Registered Users**: Individuals who have created an account on the platform, allowing them to access personalized features.

* **Guest User**: An unregistered visitor who can browse public assistance requests but has limited platform interactions.

* **All users**: Registered users and guest users.

* **Register**: The process of creating an account by providing necessary credentials and personal details.

* **Log In**: The action of accessing a registered account by entering valid credentials.

* **Public Assistance Requests**: Tasks or services posted on the platform that are visible to all users, including guest users.

* **Post a Request**: The action of creating a new assistance request by providing task details and requirements.

*  **Volunteer**: A user who offers to help with an assistance request posted by another user.

* **Dashboard**: A personalized interface displaying user's current activities and past activities.

* **Administrator**: A user with elevated privileges responsible for managing users, monitoring activities, and ensuring platform integrity.

* **Feed**: A dynamic list of relevant assistance requests to users, allowing them to browse and select tasks.

* **Notification**: Alerts or messages informing users about important updates, such as new requests, volunteer sign-ups, or task completions.

* **Tags/Labels**: Keywords or categories assigned to assistance requests for better organization and searchability.

* **Verification**: The process of confirming the authenticity of users or tasks to maintain trust and safety within the platform.

* **Requester**: Any registered user who creates or posts assistance requests.
