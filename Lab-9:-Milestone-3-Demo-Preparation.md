# Demo-Data Strategy (Content & Use-case Alignment)

## User Roles & Personas

We have established four distinct user accounts representing different stakeholder types within our community platform:

* **User 1 – Kerim Gül** (New Volunteer)  
  A first-time user who will complete the registration flow during the demo. This account has no pre-existing data and serves to demonstrate the complete onboarding experience, including language selection, community guideline acceptance, and initial platform navigation.

* **User 2 – Emre Yıldız** (Active Request Creator)  
  An established platform member with an existing history of activity. Emre's account represents a user seeking assistance from the community and demonstrates the request creator's perspective throughout the workflow.

* **User 3 – Robert Brown** (Policy Violator)  
  A registered user whose account contains content that violates community guidelines. This persona enables demonstration of the platform's content moderation and safety features.

* **Admin** (Platform Moderator)  
  A pre-configured administrative account with full moderation privileges, capable of reviewing reported content and taking enforcement actions.

## Pre-populated State

To ensure a smooth demonstration without requiring real-time data creation, the following baseline data has been seeded:

* **User Accounts:** Users 2 and 3 (Emre Yıldız and Robert Brown) are fully registered with complete profiles, allowing immediate interaction without setup delays.

* **Emre's Request Portfolio:** User 2 has five active requests posted to the platform prior to the demo. The primary request—titled **"Matematik Dersi" (Math Tutoring)**—is intentionally created with insufficient detail (no specific math topics listed) to naturally trigger the commenting/clarification workflow.

* **Robert's Problematic Request:** User 3 has created a request containing a suspicious and nonsensical description (**"AAAAAAAAAAAAAA"**) that appears potentially harmful or spam-like, providing grounds for a legitimate user report.

* **Location Data:** All requests include geolocation metadata, with at least one request tagged to **Beyoğlu** district to demonstrate the location-based filtering functionality.

* **Admin Access:** The administrative account is fully configured with moderation panel access and appropriate permissions.

## Edge Case & Feature-Demonstration Data

We have strategically included specific data scenarios to showcase critical platform features:

* **Ambiguous Request Content:**  
  Emre's "Matematik Dersi" request deliberately omits specific topic details (e.g., algebra, calculus, geometry). This creates an authentic need for Kerim to post a clarifying question in the comments section, demonstrating the platform's communication features and how users can resolve information gaps before committing to volunteer.

* **Gamification Trigger Data:**  
  The system is configured to award Kerim the **"First Comment"** badge immediately after posting his initial comment, allowing demonstration of the badge notification system and profile badge progress tracking (e.g., "7/10 completed").

* **Reportable Content:**  
  Robert's request contains content that is ambiguously problematic (not explicitly offensive, but suspicious enough to warrant reporting). This represents a realistic moderation scenario where context-aware human judgment is required, showcasing the platform's reporting workflow and admin warning system.

* **Follow Relationship & Feed Personalization:**  
  Once Kerim follows Emre after the completed transaction, the demo can immediately show Emre's requests appearing in Kerim's personalized home feed, demonstrating the social networking and content discovery features.

* **Multi-language Support:**  
  All pre-populated content exists in both English and Turkish to support the language-switching demonstration during registration and ensure seamless interaction when Kerim switches to Turkish.

## Data Flow Summary

This data strategy supports a complete user journey from registration through content discovery, engagement, transaction completion, and safety enforcement—all within a 15-minute demonstration window, without requiring artificial waiting periods or manual data entry during the presentation.

# Demo plan (Presentation flow & Key scenarios)

## 0:00 – 1:00 **(Kerim Gül) — Registration & Language Change**
- Opens the platform and lands on the **Register** screen.
- Changes the language from **English → Turkish**.
- Enters the necessary credentials and reads the **community guideline**.
- Completes the registration process.

## 1:00 – 2:00 **(Kerim Gül) — Home Page & All Requests**
- Arrives at the **Home** page.
- Navigates to **All Requests**.

## 2:00 – 3:00 **(Kerim Gül) — Location Filtering**
- Types **“Beyoğlu”** into the location filter input.
- Demonstrates how the list dynamically updates.

## 3:00 – 4:00 **(Kerim Gül) — Finding Emre’s Request**
- Scrolls filtered results.
- Finds **“Matematik Dersi”** by **Emre Yıldız**.
- Opens the request detail page.

## 4:00 – 5:00 **(Kerim Gül) — Asking for Clarification**
- Enters the **Comments** section.
- Comments: _“Hangi konular için yardıma ihtiyacınız var?”_

## 5:00 – 6:00 **(Kerim Gül) — Badge Interaction**
- Receives the **First Comment** badge.
- Opens the **Badges** on the profile page.
- Reviews badges.
- Hovers over badges showing progress indicators like **7/10**, **3/5**, etc.

## 6:00 – 7:00 **(Emre Yıldız) — Responding to Kerim**
- Sees a new comment notification.
- Replies with an explanation of the topics for the math lesson.

## 7:00 – 8:00 **(Kerim Gül) — Volunteering**
- Reads Emre’s reply.
- Clicks **Volunteer** to apply for the request.

## 8:00 – 9:00 **(Emre Yıldız) — Assigning the Volunteer**
- Emre views Kerim’s volunteer application.
- Assigns Kerim as the official volunteer.

## 9:00 – 10:00 **(Emre Yıldız) — Completion of the Request**
- Emre marks the request as **Completed**.

## 10:00 – 11:00 **(Kerim Gül) — Rating, Review & Following**
- Kerim rates and reviews Emre: _“Emre çok ilgiliydi, teşekkür ederim!”_
- Submits the review.
- Follows Emre.
- Shows Emre’s requests appearing on Kerim’s **Home** page.

## 11:00 – 12:00 **(Kerim Gül) — Browsing New Requests**
- Continues browsing for new opportunities.
- Encounters Robert Brown’s request with the suspicious description **“AAAAAAAAAAAAAA”**.
- Identifies it as inappropriate.

## 12:00 – 13:00 **(Kerim Gül) — Reporting the Request**
- Opens the problematic request.
- Clicks **Report**.
- Fills a short explanation and submits the report.

## 13:00 – 14:00 **(Admin) — Moderation Panel**
- Opens the **Reported Requests** panel.
- Finds Kerim’s report on Robert’s request.
- Sends a **Warning** to Robert.

## 14:00 – 15:00 **(Robert Brown) — Warning Notification**
- Sees a new notification.
- Opens the **Warning** message from Admin.