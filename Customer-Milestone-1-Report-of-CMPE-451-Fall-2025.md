# Milestone 1 Report

## Introduction

Before getting right into the Milestone Review, it is nice to remember the project. **Neighborhood Assistance Board** brings back the community spirit of old neighborhoods, powered by modern technology. Whether you need help with grocery shopping, tutoring, minor repairs, or want to volunteer your skills, our web and mobile platform connects neighbors who need assistance with those ready to help. With personalized task feeds, secure communication, verified ratings, and location-based matching, we make neighborhood cooperation simple, safe, and trustworthy.

Even though all the features are not implemented yet, we had a great leap towards being a great team with the lessons we learned from the previous semester, which will make us build the community we want to live in. 

## Project Status

The project is approaching the Minimum Viable Product (MVP) stage. It includes most of the key functionalities such as **creating a request**, **volunteering**, and **being accepted as a volunteer**. We are ahead of schedule for the first milestone and we implemented some of the features from our intermediate milestone [Milestone 1.5 - DaVinci](https://github.com/bounswe/bounswe2025group8/milestone/7). The system has already been deployed, although it is currently operating without an HTTPS certificate. We have taken immediate steps to get one.

However, it currently lacks crucial accessibility features, which are essential for such a project.

Consequently, we are revising the deliverables for upcoming milestones to integrate this work. Our immediate priority will be a targeted subset of these features, specifically, focusing on enhancements for the visually impaired, rather than addressing all accessibility standards at once. This focused approach will help us deliver higher-quality, well-tested implementations that make a real impact.

## Summary of Customer Feedback and Reflections

The customer provided targeted feedback emphasizing feature alignment, user safety, and inclusivity. Each scenario should explicitly correspond to a defined system feature, avoiding elements outside scope. While the category-based filtering was well received, the addition of location-based search was requested.

The customer recommended implementing a complaint and reporting mechanism for inappropriate content and ensuring strict privacy protection by concealing personal information. They also highlighted the need for volunteer confirmation workflows and reminder notifications prior to assigned events.

Further feedback included improving the review system with sub-categories and separate ratings for requester and volunteer roles, and enhancing visual representations to clearly illustrate interactions. The platform should also foster community inclusivity and broaden activity domains. Finally, global accessibility in location selection should be supported in the mobile version.

## List and Status of All Project Deliverables

Below is a summary table listing all major deliverables required for **Customer Milestone 1**, along with their current completion status and relevant links.

| Deliverable | Description | Status | Link / Reference |
|--------------|-------------|--------|------------------|
| **Revised Software Requirements Specification (SRS)** | Requirements document updated to align with W3C standards and customer feedback. Existing requirements were reviewed, clarified, and expanded. | 🟢 Completed | [Requirements Wiki Page](https://github.com/bounswe/bounswe2025group8/wiki/Requirements) |
| **Revised Software Design (UML Diagrams)** | Use case, class, and sequence diagrams were revised according to updated requirements. The class structure was refined to better represent the project architecture, sequence diagrams were aligned with the new class diagram and corrected for alt fragments, and new admin features were added to the use case diagrams. | 🟢 Completed | [Design Diagrams Wiki Section](https://github.com/bounswe/bounswe2025group8/wiki#-diagrams) |
| **Team Development Policies** | The team follows clear collaboration and version control standards. The communication plan (revised for CMPE451) defines weekly meetings, rapid communication channels, and lab coordination. Existing Git conventions from CMPE352 are maintained, including branch naming (`name/field/topic`) and Conventional Commits for structured commit history. | 🟢 Completed | [Communication Plan](https://github.com/bounswe/bounswe2025group8/wiki/Communication-Plan), [Commit Message Standards](https://github.com/bounswe/bounswe2025group8/wiki/Commit-Message-Standards), [Branch Naming Standard](https://github.com/bounswe/bounswe2025group8/wiki/Branch-Naming-Standard) |
| **Project Plan** | The project plan is structured around five GitHub milestones that define development phases and deliverables. Milestones 0.5 and 1 have been largely completed, covering requirements, design updates, and deployment of initial core features (login, register, post assistance, volunteer, visiting profile). Milestones 1.5, 2, and 3 are scheduled for MVP delivery and final deployment. Each milestone includes specific deliverables and future objectives. Even though we have defined objectives and deliverables, plans are prone to change which is their strength. | 🟡 In Progress | [Milestone 0.5 – Renaissance](https://github.com/bounswe/bounswe2025group8/milestone/5), [Milestone 1 – __init__](https://github.com/bounswe/bounswe2025group8/milestone/6), [Milestone 1.5 – DaVinci](https://github.com/bounswe/bounswe2025group8/milestone/7), [Milestone 2 – MVP Delivery](https://github.com/bounswe/bounswe2025group8/milestone/3), [Milestone 3 – Final Delivery](https://github.com/bounswe/bounswe2025group8/milestone/4) |
| **Weekly Reports and Meeting Notes** | Weekly reports and meeting notes are regularly maintained on the wiki, including summaries of internal discussions and customer meetings. These records ensure consistent tracking of progress, decisions, and feedback. | 🟢 Completed | [Meeting Notes Wiki Section](https://github.com/bounswe/bounswe2025group8/wiki#-meeting-notes) |
| **Milestone Review** | The milestone review is written collaboratively and the full review is compiled. | 🟢 Completed | — |
| **Individual Contributions** | You can see the individual contributions in this page. | 🟢 Completed | — |
| **Pre-release Version of the Software** | Pre-release created on 21 October 2025 including full source code (frontend, backend, mobile) and an Android APK file. The release contains all features implemented for this milestone. | 🟢 Completed | [Pre-release on GitHub](https://github.com/bounswe/bounswe2025group8/releases/tag/customer-milestone-1_cmpe451-fall2025) |

## Evaluation of the Status

We now have fully functional Frontend, Mobile, and Backend components that deliver both the planned features and several additional improvements beyond our initial schedule. Our documentation, including meeting notes, implementation documentations, and lab reports, along with our repository structure and Wiki page, are well-organized and consistently follow established conventions.

Despite these achievements, a few areas still require attention. The system currently lacks HTTPS certificate and accessibility features, both of which are critical for ensuring user trust, data protection, and inclusivity.

To address these issues promptly, we have begun the process of obtaining and configuring an HTTPS certificate. In parallel, we have opened an issue in our repository to revise the milestone deliverables, incorporating a structured plan for the implementation of accessibility features. This ensures that future development efforts remain organized, transparent, and aligned with our overall project goals.

## Evaluation of tools and processes for project management

### Tools: Github Projects

To effectively manage our project tasks and monitor overall progress, we started using GitHub Projects. This tool served as our central hub for organizing work, tracking progress, and maintaining visibility across the team.

**How it was used:**
GitHub Projects proved instrumental in structuring our work. We effectively utilized its iteration view for granular task management within our development cycles, enabling us to decompose larger objectives into manageable items. The roadmap view provided a higher-level overview, helping us visualize the project's trajectory and key milestones over time. Each task was assigned, its status updated, and progress was tracked directly within the platform.

**Enhanced Tracking:** GitHub Projects significantly "improved our tracking." It offered a clear, centralized location for all tasks, making it easy for team members to see what needed to be done, who was responsible, and the current status. This clarity was invaluable for individual accountability and team alignment.

**Comprehensive Visibility:** The various views (backlog, roadmap) provided excellent visibility into both granular task progress and the broader project timeline. This helped us anticipate potential bottlenecks and communicate progress.

**Challenges/Limitations:** A notable limitation we encountered was the absence of custom automated workflows in that would synchronize updates between issues and the Project board. This meant repetitive manual status assignments and updates to field values, rather than having these actions triggered automatically by changes in issue progress. This occasionally added overhead and required manual maintenance to ensure the project board accurately reflected the current state of work. 

Effective communication and a structured approach to our work were vital for our team's cohesion and productivity.

### Processes: Iteration-based Development 

**How it was implemented:** We adopted a development cycle inspired by Agile methodologies, operating in 2 or 3-week long iterations. This structured approach allowed us to focus on a defined set of deliverables within each period. Complementing this, we held weekly syncs every Thursday. These meetings served as a crucial touchpoint for the entire team, providing a dedicated forum for updates, discussions, and problem-solving.

**Improved Efficiency:** The "iterations improved efficiency by dividing the tasks" into manageable chunks. This fostered focused work and made progress easier to measure. It allowed us to deliver value incrementally and adapt to changes more readily.

**Accountability and Alignment:** Weekly syncs ensured that everyone was aware of individual and team progress, upcoming challenges, and any blockers. They provided a regular forum for discussion, decision-making, and real-time problem-solving, keeping the team aligned with project goals and fostering a strong sense of shared ownership.

**Predictability:** The consistent rhythm of iterations and syncs brought a welcome sense of predictability to our workflow, which aided in planning, managing expectations, and providing regular updates.

**Challenges/Limitations:** The initial planning and breakdown of tasks for each 2-3 week iteration required dedicated time and effort. If not done thoroughly, this could occasionally lead to mid-cycle adjustments or a less clear focus for the team.

## **Covered Requirements: 

## **1. Functional Requirements**

### **1.1 User Requirements**

#### **1.1.1 Registration/Login**
- 1.1.1.1 Guest users shall be able to **register** using their credentials. These credentials are: Name, surname, username, e-mail address and phone number.
- 1.1.1.2 Registered users shall be able to **log in** using their e-mail address and password.
- 1.1.1.5 Passwords shall meet **minimum strength as defined in the glossary**, without any additional complexity rules.
- 1.1.1.6 Credentials shall be **stored with strong one-way hashing**.
- 1.1.1.8 Registration shall include explicit consent to privacy/terms; collect minimum necessary data only. **(Partially Implemented)**

#### **1.1.2 Guest User**
- 1.1.2.1 Guest users shall be able to **view public assistance requests** but cannot interact with them.
- 1.1.2.2 To **post a request** or **volunteer**, guest users shall **register and log in**.
- 1.1.2.4 Where interaction is disabled for guests, the UI shall **clearly explain why** and how to enable access (register/login).

#### **1.1.3 Registered User**
- 1.1.3.1 Registered users shall be able to create, edit, and delete assistance requests. (except delete)
- 1.1.3.2 Registered users shall be able to **volunteer for available requests**.
- 1.1.3.3 Registered users shall have access to a **dashboard** displaying their current activities and past activities.
- 1.1.3.4 Requesters shall be able to cancel or update their tasks.
- 1.1.3.5 Registered users shall be able to enter location for tasks manually.
- 1.1.3.8 Location entry shall support **locale formats**; exact location is **hidden from public by default**. **(Partially Implemented)**

#### **1.1.6 Personal Page**
- 1.1.6.1 The system shall display each registered user’s essential information -including name, past and active tasks, average rating, total completed tasks, and reviews- without revealing the registered user’s location.
- 1.1.6.2 Registered users shall be able to edit their personal information.
- 1.1.6.3 Sensitive data (e.g. phone, exact location) shall not be public by default.

#### **1.1.7 Feed**
- 1.1.7.2 All users shall be able to filter assistance requests based on relevant criteria (e.g., category, location, urgency) to facilitate easy discovery.

#### **1.1.8 Task Creation & Management**
- 1.1.8.1 Tasks shall include: title, description, category, location, deadline, requirements, urgency level and volunteer number.
- 1.1.8.2 All users shall be able to categorize tasks (groceries, tutoring, repairs, etc.).
- 1.1.8.3 Volunteers shall be able to browse and search available tasks. **(Partially Implemented)**
- 1.1.8.4 All users shall be able to track task status (posted, assigned, in-progress, completed). **(Partially Implemented)**
- 1.1.8.11 Task data shall be stored securely and only shared with authorized users (e.g., assignee, requester). (Security & Protection)

#### **1.1.9 Task Assignment & Completion**
- 1.1.9.1 Registered users shall only be able to see the exact location and phone number once they are assigned to the task.
- 1.1.9.3 Requesters shall be able to select the assignee among volunteers. **Both one-by-one and group selection approaches shall be supported.**
- 1.1.9.4 Requesters shall be able to change the assignee for a task after it was assigned to a volunteer.
- 1.1.9.5 Registered users shall not be able to volunteer for a task once it has been assigned. However, if the assignment is canceled, the task shall become available for new volunteers.
- 1.1.9.6 Communication of sensitive details (phone, address) shall be encrypted in transit and access-logged.


## **1.2 System Requirements**

### **1.2.1 Communication & Notifications**
- 1.2.1.1 The system shall send real-time notifications when a registered user’s request is accepted or updated.
- 1.2.1.3 Registered users shall be allowed to share their phone numbers only after a task has been assigned. A built-in chat feature is not required.
- 1.2.1.5 Notifications shall respect user privacy: they shall not include sensitive personal data (e.g., phone number, exact address) unless explicitly authorized.
- 1.2.1.8 All notification events shall be logged securely to provide traceability and accountability.

### **1.2.2 Search** **(Partially Implemented)**
- 1.2.2.1 The system shall provide a **search function** allowing all users to find assistance requests based on keywords, location, and category. (except location)
- 1.2.2.5 The task titles shall be searchable.

---

## **2. Non-Functional Requirements**

### **2.3 Privacy and Security**

- 2.3.1 The platform shall comply with the General Data Protection Regulation (GDPR), ensuring that all personal data is processed in a lawful, transparent, and purpose-specific manner.  
- 2.3.2 The platform shall adhere to the Turkish Law on the Protection of Personal Data (KVKK) by enforcing data minimization, ensuring data accuracy, and implementing robust security measures to prevent unauthorized access and data breaches.  
- 2.3.4 Privacy by Design shall be applied: collect only minimum necessary data, support anonymization/pseudonymization where possible, and provide users with clear consent and control over their data.  
- 2.3.5 All sensitive data shall be encrypted both in transit and at rest, with strong authentication and access control mechanisms.  

### **2.4 UI/UX (Usability)**

- 2.4.1 The user interface shall be designed for maximum usability, featuring intuitive navigation and a clear presentation of critical information (such as task details and user ratings) to facilitate a seamless user experience.  
- 2.4.2 The interface shall follow consistent and predictable navigation patterns, adapting to different devices and contexts (responsive/adaptive design).  
- 2.4.3 The system shall support inclusive design principles, ensuring equitable access across abilities, cultures, and demographics, and avoiding discriminatory patterns.  **(Partially Implemented)**

---

## Individual Contributions

### Üveys Aydemir
- Responsibilities: Fixing bugs and refactoring UI in frontend. Also resolve conflicts in some PRs.
- Main contributions: During the Milestone 1, I focused on improving the frontend codebase—refactoring some UI components like the home page, sidebar, search bar and the post-assistance feature to make them more system and user friendly. I also helped bring in categories page and the “all requests” page. Also, I created and reviewed several pull requests aimed. On the process side, I stayed active in issue management—handling assigned items, creating new ones where needed, and reviewing teammates’ issues to keep things on track.
- Code-related significant issues: 
  - [Refactoring of the frontend of "Home Page"](https://github.com/bounswe/bounswe2025group8/issues/258)
  - [Refactoring of the frontend of "Post Assistance Feature"](https://github.com/bounswe/bounswe2025group8/issues/261)
    - [PR 277](https://github.com/bounswe/bounswe2025group8/pull/277)
  - [Refactor sidebar](https://github.com/bounswe/bounswe2025group8/issues/317) 
    - [PR 318](https://github.com/bounswe/bounswe2025group8/pull/318)
  - [Refactor searchbar](https://github.com/bounswe/bounswe2025group8/issues/319) 
    - [PR 320](https://github.com/bounswe/bounswe2025group8/pull/320)
  - [Categories page](https://github.com/bounswe/bounswe2025group8/issues/321)
  - [Refactor ui of categories and password service pages](https://github.com/bounswe/bounswe2025group8/issues/330)
    - [PR 331](https://github.com/bounswe/bounswe2025group8/pull/331)
  - [Fix the Design Issue in All Requests Page](https://github.com/bounswe/bounswe2025group8/issues/327)
    - [PR 328](https://github.com/bounswe/bounswe2025group8/pull/328)
    - [PR 326](https://github.com/bounswe/bounswe2025group8/pull/326)
  - [Selecting Volunteers and Being a Volunteer Feature](https://github.com/bounswe/bounswe2025group8/issues/382)
    - [PR 385](https://github.com/bounswe/bounswe2025group8/pull/385)
  - [Unseen task details on volunteer tab on profile](https://github.com/bounswe/bounswe2025group8/issues/401)
    - [PR 402](https://github.com/bounswe/bounswe2025group8/pull/402)
  - [Empty title and description error in create request](https://github.com/bounswe/bounswe2025group8/issues/405)
    - [PR 406](https://github.com/bounswe/bounswe2025group8/pull/406)
- Non-code-related significant issues: 
  - [#207](https://github.com/bounswe/bounswe2025group8/issues/207)
  - [#221](https://github.com/bounswe/bounswe2025group8/issues/221)
  - [#242](https://github.com/bounswe/bounswe2025group8/issues/242)
  - [#243](https://github.com/bounswe/bounswe2025group8/issues/243)
  - [#276](https://github.com/bounswe/bounswe2025group8/issues/276)
  - [#339](https://github.com/bounswe/bounswe2025group8/issues/339)
  - [#287](https://github.com/bounswe/bounswe2025group8/issues/287)
  - [#386](https://github.com/bounswe/bounswe2025group8/issues/386)
- Pull requests that you have created, merged, and reviewed
    - [init: Frontend/development #237](https://github.com/bounswe/bounswe2025group8/pull/237)
    - [Frontend/development #239](https://github.com/bounswe/bounswe2025group8/pull/239)
    - [All implementations in Frontend/development to main for deployment #361](https://github.com/bounswe/bounswe2025group8/pull/361)
    - [Frontend/development #366](https://github.com/bounswe/bounswe2025group8/pull/366)

### Ahmet Eren Aslan
- **Responsibilities:**  
  - Frontend development for web, integration with backend APIs, and reviewing major PRs related to the frontend.
- **Main Contributions:**  
  - Implemented core frontend features: Login/Register page, Home Page, Post Assistance, Volunteering, and Visiting Profile.  
  - Integrated backend functionality with frontend components.  
  - Developed Request Detail page with edit and delete functionalities.  
  - Maintained weekly reports and documentation for milestone progress.
- **Code-related Significant Issues:**  
  - [Issue #235](https://github.com/bounswe/bounswe2025group8/issues/235) – Implemented frontend of Login/Register page  
  - [Issue #261](https://github.com/bounswe/bounswe2025group8/issues/261) – Developed frontend for Post Assistance feature  
  - [PR #269](https://github.com/bounswe/bounswe2025group8/pull/269) – Integrated backend for login and registration  
  - [PR #314](https://github.com/bounswe/bounswe2025group8/pull/314) – API integration for Home Page  
  - [PR #342](https://github.com/bounswe/bounswe2025group8/pull/342) – Added Request Detail page with edit/delete
- **Non-code-related Significant Issues:**  
  - [Issue #220](https://github.com/bounswe/bounswe2025group8/issues/220) – Updated requirements according to W3C standards  
  - [Issue #310](https://github.com/bounswe/bounswe2025group8/issues/310) – Prepared frontend documentation for the first milestone  
  - [Issue #378](https://github.com/bounswe/bounswe2025group8/issues/378) – Documented Meeting 4 notes  
  - [Issue #252](https://github.com/bounswe/bounswe2025group8/issues/252) – Configured GitHub Projects for milestone tracking
- **Pull Requests Created, Merged, and Reviewed:**  
  - Created: [#237](https://github.com/bounswe/bounswe2025group8/pull/237), [#239](https://github.com/bounswe/bounswe2025group8/pull/239), [#314](https://github.com/bounswe/bounswe2025group8/pull/314), [#342](https://github.com/bounswe/bounswe2025group8/pull/342)  
  - Reviewed: [#270](https://github.com/bounswe/bounswe2025group8/pull/270), [#315](https://github.com/bounswe/bounswe2025group8/pull/315), [#326](https://github.com/bounswe/bounswe2025group8/pull/326), [#334](https://github.com/bounswe/bounswe2025group8/pull/334), [#343](https://github.com/bounswe/bounswe2025group8/pull/343), [#344](https://github.com/bounswe/bounswe2025group8/pull/344), [#345](https://github.com/bounswe/bounswe2025group8/pull/345)  
  - Conflicts & Resolutions: No major conflicts; minor merge conflicts resolved during PR integrations.
- **Additional Information:**  
  - Participated actively in meetings and agenda preparation.  
  - Contributed to milestone planning and deployment preparations.

### Musa Kaan Güney
- **Responsibilities:**  
  - Frontend development for web, integration with backend APIs, and reviewing major PRs related to the frontend.
- **Main Contributions:**  
  - Implemented core frontend features: Login/Register page, Home Page, Post Assistance, Volunteering, and Visiting Profile.  
  - Integrated backend functionality with frontend components.  
  - Maintained weekly reports and documentation for milestone progress.
  - Refactored the components and pages of frontend.
  - Developed All Request Page in home page.
  - Developed Profile page with edit profile features.

- **Code-related Significant Issues:**  
  - [#235](https://github.com/bounswe/bounswe2025group8/issues/235) – Login & Register  
  - [#258](https://github.com/bounswe/bounswe2025group8/issues/258) – Home Page
  - [#261](https://github.com/bounswe/bounswe2025group8/issues/261) – Post Assistance Feature  
  - [#290](https://github.com/bounswe/bounswe2025group8/issues/290) – Volunteer a Task Feature
  - [#303](https://github.com/bounswe/bounswe2025group8/issues/303) – Visiting Profile Feature 
  - [PR#322](https://github.com/bounswe/bounswe2025group8/pull/322) / [PR#323](https://github.com/bounswe/bounswe2025group8/pull/323) / [#325](https://github.com/bounswe/bounswe2025group8/issues/325)  – Refactor MainLayout and Side bar.
  - [PR#324](https://github.com/bounswe/bounswe2025group8/pull/324) / [PR#345](https://github.com/bounswe/bounswe2025group8/pull/345) / [#329](https://github.com/bounswe/bounswe2025group8/issues/329)– All Requests Page 
  - [PR#344](https://github.com/bounswe/bounswe2025group8/pull/344) – Profile Page 
  - [PR#375](https://github.com/bounswe/bounswe2025group8/pull/375) / [#374](https://github.com/bounswe/bounswe2025group8/issues/374) – Edit Profile Feature
  - [PR#381](https://github.com/bounswe/bounswe2025group8/pull/381) / [#382](https://github.com/bounswe/bounswe2025group8/issues/382) – Select and Be a Volunteer Features
  - [PR#380](https://github.com/bounswe/bounswe2025group8/pull/380) / [PR#410](https://github.com/bounswe/bounswe2025group8/pull/410) /[#379](https://github.com/bounswe/bounswe2025group8/issues/379) / [#409](https://github.com/bounswe/bounswe2025group8/issues/409) – Request Detail Page
  - [PR#364](https://github.com/bounswe/bounswe2025group8/pull/364) / [#363](https://github.com/bounswe/bounswe2025group8/issues/363) – Refactor Assets

- **Non-code-related Significant Issues:**  
  - [Issue #208](https://github.com/bounswe/bounswe2025group8/issues/219) – Update & Add Milestones
  - [Issue #219](https://github.com/bounswe/bounswe2025group8/issues/219) – Updated requirements according to W3C standards  
  - [Issue #362](https://github.com/bounswe/bounswe2025group8/issues/362) - Deploy the current version of the App

- **Pull Requests Created, Merged, and Reviewed:**  
  - Created:  [322](https://github.com/bounswe/bounswe2025group8/pull/322), [323](https://github.com/bounswe/bounswe2025group8/pull/323), [324](https://github.com/bounswe/bounswe2025group8/pull/324), [333](https://github.com/bounswe/bounswe2025group8/pull/333), [340](https://github.com/bounswe/bounswe2025group8/pull/340), [341](https://github.com/bounswe/bounswe2025group8/pull/341), [344](https://github.com/bounswe/bounswe2025group8/pull/344), [345](https://github.com/bounswe/bounswe2025group8/pull/345), [361](https://github.com/bounswe/bounswe2025group8/pull/361), [364](https://github.com/bounswe/bounswe2025group8/pull/364), [375](https://github.com/bounswe/bounswe2025group8/pull/375), [380](https://github.com/bounswe/bounswe2025group8/pull/380), [381](https://github.com/bounswe/bounswe2025group8/pull/381), [410](https://github.com/bounswe/bounswe2025group8/pull/410), [412](https://github.com/bounswe/bounswe2025group8/pull/412), [415](https://github.com/bounswe/bounswe2025group8/pull/415)
  - Reviewed: [#237](https://github.com/bounswe/bounswe2025group8/pull/237), [239](https://github.com/bounswe/bounswe2025group8/pull/239), [277](https://github.com/bounswe/bounswe2025group8/pull/277), [318](https://github.com/bounswe/bounswe2025group8/pull/318), [320](https://github.com/bounswe/bounswe2025group8/pull/320), [326](https://github.com/bounswe/bounswe2025group8/pull/326), [328](https://github.com/bounswe/bounswe2025group8/pull/328), [332](https://github.com/bounswe/bounswe2025group8/pull/332), [338](https://github.com/bounswe/bounswe2025group8/pull/338), [342](https://github.com/bounswe/bounswe2025group8/pull/342),[376](https://github.com/bounswe/bounswe2025group8/pull/376), [377](https://github.com/bounswe/bounswe2025group8/pull/377), [402](https://github.com/bounswe/bounswe2025group8/pull/402), [413](https://github.com/bounswe/bounswe2025group8/pull/413), [414](https://github.com/bounswe/bounswe2025group8/pull/414)
  - Conflicts & Resolutions: No major conflicts; minor merge conflicts resolved during PR integrations.

- **Additional Information:**  
  - Participated actively in meetings.  
  - Contributed to milestone planning and deployment preparations.

### Alperen Garip
- **Responsibilities:**  
  - Developer for the **mobile application (React Native/Expo)**.  
  - Helped to implement key mobile features, backend integrations, and bug fixes.  
  - Reviewed and merged PRs related to mobile development.  
  - Maintained weekly effort logs and documentation for Customer Milestone 1.

- **Main Contributions:**  
  - [PR #411](https://github.com/bounswe/bounswe2025group8/pull/411) – Helped to solve a bug about number of volunteered while selecting.
  - [PR #417](https://github.com/bounswe/bounswe2025group8/pull/417) – Reviewed and merged teammates’ PRs related to mobile functionality.  
  - [PR #418](https://github.com/bounswe/bounswe2025group8/pull/418) – Resolved a privacy bug where phone numbers were visible to non-assigned users.  
  - [PR #421](https://github.com/bounswe/bounswe2025group8/pull/421) – Fixed request detail errors and configured deployed backend IP for the mobile app.  
  - [PR #422](https://github.com/bounswe/bounswe2025group8/pull/422) – Added new signup field validations for improved user experience.  
  - Documented personal weekly effort reports and milestone progress on the wiki.

- **Code-related Significant Issues:**  
  - [Issue #391](https://github.com/bounswe/bounswe2025group8/issues/391) – Fixed request details error as volunteer/guest.  
  - [PR #417](https://github.com/bounswe/bounswe2025group8/pull/417) – Reviewed and merged teammate’s fixes for status message and related errors.
  - [PR #418](https://github.com/bounswe/bounswe2025group8/pull/418) – Fixed phone number visibility bug.  
  - [PR #421](https://github.com/bounswe/bounswe2025group8/pull/421) – Fixed request details and configured deployed IP.  
  - [PR #422](https://github.com/bounswe/bounswe2025group8/pull/422) – Added signup field validations.  


- **Non-code-related Significant Issues:**  
    - [Issue #224](https://github.com/bounswe/bounswe2025group8/issues/224) – Updated Use Case Diagram and the Register Feature Diagram.
    - [Issue #369](https://github.com/bounswe/bounswe2025group8/issues/369) – Wrote UX Design part of Demo documentation.
    - [Issue #372](https://github.com/bounswe/bounswe2025group8/issues/372) – Wrote Script part of Demo documentation.
  - Closed and reviewed several coordination and meeting issues (#232, #238, #246, #271, #281, #349).  
  - Updated personal effort logs on the wiki for each week.

- **Pull Requests Created, Merged, and Reviewed:**  
  - **Created:**  [#418](https://github.com/bounswe/bounswe2025group8/pull/418),[#421](https://github.com/bounswe/bounswe2025group8/pull/421),[#422](https://github.com/bounswe/bounswe2025group8/pull/422)
  - **Merged:** [#417](https://github.com/bounswe/bounswe2025group8/pull/417)  
  - **Reviewed:** [#417](https://github.com/bounswe/bounswe2025group8/pull/417)  
  - **Conflicts & Resolutions:** No major conflicts occurred; minor syncs handled during merges into `mobile/development`.

- **Additional Information:**  
  - Maintained the [Efforts Page – Alperen Garip](https://github.com/bounswe/bounswe2025group8/wiki/Personal-Efforts-Page-%E2%80%90%E2%80%90-Alperen-Garip).  
  - Participated in weekly meetings, lab meetings and milestone planning.  
  - Contributed to documentation and demo preparations for Customer Milestone 1.

### Eray Yüklü

- **Responsibilities**
   - Backend architecture maintenance and documentation from previous semester (CMPE 352)
   - Requirements engineering and W3C standards compliance
   - Customer meeting preparation and elicitation question development
   - Frontend development (transitioned mid-milestone due to team workload distribution)
   - Cross-platform integration and deployment coordination
   - Meeting facilitation, note-taking, and issue management

- **Main Contributions**
   - **Backend Foundation & Documentation:** Successfully migrated and maintained the backend system developed in CMPE 352, ensuring its reliability for Milestone 1. Reviewed and approved the backend migration PR [#249](https://github.com/bounswe/bounswe2025group8/pull/249), analyzed existing API documentation, and identified areas for improvement [#232](https://github.com/bounswe/bounswe2025group8/issues/232).
   - **Requirements & Standards Compliance:** Updated UML Sequence diagrams for Select Assignee and Recover Password features to reflect current implementation [#225](https://github.com/bounswe/bounswe2025group8/issues/225). Reviewed and validated sequence diagram implementations from team members [#228](https://github.com/bounswe/bounswe2025group8/issues/228).
   - **Customer Engagement & Elicitation:** Organized and facilitated customer alignment meeting [#263](https://github.com/bounswe/bounswe2025group8/issues/263), prepared comprehensive elicitation questions [#265](https://github.com/bounswe/bounswe2025group8/issues/265), created detailed meeting agenda [#266](https://github.com/bounswe/bounswe2025group8/issues/266), and implemented post-meeting requirement updates [#268](https://github.com/bounswe/bounswe2025group8/issues/268). Led backend team meeting specifically for elicitation question preparation [#275](https://github.com/bounswe/bounswe2025group8/issues/275).

   - **Frontend Development (Critical Mid-Milestone Transition):** Recognizing the frontend team's heavy workload and leveraging the stable backend foundation, transitioned to active frontend development role for the second half of Milestone 1. This demonstrated versatility across project domains, which is highly valued in this course. Key implementations include:
      - Developed Volunteer a Task feature [#290](https://github.com/bounswe/bounswe2025group8/issues/290)
      - Implemented Select Volunteer functionality [#335](https://github.com/bounswe/bounswe2025group8/issues/335) with PR [#334](https://github.com/bounswe/bounswe2025group8/pull/334)
      - Created Request Details Page with comprehensive functionality [PR #342](https://github.com/bounswe/bounswe2025group8/pull/342)
      - Fixed critical page reload bug after volunteering action [#347](https://github.com/bounswe/bounswe2025group8/issues/347)
      - Reviewed the resolved UI issues including categories, cards, and password reset flows [PR #331](https://github.com/bounswe/bounswe2025group8/pull/331)

   - **Backend Logic Refinement:** Implemented critical task status management logic to enforce count-based POSTED/ASSIGNED transitions [#383](https://github.com/bounswe/bounswe2025group8/issues/383) with PR [#384](https://github.com/bounswe/bounswe2025group8/pull/384), ensuring tasks remain in POSTED status until volunteer capacity is reached.

   - **Deployment & Integration:** Led deployment efforts for Milestone 1 [#362](https://github.com/bounswe/bounswe2025group8/issues/362), resolved critical backend-frontend connection issues on remote server [#404](https://github.com/bounswe/bounswe2025group8/issues/404) with PR [#416](https://github.com/bounswe/bounswe2025group8/pull/416). Conducted intensive cross-platform troubleshooting with mobile team to resolve authentication issues [#419](https://github.com/bounswe/bounswe2025group8/issues/419), implementing CORS configuration fixes [PR #420](https://github.com/bounswe/bounswe2025group8/pull/420) through synchronous HTTP status monitoring between GCP VM server and Expo-Go mobile environment.

   - **Demo Preparation:** Created comprehensive demo users and sample tasks for Milestone 1 presentation [#425](https://github.com/bounswe/bounswe2025group8/issues/425) to showcase platform functionality effectively.

   - **Project Management & Documentation:** Systematically created and organized parent-child issue hierarchies from meeting notes with proper labels and assignments [Issues #217-232](https://github.com/bounswe/bounswe2025group8/issues). Took detailed meeting notes and maintained wiki documentation for Meeting 1 ([Wiki Link](https://github.com/bounswe/bounswe2025group8/wiki/451---Meeting-Notes-1)) and Meeting 3 ([Wiki Link](https://github.com/bounswe/bounswe2025group8/wiki/451---Meeting-Notes-3)). Created Lab 3 report documentation ([Wiki Link](https://github.com/bounswe/bounswe2025group8/wiki/Lab3)). Updated and managed milestone implementation issue due dates [#313](https://github.com/bounswe/bounswe2025group8/issues/313).

   - **Code-related Significant Issues**
      - [Issue #225](https://github.com/bounswe/bounswe2025group8/issues/225) – Updated UML Sequence diagrams for Select Assignee and Recover Password
      - [Issue #232](https://github.com/bounswe/bounswe2025group8/issues/232) – Analyzed backend implementation and reviewed API documentation
      - [Issue #290](https://github.com/bounswe/bounswe2025group8/issues/290) – Implemented Volunteer a Task frontend feature
      - [Issue #335](https://github.com/bounswe/bounswe2025group8/issues/335) – Developed Select Volunteer frontend functionality
      - [Issue #347](https://github.com/bounswe/bounswe2025group8/issues/347) – Fixed page reload bug after volunteering
      - [Issue #383](https://github.com/bounswe/bounswe2025group8/issues/383) – Implemented task status logic for POSTED/ASSIGNED transitions
      - [Issue #404](https://github.com/bounswe/bounswe2025group8/issues/404) – Resolved backend-frontend connection issues on deployment server
      - [Issue #419](https://github.com/bounswe/bounswe2025group8/issues/419) – Fixed authentication issues for mobile platform access

   - **Non-code-related Significant Issues**
      - [Issue #216](https://github.com/bounswe/bounswe2025group8/issues/216) – Attended and participated in Thursday evening team meeting
      - [Issue #263](https://github.com/bounswe/bounswe2025group8/issues/263) – Organized Customer Alignment Meeting
      - [Issue #265](https://github.com/bounswe/bounswe2025group8/issues/265) – Prepared comprehensive elicitation questions for customer meeting
      - [Issue #266](https://github.com/bounswe/bounswe2025group8/issues/266) – Created detailed customer meeting agenda
      - [Issue #268](https://github.com/bounswe/bounswe2025group8/issues/268) – Implemented post-meeting requirement updates
      - [Issue #275](https://github.com/bounswe/bounswe2025group8/issues/275) – Organized backend team meeting for elicitation questions
      - [Issue #296](https://github.com/bounswe/bounswe2025group8/issues/296) – Created Lab 3 report and documentation
      - [Issue #307](https://github.com/bounswe/bounswe2025group8/issues/307) – Took detailed notes during Meeting 3
      - [Issue #313](https://github.com/bounswe/bounswe2025group8/issues/313) – Updated due dates for Milestone 1 implementation issues
      - [Issue #362](https://github.com/bounswe/bounswe2025group8/issues/362) – Coordinated deployment of current application version
      - [Issue #425](https://github.com/bounswe/bounswe2025group8/issues/425) – Created demo users and tasks for Milestone 1 presentation
      - [Issue #446](https://github.com/bounswe/bounswe2025group8/issues/446) – Documented Milestone 1 personal contributions

- **Pull Requests Created, Merged, and Reviewed**

   - Created & Merged
      - [PR #334](https://github.com/bounswe/bounswe2025group8/pull/334) – feat: FRONTEND - Select Volunteer Page
      - [PR #342](https://github.com/bounswe/bounswe2025group8/pull/342) – feat: FRONTEND - Request Details Page
      - [PR #384](https://github.com/bounswe/bounswe2025group8/pull/384) – feat(task-status): enforce count-based POSTED/ASSIGNED logic
      - [PR #416](https://github.com/bounswe/bounswe2025group8/pull/416) – fix(deployment): point frontend API to 35.222.191.20:8000
      - [PR #420](https://github.com/bounswe/bounswe2025group8/pull/420) – fix(auth): allow all origins (intensive cross-platform debugging with mobile team)

   - Reviewed & Merged
      - [PR #249](https://github.com/bounswe/bounswe2025group8/pull/249) – Old Backend Added (critical migration from CMPE 352)
      - [PR #331](https://github.com/bounswe/bounswe2025group8/pull/331) – fix(ui): categories, cards, forgot and reset password
      - [PR #389](https://github.com/bounswe/bounswe2025group8/pull/389) – Reviewed and approved frontend improvements

   - Issues Reviewed
      - [#228](https://github.com/bounswe/bounswe2025group8/issues/228) – Diagram Update(Cancel Assistance & Ban User)
      - [#235](https://github.com/bounswe/bounswe2025group8/issues/235) – Login/Register frontend review
      - [#252](https://github.com/bounswe/bounswe2025group8/issues/252) – GitHub Projects configuration review
      - [#253](https://github.com/bounswe/bounswe2025group8/issues/253),[#348](https://github.com/bounswe/bounswe2025group8/issues/348) – Other Team Members' Personal Weekly Report review
      - [#285](https://github.com/bounswe/bounswe2025group8/issues/285) – Requirements Update Review
      - [#330](https://github.com/bounswe/bounswe2025group8/issues/330) – Frontend UI Refactors Review


   - Conflicts & Resolutions: No major merge conflicts encountered. Minor conflicts during PR integrations were resolved through careful coordination with team members. The authentication fix PR [#420](https://github.com/bounswe/bounswe2025group8/pull/420) required extensive synchronous debugging sessions with the mobile team, monitoring HTTP status codes between the GCP VM server and Expo-Go mobile environment to identify and resolve CORS configuration issues.

   - Additional Information

      - Cross-Domain Expertise: Demonstrated versatility by actively contributing to backend architecture, requirements engineering, customer engagement, frontend development, and deployment operations throughout Milestone 1. This comprehensive involvement across multiple project domains aligns with course expectations for holistic participation.

      - Meeting Participation: Consistently attended all team meetings ([#216](https://github.com/bounswe/bounswe2025group8/issues/216), [#256](https://github.com/bounswe/bounswe2025group8/issues/256), [#275](https://github.com/bounswe/bounswe2025group8/issues/275), [#373](https://github.com/bounswe/bounswe2025group8/issues/373)), took detailed notes, and facilitated discussions. Created comprehensive meeting documentation on the project wiki.

      - Issue Management Excellence: Systematically created 15+ well-structured parent-child issues from meeting notes in Week 1 ([#217-232](https://github.com/bounswe/bounswe2025group8/issues?q=is%3Aissue%20%23217%20%23218%20%23219%20%23220%20%23221%20%23222%20%23223%20%23224%20%23225%20%23226%20%23227%20%23228%20%23229%20%23230%20%23231%20%23232)), establishing clear task hierarchy with appropriate labels, assignments, and categorization. Maintained consistent weekly personal reporting ([#238](https://github.com/bounswe/bounswe2025group8/issues/238), [#278](https://github.com/bounswe/bounswe2025group8/issues/278), [#336](https://github.com/bounswe/bounswe2025group8/issues/336), [#390](https://github.com/bounswe/bounswe2025group8/issues/390)).

      - Physical Collaboration: Organized in-person meeting with team member Erdem to review and resolve deployment issues from previous semester [#231](https://github.com/bounswe/bounswe2025group8/issues/231), demonstrating commitment to hands-on problem-solving.
I met with frontend team in the CMPE Lounge in the Week-3's weekend and we implemented the features that I mentioned above.
Also we met with entire team 1 day before 1st Milestone and worked long hours, handle the deployment problems and authentication problems with Mobile team collaboratively.

      - Strategic Pivot: Successfully transitioned from backend-focused role to active frontend development when team needs shifted, maintaining high-quality contributions across both domains. This flexibility was crucial for Milestone 1 success given the stable backend foundation from CMPE 352 and increased frontend workload.

      - Deployment Leadership: Took ownership of critical last-minute deployment challenges, coordinating across web and mobile platforms to ensure successful Milestone 1 demonstration. The authentication fix particularly required intensive collaborative debugging sessions with the mobile team.

### Hayrettin Eren YILDIZ
- **Responsibilities:** Built the mobile app using React Native, reviewed and approved pull requests, contributed to implementing key app features by integrating with the backend and fixing critical bugs, and consistently tracked weekly progress while preparing documentation for the first project milestone.
- **Main contributions:** 
  - Implemented Post Feature and Select Volunteer features and related bugs.
  - Implemented Visiting Profile from post feature.
  - Helped the other members of mobile team while implementing features and review/merge their PR's. 
  - Maintained weekly reports and documentation for milestone progress.
- **Code-related significant issues:**
   - [Implementing Login & Register](https://github.com/bounswe/bounswe2025group8/issues/244)
      - [Login, signup and home page](https://github.com/bounswe/bounswe2025group8/commit/4530f35ac469ea721646ae187b489268a4adac79)
   - [Implementing Home Page](https://github.com/bounswe/bounswe2025group8/issues/259)
      - [Login, signup and home page](https://github.com/bounswe/bounswe2025group8/commit/4530f35ac469ea721646ae187b489268a4adac79)
   - [Implementing Post Assistance Feature](https://github.com/bounswe/bounswe2025group8/issues/262)
      - [PR Add voluntering and reaching profile from post on mobile](https://github.com/bounswe/bounswe2025group8/pull/346)
   - [Volunteer a Task Feature](https://github.com/bounswe/bounswe2025group8/issues/295)
      - [PR Add voluntering and reaching profile from post on mobile](https://github.com/bounswe/bounswe2025group8/pull/346)
   - [Visiting Profile Feature](https://github.com/bounswe/bounswe2025group8/issues/305)
      - [PR Add voluntering and reaching profile from post on mobile](https://github.com/bounswe/bounswe2025group8/pull/346)
   - [[BUG] Leave a review opening edit request window](https://github.com/bounswe/bounswe2025group8/issues/351)
      - [PR 392](https://github.com/bounswe/bounswe2025group8/pull/392)
   - [[BUG] Cannot visit profile from Assigned Volunteers section in Request Details](https://github.com/bounswe/bounswe2025group8/issues/352)
      - [PR 346](https://github.com/bounswe/bounswe2025group8/pull/346)
   - [[BUG] Error loading request details as a volunteer or guest](https://github.com/bounswe/bounswe2025group8/issues/391)
   - [Implementing Login & Register features for frontend (reviewed)](https://github.com/bounswe/bounswe2025group8/issues/235)
      - [PR 237](https://github.com/bounswe/bounswe2025group8/pull/237), [PR 239](https://github.com/bounswe/bounswe2025group8/pull/239)
   - [Deploy the current version of the App (reviewed)](https://github.com/bounswe/bounswe2025group8/issues/362)
   - [Reload the Page Bug after Volunteering (added a comment about a bug)](https://github.com/bounswe/bounswe2025group8/issues/336)
      - [PR 365](https://github.com/bounswe/bounswe2025group8/pull/365)

- **Non-code-related significant issues:**
   - [Update Wiki Home Page ](https://github.com/bounswe/bounswe2025group8/issues/213)
   - [Update Communication Plan](https://github.com/bounswe/bounswe2025group8/issues/214)
   - [Diagram Update for Confirm & Change Profile](https://github.com/bounswe/bounswe2025group8/issues/227)
   - [Configure GitHub Projects](https://github.com/bounswe/bounswe2025group8/issues/252)
   - [Demo Documentation - Mobile Scenario](https://github.com/bounswe/bounswe2025group8/issues/371)

- **Pull requests that you have created, merged, and reviewed:**
   - [Add voluntering and reaching profile from post on mobile (created by me)](https://github.com/bounswe/bounswe2025group8/pull/346)
   - [fix(mobile): bug about number of volunteered while selecting (created by me)](https://github.com/bounswe/bounswe2025group8/pull/411)
   - [Getting categories from backend api (reviewed)](https://github.com/bounswe/bounswe2025group8/pull/400)
   - [Fixed status message and removed slot numbers, volunteer count causing errors (reviewed)](https://github.com/bounswe/bounswe2025group8/pull/411)
   - [Fixed Phone number being displayed when user is not assigned (worked on)](https://github.com/bounswe/bounswe2025group8/pull/418)
   - [Fixed errors in request details, configured deployed IP (worked on and merged)](https://github.com/bounswe/bounswe2025group8/pull/421)
   - [Fixed authentication logic (worked on and merged)](https://github.com/bounswe/bounswe2025group8/pull/422)
   - [Added mobile project folder from mobile/development branch to main (merged)](https://github.com/bounswe/bounswe2025group8/pull/423)

- **Additional information:**
   - Less important issues I reviewed or I opened.
      - [#229](https://github.com/bounswe/bounswe2025group8/issues/229)
      - [#236](https://github.com/bounswe/bounswe2025group8/issues/236)
      - [#241](https://github.com/bounswe/bounswe2025group8/issues/241)
      - [#242](https://github.com/bounswe/bounswe2025group8/issues/242)
      - [#245](https://github.com/bounswe/bounswe2025group8/issues/245)
      - [#250](https://github.com/bounswe/bounswe2025group8/issues/250)
      - [#253](https://github.com/bounswe/bounswe2025group8/issues/253)
      - [#272](https://github.com/bounswe/bounswe2025group8/issues/272)
      - [#273](https://github.com/bounswe/bounswe2025group8/issues/273)
      - [#276](https://github.com/bounswe/bounswe2025group8/issues/276)
      - [#313](https://github.com/bounswe/bounswe2025group8/issues/313)
      - [#387](https://github.com/bounswe/bounswe2025group8/issues/387)
      - [#388](https://github.com/bounswe/bounswe2025group8/issues/388)
      - [#393](https://github.com/bounswe/bounswe2025group8/issues/393)
      - [#395](https://github.com/bounswe/bounswe2025group8/issues/395)
      - [#211](https://github.com/bounswe/bounswe2025group8/issues/211)
      - [#215](https://github.com/bounswe/bounswe2025group8/issues/215)
      - [#246](https://github.com/bounswe/bounswe2025group8/issues/246)
      - [#271](https://github.com/bounswe/bounswe2025group8/issues/271)
      - [#311](https://github.com/bounswe/bounswe2025group8/issues/311)
      - [#350](https://github.com/bounswe/bounswe2025group8/issues/350)
      - [#396](https://github.com/bounswe/bounswe2025group8/issues/396)
      - [#424](https://github.com/bounswe/bounswe2025group8/issues/424)

### Ali Sonmez

- **Responsibilities:**  
  - Project planner
  - Communicator  
  - Developer in the **Frontend Team** 
  
- **Main Contributions:**  
  - Planning what to implement when
  - Organizing meetings
  - Frontend codes for:
     - Login & Register pages
     - Post Assistance
  - Debugging both Frontend and Backend

- **Code-related Significant Issues:**  
  - [#235](https://github.com/bounswe/bounswe2025group8/issues/235) – Login & Register  
  - [#258](https://github.com/bounswe/bounswe2025group8/issues/258) – Home Page
  - [#261](https://github.com/bounswe/bounswe2025group8/issues/261) – Post Assistance Feature  
  - [#290](https://github.com/bounswe/bounswe2025group8/issues/290) – Volunteer a Task Feature
  - [#303](https://github.com/bounswe/bounswe2025group8/issues/303) – Visiting Profile Feature 

- **Non-code-related Significant Issues:**  
  - [#218](https://github.com/bounswe/bounswe2025group8/issues/218) – Requirement Update
  - [#264](https://github.com/bounswe/bounswe2025group8/issues/264) – Schedule Customer Meeting
  - [#287](https://github.com/bounswe/bounswe2025group8/issues/287) – Update & Add Milestones

- **Pull Requests Created, Merged, and Reviewed:**  
  - **Created/Contributed:**  [#237](https://github.com/bounswe/bounswe2025group8/pull/237), [#239](https://github.com/bounswe/bounswe2025group8/pull/239), [#270](https://github.com/bounswe/bounswe2025group8/pull/270), [#315](https://github.com/bounswe/bounswe2025group8/pull/315), [#332](https://github.com/bounswe/bounswe2025group8/pull/332), [#338](https://github.com/bounswe/bounswe2025group8/pull/338), [#361](https://github.com/bounswe/bounswe2025group8/pull/361), [#377](https://github.com/bounswe/bounswe2025group8/pull/377)
  - **Merged/Reviewed:** [#269](https://github.com/bounswe/bounswe2025group8/pull/269), [#326](https://github.com/bounswe/bounswe2025group8/pull/326), [#333](https://github.com/bounswe/bounswe2025group8/pull/333), [#375](https://github.com/bounswe/bounswe2025group8/pull/375)  
  - **Conflicts & Resolutions:** No major conflicts occurred; minor syncs handled during merges into `frontend/development`.

- **Additional Information:**  
  - Thought thoroughly on what to do better than the previous semester.
  - Thought about the meeting agendas.
  - Thought about planning and how to optimize our work.

### Abdullah Rüzgar

- Responsibilities: 
  *  Development of mobile
  *  Setup of GitHub Projects

- Main contributions: 
  * Setup Github Project for improved project management with automated workflows and backlog, iteration, roadmap views
  * Setup fresh Mobile project and migrated some reusable pages such as login, register
  * Collaborated implementation of Customer Milestone 1 features within the mobile team 
  * Tested the mobile features for bugs and created several bug issues with clear descriptions and reproduction steps
  * Fixed critical bugs in the mobile code
  * Wrote "Evaluation of Tools & Processes for Project Management" part of the milestone report
  * Created mobile scenario for the Milestone Demo and participated in the mobile functionality demonstration

- Code-related significant issues: 

  * [#244 [MOBILE] Login & Register](https://github.com/bounswe/bounswe2025group8/issues/244)
    * [Login, signup and home page](https://github.com/bounswe/bounswe2025group8/commit/4530f35ac469ea721646ae187b489268a4adac79)

  * [#259 [MOBILE] Home Page](https://github.com/bounswe/bounswe2025group8/issues/259) 
    * [Login, signup and home page](https://github.com/bounswe/bounswe2025group8/commit/4530f35ac469ea721646ae187b489268a4adac79)

  * [#262 [MOBILE] Post Assistance Feature](https://github.com/bounswe/bounswe2025group8/issues/262)
    * [PR#346 Add volunteering and reaching profile from post](https://github.com/bounswe/bounswe2025group8/pull/346)

  * [#295 [MOBILE] Volunteer a Task Feature](https://github.com/bounswe/bounswe2025group8/issues/295)
    * [PR#346 Add volunteering and reaching profile from post](https://github.com/bounswe/bounswe2025group8/pull/346)

  * [#305 [MOBILE] Visiting Profile Feature](https://github.com/bounswe/bounswe2025group8/issues/305)
    * [PR#346 Add volunteering and reaching profile from post](https://github.com/bounswe/bounswe2025group8/pull/346)

  * [#424 [MOBILE] Select Volunteer Feature](https://github.com/bounswe/bounswe2025group8/issues/424)
    * [PR#346 Add volunteering and reaching profile from post](https://github.com/bounswe/bounswe2025group8/pull/346)
    * [PR#411 fix(mobile): bug about number of volunteered while selecting](https://github.com/bounswe/bounswe2025group8/pull/411)

  * [#351 [MOBILE][BUG] Leave a review opening edit request window](https://github.com/bounswe/bounswe2025group8/issues/351)
    * [PR#392 fixed [MOBILE][BUG] Leave a review opening edit request window](https://github.com/bounswe/bounswe2025group8/pull/392)

  * [#352 [MOBILE][BUG] Cannot visit profile from Assigned Volunteers section in Request Details](https://github.com/bounswe/bounswe2025group8/issues/352)
    * [PR#346 Add volunteering and reaching profile from post](https://github.com/bounswe/bounswe2025group8/pull/346)

  * [#354 [MOBILE][BUG] Logging out in the middle of Create Assistance Request](https://github.com/bounswe/bounswe2025group8/issues/354)
    * [PR#389 fixed log-out error](https://github.com/bounswe/bounswe2025group8/pull/389) 

  * [#391 [MOBILE][BUG] Error loading request details as a volunteer or guest](https://github.com/bounswe/bounswe2025group8/issues/391)
    * [PR#421 Fixed errors in request details, configured deployed IP](https://github.com/bounswe/bounswe2025group8/pull/421)


- Non-code-related significant issues: 
  * [Setup Github Projects](https://github.com/bounswe/bounswe2025group8/issues/242)
  * [Configure GitHub Projects](https://github.com/bounswe/bounswe2025group8/issues/252)
  * [Demo Documentation - Mobile Scenario](https://github.com/bounswe/bounswe2025group8/issues/371)
  * [Tools and Processes Evaluation Document](https://github.com/bounswe/bounswe2025group8/issues/435)
  * [Diagram Update - Abdullah (Cancel Assistance & Ban User)](https://github.com/bounswe/bounswe2025group8/issues/228)

- Pull requests that you have created, merged, and reviewed

  * [PR#346 Add voluntering and reaching profile from post on mobile](https://github.com/bounswe/bounswe2025group8/pull/346) - Reviewed and merged with no conflicts
  * [PR#389 fixed [MOBILE][BUG] Logging out in the middle of Create Assistance Request](https://github.com/bounswe/bounswe2025group8/pull/389) - Created by me
  * [PR#392 fixed [MOBILE][BUG] Leave a review opening edit request window](https://github.com/bounswe/bounswe2025group8/pull/392) - Created by me
  * [PR#400 Implemented getting categories from backend](https://github.com/bounswe/bounswe2025group8/pull/400) - Created by me
  * [PR#411 fix(mobile): bug about number of volunteered while selecting](https://github.com/bounswe/bounswe2025group8/pull/411) - Reviewed and merged with no conflicts
  * [PR#417 Fixed status message and errors](https://github.com/bounswe/bounswe2025group8/pull/417) - Created by me
  * [PR#418 Fixed phone number being displayed when user is not assigned](https://github.com/bounswe/bounswe2025group8/pull/418) - Reviewed and merged
  * [PR#421 Fixed errors in request details, configured deployed IP](https://github.com/bounswe/bounswe2025group8/pull/421) - Reviewed PR
  * [PR#422 Fixed authentication logic](https://github.com/bounswe/bounswe2025group8/pull/422) - Reviewed PR
  * [PR#423 Added mobile project folder from mobile/development branch](https://github.com/bounswe/bounswe2025group8/pull/423) - Created by me
    * Due to merge conflicts while merging mobile/development into the main branch, we created a merge branch and uploaded the mobile project folder then opened a PR from the merge branch which was based on main.
  * Commit: [pushed listVolunteers method in api.ts since github saw no changes in merge pr](https://github.com/bounswe/bounswe2025group8/commit/406b2066a081f91d132d466ad9db9d42aeda8ecf)
    * In PR#422 GitHub didn't recognize changes to the listVolunteers() function and saw no conflicts when it should have. So we pushed changes directly to the mobile/development branch to impose our changes as a solution.

### Yusuf Kaan Akçay

- **Responsibilities:**  
  - Contributor to **planning**, **elicitation**, and **documentation** processes  
  - Actively involved in **team coordination** and **customer communication**  
  - Supported both **frontend** and **backend** documentation and analysis efforts  

- **Main Contributions:**  
  - Contributed to the **elicitation process** by preparing agendas and question sets for customer meetings  
  - Helped refine and update **Rate & Review** and **Post Assistance** diagrams in collaboration with the team  
  - Contributed to preparing **backend and frontend implementation documentation** for the first milestone  
  - Participated in **planning and review discussions** to align tasks with milestone goals  

- **Code-related Significant Issues:**  
  - [#342](https://github.com/bounswe/bounswe2025group8/pull/342) – Contributed to the **Request Detail Page** implementation, including edit and delete functionalities  

- **Non-code-related Significant Issues:**  
  - [#210](https://github.com/bounswe/bounswe2025group8/issues/210) – Project Review and Planning  
  - [#226](https://github.com/bounswe/bounswe2025group8/issues/226) – Updated Diagrams (Rate & Review, Post Assistance)  
  - [#263](https://github.com/bounswe/bounswe2025group8/issues/263) – Organized Customer Alignment Meeting  
  - [#265](https://github.com/bounswe/bounswe2025group8/issues/265) – Prepared Elicitation Questions  
  - [#266](https://github.com/bounswe/bounswe2025group8/issues/266) – Drafted Customer Meeting Agenda  
  - [#268](https://github.com/bounswe/bounswe2025group8/issues/268) – Supported Post-Meeting Update Implementation  
  - [#309](https://github.com/bounswe/bounswe2025group8/issues/309) – Contributed to Backend Implementation Documentation  
  - [#310](https://github.com/bounswe/bounswe2025group8/issues/310) – Contributed to Frontend Implementation Documentation  
  - [#370](https://github.com/bounswe/bounswe2025group8/issues/370) – Prepared Web Scenarios  


- **Pull Requests Created, Merged, and Reviewed:**  
  - **Contributed:** [#342](https://github.com/bounswe/bounswe2025group8/pull/342)  
  - **Conflicts & Resolutions:** No major conflicts encountered; minor syncs resolved collaboratively.  

### Salih Erdem Koçak

- **Responsibilities:**  
  - Developer in the **Backend Team** 
  - Backend architecture maintenance and documentation from previous semester (CMPE 352)
  - Requirements engineering and W3C standards compliance
  - Customer meeting preparation and elicitation question development
- **Main Contributions:**  
  - **Backend Foundation & Documentation:** Successfully migrated and maintained the backend system developed in CMPE 352, ensuring its reliability for Milestone 1. Created PR [#249](https://github.com/bounswe/bounswe2025group8/pull/249), analyzed existing API documentation, and identified areas for improvement [#232](https://github.com/bounswe/bounswe2025group8/issues/232) together with Eray.

  - **Customer Engagement & Elicitation:** Joined customer alignment meeting [#263](https://github.com/bounswe/bounswe2025group8/issues/263), prepared comprehensive elicitation questions [#265](https://github.com/bounswe/bounswe2025group8/issues/265). Attended backend team meeting specifically for elicitation question preparation [#275](https://github.com/bounswe/bounswe2025group8/issues/275).

  - **Bug Fix:** Fixed the reload bug related to the backend not being correctly operated, opened the pr [#365] (https://github.com/bounswe/bounswe2025group8/pull/365), at the end the pr would not merged because same fix also applied on a parallel branch from a teammate.


- **Code-related Significant Issues:**  
  - [#231](https://github.com/bounswe/bounswe2025group8/issues/231) – Deployment
  - [#232](https://github.com/bounswe/bounswe2025group8/issues/232) – Backend Documentation

- **Non-code-related Significant Issues:**  
  - [#223](https://github.com/bounswe/bounswe2025group8/issues/223) – Diagram Update
  - [#265](https://github.com/bounswe/bounswe2025group8/issues/265) – Prepare Elicitation Questions
  - [#285](https://github.com/bounswe/bounswe2025group8/issues/285) – Requirement Update

- **Pull Requests Created:**  
  - **Created/Contributed:**  [#249](https://github.com/bounswe/bounswe2025group8/pull/249), [#365](https://github.com/bounswe/bounswe2025group8/pull/365)
  
  - **Conflicts & Resolutions:** No major conflicts occurred.

- **Additional Information:**  
  - Actively joined meetings and labs, discuss the project with my teammates.


### Mustafa Batuhan Büber

- **Responsibilities:** 
  *  Development of mobile
  *  Deployment of mobile

- **Main contributions:** 
  * Collaborated implementation of Milestone 1 features within the mobile team 
  * Tested the mobile features for bugs and fixed them with the mobile team
  * Created a mobile scenario for the Milestone Demo and participated in the mobile functionality demonstration

- **Code-related significant issues:**

  * Issue [#244: [MOBILE] Login & Register](https://github.com/bounswe/bounswe2025group8/issues/244) - I helped my teammates by testing whether the feature worked correctly and pointing out bugs.
    * PR [#306](https://github.com/bounswe/bounswe2025group8/pull/306) Fix IP and port settings, and fix web login issue
  * Issue [#259: [MOBILE] Home Page](https://github.com/bounswe/bounswe2025group8/issues/244) - I helped my teammates by testing whether the feature worked correctly and pointing out bugs.
  * Issue [#262: [MOBILE] Post Assistance Feature](https://github.com/bounswe/bounswe2025group8/issues/262) - I helped my teammates by testing whether the feature worked correctly and pointing out bugs.
  * Issue [#295: [MOBILE] Volunteer a Task Feature](https://github.com/bounswe/bounswe2025group8/issues/295) - I helped my teammates by testing whether the feature worked correctly and pointing out bugs.
  * Issue [#305: [MOBILE] Visiting Profile Feature](https://github.com/bounswe/bounswe2025group8/issues/305) - I helped my teammates by testing whether the feature worked correctly and pointing out bugs.
  * Issue [#424: [MOBILE] Select Volunteer Feature](https://github.com/bounswe/bounswe2025group8/issues/424) - I helped my teammates by testing whether the feature worked correctly and pointing out bugs.
    * PR [#411](https://github.com/bounswe/bounswe2025group8/pull/411) Bug about number of volunteered while selecting
  * Issue [#453: [MOBILE] Deploy Mobile App](https://github.com/bounswe/bounswe2025group8/issues/424) - The mobile app has been successfully built and is now installable via APK. We added the APK file ([neighborhood-assistance-0.1.0-beta.apk](https://github.com/bounswe/bounswe2025group8/releases/download/customer-milestone-1_cmpe451-fall2025/neighborhood-assistance-0.1.0-beta.apk)) to [the release](https://github.com/bounswe/bounswe2025group8/releases/tag/customer-milestone-1_cmpe451-fall2025)

- **Non-code-related significant issues:**
  * [Issue #210: Review](https://github.com/bounswe/bounswe2025group8/issues/210) - Reviewed the previous project and contributed to plan.
  * [Issue #229: Update Diagrams](https://github.com/bounswe/bounswe2025group8/issues/229) - Updated **Attach Photo** and **Update Assistance** UML diagrams according to the new class diagram.
  * [Issue #256: Meeting 2](https://github.com/bounswe/bounswe2025group8/issues/256) - I was the note taker in Meeting 2. I created the Meeting 2 Notes page with the meeting context, and I created all the necessary issues.
  * [Issue #251: Lab2 Report](https://github.com/bounswe/bounswe2025group8/issues/251) - I wrote the Lab 2 report for the team.
  * [Issue #371: Demo Documentation](https://github.com/bounswe/bounswe2025group8/issues/371) - We created a mobile scenario for the demo.

- **Pull requests that I have created and worked on:**
  * PR [#306](https://github.com/bounswe/bounswe2025group8/pull/306) Fix IP and port settings, and fix web login issue

- **Pull requests that I have worked on:**
  * PR [#411](https://github.com/bounswe/bounswe2025group8/pull/411) Bug about number of volunteered while selecting

- **Pull requests that I have reviewed:**
  * PR [#417](https://github.com/bounswe/bounswe2025group8/pull/418) Fixed status message and errors
  * PR [#418](https://github.com/bounswe/bounswe2025group8/pull/418) Fixed phone number being displayed when user is not assigned
  * PR [#421](https://github.com/bounswe/bounswe2025group8/pull/421) Fixed errors in request details, configured deployed IP
  * PR [#422](https://github.com/bounswe/bounswe2025group8/pull/422) Fixed authentication logic
  * PR [#423](https://github.com/bounswe/bounswe2025group8/pull/423) Added mobile project folder from mobile/development branch

- **Additional Information:**  
  * Actively joined meetings and labs, and discussed the features with my teammates.
  * Took part in the demo presentation, handling the mobile scenario.
  * Maintained my efforts page regularly.

## Additional Links to Design

- [Revised Software Requirements Specification](https://github.com/bounswe/bounswe2025group8/wiki/Requirements)
- [Revised Software Design](https://github.com/bounswe/bounswe2025group8/wiki#-diagrams)
- [Communication Plan](https://github.com/bounswe/bounswe2025group8/wiki/Communication-Plan)
- [Git Development Policies](https://github.com/bounswe/bounswe2025group8/wiki#-git-standards)
- [Project Plan](https://github.com/orgs/bounswe/projects/117/views/4)
- [Weekly Reports](https://github.com/bounswe/bounswe2025group8/wiki#-team) _(You can click to Efforts and Contributions)_
- [Meeting Notes](https://github.com/bounswe/bounswe2025group8/wiki#-meeting-notes)
