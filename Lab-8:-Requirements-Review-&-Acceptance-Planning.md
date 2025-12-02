# Revisit Requirements

## **1. Functional Requirements**

### **1.1 User Requirements**

#### **1.1.1 Registration/Login**
- 1.1.1.3 Registered users shall have password recovery options available. Password reset links shall be single-use and valid for one day. **(Not Started - We will not implement this.)**
- 1.1.1.4 Account activation shall require e-mail verification. **(Not Started - We will not implement this.)**
- 1.1.1.7 2FA shall be available as an optional control. **(Not Started - We will not implement this.)**
- 1.1.1.8 Registration shall include explicit consent to privacy/terms; collect minimum necessary data only. **(In Progress - We will edit the Terms & Privacy description in the registration page.)**
- 1.1.1.9 Login/register forms shall support internationalized input, standard language tags (BCP 47), RTL (Right-to-Left) where applicable, and locale-aware dates/numbers. **(Not Started - We will not implement this.)**
- 1.1.1.10 All form fields shall have clear error messages (announced to assistive tech), keyboard operability, sufficient color contrast, and scalable text. **(In Progress - Current forms have keyboard operability and sufficient color contrast. We will implement the scalable text setting.)**

#### **1.1.2 Guest User**
- 1.1.2.3 Public pages shall maintain sufficient color contrast, text scalability, and full keyboard navigation. **(In Progress - Public pages have keyboard navigation, and sufficient color contrast. We will implement the scalable text setting.)**

#### **1.1.3 Registered User**
- 1.1.3.7 Users shall have data rights controls: view/download their data, withdraw consent, and request deletion via the UI. **(In Progress)**
- 1.1.3.8 Location entry shall support **locale formats**; exact location is **hidden from public by default**. **(In Progress - We will fix the related bug in backend, then this will be completed.)**
- 1.1.3.10 Create/edit flows shall be WCAG-conformant (labels, focus order, contrast, keyboard operability). **(In Progress - Most of the create/edit forms or input fields are WCAG-conformant. We will fix the minor bugs. Then this will be completed.)**
- 1.1.3.11 Users shall be able to export their own activity history; an activity feed shall be exportable in Activity Streams 2.0 where applicable. **(Not Started - We will not implement this.)**

#### **1.1.4 Administrator**
- 1.1.4.5 Administrators shall have triage and escalation tools for harmful behavior with auditable logs and transparent outcomes. **(Not Started - We will not implement this.)**

#### **1.1.5 Registered User Interactions**
- 1.1.5.1 Registered users shall be able to communicate via a private channel. **(Not Started - We will not implement this.)**
- 1.1.5.4 Rating/review features shall include guidelines, dispute/appeal mechanisms, and checks that discourage harassment or bias (e.g., rate-limits, flagging). **(Not Started - We will not implement this.)**
- 1.1.5.5 Communication UIs shall support multiple languages, alt text for non-text content, and keyboard navigation. **(Not Started - Since we will not implement the communication feature, this will not be implemented.)**
- 1.1.5.6 Users shall be able to block, and mute other users or content. **(Not Started - We will not implement this.)**

#### **1.1.6 Personal Page**
- 1.1.6.4 Personal page content shall be accessible: text alternatives for images, keyboard navigation, and screen-reader-friendly structure. **(In Progress - The current personal page content is accessible, and screen-reader-friendly structure. We will add text alternatives for images, and keyboard navigation also.)**
- 1.1.6.5 Personal information editing shall support internationalization (Unicode, BCP 47 tags, locale-aware formatting). **(In Progress - We will not implement this.)**

#### **1.1.7 Feed**
- 1.1.7.1 Registered users shall have a personalized feed displaying relevant assistance requests. **(Not Started - We will not implement this.)**
- 1.1.7.3 The feed shall support Activity Streams 2.0 representation for interoperability and portability. **(Not Started - We will not implement this.)**
- 1.1.7.4 Filters and sorting controls shall be fully accessible. **(In Progress - There is a location filter mechanism. We will implement a sorting mechanism according to the requests' urgency level.)**
- 1.1.7.5 Feed ranking or personalization algorithms shall be transparent, with explanations provided to users on why items appear. **(Not Started - We will not implement this.)**

#### **1.1.8 Task Creation & Management**
- 1.1.8.6 Registered users shall be able to use auto-creation option for recurring tasks. **(Not Started - We will not implement this.)**
- 1.1.8.7 Recurring tasks should not be re-created if no volunteers were assigned; deadlines remain the same unless edited. **(Not Started - We will not implement this.)**
- 1.1.8.8 Task creation/editing forms shall comply with WCAG and support multilingual input. **(In Progress - Most of the create/edit forms or input fields are WCAG-conformant. We will fix the minor bugs. Then this will be completed.)**
- 1.1.8.9 Uploaded photos shall require alt text; metadata shall be stripped/anonymized. **(Not Started - We will add alt texts for images.)**
- 1.1.8.10 Task recurrence and deadlines shall respect locale-aware date/time formats. **(Not Started - We will not implement this.)**

#### **1.1.9 Task Assignment & Completion**
- 1.1.9.7 Task completion workflows shall provide accessible confirmation dialogs and feedback messages. **(In Progress - The current task completion workflows have proper feedback messages. We will implement confirmation dialogs also.)**
- 1.1.9.8 Assignment and completion activities shall be available for export in Activity Streams 2.0 format. **(Not Started - We will not implement this.)**

---

### **1.2 System Requirements**

#### **1.2.1 Communication & Notifications**
- 1.2.1.2 Registered users shall have the ability to customize notification settings. **(Not Started - We will not implement this.)**
- 1.2.1.6 Notification delivery shall support multiple languages and locale-specific formatting. **(Not Started - We will support an additional language.)**

#### **1.2.2 Search**
- 1.2.2.2 Registered user profiles shall be accessed through searching and filtering. **(In Progress - The users can be searched on the mobile app, but not the web. We will implement it also there.)**
- 1.2.2.3 Engagement metrics shall be incorporated into default task sorting criteria. **(Not Started - We will not implement this.)**
- 1.2.2.4 There shall be an option to filter tasks by rating. **(Not Started - We will not implement this.)**
- 1.2.2.6 Default sorting shall be based on deadline, location, and user activity, with customization allowed. **(Not Started - We will implement a sorting feature based on the urgency levels.)**
- 1.2.2.8 There shall be a sorting feature. **(Not Started - We will implement a sorting feature based on the urgency levels.)**

#### **1.2.3 Labels**
- 1.2.3.1 Users may propose custom tags; moderators can create them. **(Not Started - We will not implement this.)**
- 1.2.3.2 The system shall allow filtering based on labels. **(Not Started - We will not implement this.)**
- 1.2.3.3 Labels shall support multiple languages/scripts. **(Not Started - We will not implement this.)**

#### **1.2.4 Review & Rating System**
- 1.2.4.2 Registered users shall be able to dispute or appeal negative reviews. **(Not Started - We will not implement this.)**
- 1.2.4.5 Registered users shall see improvement over time through badges. **(Not Started - We will implement some badges.)**
- 1.2.4.6 Review and rating activities shall be represented in Activity Streams 2.0 format. **(Not Started - We will not implement this.)**

#### **1.2.5 Admin & Moderation Features**
- 1.2.5.1 There could be admins selected from registered users of the communities. **(In Progress - We will not implement this.)**
- 1.2.5.4 Admin moderation actions shall be logged and represented in Activity Streams 2.0 format. **(Not Started - We will not implement this.)**

#### **1.2.6 Payments & Monetization**
- 1.2.6.2 Voluntary donations would sustain the app. **(Not Started - We will not implement this.)**
- 1.2.6.3 Donation-related activities shall be represented in Activity Streams 2.0 format. **(Not Started - We will not implement this.)**
- 1.2.6.4 Donation data shall follow privacy by design. **(Not Started - We will not implement this.)**

#### **1.2.7 Bookmarking**
- 1.2.7.1 Registered users shall be able to bookmark tasks. **(Not Started - We will not implement this.)**
- 1.2.7.2 Bookmarked items shall be organized using predefined tags. **(Not Started - We will not implement this.)**
- 1.2.7.3 Registered users shall receive notifications when a bookmarked task is updated. **(Not Started - We will not implement this.)**
- 1.2.7.4 Bookmarks shall be kept private. **(Not Started - We will not implement this.)**
- 1.2.7.5 Bookmark/follow activities shall be represented in Activity Streams 2.0. **(Not Started - We will not implement this.)**
- 1.2.7.6 Registered users shall be able to follow each other. **(Not Started - We will implement a following system for registered users.)**

---

## **2. Non-Functional Requirements**

### **2.1 Performance and Scalability**
- 2.1.1 Page load times under 2 seconds for 95% of requests. **(Not Started - We will not implement this.)**
- 2.1.2 Support up to 5,000 concurrent users and 500 req/sec. **(Not Started - We will not implement this.)**
- 2.1.3 Continuous monitoring for 99.9% uptime. **(Not Started - We will not implement this.)**

### **2.2 Accessibility/Availability**
- 2.2.1 WCAG 2.1 Level AA conformance for at least 95% of pages. **(In Progress - We will not implement this.)**
- 2.2.1.1 Text alternatives, contrast, scalable text, keyboard support, assistive tech compatibility. **(In Progress - We will add text alernatives and scalable text setting, then this will be completed.)**
- 2.2.2 Availability target of 99.9% uptime. **(Not Started - We will not implement this.)**
- 2.2.3 Support internationalization (BCP 47, RTL/LTR, locale formatting). **(Not Started  - We will not implement this.)**

### **2.3 Privacy and Security**
- 2.3.3 Provide clear and comprehensive privacy policies. **(Not Started - We will edit our current privacy policy.)**

### **2.4 UI/UX (Usability)**
- 2.4.3 Support inclusive design principles. **(In Progress - This is mostly completed. After we will fix the minor inconsistency bugs about the design, this will be completed.)**
- 2.4.4 Provide feedback and recognition mechanisms (e.g., badges). **(Not Started - We will implement some badges.)**

# Acceptance Test Planning

## 1. Test Organization & Structure

### 1.1 Test Organization Strategy

Tests are organized across three dimensions:

**By User Role**: Guest Users | Registered Users (Requesters/Volunteers) | Administrators

**By Feature Module**: Authentication | Request Management | Volunteer Matching | Task Lifecycle | Ratings & Reviews | Notifications | Search & Filtering | Reporting & Moderation

**By User Journey**: Complete end-to-end workflows validating real user scenarios

### 1.2 Test Case Template

Each acceptance test follows this structure:

| Field | Format |
|-------|--------|
| **Test Case ID** | `AT_[PLATFORM]_[MODULE]_[NUMBER]` (e.g., AT_WEB_REQUEST_001) |
| **Priority** | High / Medium / Low |
| **User Role** | Guest / Requester / Volunteer / Admin |
| **Related Requirements** | Requirement IDs |
| **Pre-conditions** | Required system state |
| **Test Steps** | Numbered user actions |
| **Expected Results** | Observable user-facing outcomes |
| **Platform** | Web / Mobile / Both |

### 1.3 Execution Plan

- **Backend Team**: API-level validation, data integrity
- **Frontend Team**: Browser-based workflows (Selenium)
- **Mobile Team**: Native mobile experience (Detox)
- **Execution Schedule**: PR-based automation + sprint-end manual testing + pre-release comprehensive suite
- **Traceability**: Maintain links between `Requirement ID → Test Case ID → Test Execution ID → Defect ID`

---
## 2. Acceptance Criteria

A test passes when it meets these criteria from a user/stakeholder perspective:

- ✅ **Functionality**: Feature works as intended, workflows complete successfully, actions produce correct results
- ✅ **Usability**: Users accomplish goals intuitively (≤5 clicks), receive clear feedback and error messages
- ✅ **Data Integrity**: Data persists correctly, changes reflect consistently, no data loss occurs
- ✅ **Error Handling**: Invalid inputs caught gracefully, users can recover without losing work
- ✅ **Cross-Platform**: Identical behavior on web/mobile, consistent across browsers, real-time sync
- ✅ **Security**: Authentication/authorization work correctly, sensitive data protected, sessions secure
- ✅ **Performance**: Acceptable response times (pages <3s, searches <1s), handles expected load
- ✅ **Quality**: Test steps execute successfully, actual matches expected, no critical defects

---


## 3. Critical User Journey Example

### Complete Task Workflow: From Registration to Review
**Test ID**: `AT_E2E_COMPLETE_001` | **Priority**: High | **Platforms**: Web + Mobile

**Scenario**: New user registers, creates request; volunteer applies, gets accepted, completes task; both exchange reviews

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Guest browses public requests | ✅ Public feed visible, requests display with details |
| 2 | Guest clicks "Register", fills form (name, username, email, phone, password), agrees to terms | ✅ Form validates inputs, shows clear error messages for invalid data |
| 3 | User submits registration | ✅ Success message displayed, redirected to login page |
| 4 | User logs in with credentials | ✅ Authentication succeeds, session established, redirected to home |
| 5 | User navigates to "Create Request" | ✅ 4-step wizard loads (General Info → Photos → Deadline → Address) |
| 6 | User fills Step 1: Title, category, description, urgency, volunteers needed | ✅ All fields accept input, validation prevents empty/invalid data |
| 7 | User uploads photos in Step 2 | ✅ Photos upload with progress indicator, thumbnails display |
| 8 | User selects deadline in Step 3 | ✅ Date/time picker works, future dates only |
| 9 | User fills address in Step 4 (country, state, city, neighborhood, street, building, door) | ✅ Dropdowns populate correctly, manual fields accept input |
| 10 | User submits request | ✅ Request created with status "POSTED", appears in profile and public feed |
| 11 | **[Volunteer]** Filters feed by category and location | ✅ Results update, matching requests displayed |
| 12 | **[Volunteer]** Views request details, clicks "Be a Volunteer" | ✅ Confirmation dialog appears, application submitted, button changes to "Withdraw" |
| 13 | **[Requester]** Receives notification, views applicant profile | ✅ Notification appears with volunteer details, profile shows rating/history |
| 14 | **[Requester]** Accepts volunteer | ✅ Task status changes to "ASSIGNED", both parties notified |
| 15 | **[Volunteer]** Views "My Tasks" | ✅ Assigned task appears with "ASSIGNED" status and requester contact info |
| 16 | **[After completion]** Requester marks task "Complete" | ✅ Status changes to "COMPLETED", review prompts sent to both users |
| 17 | **[Both]** Submit reviews (5 stars + comment) | ✅ Reviews saved, user ratings updated, completed_task_count incremented |
| 18 | **[Both]** View profiles | ✅ Reviews appear on profiles with timestamp, average ratings reflect new reviews |

**Linked Tests**: 
- Backend: `test_integration.py::test_complete_task_workflow`
- Frontend: `test_create_request_page.py`, `test_volunteer_request.py`
- Mobile: `create_request.test.js`, `volunteer.test.js`

---

## 4. Test Coverage Analysis


### 4.1 Current Test Status

**Backend (Django/Python)**: 
- 25+ test files: models, serializers, views, authentication
- 4 comprehensive integration workflow tests
- API endpoint tests

**Frontend Web (Selenium/Python)**: 
- 5 E2E test suites: registration, login, request creation, volunteering, guest browsing
- Page Object Model for maintainability

**Mobile (Detox/JavaScript)**:
- 5 E2E test suites covering main user flows
- Mobile-specific gesture and navigation tests

### 4.2 Priority Gaps Requiring Acceptance Tests

**High Priority**:
- ❌ Complete review/rating submission workflow
- ❌ Notification delivery and interaction
- ❌ Multi-volunteer task coordination


**Medium Priority**:
- ❌ Profile editing and photo uploads
- ❌ Search/filtering edge cases
- ❌ Cross-browser compatibility (Firefox, Safari)
- ❌ Bookmark/comment functionality


---

## 5. Test Execution Strategy

### 5.1 Automation Approach

**Automated**:
- Registration, login flows
- Request creation wizard
- Search/filtering
- Task status transitions
- Tools: Django TestCase, Selenium, Detox

**Manual**:
- UX/usability assessment
- Visual design validation
- Cross-browser rendering
- Mobile device-specific behaviors
- Admin moderation workflows
- Exploratory testing

### 5.2 Test Data

**Test Accounts**:
- Guest (no account)
- Requester: `requester@test.com` | Password: `Test123!`
- Volunteer: `volunteer@test.com` | Password: `Test123!`
- Admin: `admin@test.com` | Password: `AdminTest123!`

**Mock Data**: Python Faker generates 50 diverse requests across categories with various statuses, urgencies, and deadlines

### 5.3 Validation Process

1. **Pre-Test**: Verify feature implemented, environment ready
2. **Execute**: Run test steps, record actual results with screenshots
3. **Classify**: PASS / FAIL / BLOCKED / PARTIAL
4. **Report Defects**: Create GitHub issues with reproduction steps
5. **Sign-Off**: Developer + Tester + Product Owner approval

---

## 6. Success Metrics

### 6.1 Quantitative Criteria

Final delivery requires:
- ✅ ≥95% of High Priority acceptance tests pass
- ✅ ≥90% of Medium Priority tests pass
- ✅ Zero Critical defects open
- ✅ ≤3 High severity defects (with workarounds)
- ✅ Cross-platform feature parity achieved

### 6.2 Qualitative Criteria

- ✅ New users complete first task without help
- ✅ Rating system builds community trust
- ✅ Common workflows require ≤5 clicks
- ✅ System handles errors gracefully
- ✅ Accessible to users with disabilities

---

## 7. Traceability Matrix Example

| Requirement ID | Requirement | Test Cases | Status | Notes |
|----------------|-------------|------------|--------|-------|
| REQ-1.1.1 | User Registration | AT_E2E_ONBOARD_001, AT_MOBILE_AUTH_001 | ✅ Pass | Web + Mobile |
| REQ-1.2.3 | Create Request | AT_E2E_ONBOARD_001, AT_WEB_REQUEST_001 | ✅ Pass | 4-step wizard |
| REQ-1.3.1 | Volunteer Application | AT_E2E_VOLUNTEER_001, AT_WEB_VOL_001 | ✅ Pass | - |
| REQ-1.3.5 | Task Lifecycle | AT_E2E_VOLUNTEER_001 | ✅ Pass | Status transitions |
| REQ-1.1.5 | Guest Browsing | AT_E2E_GUEST_001 | ✅ Pass | Access restrictions |
| REQ-1.4.2 | Reporting | AT_E2E_MODERATION_001 | ✅ Pass | Admin workflows |
| REQ-1.3.7 | Reviews | AT_WEB_REVIEW_001 | 🔄 Pending | Manual test needed |
| REQ-1.5.1 | Notifications | AT_NOTIF_001 | 🔄 Pending | In progress |

# Current Compliance Status

## Activity Streams 2.0 Compliance

**Status:** Partial 

**Have:** Notification API with activities (volunteer applied, task completed, etc.)

**Missing:** JSON-LD `@context`, standard AS2.0 type names (`Offer` instead of `VOLUNTEER_APPLIED`), standard field names (`actor`/`object` instead of `user`/`related_task`)

**Plan:** Add `/activitystreams/` endpoint that wraps existing notifications in AS2.0 format with proper `@context` and vocabulary.

---

## Accessibility WCAG 2.1 AA

##### Status: Completed

##### Implemented
We implemented all accessibility criteria mentioned in WCAG 2.1 AA both in frontend and mobile for visually impaired users.

- Dark mode and high contrast.
- Keyboard navigation for frontend.
- Provide alternative texts for non-decorative images. Also hide decorative images from screen reader since they require extra swipe actions which make navigating in the app harder for visually impaired users.
- Grouping necessary elements for better accessibility experience. For example, in a request card, the screen reader reads all information at once, reducing unnecessary swipe actions.
- Add necessary descriptive accessibility labels.

##### Further Implementations
- No further implementations are needed because we covered all the necessary requirements mentioned in WCAG 2.1 AA for visually impaired users.

##### How to ensure that it is completed?
Automated tools are not reliable for accessibility, so we tested everything manually. For color contrast ratios, we used a contrast ratio calculator to ensure all values meet WCAG 2.1 AA requirements.

---

## Internationalization (i18n) Compliance

### **Current Compliance Status**
- **BCP 47 Tags:** Partially compliant. English exists but tags are not consistently applied.
- **Language Support (EN + TR):** English is available; Turkish translations not yet implemented. Some texts remain hard-coded.
- **Text Direction:** Fully compliant. Both supported languages are LTR; RTL is out of scope.
- **Locale-Aware Formatting:** Partially compliant. Date formatting is not yet locale-aware; no currency usage; number formatting not standardized.

### **Plan to Address Gaps**
- Apply correct BCP 47 tags (`en`, `en-US`, `tr`, `tr-TR`) across all components.  
- Externalize all user-facing text and add full Turkish translations (labels, errors, messages, notifications).  
- Implement locale-aware date formatting and use locale helpers for any displayed numeric values.

### **Ensuring Full Compliance Before Final Delivery**
- Test the entire application in both EN and TR for accurate translations and formatting.  
- Run automated checks to detect missing translation keys and verify locale usage.  
- Remove all hard-coded strings and ensure consistent application of BCP 47 tags.


All required compliance subsections have now been prepared with @erdkocak and @uveysaydemir. The compliance analysis, gap identification, and completion strategy have been consolidated into a single structured block, ready to be added to the final report.

If further refinement or formatting changes are needed, I can update the section accordingly.

# User Experience Assessment

## 1. What We Heard From Our Stakeholders

During our reviews and feedback sessions, the main concern raised was about the **Admin Panel**.  
Our stakeholders mentioned that it is **difficult to navigate**, especially when trying to find users and the requests they created.  
This made moderation slower and less comfortable than expected.

This feedback highlighted that the admin experience needs to be clearer, simpler, and more supportive.

## 2. What We Plan to Improve

To make the platform easier, friendlier, and more community-oriented, we are planning the following changes:
### Easier navigation for admins
We will improve the navigation pattern of an admin while using the admin panel, especially the navigation between **all requests**, **reported requests**, and **reported users**.

### More flexible moderation  
Admins will have the option to send warnings, not just ban users. This supports fairer and more constructive moderation.

### Easier access to volunteer profiles  
Requesters will be able to click a volunteer’s name or profile picture to view their profile directly when accepting volunteers.

### Clear community guidelines  
We will prepare a simple and welcoming guidelines page that explains the mission of the project and the rules for keeping the community safe.

### Badges to encourage engagement  
We will introduce badges to reward helpful behavior, consistent volunteering, and positive impact.

### A “Following” feature  
Users will be able to follow people they care about and get notified when they post a request.

### Commenting on requests  
Users will be able to comment on requests to clarify ambiguities and ensure better communication between requesters and volunteers.

### Additional language support  
We plan to introduce multilingual support so that users from different backgrounds can comfortably navigate and use the platform.

### Privacy-respecting handling of banned users  
For banned users, we plan to mask or anonymize their names (e.g., showing them as `[deleted]`) to protect privacy while still providing necessary moderation records.

## 3. UX Goals For the Final Delivery

By the time we finish the project, our UX goals are:

- Make the admin panel much easier and quicker to use  
- Support smoother interactions between requesters and volunteers  
- Build a more welcoming and safe community through guidelines  
- Motivate users with badges and recognition mechanisms  
- Help users stay connected with the people they care about  
- Provide a more inclusive experience through multilingual support  
- Respect user privacy during moderation processes  
- Deliver a clean, reliable, and intuitive experience on both web and mobile

Overall, our aim is to create a platform that feels **helpful, accessible, and supportive**—a place where people feel comfortable asking for help and motivated to assist others. You can see our planned features in [Milestone 2.5 – Hello, Community!](https://github.com/bounswe/bounswe2025group8/milestone/8) and [Milestone 3 – Final Delivery](https://github.com/bounswe/bounswe2025group8/milestone/4).
