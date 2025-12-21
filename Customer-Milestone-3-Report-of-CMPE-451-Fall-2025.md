# 1. Weekly Reports and Meeting Notes

- **Weekly Reports:** [Our team's weekly reports](https://github.com/bounswe/bounswe2025group8/wiki#-team) _(Please click **Efforts and Contributions** to see the corresponding user's weekly reports.)_
- **Meeting Notes:** [Our team's meeting notes](https://github.com/bounswe/bounswe2025group8/wiki#-meeting-notes)

# 2. Project Documentation

- **Final SRS:** [SRS v1.0.0](https://github.com/bounswe/bounswe2025group8/wiki/Requirements)
- **Final Design:** [UML Diagrams](https://github.com/bounswe/bounswe2025group8/wiki#-diagrams)
- **API Documentation:** You can see the API documentation at `https://neighborhelp.webhop.me/api/docs`.
- **Deployed Web App:** Feel free to test and enjoy our web app at `https://neighborhelp.webhop.me`.
- **Mobile Release:** You can check our mobile relase at the page [Release 1.0.0](https://github.com/bounswe/bounswe2025group8/releases/tag/customer-milestone-3_cmpe451-fall2025).

# 3. Project Review

## Project Status Summary 
Neighborhood Assistance Board reached its release **v1.0.0** successfully to make helping people and requesting help from people easier. In addition to fundamental features such as requesting help and volunteering for a request, we incentivize people to help via some features such as badges and rates.

## Deliverable Status
We have implemented all the [planned deliverables](https://github.com/bounswe/bounswe2025group8/milestones) in the [latest relase](https://github.com/bounswe/bounswe2025group8/releases/tag/customer-milestone-3_cmpe451-fall2025).

## Final Release Notes
- Profile photos, user search, following/followers, viewing volunteer profiles, and requests from followed users.
- Commenting on requests, real-time notifications, and improved discussion handling across web and mobile.
- Badge earning system, achievement notifications, and profile badge display with multilingual support.
- Reporting system, admin warnings, banned-user handling, masked sensitive data, and safer community moderation.
- Multilingual support (Turkish and English), consistent theming, and accessibility-focused UI improvements.
- Expanded backend, frontend, mobile, and Selenium tests; API refinements; mock data generation; and overall stability improvements. 

## Process Improvements
While getting ready for the Milestone 3, we **increased the amount of face-to-face meetings** since we did not have a chance to compensate time that was wasted because of some mistakes. In addition, **Frontend and Mobile teams communicated with Backend team more often** because new features had to be implemented at the backend side and we did not have so much time to wait for new APIs. However, the team was satisfied with the overall process.

### Final Milestone Demo Reflections
For this demo, we put much more effort to prepare a well-suited mock data to the scenario since it was the main feedback from the previous demo. And we think that we collected its fruits. We demonstrated the newly implemented features without any flow issues in the presentation. However, we received a valuable feedback anyway, which is actually a great opportunity to improve our app. In **location-based filtering**, we use a string-based method, meaning that we search the given string from the user to filter based on locations. Nonetheless, this is not a good approach since **i)** there might be multiple locations with the same name and **ii)** it is unpractical to write something rather than picking somewhere on a map. This feature, definitely, needs an improvement.

## What Could Have Been Done Differently
Even though the team is satisfied with the overall execution of the plans, there are definitely some improvements needed:
1. **Better CI/CD:** We should have made use of GitHub Actions to have a smoother loop.
2. **More focus on testing:** We should have increased the number of tests we had to make the system more stable.

# 4. Progress Based on Teamwork

## 4.1 Team Contribution Summary
| Team Member | Contributions (Summary) | Major PRs / Issues |
|---|---|---|
| **Yusuf Kaan Akçay** | Contributed as a cross-functional developer primarily across **Frontend & Backend**, with a strong focus on **media/photo workflows**, **branch integration**, and **security/privacy**. Delivered the **Profile Picture** feature end-to-end on the web side (upload + integration), implemented and validated **photo loading** across dev branches, and supported deployment-readiness through ** Image storage** work. Played an active role in **stabilizing the codebase** by resolving merge conflicts and unifying API endpoint usage across development branches. On the backend side, implemented critical **privacy protection** by masking sensitive user fields (address/phone) and contributed to Milestone deliverables such as **demo data strategy**, **compliance/report sections**, and **community guidelines** documentation. | **PRs:** [PR #582](https://github.com/bounswe/bounswe2025group8/pull/582) (Profile photo upload – frontend), [PR #525](https://github.com/bounswe/bounswe2025group8/pull/525) (Frontend changes for loading photo), [PR #523](https://github.com/bounswe/bounswe2025group8/pull/523) (Backend changes for loading photo), [PR #528](https://github.com/bounswe/bounswe2025group8/pull/528) (Photo loading – frontend dev branch), [PR #529](https://github.com/bounswe/bounswe2025group8/pull/529) (Photo loading – backend dev branch), [PR #733](https://github.com/bounswe/bounswe2025group8/pull/733) (Mask sensitive user data), [PR #573](https://github.com/bounswe/bounswe2025group8/pull/573) (Resolve conflict: mobile/development-main), [PR #572](https://github.com/bounswe/bounswe2025group8/pull/572) (Resolve conflict: backend/development-main), [PR #342](https://github.com/bounswe/bounswe2025group8/pull/342) (Request Detail page). **Issues:** [Issue #569](https://github.com/bounswe/bounswe2025group8/issues/569) (Profile Picture feature), [Issue #559](https://github.com/bounswe/bounswe2025group8/issues/559) (Unify API endpoints & resolve merge conflicts), [Issue #567](https://github.com/bounswe/bounswe2025group8/issues/567) (Resolve merge conflicts between dev branches), [Issue #521](https://github.com/bounswe/bounswe2025group8/issues/521) (Frontend check: loading photos), [Issue #438](https://github.com/bounswe/bounswe2025group8/issues/438) (HTTPS configuration & image storing), [Issue #703](https://github.com/bounswe/bounswe2025group8/issues/703) (Privacy bug: exposed address/phone), [Issue #763](https://github.com/bounswe/bounswe2025group8/issues/763) (Demo-data strategy), [Issue #716](https://github.com/bounswe/bounswe2025group8/issues/716) (LAB8 compliance status), [Issue #690](https://github.com/bounswe/bounswe2025group8/issues/690) (Community guidelines). |
| **Ahmet Eren Aslan** | Implemented web features across all three milestones, including Login/Register, Home Page, Post Assistance, Rate & Review system with segmented ratings, Notification panel, Turkish language support and Badge system. Developed E2E Selenium test suites for guest browsing and volunteering workflows. Fixed bugs including ISO code display issue and theme support. Integrated frontend with backend APIs for photos, notifications, and task management. Contributed to testing infrastructure with unit tests and maintained project documentation. Reviewed large-scale frontend pull requests, ensuring code quality and consistency across the team. | **PRs:** [PR #838](https://github.com/bounswe/bounswe2025group8/pull/838) (Unit tests), [PR #807](https://github.com/bounswe/bounswe2025group8/pull/807) (Theme consistency), [PR #804](https://github.com/bounswe/bounswe2025group8/pull/804) (Edit request theme support), [PR #741](https://github.com/bounswe/bounswe2025group8/pull/741) (ISO codes fix), [PR #655](https://github.com/bounswe/bounswe2025group8/pull/655) (Segmented rate implementation), [PR #650](https://github.com/bounswe/bounswe2025group8/pull/650) (Address selection refactor), [PR #633](https://github.com/bounswe/bounswe2025group8/pull/633) (Category tests fix), [PR #629](https://github.com/bounswe/bounswe2025group8/pull/629) (Selenium volunteering tests), [PR #628](https://github.com/bounswe/bounswe2025group8/pull/628) (Selenium guest browsing tests), [PR #570](https://github.com/bounswe/bounswe2025group8/pull/570) (Notification feature), [PR #522](https://github.com/bounswe/bounswe2025group8/pull/522) (Backend photo API integration), [PR #342](https://github.com/bounswe/bounswe2025group8/pull/342) (Request Detail page), [PR #314](https://github.com/bounswe/bounswe2025group8/pull/314) (Home Page API integration), [PR #269](https://github.com/bounswe/bounswe2025group8/pull/269) (Login/Register backend integration). **Issues:** [Issue #777](https://github.com/bounswe/bounswe2025group8/issues/777) (Badge system), [Issue #691](https://github.com/bounswe/bounswe2025group8/issues/691) (Badge ideas proposal), [Issue #761](https://github.com/bounswe/bounswe2025group8/issues/761) (Milestone 3 demo plan), [Issue #739](https://github.com/bounswe/bounswe2025group8/issues/739) (ISO codes bug), [Issue #729](https://github.com/bounswe/bounswe2025group8/issues/729) (Turkish language support), [Issue #714](https://github.com/bounswe/bounswe2025group8/issues/714) (Acceptance test planning), [Issue #603](https://github.com/bounswe/bounswe2025group8/issues/603) (Backend endpoints documentation), [Issue #565](https://github.com/bounswe/bounswe2025group8/issues/565) (E2E tests Scenarios 4 & 5), [Issue #512](https://github.com/bounswe/bounswe2025group8/issues/512) (Search & Notification), [Issue #471](https://github.com/bounswe/bounswe2025group8/issues/471) (Rate & Review frontend), [Issue #310](https://github.com/bounswe/bounswe2025group8/issues/310) (Milestone 1 frontend documentation), [Issue #261](https://github.com/bounswe/bounswe2025group8/issues/261) (Post Assistance frontend), [Issue #252](https://github.com/bounswe/bounswe2025group8/issues/252) (GitHub Projects configuration), [Issue #235](https://github.com/bounswe/bounswe2025group8/issues/235) (Login/Register frontend), [Issue #220](https://github.com/bounswe/bounswe2025group8/issues/220) (W3C standards requirements) |
| **Üveys Aydemir** | Implemented web features during all three milestones, including Profile page, Register, Rate & Review, Themes, Accessibility Support system with segmented ratings, Notification panel, Turkish language support and Badge system. Developed E2E Selenium test suites for login and register workflows. Fixed bugs including ISO code display issue and theme support. Refactoring and fix UI of Home, Create Request, Sidebar, Searchbar, All Requests, Forgot/Reset password pages and various of components. Fixing bugs on volunteering, creating request, logics. Reviewed frontend pull requests, ensuring differences are bug-free and met the acceptance criteria. Resolve conflicts whenever needed. | **PRs:** [PR #809](https://github.com/bounswe/bounswe2025group8/pull/809) (Show followers and followings), [PR #782](https://github.com/bounswe/bounswe2025group8/pull/782) (Badge Earning), [PR #655](https://github.com/bounswe/bounswe2025group8/pull/655) (Segmented Rating), [PR #621](https://github.com/bounswe/bounswe2025group8/pull/621) (Login/Register automation test), [PR #578](https://github.com/bounswe/bounswe2025group8/pull/578) (Accessibility Support), [PR #524](https://github.com/bounswe/bounswe2025group8/pull/524) (Theme Support), [PR #518](https://github.com/bounswe/bounswe2025group8/pull/518) (Empty Location Bug), [PR #503](https://github.com/bounswe/bounswe2025group8/pull/503) (Location based filtering), [PR #406](https://github.com/bounswe/bounswe2025group8/pull/406) (Avoid empty fields while creating request), [PR #385](https://github.com/bounswe/bounswe2025group8/pull/385) (Fix more than one volunteer problem),[PR #326](https://github.com/bounswe/bounswe2025group8/pull/326) (Categories Page create) **Issues:**  [Issue #808](https://github.com/bounswe/bounswe2025group8/issues/808) (Show followers and followings), [Issue #777](https://github.com/bounswe/bounswe2025group8/issues/777) (Implement Badges), [Issue #761](https://github.com/bounswe/bounswe2025group8/issues/761) (Prepare Demo plan for "Lab 9: Milestone 3 Demo Preparation"), [Issue #716](https://github.com/bounswe/bounswe2025group8/issues/716) (Prepare Current Compliance Status part of LAB8 Report), [Issue #651](https://github.com/bounswe/bounswe2025group8/issues/651) (Implement Segmented Review), [Issue #587](https://github.com/bounswe/bounswe2025group8/issues/587) (Implement Accessibility Support), [Issue #586](https://github.com/bounswe/bounswe2025group8/issues/586) (Login/Register automation test), [Issue #508](https://github.com/bounswe/bounswe2025group8/issues/508) (Theme Support), [Issue #504](https://github.com/bounswe/bounswe2025group8/issues/504) (Fix empty location on create request), [Issue #499](https://github.com/bounswe/bounswe2025group8/issues/499) (Location Base Filtering), [Issue #405](https://github.com/bounswe/bounswe2025group8/issues/405) (Fix empty title and description on create request) |
| **Mustafa Batuhan Büber** | As a mobile developer, translated requirements into production-ready implementations by delivering several core features end-to-end. Built the **Badge** system and a full **Commenting** feature. Implemented key user-facing functionality including **Location-Based Filtering**, **Rate & Review** and **Mark as Complete**. Played an active role in the application’s design like badge images. Improved deployment by creating a **Dockerized build** setup. Owned APK build generation and delivery for the mobile app throughout all three milestones. Contributed to project documentations. | **Features**: Badge Feature ([PR #821](https://github.com/bounswe/bounswe2025group8/pull/821), [Issue #778](https://github.com/bounswe/bounswe2025group8/issues/778)), Commenting Feature ([PR #702](https://github.com/bounswe/bounswe2025group8/pull/702), [Issue #689](https://github.com/bounswe/bounswe2025group8/issues/689)), Location-Based Filtering Feature ([PR #557](https://github.com/bounswe/bounswe2025group8/pull/557), [Issue #500](https://github.com/bounswe/bounswe2025group8/issues/500)), Rate & Review Feature ([PR #478](https://github.com/bounswe/bounswe2025group8/pull/478), [Issue #470](https://github.com/bounswe/bounswe2025group8/issues/470)), Mark as Complete Feature ([PR #476](https://github.com/bounswe/bounswe2025group8/pull/476), [Issue #440](https://github.com/bounswe/bounswe2025group8/issues/440))<br><br>**Deployment**: Dockerized Build ([PR #666](https://github.com/bounswe/bounswe2025group8/pull/666), [Issue #700](https://github.com/bounswe/bounswe2025group8/issues/700))<br><br>**Designs:** Badge images ([Issue #756](https://github.com/bounswe/bounswe2025group8/issues/756))<br><br>_Only the major PRs and issues are shown here. To see further, please, refer to my weekly reports._ |
| **Alperen Garip**| Worked as a Mobile Team developer with a focus on stability, QA, and end-to-end user-flow correctness. Delivered critical fixes in authentication, request details reliability (including deployed backend/IP configuration), and privacy-related UI behavior (preventing phone-number exposure when the user is not assigned). Strengthened the quality pipeline by improving unit tests and stabilizing flaky E2E tests covering volunteering, login, and registration flows. Also contributed to project deliverables such as acceptance test planning and other milestone/report tasks, and supported team integration through PR reviews and merges. | **PRs:** [#422](https://github.com/bounswe/bounswe2025group8/pull/422) (Fix authentication logic), [#421](https://github.com/bounswe/bounswe2025group8/pull/421) (Fix request details + configure deployed IP), [#418](https://github.com/bounswe/bounswe2025group8/pull/418) (Hide phone number when user is not assigned), [#814](https://github.com/bounswe/bounswe2025group8/pull/814) (Improve unit tests), [#837](https://github.com/bounswe/bounswe2025group8/pull/837) (Fix flaky E2E tests: volunteer/login/registration). **Issues:** [#778](https://github.com/bounswe/bounswe2025group8/issues/778) (Implement Badge), [#730](https://github.com/bounswe/bounswe2025group8/issues/730) (Add Turkish Language Support), [#727](https://github.com/bounswe/bounswe2025group8/issues/727) (Implement User Following Feature), [#689](https://github.com/bounswe/bounswe2025group8/issues/689) (Add Commenting Feature to Requests), [#601](https://github.com/bounswe/bounswe2025group8/issues/601) (Accessibility features for blind users), [#502](https://github.com/bounswe/bounswe2025group8/issues/502) (Meeting-7 Agenda), [#714](https://github.com/bounswe/bounswe2025group8/issues/714) (Acceptance Test Planning – LAB8), [#598](https://github.com/bounswe/bounswe2025group8/issues/598) (Milestone 2 Demo Preparation report), [#674](https://github.com/bounswe/bounswe2025group8/issues/674) (Prepare Milestone Review), [#691](https://github.com/bounswe/bounswe2025group8/issues/691) (Propose Two Creative Badge Ideas for the App), [#836](https://github.com/bounswe/bounswe2025group8/issues/836) (Customer Milestone 3 report). |
| **Musa Kaan Güney**| Contributed extensively to frontend development across all three milestones. In the final weeks, implemented Turkish language support with i18n integration and user following functionality. Requirements are updated by looking their status and reported in lab 8. Developed and refactored commenting system on request pages with improved UI/UX and added volunteer profile viewing from select volunteer page. Created Selenium test suite for category filtering. Implemented comprehensive privacy controls by hiding requester private information and grouping rate & reviews by role (volunteer/requester) in profile pages. Fixed critical bugs related to default profile picture handling, enabled all volunteers access to rate and review requester, and improved task images display in Request Cards. Prepared Lab 7 documentation and itemized necessary backend endpoints. Implemented Rate & Review feature with role-based segmentation and full frontend-backend integration. Developed delete task feature and prepared MVP implementation reports. Implemented "Mark as Complete" functionality. Developed volunteer selection and application system with edit profile functionality across related pages. Implemented Profile page with visiting functionality and All Requests page. | [PR #767](https://github.com/bounswe/bounswe2025group8/pull/767), [Issue #729](https://github.com/bounswe/bounswe2025group8/issues/729) (Turkish Language Support), [PR #764](https://github.com/bounswe/bounswe2025group8/pull/764), [Issue #726](https://github.com/bounswe/bounswe2025group8/issues/726) (User Following Feature), [Issue #717](https://github.com/bounswe/bounswe2025group8/issues/717) (Lab 8 Requirements), [PR #699](https://github.com/bounswe/bounswe2025group8/pull/699), [Issue #688](https://github.com/bounswe/bounswe2025group8/issues/688) (Commenting Feature), [PR #697](https://github.com/bounswe/bounswe2025group8/pull/697), [Issue #687](https://github.com/bounswe/bounswe2025group8/issues/687) (Volunteer Profile View), [PR #634](https://github.com/bounswe/bounswe2025group8/pull/634), [Issue #562](https://github.com/bounswe/bounswe2025group8/issues/562) (Selenium Category Filter Test), [PR #619](https://github.com/bounswe/bounswe2025group8/pull/619), [Issue #599](https://github.com/bounswe/bounswe2025group8/issues/599) (Hide Requester Private Info), [PR #618](https://github.com/bounswe/bounswe2025group8/pull/618), [Issue #577](https://github.com/bounswe/bounswe2025group8/issues/577) (Group Rate&Reviews by Role), [PR #617](https://github.com/bounswe/bounswe2025group8/pull/617), [Issue #600](https://github.com/bounswe/bounswe2025group8/issues/600) (Fix Default Profile Picture), [PR #616](https://github.com/bounswe/bounswe2025group8/pull/616), [PR #615](https://github.com/bounswe/bounswe2025group8/pull/615), [Issue #576](https://github.com/bounswe/bounswe2025group8/issues/576)  (All Volunteers Review Access), [PR #610](https://github.com/bounswe/bounswe2025group8/pull/610), [Issue #609](https://github.com/bounswe/bounswe2025group8/issues/609) (Request Card Task Images), [Issue #602](https://github.com/bounswe/bounswe2025group8/issues/602) (Lab 7 Documentation), [Issue #603](https://github.com/bounswe/bounswe2025group8/issues/603) (Backend Endpoints Documentation), [PR #535](https://github.com/bounswe/bounswe2025group8/pull/535), [Issue #471](https://github.com/bounswe/bounswe2025group8/issues/471) (Rate & Review Page), [PR #527](https://github.com/bounswe/bounswe2025group8/pull/527), [Issue #492](https://github.com/bounswe/bounswe2025group8/issues/492) (Delete Post Feature), [Issue #490](https://github.com/bounswe/bounswe2025group8/issues/490) (Lab 5 MVP Report), [PR #455](https://github.com/bounswe/bounswe2025group8/pull/455), [Issue #441](https://github.com/bounswe/bounswe2025group8/issues/441) (Mark as Complete Implementation), [PR #381](https://github.com/bounswe/bounswe2025group8/pull/381), [Issue #382](https://github.com/bounswe/bounswe2025group8/issues/382) (Volunteer Selection & Application), [PR #375](https://github.com/bounswe/bounswe2025group8/pull/375), [Issue #374](https://github.com/bounswe/bounswe2025group8/issues/374) (Edit Profile Feature),  [PR #333](https://github.com/bounswe/bounswe2025group8/pull/333), [Issue #303](https://github.com/bounswe/bounswe2025group8/issues/303) (Profile Page Implementation), [PR #324](https://github.com/bounswe/bounswe2025group8/pull/324), [Issue #329](https://github.com/bounswe/bounswe2025group8/issues/329) (All Requests Implementation) |
| **Salih Erdem Koçak** | Acted as a cross-functional developer in both **Backend and Mobile Teams**. Spearheaded the migration and maintenance of the backend architecture from CMPE 352, ensuring W3C compliance and system reliability. Contributed significantly to core features including the **Profile Photo system** (full-stack), **Task Request Images**, and **Backend Testing** infrastructure. Played a key role in requirements engineering by preparing elicitation questions and leading customer alignment meetings. Focused on project workflow optimization by designing branch management strategies to minimize merge conflicts and establishing testing documentation for the MVP. | **PRs:** [#664](https://github.com/bounswe/bounswe2025group8/pull/664) (Mobile profile), [#660](https://github.com/bounswe/bounswe2025group8/pull/660) (Unit tests), [#659](https://github.com/bounswe/bounswe2025group8/pull/659) (Auth/Image fixes), [#658](https://github.com/bounswe/bounswe2025group8/pull/658) (Backend profile), [#627](https://github.com/bounswe/bounswe2025group8/pull/627) (Mobile integration), [#580](https://github.com/bounswe/bounswe2025group8/pull/580) (Backend images), [#579](https://github.com/bounswe/bounswe2025group8/pull/579) (Task req images), [#526](https://github.com/bounswe/bounswe2025group8/pull/526) (Initial mobile), [#365](https://github.com/bounswe/bounswe2025group8/pull/365) (Reload bug fix), [#249](https://github.com/bounswe/bounswe2025group8/pull/249) (Backend migration). **Issues:** [#568](https://github.com/bounswe/bounswe2025group8/issues/568) (Profile Photo feature), [#555](https://github.com/bounswe/bounswe2025group8/issues/555) (Backend testing), [#551](https://github.com/bounswe/bounswe2025group8/issues/551) (Test documentation), [#520](https://github.com/bounswe/bounswe2025group8/issues/520) (Task Request Images), [#490](https://github.com/bounswe/bounswe2025group8/issues/490) (MVP Acceptance Test Plan), [#285](https://github.com/bounswe/bounswe2025group8/issues/285) (Requirement update), [#265](https://github.com/bounswe/bounswe2025group8/issues/265) (Elicitation questions), [#232](https://github.com/bounswe/bounswe2025group8/issues/232) (Backend documentation), [#231](https://github.com/bounswe/bounswe2025group8/issues/231) (Deployment), [#223](https://github.com/bounswe/bounswe2025group8/issues/223) (Diagram update). |
| **Abdullah Rüzgar** | Designed and implemented end-to-end mobile features, including user following workflows, follower requests, task updates, rating and review mechanisms, badge functionality, and pop-up notifications. Contributed to mobile localization efforts, including support for Turkish language integration and resolving translation-related issues across the application. Maintained and synchronized the mobile/development branch, ensuring continuous alignment with backend API changes and smooth feature integration. Resolved critical functional, authentication, localization, and UI-related bugs, and delivered performance optimizations such as improved task photo loading. Actively contributed to mobile-specific planning, UX assessments, milestone reviews, demo preparation, and documentation, supporting release readiness throughout the project lifecycle. | **PRs:** [PR #830](https://github.com/bounswe/bounswe2025group8/pull/830) (Pop-up Notifications), [PR #793](https://github.com/bounswe/bounswe2025group8/pull/793) (Following), [PR #744](https://github.com/bounswe/bounswe2025group8/pull/744) (Turkish i18n), [PR #795](https://github.com/bounswe/bounswe2025group8/pull/795) (Photo optimization), [PR #765](https://github.com/bounswe/bounswe2025group8/pull/765) (Search fix), [PR #813](https://github.com/bounswe/bounswe2025group8/pull/813) (Community guidelines), [PR #663](https://github.com/bounswe/bounswe2025group8/pull/663) (Rate & Review), [PR #648](https://github.com/bounswe/bounswe2025group8/pull/648) (Location filter), [PR #626](https://github.com/bounswe/bounswe2025group8/pull/626) (Global address), [PR #536](https://github.com/bounswe/bounswe2025group8/pull/536) (Update Request). **Issues:** [Issue #778](https://github.com/bounswe/bounswe2025group8/issues/778) (Badge), [Issue #761](https://github.com/bounswe/bounswe2025group8/issues/761) (Milestone 3 Demo plan), [Issue #730](https://github.com/bounswe/bounswe2025group8/issues/730) (Turkish support), [Issue #727](https://github.com/bounswe/bounswe2025group8/issues/727) (Following), [Issue #537](https://github.com/bounswe/bounswe2025group8/issues/537) (Update Request Feature), [Issue #513](https://github.com/bounswe/bounswe2025group8/issues/513) (Search & Notification), [Issue #500](https://github.com/bounswe/bounswe2025group8/issues/500) (Location Based Filtering), [Issue #470](https://github.com/bounswe/bounswe2025group8/issues/470) (Rate & Review), [Issue #435](https://github.com/bounswe/bounswe2025group8/issues/435),[#674](https://github.com/bounswe/bounswe2025group8/issues/674) (Tools and Processes Evaluation), [Issue #440](https://github.com/bounswe/bounswe2025group8/issues/440) (Mark as Complete), [Issue #424](https://github.com/bounswe/bounswe2025group8/issues/424) (Select Volunteer), [Issue #305](https://github.com/bounswe/bounswe2025group8/issues/305) (Visit Profile), [Issue #295](https://github.com/bounswe/bounswe2025group8/issues/295) (Volunteer), [Issue #242](https://github.com/bounswe/bounswe2025group8/issues/242) (Github Projects), [Issue #836](https://github.com/bounswe/bounswe2025group8/issues/836) (UI/UX Milestone 3 report), [Issue #715](https://github.com/bounswe/bounswe2025group8/issues/715) (Review and Acceptance Planning) |
| **Ali Sonmez** | Planned and executed the process between milestones for the team. Implemented web features across all three milestones, including Login/Register, Post Assistance, Profile Page, Mark a Request as Complete, Request Search, Reporting, Admin, and User Search. Developed E2E Selenium test suites for creating a request. Fixed bugs related to request creating, volunteering, filtering using categories, and notifications. Integrated frontend with backend APIs for notifications, badges, reporting, and admin actions. Contributed to project documentation. Reviewed large-scale frontend pull requests, ensuring code quality and consistency across the team. | **PRs:** [PR #662](https://github.com/bounswe/bounswe2025group8/pull/662) (Admin Page), [PR #661](https://github.com/bounswe/bounswe2025group8/pull/661) (Report), [PR #581](https://github.com/bounswe/bounswe2025group8/pull/581) (Create Request E2E Tests), [PR #455 ](https://github.com/bounswe/bounswe2025group8/pull/455) (Mark as Complete), [PR #332 ](https://github.com/bounswe/bounswe2025group8/pull/332) (User Profiles)<br><br>**Issues:** [Issue #777](https://github.com/bounswe/bounswe2025group8/issues/777) (Badge system), [Issue #726](https://github.com/bounswe/bounswe2025group8/issues/726) (User Following), [Issue #721](https://github.com/bounswe/bounswe2025group8/issues/721) (Improvements on Comments), [Issue #674](https://github.com/bounswe/bounswe2025group8/issues/674) (Milestone 2 Report), [Issue #564](https://github.com/bounswe/bounswe2025group8/issues/564) (Implement E2E Tests), [Issue #516](https://github.com/bounswe/bounswe2025group8/issues/516) (Admin), [Issue #499](https://github.com/bounswe/bounswe2025group8/issues/499) (Location-Based Filterin), [Issue #471](https://github.com/bounswe/bounswe2025group8/issues/471) (Rate & Review), [Issue #437](https://github.com/bounswe/bounswe2025group8/issues/437) (Update Milestone Deliverables), [Issue #287](https://github.com/bounswe/bounswe2025group8/issues/287) (Update Milestone Deliverables and the Overall Plan)<br><br>_Only the major PRs and issues are shown here. To see further, please, refer to my weekly reports._ |
| **Hayrettin Eren Yildiz** | Implemented key mobile features and improvements, including Turkish system-language support, accessibility for blind users, dark mode and high-contrast mode, and report-to-admin functionality. Contributed to core user flows such as login/register, home page, volunteering, and profile navigation (including opening profiles from posts), and resolved multiple mobile bugs affecting reviews and request details. Also contributed to mobile testing infrastructure and supported project documentation and UX assessment tasks. | **PRs:** [PR #744](https://github.com/bounswe/bounswe2025group8/pull/744) (Turkish system-language support), [PR #719](https://github.com/bounswe/bounswe2025group8/pull/719) (Report-to-admin feature), [PR #665](https://github.com/bounswe/bounswe2025group8/pull/665) (Mobile test setup), [PR #607](https://github.com/bounswe/bounswe2025group8/pull/607) (Accessibility for blind users), [PR #538](https://github.com/bounswe/bounswe2025group8/pull/538) (Dark mode & high-contrast mode), [PR #411 ](https://github.com/bounswe/bounswe2025group8/pull/346) (Implement selecting volunteer logic), [PR #346](https://github.com/bounswe/bounswe2025group8/pull/346) (Clickable profiles & volunteering from posts). **Issues:** [Issue #836](https://github.com/bounswe/bounswe2025group8/issues/836) (Milestone 3 report Utilized Standards), [Issue #730](https://github.com/bounswe/bounswe2025group8/issues/730) (Turkish language support), [Issue #720](https://github.com/bounswe/bounswe2025group8/issues/720) (Report-to-admin feature), [Issue #715](https://github.com/bounswe/bounswe2025group8/issues/715) (User Experience Assessment – Lab 8), [Issue #684](https://github.com/bounswe/bounswe2025group8/issues/684) (Milestone 2 individual contribution), [Issue #601](https://github.com/bounswe/bounswe2025group8/issues/601) (Accessibility features for blind users), [Issue #566](https://github.com/bounswe/bounswe2025group8/issues/566) (Meeting-8 agenda), [Issue #563](https://github.com/bounswe/bounswe2025group8/issues/563) (Lab Report 6), [Issue #509](https://github.com/bounswe/bounswe2025group8/issues/509) (Dark mode & high-contrast), [Issue #500](https://github.com/bounswe/bounswe2025group8/issues/500) (Location-based filtering), [Issue #490](https://github.com/bounswe/bounswe2025group8/issues/490) (Lab 5 MVP planning report), [Issue #447](https://github.com/bounswe/bounswe2025group8/issues/447) (Mark post as complete), [Issue #391](https://github.com/bounswe/bounswe2025group8/issues/391) (Bug fixes), [Issue #352](https://github.com/bounswe/bounswe2025group8/issues/352), [Issue #351](https://github.com/bounswe/bounswe2025group8/issues/351), [Issue #305](https://github.com/bounswe/bounswe2025group8/issues/305) (Visiting profiles), [Issue #295](https://github.com/bounswe/bounswe2025group8/issues/295) (Volunteer a task), [Issue #262](https://github.com/bounswe/bounswe2025group8/issues/262) (Post assistance feature), [Issue #259](https://github.com/bounswe/bounswe2025group8/issues/259) (Home page), [Issue #244](https://github.com/bounswe/bounswe2025group8/issues/244) (Login & register) |
| **Eray Yüklü** | Contributed extensively to backend development and deployment infrastructure across all three milestones. In the final weeks, implemented badge achievement system with automated notifications, admin warning system for user moderation, and activated comment notifications. Developed comprehensive mock data generation system for demo environments and managed infrastructure migration from GCP to Azure. Implemented user following system with complete backend infrastructure including follow/unfollow endpoints and followed users' task retrieval. Created user search functionality backend and implemented privacy controls by masking sensitive user data in API responses. Fixed critical deployment bugs including Caddyfile routing issues and domain-specific image fetching problems. Handled banned user display logic and prepared API documentation for multiple features. Developed admin user functionality with authentication system. Prepared Lab 8 acceptance test planning and Lab 9 demo data strategy. Added missing backend tests to improve coverage and served as meeting note-taker to maintain team alignment. Managed multiple deployment cycles and resolved production environment issues throughout the milestone. | [PR #820](https://github.com/bounswe/bounswe2025group8/pull/820), [Issue #819](https://github.com/bounswe/bounswe2025group8/issues/819) (Admin Warnings System), [PR #786](https://github.com/bounswe/bounswe2025group8/pull/786), [Issue #785](https://github.com/bounswe/bounswe2025group8/issues/785) (Badge Achievement Notifications), [PR #818](https://github.com/bounswe/bounswe2025group8/pull/818), [Issue #817](https://github.com/bounswe/bounswe2025group8/issues/817) (Comment Notifications), [PR #772](https://github.com/bounswe/bounswe2025group8/pull/772), [Issue #776](https://github.com/bounswe/bounswe2025group8/issues/776) (Badge System Backend), [Issue #842](https://github.com/bounswe/bounswe2025group8/issues/842) (Azure Migration), [PR #759](https://github.com/bounswe/bounswe2025group8/pull/759), [Issue #758](https://github.com/bounswe/bounswe2025group8/issues/758) (Mock Data Generation), [PR #738](https://github.com/bounswe/bounswe2025group8/pull/738), [Issue #735](https://github.com/bounswe/bounswe2025group8/issues/735) (User Following System), [PR #771](https://github.com/bounswe/bounswe2025group8/pull/771), [Issue #770](https://github.com/bounswe/bounswe2025group8/issues/770) (Followed Users' Tasks Endpoint), [PR #736](https://github.com/bounswe/bounswe2025group8/pull/736), [Issue #734](https://github.com/bounswe/bounswe2025group8/issues/734) (User Search Backend), [PR #733](https://github.com/bounswe/bounswe2025group8/pull/733), [Issue #703](https://github.com/bounswe/bounswe2025group8/issues/703) (Privacy Controls), [PR #724](https://github.com/bounswe/bounswe2025group8/pull/724) (Banned User Display Logic), [Issue #773](https://github.com/bounswe/bounswe2025group8/issues/773) (Badge API Documentation), [Issue #737](https://github.com/bounswe/bounswe2025group8/issues/737) (User Following API Documentation), [PR #671](https://github.com/bounswe/bounswe2025group8/pull/671), [Issue #672](https://github.com/bounswe/bounswe2025group8/issues/672) (Caddyfile Routing Fix), [PR #645](https://github.com/bounswe/bounswe2025group8/pull/645), [Issue #643](https://github.com/bounswe/bounswe2025group8/issues/643) (Admin User Creation), [Issue #647](https://github.com/bounswe/bounswe2025group8/issues/647) (Admin API Documentation), [PR #670](https://github.com/bounswe/bounswe2025group8/pull/670) (Backend Tests), [Issue #714](https://github.com/bounswe/bounswe2025group8/issues/714) (Lab 8 Acceptance Testing), [Issue #763](https://github.com/bounswe/bounswe2025group8/issues/763) (Demo Data Strategy), [Issue #835](https://github.com/bounswe/bounswe2025group8/issues/835) (Demo Environment Preparation) |

## 4.2 Status of Requirements

### Completed
- **1. Functional Requirements**
  - **1.1 User Requirements**
    - 1.1.1 **Registration/Login**
      - 1.1.1.1, 1.1.1.2, 1.1.1.5, 1.1.1.6, 1.1.1.8
    - 1.1.2 **Guest User**
      - 1.1.2.1, 1.1.2.2, 1.1.2.4
    - 1.1.3 **Registered User**
      - 1.1.3.1, 1.1.3.2, 1.1.3.3, 1.1.3.4, 1.1.3.5, 1.1.3.6, 1.1.3.7, 1.1.3.8, 1.1.3.9, 1.1.3.10
    - 1.1.4 **Administrator**
      - 1.1.4.1, 1.1.4.2, 1.1.4.3, 1.1.4.4
    - 1.1.5 **Registered User Interactions**
      - 1.1.5.2, 1.1.5.3
    - 1.1.6 **Personal Page**
      -  1.1.6.1, 1.1.6.2, 1.1.6.3 ,1.1.6.4
    - 1.1.7 **Feed**
      -  1.1.7.2
    - 1.1.8 **Task Creation & Management**
      - 1.1.8.1, 1.1.8.2, 1.1.8.3, 1.1.8.4, 1.1.8.5, 1.1.8.8, 1.1.8.9, 1.1.8.11, 1.1.8.12
    - 1.1.9 **Task Assignment & Completion**
      - 1.1.9.1, 1.1.9.2, 1.1.9.3, 1.1.9.4, 1.1.9.5, 1.1.9.6 1.1.9.7
  - **1.2 System Requirements**
    - 1.2.1 **Communication & Notifications**
      - 1.2.1.1, 1.2.1.3, 1.2.1.4, 1.2.1.5, 1.2.1.7, 1.2.1.8
    - 1.2.2 **Search**
      - 1.2.2.1, 1.2.2.2, 1.2.2.5, 1.2.2.7
    - 1.2.4 **Review & Rating System**
      - 1.2.4.1, 1.2.4.3, 1.2.4.4 1.2.4.5, 1.2.4.7 1.2.4.8
    - 1.2.5 **Admin & Moderation Features**
      - 1.2.5.2, 1.2.5.3, 1.2.5.5, 1.2.5.6
    - 1.2.6 **Payments & Monetization**
      - 1.2.6.1
    - 1.2.7 **Bookmarking**
      - 1.2.7.6
- **2. Non-Functional Requirements**
  - **2.3 Privacy and Security**
    - 2.3.1, 2.3.2, 2.3.3, 2.3.4, 2.3.5
  - **2.4 UI/UX**
    - 2.4.1, 2.4.2, 2.4.3, 2.4.4

### In Progress
- **1. Functional Requirements**
  - **1.1 User Requirements**
    - 1.1.1 **Registration/Login**
      - 1.1.1.10
    - 1.1.2 **Guest User**
      - 1.1.2.3
    - 1.1.7 **Feed**
      - 1.1.7.4
- **2. Non-Functional Requirements**
  - **2.2 Accessibility/Availability**
    - 2.2.1

### Not Started
- **1. Functional Requirements**
  - **1.1 User Requirements**
    - 1.1.1 **Registration/Login**
      - 1.1.1.3, 1.1.1.4, 1.1.1.7, 1.1.1.9
    - 1.1.3 **Registered User**
      - 1.1.3.11
    - 1.1.4 **Administrator**
      - 1.1.4.5
    - 1.1.5 **Registered User Interactions**
      - 1.1.5.1, 1.1.5.4, 1.1.5.5, 1.1.5.6
    - 1.1.6 **Personal Page**
      - 1.1.6.5
    - 1.1.7 **Feed**
      - 1.1.7.1, 1.1.7.3, 1.1.7.5
    - 1.1.8 **Task Creation & Management**
      - 1.1.8.6, 1.1.8.7, 1.1.8.10
    - 1.1.9 **Task Assignment & Completion**
      - 1.1.9.8
  - **1.2 System Requirements**
    - 1.2.1 **Communication & Notifications**
      - 1.2.1.2, 1.2.1.6
    - 1.2.2 **Search**
      - 1.2.2.3, 1.2.2.4, 1.2.2.6, 1.2.2.8
    - 1.2.3 **Labels**
      - 1.2.3.1, 1.2.3.2, 1.2.3.3
    - 1.2.4 **Review & Rating System**
      - 1.2.4.2, 1.2.4.6
    - 1.2.5 **Admin & Moderation Features**
      - 1.2.5.1, 1.2.5.4
    - 1.2.6 **Payments & Monetization**
      - 1.2.6.2, 1.2.6.3, 1.2.6.4
    - 1.2.7 **Bookmarking**
      - 1.2.7.1, 1.2.7.2, 1.2.7.3, 1.2.7.4, 1.2.7.5
- **2. Non-Functional Requirements**
  - **2.1 Performance and Scalability**
    - 2.1.1, 2.1.2, 2.1.3
  - **2.2 Accessibility/Availability**
    - 2.2.2, 2.2.3


## 4.3 API Endpoints

### API Documentation Links: 

- [Doc Format](https://neighborhelp.webhop.me/api/docs/)
- [Redoc-Format](https://neighborhelp.webhop.me/api/redoc/)
- [Downloadable Schema](https://neighborhelp.webhop.me/api/schema/)

### Sample Usage Scenarios

#### Scenario 1: User Following and Retrieving Tasks from Followed Users *(New after MS2)*

**Endpoint:** `POST /api/users/{id}/follow/` and `GET /api/tasks/followed/`

**Scenario Description:** A user follows another community member and then retrieves all open assistance tasks posted by the users they follow.

##### Step 1: Follow a User

**The Request:**
```bash
curl -X POST "https://neighborhelp.webhop.me/api/users/5/follow/" \
  -H "Authorization: Token abc123def456token789" \
  -H "Content-Type: application/json"
```

**The Response:**
```json
{
  "status": "success",
  "message": "You are now following jane_doe."
}
```

##### Step 2: Get Tasks from Followed Users

**The Request:**
```bash
curl -X GET "https://neighborhelp.webhop.me/api/tasks/followed/?limit=10" \
  -H "Authorization: Token abc123def456token789" \
  -H "Content-Type: application/json"
```

**The Response:**
```json
{
  "status": "success",
  "message": "Followed users tasks retrieved successfully",
  "data": [
    {
      "id": 42,
      "title": "Help with grocery shopping",
      "description": "Need someone to pick up groceries from the local market",
      "category": "GROCERY_SHOPPING",
      "category_display": "Grocery Shopping",
      "location": "123 Main St, ***",
      "deadline": "2025-12-25T14:00:00Z",
      "requirements": "Must have a car",
      "urgency_level": 3,
      "volunteer_number": 1,
      "status": "POSTED",
      "status_display": "Posted",
      "is_recurring": false,
      "creator": {
        "id": 5,
        "username": "jane_doe",
        "name": "Jane",
        "surname": "Doe",
        "rating": 4.8,
        "completed_task_count": 15
      },
      "assignee": null,
      "created_at": "2025-12-19T10:30:00Z",
      "updated_at": "2025-12-19T10:30:00Z",
      "primary_photo_url": null
    },
    {
      "id": 38,
      "title": "Tutoring for high school math",
      "description": "Looking for someone to help my daughter with calculus",
      "category": "TUTORING",
      "category_display": "Tutoring",
      "location": "456 Oak Ave, ***",
      "deadline": "2025-12-28T16:00:00Z",
      "requirements": "Experience in teaching math",
      "urgency_level": 2,
      "volunteer_number": 1,
      "status": "POSTED",
      "status_display": "Posted",
      "is_recurring": true,
      "creator": {
        "id": 5,
        "username": "jane_doe",
        "name": "Jane",
        "surname": "Doe",
        "rating": 4.8,
        "completed_task_count": 15
      },
      "assignee": null,
      "created_at": "2025-12-18T09:15:00Z",
      "updated_at": "2025-12-18T09:15:00Z",
      "primary_photo_url": null
    }
  ]
}
```

---

#### Scenario 2: Complete Task Workflow with Volunteer Selection and Review Submission *(Enhanced after MS2)*

**Endpoints:** `POST /api/tasks/{id}/volunteers/` and `POST /api/tasks/{id}/reviews/`

**Scenario Description:** A task creator selects multiple volunteers from applicants, marks the task as completed, and then submits a detailed review for a volunteer with role-based rating criteria.

##### Step 1: Accept Multiple Volunteers for a Task

**The Request:**
```bash
curl -X POST "https://neighborhelp.webhop.me/api/tasks/42/volunteers/" \
  -H "Authorization: Token abc123def456token789" \
  -H "Content-Type: application/json" \
  -d '{
    "volunteer_ids": [12, 15, 18]
  }'
```

**The Response:**
```json
{
  "status": "success",
  "message": "Successfully updated task volunteers. 3 volunteers assigned.",
  "data": {
    "assigned_volunteers": [
      {
        "id": 12,
        "user": {
          "id": 7,
          "username": "helpful_neighbor",
          "name": "John",
          "surname": "Smith",
          "rating": 4.9,
          "completed_task_count": 23
        },
        "task": 42,
        "status": "ACCEPTED",
        "applied_at": "2025-12-19T11:00:00Z"
      },
      {
        "id": 15,
        "user": {
          "id": 9,
          "username": "community_helper",
          "name": "Sarah",
          "surname": "Johnson",
          "rating": 4.7,
          "completed_task_count": 12
        },
        "task": 42,
        "status": "ACCEPTED",
        "applied_at": "2025-12-19T12:30:00Z"
      },
      {
        "id": 18,
        "user": {
          "id": 11,
          "username": "good_samaritan",
          "name": "Mike",
          "surname": "Brown",
          "rating": 4.5,
          "completed_task_count": 8
        },
        "task": 42,
        "status": "ACCEPTED",
        "applied_at": "2025-12-19T14:00:00Z"
      }
    ],
    "task_status": "ASSIGNED",
    "total_assigned": 3
  }
}
```

##### Step 2: Submit Review with Role-Based Ratings (Requester reviewing Volunteer)

**The Request:**
```bash
curl -X POST "https://neighborhelp.webhop.me/api/tasks/42/reviews/" \
  -H "Authorization: Token abc123def456token789" \
  -H "Content-Type: application/json" \
  -d '{
    "reviewee_id": 7,
    "comment": "John was incredibly helpful and arrived on time. Completed the task perfectly!",
    "reliability": 5.0,
    "task_completion": 5.0,
    "communication_requester_to_volunteer": 4.5,
    "safety_and_respect": 5.0
  }'
```

**The Response:**
```json
{
  "status": "success",
  "message": "Review submitted successfully.",
  "data": {
    "id": 156,
    "score": 4.875,
    "comment": "John was incredibly helpful and arrived on time. Completed the task perfectly!",
    "timestamp": "2025-12-20T10:30:00Z",
    "reviewer": {
      "id": 3,
      "username": "task_creator",
      "name": "Alice",
      "surname": "Williams",
      "rating": 4.6,
      "completed_task_count": 5
    },
    "reviewee": {
      "id": 7,
      "username": "helpful_neighbor",
      "name": "John",
      "surname": "Smith",
      "rating": 4.9,
      "completed_task_count": 24
    },
    "task": 42,
    "accuracy_of_request": null,
    "communication_volunteer_to_requester": null,
    "safety_and_preparedness": null,
    "reliability": 5.0,
    "task_completion": 5.0,
    "communication_requester_to_volunteer": 4.5,
    "safety_and_respect": 5.0,
    "is_volunteer_to_requester": false,
    "is_requester_to_volunteer": true
  }
}
```

---

#### Scenario 3: Admin Workflow - Report Management and User Moderation *(New after MS2)*

**Endpoints:** `GET /api/admin/reports/`, `GET /api/admin/users/{id}/`, and `POST /api/admin/users/{id}/ban/`

**Scenario Description:** An administrator reviews all pending reports, investigates a specific reported user's profile and history, and then bans the user for violating community guidelines.

##### Step 1: Get All Reports with Statistics

**The Request:**
```bash
curl -X GET "https://neighborhelp.webhop.me/api/admin/reports/?type=all&status=PENDING" \
  -H "Authorization: Token admin_token_xyz789" \
  -H "Content-Type: application/json"
```

**The Response:**
```json
{
  "status": "success",
  "data": {
    "task_reports": {
      "reports": [
        {
          "id": 23,
          "reporter": {
            "id": 12,
            "username": "concerned_user"
          },
          "task": {
            "id": 89,
            "title": "Suspicious task posting"
          },
          "report_type": "SPAM",
          "description": "This task appears to be a scam asking for personal information",
          "status": "PENDING",
          "created_at": "2025-12-19T08:00:00Z"
        }
      ],
      "pagination": {
        "current_page": 1,
        "total_pages": 1,
        "total_items": 1,
        "items_per_page": 20
      }
    },
    "user_reports": {
      "reports": [
        {
          "id": 45,
          "reporter": {
            "id": 8,
            "username": "trustworthy_member"
          },
          "reported_user": {
            "id": 25,
            "username": "suspicious_user"
          },
          "report_type": "HARASSMENT",
          "description": "This user sent inappropriate messages after completing a task",
          "status": "PENDING",
          "created_at": "2025-12-18T15:30:00Z"
        },
        {
          "id": 47,
          "reporter": {
            "id": 14,
            "username": "another_member"
          },
          "reported_user": {
            "id": 25,
            "username": "suspicious_user"
          },
          "report_type": "SCAM",
          "description": "User asked for payment outside the platform",
          "status": "PENDING",
          "created_at": "2025-12-19T09:45:00Z"
        }
      ],
      "pagination": {
        "current_page": 1,
        "total_pages": 1,
        "total_items": 2,
        "items_per_page": 20
      }
    },
    "statistics": {
      "total_task_reports": 15,
      "pending_task_reports": 1,
      "total_user_reports": 28,
      "pending_user_reports": 2
    }
  }
}
```

##### Step 2: Get Detailed User Information for Investigation

**The Request:**
```bash
curl -X GET "https://neighborhelp.webhop.me/api/admin/users/25/" \
  -H "Authorization: Token admin_token_xyz789" \
  -H "Content-Type: application/json"
```

**The Response:**
```json
{
  "status": "success",
  "data": {
    "user_id": 25,
    "username": "suspicious_user",
    "email": "suspicious@example.com",
    "name": "John",
    "surname": "Fake",
    "phone_number": "+90 555 000 0000",
    "location": "Unknown Location",
    "rating": 2.1,
    "completed_task_count": 3,
    "status": "active",
    "user_reports": [
      {
        "id": 45,
        "reporter": {
          "id": 8,
          "username": "trustworthy_member"
        },
        "report_type": "HARASSMENT",
        "description": "This user sent inappropriate messages after completing a task",
        "status": "PENDING",
        "created_at": "2025-12-18T15:30:00Z"
      },
      {
        "id": 47,
        "reporter": {
          "id": 14,
          "username": "another_member"
        },
        "report_type": "SCAM",
        "description": "User asked for payment outside the platform",
        "status": "PENDING",
        "created_at": "2025-12-19T09:45:00Z"
      }
    ],
    "user_reports_count": 2,
    "task_reports_count": 1,
    "flagged_tasks": [
      {
        "task_id": 89,
        "task_title": "Suspicious task posting",
        "created_at": "2025-12-17T12:00:00Z",
        "report_type": "SPAM",
        "report_description": "This task appears to be a scam asking for personal information"
      }
    ]
  }
}
```

##### Step 3: Ban the User

**The Request:**
```bash
curl -X POST "https://neighborhelp.webhop.me/api/admin/users/25/ban/" \
  -H "Authorization: Token admin_token_xyz789" \
  -H "Content-Type: application/json" \
  -d '{
    "reason": "Multiple reports of harassment and scam attempts. User violated community guidelines by requesting off-platform payments and sending inappropriate messages."
  }'
```

**The Response:**
```json
{
  "status": "success",
  "message": "User banned successfully.",
  "data": {
    "user_id": 25,
    "username": "suspicious_user",
    "new_status": "banned",
    "banned_at": "2025-12-20T11:15:00Z",
    "reason": "Multiple reports of harassment and scam attempts. User violated community guidelines by requesting off-platform payments and sending inappropriate messages.",
    "reports_resolved": 2
  }
}
```


## 4.4 User Interface / User Experience
### Artifacts
#### Link to Frontend Code: [Frontend Code](https://github.com/bounswe/bounswe2025group8/tree/main/app/frontend)  - [Mobile Code](https://github.com/bounswe/bounswe2025group8/tree/main/app/mobile)
#### Screenshots (From Web):

[Comment section](https://github.com/user-attachments/assets/36a8ea10-2d61-403c-ab03-6e65695f7b8d): This shows the comment section with existing comments and comment input & send button.

[Community guideline 1](https://github.com/user-attachments/assets/561cb5ad-404c-4b26-8ccc-ecf8d9ba1208) [2](https://github.com/user-attachments/assets/635d9d92-de21-44e1-9f43-68adf696f122) [3](https://github.com/user-attachments/assets/636abc28-df18-4b17-906b-5d2c679023e4): These show the community guideline page defining rules and expected behaviour of users

[Send warning for admins](https://github.com/user-attachments/assets/139ec16c-a18a-4e57-9a96-a41d0ff9e65f): This shows the send warning view in admin panel

[Follow](https://github.com/user-attachments/assets/191d644e-11cb-4ca1-b242-6b4f9447043f) [Followers](https://github.com/user-attachments/assets/3a51e3a4-9353-4084-b089-913f5bb64c52) [Followings](https://github.com/user-attachments/assets/64e42479-76bd-44ca-979a-6555b11ec044): These show the follow button, followers and following lists and counts shown in profile page

[Language support Home](https://github.com/user-attachments/assets/b0ecb521-dd3d-4c47-9450-62635bb2156e) [Profile](https://github.com/user-attachments/assets/a6980064-f699-415b-9bce-2f8bdac0ab8e) [Sign-in](https://github.com/user-attachments/assets/0a8c20ff-6aef-4396-bb12-fcb48733b7b7): These show the added Turkish language support with example from Home, Profile and Sign-in pages.

### UX & Accessibility Analysis (New Work Only)
#### Accessibility & Inclusivity:
Language Support: We have implemented language support currently focused on Turkish, ensuring the platform is accessible to all users and reducing barriers for non-English speakers.

Extended Screen Reader Support: We extended accessibility support for visually impaired users by adding screen reader labels to the new features and pages.

Extended High Contrast Mode: High contrast support is extended to include the new added pages.

#### Ethical Considerations:

Transparency in Moderation: The "Send Warning" feature for admins is designed with ethical transparency in mind. It ensures that users are notified of specific guideline violations rather than being immediately banned, allowing for a fair process before any account suspension.

Informed Consent: By integrating the Community Guidelines directly into the registration flow, we ensure that user participation is based on informed consent regarding the platform's social and behavioral standards.

Digital Equality: Adding language support prevents digital exclusion, making the Neighbourhood Assistance Board available to a wider range of  users rather than being limited by a language barrier.

## 4.5 Utilized Standards

### Compliance Summary

| Standard | Compliance Level | New in M3 |
|----------|-----------------|-----------|
| WCAG 2.1 AA/AAA | ✅ Full Compliance | Enhanced |
| W3C Activity Streams 2.0 | ✅ Applied | Maintained |
| Observer Design Pattern | ✅ Implemented | **New** |
| RESTful API (HTTP/1.1) | ✅ Full Compliance | Maintained |
| Internationalization (i18n) | ✅ Implemented | **New** |

---

### Deep Dive (New Implementations)

#### 1. Observer Design Pattern via Django Signals

**Standard:** [Observer Design Pattern](https://en.wikipedia.org/wiki/Observer_pattern)

**Evidence:**

Our implementation uses Django's signal system to implement the Observer pattern. When model state changes occur (e.g., task completion, volunteer acceptance, comment creation), signals automatically trigger notifications and badge checks.

```python
# backend/core/signals.py

from django.db.models.signals import post_save
from django.dispatch import receiver
from core.models import Volunteer, Task, Review, UserFollows, Comment
from core.services.badge_service import BadgeService


@receiver(post_save, sender=Volunteer)
def check_volunteer_badges(sender, instance, created, **kwargs):
    """Check and award badges when a volunteer record is created or updated"""
    if instance.status == 'ACCEPTED':
        user = instance.user
        
        # Check volunteer-specific badges
        BadgeService.check_volunteer_badges(user, instance)
        
        # Check user-level badges that might be affected
        BadgeService.check_neighborhood_hero(user)
        BadgeService.check_jack_of_all_trades(user)
        BadgeService.check_caring_contributor(user)


@receiver(post_save, sender=Task)
def check_task_badges(sender, instance, created, **kwargs):
    """Check and award badges when a task is created or updated"""
    user = instance.creator
    
    if created:
        BadgeService.check_task_creation_badges(user, instance)
    
    if instance.status == 'COMPLETED':
        volunteers = Volunteer.objects.filter(task=instance, status='ACCEPTED')
        for volunteer in volunteers:
            BadgeService.check_task_completion_badges(volunteer.user, instance)


@receiver(post_save, sender=Comment)
def check_comment_badges(sender, instance, created, **kwargs):
    """Check and award badges when a comment is created"""
    if created:
        user = instance.user
        BadgeService.check_icebreaker(user)
        
        # Send notifications
        from core.models import Notification
        Notification.send_comment_added_notification(instance)
```

**Reasoning:**

The Observer pattern provides:
- **Low coupling:** The subject (model) only knows the interface of the observer (signal handler), not its concrete implementation.
- **Automatic propagation:** State changes automatically trigger dependent behaviors without explicit calls.
- **Scalability:** New observers can be added without modifying the subject.

This is used for:
- Badge award system (automatic badge checks on state changes)
- Notification delivery (automatic notifications when events occur)

---

#### 2. Internationalization (i18n) - BCP 47 Language Tags

**Standard:** [BCP 47 Language Tags](https://www.rfc-editor.org/info/bcp47), [W3C Internationalization](https://www.w3.org/International/)

**Evidence:**

We implemented full internationalization support with English and Turkish locales across both **Frontend** and **Mobile** platforms.

##### Frontend i18n Configuration:

```typescript
// frontend/src/i18n/config.ts

import i18n from 'i18next';
import { initReactI18next } from 'react-i18next';
import LanguageDetector from 'i18next-browser-languagedetector';

import enTranslation from './locales/en.json';
import trTranslation from './locales/tr.json';

const resources = {
  en: { translation: enTranslation },
  tr: { translation: trTranslation },
};

i18n
  .use(LanguageDetector)
  .use(initReactI18next)
  .init({
    resources,
    lng: savedLanguage || 'en',
    fallbackLng: 'en',
    supportedLngs: ['en', 'tr'], // BCP 47 language tags
    interpolation: {
      escapeValue: false, // React provides XSS protection
    },
    detection: {
      order: ['localStorage'],
      caches: ['localStorage'],
    },
  });
```

##### Mobile i18n Configuration:

```typescript
// mobile/lib/i18n.ts

import i18n from 'i18next';
import { initReactI18next } from 'react-i18next';
import AsyncStorage from '@react-native-async-storage/async-storage';
import * as Localization from 'expo-localization';

import en from './locales/en.json';
import tr from './locales/tr.json';

const RESOURCES = {
    en: { translation: en },
    tr: { translation: tr },
};

const LANGUAGE_DETECTOR = {
    type: 'languageDetector',
    async: true,
    detect: async (callback: (lang: string) => void) => {
        try {
            const savedLanguage = await AsyncStorage.getItem('user-language');
            if (savedLanguage) {
                callback(savedLanguage);
                return;
            }
        } catch (error) {
            console.log('Error reading language', error);
        }
        // Fall back to device locale
        const bestLanguage = Localization.getLocales()[0]?.languageCode;
        callback(bestLanguage === 'tr' ? 'tr' : 'en');
    },
    cacheUserLanguage: async (language: string) => {
        await AsyncStorage.setItem('user-language', language);
    },
};

i18n
    .use(initReactI18next)
    .use(LANGUAGE_DETECTOR as any)
    .init({
        resources: RESOURCES,
        fallbackLng: 'en',
        interpolation: { escapeValue: false },
    });
```

##### Mobile Component Usage:

```typescript
// mobile/app/settings.tsx

import { useTranslation } from 'react-i18next';

export default function Settings() {
  const { t } = useTranslation();

  const themeOptions = [
    { label: t('settings.themeSystem'), description: t('settings.themeSystemDesc'), value: 'system' },
    { label: t('settings.themeLight'), description: t('settings.themeLightDesc'), value: 'light' },
    { label: t('settings.themeDark'), description: t('settings.themeDarkDesc'), value: 'dark' },
    { label: t('settings.themeHighContrast'), description: t('settings.themeHighContrastDesc'), value: 'highContrast' },
  ];

  return (
    <SafeAreaView>
      <Text>{t('settings.title')}</Text>
      <Text>{t('settings.appearance')}</Text>
      {/* Theme options rendered with translated labels */}
    </SafeAreaView>
  );
}
```

##### Mobile Turkish Locale (700+ keys):

```json
// mobile/lib/locales/tr.json (excerpt)
{
  "common": {
    "app": "Mahalle Yardımlaşma Panosu",
    "success": "Başarılı",
    "error": "Hata",
    "cancel": "İptal",
    "save": "Kaydet"
  },
  "notifications": {
    "title": "Bildirimler",
    "markAllRead": "Tümünü Okundu İşaretle",
    "empty": "Henüz bildirim yok."
  },
  "settings": {
    "title": "Ayarlar",
    "appearance": "Görünüm",
    "themeLight": "Açık",
    "themeDark": "Koyu",
    "themeHighContrast": "Yüksek Kontrast"
  }
}
```

**Reasoning:**

- **BCP 47 Compliance:** Using standard language tags (`en`, `tr`) for language identification
- **Cross-Platform:** Implemented on both web (localStorage) and mobile (AsyncStorage)
- **Device Locale Detection:** Mobile uses `expo-localization` to detect device language
- **Complete Coverage:** 1400+ keys on frontend, 700+ keys on mobile
- **Persistence:** User language preference is saved and restored across sessions
- **Fallback:** English is used as fallback for missing translations

## 4.6 Testing & Quality Assurance

### Test Execution Reports

| Component | HTML Report (Human Readable) | XML Report (Machine Readable) |
| :--- | :--- | :--- |
| **Backend API** | [Link to HTML Report](https://github.com/bounswe/bounswe2025group8/blob/main/reports/backend/unit-tests/report.html) | [Link to XML](https://github.com/bounswe/bounswe2025group8/blob/main/reports/backend/unit-tests/report.xml) |
| **Web App** | [Unit Test Report (HTML)](https://github.com/bounswe/bounswe2025group8/blob/main/reports/web/unit-tests/html/index.html) / [E2E Selenium Report (HTML)](https://github.com/bounswe/bounswe2025group8/blob/main/reports/web/E2E/selenium_report.html) | [Unit XML](https://github.com/bounswe/bounswe2025group8/blob/main/reports/web/unit-tests/junit.xml) / [Selenium XML](https://github.com/bounswe/bounswe2025group8/blob/main/reports/web/E2E/selenium_report.xml) |
| **Mobile App** | [Unit Test Report (HTML)](https://github.com/bounswe/bounswe2025group8/blob/main/reports/mobile/unit-tests/html/index.html) / [E2E Detox Report (HTML)](https://github.com/bounswe/bounswe2025group8/blob/main/reports/mobile/E2E/e2e_report.html) | [Unit XML](https://github.com/bounswe/bounswe2025group8/blob/main/reports/mobile/unit-tests/junit.xml) / [E2E XML](https://github.com/bounswe/bounswe2025group8/blob/main/reports/mobile/E2E/e2e_junit.xml) |

---

**⚠️ Important: How to View the Backend API Unit Test Report**

1. Open your terminal or command prompt
2. Navigate to the report folder:
   ```bash
   cd reports/backend/unit-tests
   python -m http.server 8002 --bind 127.0.0.1
   ```
3. Open your browser and go to: http://127.0.0.1:8002/report.html

**⚠️ Important: How to View the Web App Unit Test Report**

The Vitest HTML report uses modern JavaScript modules. For security reasons, browsers block these features if you try to open the file directly (via `file://`). You must view the report using a local web server.

**Method 1: Using Python**
1. Open your terminal or command prompt.
2. Navigate to the folder containing the [index.html](https://github.com/bounswe/bounswe2025group8/blob/main/reports/web/unit-tests/html/index.html) report.
3. Run the command: `python -m http.server`
4. Open your web browser and go to: [http://localhost:8000](http://localhost:8000)

**Method 2: Using VS Code "Live Server"**
1. Open the report folder in VS Code.
2. Right-click the [index.html](https://github.com/bounswe/bounswe2025group8/blob/main/reports/web/unit-tests/html/index.html) file.
3. Select **"Open with Live Server"** (requires the _Live Server_ extension).

**⚠️ Important: How to View the Mobile App Unit Test Report**

The Jest HTML report can be viewed directly in your browser or via a local server:

**Method 1: Direct File Opening**
1. Navigate to `reports/mobile/unit-tests/html/`
2. Open `index.html` directly in your browser

**Method 2: Using Python**
1. Open your terminal or command prompt.
2. Navigate to the report folder:
   ```bash
   cd reports/mobile/unit-tests/html
   python -m http.server 8003
   ```
3. Open your web browser and go to: [http://localhost:8003](http://localhost:8003)

---

### New Test Evidence

Below are the direct links to the source code for the new tests implemented for this milestone:

* **Integration Tests:** [Link to related folder in GitHub](https://github.com/bounswe/bounswe2025group8/tree/main/app/backend/core/tests)
* **End-to-end (E2E) Tests:**
    * [Web: Selenium Python scripts](https://github.com/bounswe/bounswe2025group8/tree/main/app/frontend/tests)
    * [Mobile: Detox E2E tests](https://github.com/bounswe/bounswe2025group8/tree/main/app/mobile/e2e)
    * *Note (Web):* The E2E tests were written for milestone 2 and no new ones were written during the preparation for milestone 3.
* **UI/UX Tests:**
    * [Web: Unit tests](https://github.com/bounswe/bounswe2025group8/tree/main/app/frontend/src/test)
    * [Mobile: Unit tests](https://github.com/bounswe/bounswe2025group8/tree/main/app/mobile/__tests__)

---

### Impact Analysis

* **Coverage:** Our testing strategy for Milestone 3 prioritized the validation of newly introduced features and high-traffic UI components that form the backbone of user interactions.
    - **Backend – New Milestone 3 Features:** Core social and gamification features—including the Badge System, User Following, and Advanced Search & Feed algorithms—achieved comprehensive coverage through dedicated backend test suites (test_badges.py, test_user_following.py, test_search_class.py, test_feed_class.py). These features are fully validated and production-ready.
    - **Web - New Milestone 3 Features:** The `LanguageSwitcher` component and `Badge` system—both critical additions for this release—achieved comprehensive test coverage, ensuring these features are fully validated and reliable for production deployment.
    - **Web - Core User Interface Components:** High-traffic components such as `UserCard` and `CategoryCard` received extensive test coverage to prevent regressions in the primary user experience.
    - **Mobile - Unit Tests:** 16 new unit test files were added covering API utilities, component logic, state management, navigation helpers, and data validation functions. 999 total tests with 98.8% pass rate.
    - **Mobile - E2E Tests:** 10 comprehensive Detox test suites covering all critical user flows: login, registration, request creation, volunteering, filtering, location display, authentication enforcement, error handling, data persistence, and performance (76/76 tests passing).

    **Note on Coverage Report:** In Backend, the new Milestone 3 features have strong test coverage with an average of ~91% across all new modules. The Badge System has the highest coverage at 95%, while Search and Feed algorithms are slightly lower at 87-88% but still comprehensive. The integration tests validate that these features work correctly together with existing functionality, achieving the target stability for v1.0.0 release.
To generate and view the latest coverage metrics locally, please run:
    ```bash
    # Web
    npm run test:coverage   # from app/frontend

    # Mobile
    npx jest --coverage     # from app/mobile
    ```

* **Bug Detection:**
    1. **Backend Badge Assignment Race Condition:** Tests revealed that concurrent task completions could create duplicate badge records. This was resolved by enforcing database-level unique constraints on (user, badge) pairs and applying transactional get_or_create() logic.
    2. **Backend Privacy Leakage in Search Results:** Search endpoints were exposing full contact details despite privacy settings, posing a GDPR risk. Privacy-aware serializers were enforced, enabling phone masking, email obfuscation, and location hiding.
    3. **Web - Component Stability (Vitest):** Unit tests for `RequestCard` detected a potential crash when the API returned a `null` image URL. The test `handles request without image gracefully` forced us to implement a fallback state, ensuring the UI remains stable even with incomplete data.
    4. **Web - State Persistence (Selenium):** The `test_05_filter_persistence` script revealed that category filters were being lost when a user refreshed the page. We resolved this by syncing the filter state with the URL query parameters.
    5. **Mobile - Navigation Flow (Detox):** E2E performance tests identified that certain screens (profile, create request, search) do not have tab bars, requiring navigation test logic adjustments to only cycle through screens with consistent tab bar presence.
    6. **Mobile - API Response Handling (Jest):** Unit tests for API functions revealed edge cases in response normalization where missing or malformed task data could cause UI crashes. Validation functions were added to handle incomplete API responses gracefully.

* **Readiness:** The 1.0.0 release is validated as Production Ready across Backend, Web, and Mobile platforms.
Critical backend workflows (authentication, task creation, volunteer management, reviews) are secured through integration testing, while frontend and mobile user journeys are protected via comprehensive unit and E2E automation (Selenium & Detox). With full coverage of new social features, zero regressions in existing flows, and a 100% mobile E2E pass rate, the application is robust, stable, and fully prepared for deployment.

## 5. Individual Contributions
### Yusuf Kaan Akçay (Backend Team)


- **Responsibilities:**
  - Developer in the **Backend Team**
  - Contributed to documentation and milestone reporting
  - Authored **Community Guidelines**
  - Took active roles in demo-data preparation and milestone planning

- **Main Contributions:**
  - Reviewed significant backend pull requests
  - Fixed a **critical privacy vulnerability** by masking sensitive user data (full address and phone number) exposed via the Task API
  - Prepared the **Demo-Data Strategy** to ensure realistic, consistent, and edge-case-aware data for the final demo
  - Authored and documented **Community Guidelines** in the project Wiki
  - Prepared the **Current Compliance Status** section for Lab 8
  - Proposed **creative badge ideas** to enhance community engagement

- **Code-related Significant Issues:**
  - [#703](https://github.com/bounswe/bounswe2025group8/issues/703) – Fix exposure of full address and phone number in Task API responses

- **Non-code-related Significant Issues:**
  - [#690](https://github.com/bounswe/bounswe2025group8/issues/690) – Author Community Guidelines
  - [#716](https://github.com/bounswe/bounswe2025group8/issues/716) – Prepare Compliance Status (Lab 8)
  - [#763](https://github.com/bounswe/bounswe2025group8/issues/763) – Prepare Demo-Data Strategy

- **Pull Requests Created/Contributed:**
  - [#733](https://github.com/bounswe/bounswe2025group8/pull/733) – Fix: mask sensitive user data in backend APIs

- **Merged / Reviewed:**
  - [#733](https://github.com/bounswe/bounswe2025group8/pull/733) – Fix: mask sensitive user data in Task-related backend APIs
  - [#735](https://github.com/bounswe/bounswe2025group8/pull/735) – Backend: improve API response consistency and data validation
  - [#785](https://github.com/bounswe/bounswe2025group8/pull/785) – Backend: minor fixes and improvements following code review feedback

- **Conflicts & Resolutions:**
  - No major merge conflicts; minor review comments were resolved through iterative commits and reviewer feedback

- **Additional Information:**
  - Actively reviewed multiple backend issues and pull requests to support overall code quality and consistency  
    (e.g., [#733](https://github.com/bounswe/bounswe2025group8/issues/733), [#735](https://github.com/bounswe/bounswe2025group8/issues/735), [#703](https://github.com/bounswe/bounswe2025group8/issues/703), [#785](https://github.com/bounswe/bounswe2025group8/issues/785))
  - Regularly attended team meetings and contributed to coordination and planning  
    ([#676](https://github.com/bounswe/bounswe2025group8/issues/676), [#722](https://github.com/bounswe/bounswe2025group8/issues/722), [#768](https://github.com/bounswe/bounswe2025group8/issues/768))

### Ahmet Eren Aslan (Frontend Team)

- **Responsibilities:**  
  - Contributed to project planning and milestone discussions
  - Developer in the **Frontend Team**
  - Participated in demo preparation and acceptance testing planning

- **Main Contributions:**  
  - Reviewed significant frontend pull requests
  - Implemented **Badge system** for user engagement and gamification
  - Fixed critical bug where frontend displayed **ISO codes instead of full location names**, improving user experience
  - Contributed to **acceptance test planning** for Lab 8
  - Prepared **demo plan** for Milestone 3 presentation
  - Proposed **creative badge ideas** to enhance community engagement
  - Implemented comprehensive **unit tests** to improve code quality and reliability

- **Code-related Significant Issues:**
  - [#729](https://github.com/bounswe/bounswe2025group8/issues/729) – [FRONTEND] Add Turkish Language Support
  - [#739](https://github.com/bounswe/bounswe2025group8/issues/739) – Bug: Frontend shows ISO codes instead of full location names
  - [#777](https://github.com/bounswe/bounswe2025group8/issues/777) – [FRONTEND] Implement Badge System

- **Non-code-related Significant Issues:**  
  - [#691](https://github.com/bounswe/bounswe2025group8/issues/691) – Propose Two Creative Badge Ideas for the App
  - [#714](https://github.com/bounswe/bounswe2025group8/issues/714) – Prepare Acceptance Test Planning part of LAB8 Report
  - [#761](https://github.com/bounswe/bounswe2025group8/issues/761) – Prepare Demo plan for "Lab 9: Milestone 3 Demo Preparation"

- **Pull Requests Created/Contributed:**
  - [#741](https://github.com/bounswe/bounswe2025group8/pull/741) – fix: Frontend shows ISO codes instead of full location names
  - [#804](https://github.com/bounswe/bounswe2025group8/pull/804) – fix: edit request theme support
  - [#807](https://github.com/bounswe/bounswe2025group8/pull/807) – fix: update theme usage in SelectVolunteer page for consistent styling
  - [#838](https://github.com/bounswe/bounswe2025group8/pull/838) – Implement comprehensive unit tests for web application
  
- **Merged/Reviewed:**
  - [#779](https://github.com/bounswe/bounswe2025group8/pull/779) – Update frontend/development with backend/development
  - [#782](https://github.com/bounswe/bounswe2025group8/pull/782) – feat(profile): implement badge earning
  - [#809](https://github.com/bounswe/bounswe2025group8/pull/809) – fix(profile): show followers and following
  - [#810](https://github.com/bounswe/bounswe2025group8/pull/810) – Ali sonmez/frontend/request of followings
  - [#812](https://github.com/bounswe/bounswe2025group8/pull/812) – fix: update navigation to go back
  - [#815](https://github.com/bounswe/bounswe2025group8/pull/815) – fix: enhance user data synchronization in ProfilePage component
  - [#823](https://github.com/bounswe/bounswe2025group8/pull/823) – Ali sonmez/frontend/send warning
  - [#825](https://github.com/bounswe/bounswe2025group8/pull/825) – Ali sonmez/badge notification
  

- **Conflicts & Resolutions:**  
  Resolved minor merge conflicts during integration to the `frontend/development` branch; no major conflicts occurred.

- **Additional Information:**  
  - Maintained consistent code review practices, ensuring code quality across the frontend team

### Üveys Aydemir (Frontend Team)

- **Responsibilities:**

  - Contributed to project planning and milestone discussions
  - Developer in the **Frontend Team**
  - Take roles in Milestone 2 and 3 preparation
  - Give briefing about accessibility and theme support to the group

- **Main Contributions:**

  - Reviewed significant frontend pull requests
  - Implemented **Badge system** for user engagement
  - Fixed critical bugs like **Empty location** or **Empty title**
  - Contributed to **Current Compliance Status** for Lab 8
  - Prepared **demo plan** for Milestone 3 presentation
  - Proposed **creative badge ideas** to enhance community engagement

- **Code-related Significant Issues:**

  - [#777](https://github.com/bounswe/bounswe2025group8/issues/777) – [FRONTEND] Implement Badge System
  - [#798](https://github.com/bounswe/bounswe2025group8/issues/798) – [Frontend] Add Community Guideline to Register Page
  - [#808](https://github.com/bounswe/bounswe2025group8/issues/808) – [Frontend]: fix followers and following modal

- **Non-code-related Significant Issues:**

  - [#716](https://github.com/bounswe/bounswe2025group8/issues/716) – Prepare Current Compliance Status part of LAB8 Report
  - [#756](https://github.com/bounswe/bounswe2025group8/issues/756) – Propose Two Creative Badge Ideas for the App
  - [#761](https://github.com/bounswe/bounswe2025group8/issues/761) – Prepare Demo plan for "Lab 9: Milestone 3 Demo Preparation"

- **Pull Requests Created/Contributed:**
  - [#779](https://github.com/bounswe/bounswe2025group8/pull/779) – Update frontend/development with backend/development
  - [#782](https://github.com/bounswe/bounswe2025group8/pull/782) – feat(profile): implement badge earning and showing badges with i18n
  - [#799](https://github.com/bounswe/bounswe2025group8/pull/799) – feat(register):add community guideline to register page
  - [#803](https://github.com/bounswe/bounswe2025group8/pull/803) – Merge the frontend/development branch into the main branch
  - [#809](https://github.com/bounswe/bounswe2025group8/pull/809) – fix(profile): show followers and following

- **Merged/Reviewed:**

  - [#732](https://github.com/bounswe/bounswe2025group8/pull/732) – feat: Implement handling for banned users across various components
  - [#764](https://github.com/bounswe/bounswe2025group8/pull/764) – User following feature in frontend is implemented
  - [#767](https://github.com/bounswe/bounswe2025group8/pull/767) – Language Support for all Pages in frontend
  - [#804](https://github.com/bounswe/bounswe2025group8/pull/804) – [Frontend] fix: edit request theme support
  - [#807](https://github.com/bounswe/bounswe2025group8/pull/807) – [Frontend] fix: update theme usage in SelectVolunteer page for consistent styling
  - [#811](https://github.com/bounswe/bounswe2025group8/pull/811) – Merge the frontend/development branch into the main branch
 
- **Conflicts & Resolutions:**  
  - [#801](https://github.com/bounswe/bounswe2025group8/pull/801) – fix: resolve conflict

- **Additional Information:**
  - Actively participated in team meetings and milestone planning.  
  - Thought what to do better than the previous milestone.

### Mustafa Batuhan Büber (Mobile Team)

- **Responsibilities:**  
   - Developer in the Mobile Team

- **Main Contributions:**  
   - Designed all badge images
   - Implemented Mobile features such as **Commenting** and **Badge**, fixing critical bugs
   - Build the app, and created the **1.0.0 release** with .apk for deliverables
   - Updated README to easily switch from deployed backend to local backend in mobile app

- **Code-related Significant Issues:**
  - [**Issue #689: Add Commenting Feature**](https://github.com/bounswe/bounswe2025group8/issues/689) – Users can add comments to requests.
  - [**Issue #730: Turkish Language Support**](https://github.com/bounswe/bounswe2025group8/issues/730) – Users can select Turkish language.
  - [**Issue #778: Implement Badge**](https://github.com/bounswe/bounswe2025group8/issues/778) – Users obtain badges depending on their activities.

- **Non-code-related Significant Issues:**
  - [**Issue #691: Propose Badge Ideas**](https://github.com/bounswe/bounswe2025group8/issues/691) – Found some badge ideas for the app.
  - [**Issue #756: Create Badge Images**](https://github.com/bounswe/bounswe2025group8/issues/756) – Created all badge images consistently.
  - [**Issue #836: Milestone 3 Report**](https://github.com/bounswe/bounswe2025group8/issues/836) – Wrote Section 4.2 Status of Requirements for the project report.

- **Pull Requests Contributed/Reviewed:**
  - [**PR #701**](https://github.com/bounswe/bounswe2025group8/pull/701), [**#805**](https://github.com/bounswe/bounswe2025group8/pull/805) – Made mobile/development up to date with the latest changes from main.
  - [**PR #702: Commenting Feature**](https://github.com/bounswe/bounswe2025group8/pull/702) – Implemented the commenting feature (Added new comments, edit/delete own comments, view comments in chronological order, click profile photo to navigate to user profile, and display user ratings).
  - [**PR #814: Improve Unit Tests**](https://github.com/bounswe/bounswe2025group8/pull/814) – Helped to plan tests on mobile, and to improve them.
  - [**PR #821: Badge Feature**](https://github.com/bounswe/bounswe2025group8/pull/821) – Implemented the whole badge system (Added 5 badge-related API functions, 3 new components, and a badges section to the profile page with a "View All" button).

- **Additional Information:**
  - Contributed to the demo process by ensuring mobile user flows were stable.
  - Regularly attended Thursday evening team meetings

### Alperen Garip (Mobile Team)

- **Responsibilities**
  - Developer in the **Mobile Team**
  - Contributed to milestone discussions, testing/QA planning, and integration support (reviews/merges)

- **Main Contributions**
  - **Testing & quality**
    - Created and improved **unit tests** on mobile.
    - Added new e2e tests and fixed **flaky E2E tests**.
  - **Core mobile bug fixes & integration**
    - Fixed **authentication logic** to ensure reliable login/register flows.
    - Fixed **request details** issues and handled **deployed backend/IP configuration** for correct environment integration.
    - Implemented a privacy-sensitive fix: prevented **phone number display** when the user is not assigned.
  - **Project reporting & planning support**
    - Contributed to **Acceptance Test Planning** (LAB8) and supported milestone/report deliverables.

- **Code-related Significant Issues (Majors)**
  - [#778](https://github.com/bounswe/bounswe2025group8/issues/778) – [MOBILE] Implement Badge
  - [#730](https://github.com/bounswe/bounswe2025group8/issues/730) – [MOBILE] Add Turkish Language Support
  - [#727](https://github.com/bounswe/bounswe2025group8/issues/727) – [MOBILE] Implement User Following Feature
  - [#689](https://github.com/bounswe/bounswe2025group8/issues/689) – [MOBILE] Add Commenting Feature to Requests
  - [#601](https://github.com/bounswe/bounswe2025group8/issues/601) – [MOBILE] Accessibility features for blind users

- **Non-code-related Significant Issues (Majors)**
  - [#714](https://github.com/bounswe/bounswe2025group8/issues/714) – Prepare Acceptance Test Planning part of LAB8 Report
  - [#502](https://github.com/bounswe/bounswe2025group8/issues/502) – Meeting-7 Agenda (note-taker)
  - [#598](https://github.com/bounswe/bounswe2025group8/issues/598) – Milestone 2 Demo Preparation report
  - [#674](https://github.com/bounswe/bounswe2025group8/issues/674) – Prepare Milestone Review
  - [#691](https://github.com/bounswe/bounswe2025group8/issues/691) – Propose Two Creative Badge Ideas for the App
  - [#836](https://github.com/bounswe/bounswe2025group8/issues/836) – Customer Milestone 3 report contributions

- **Pull Requests Created (Majors)**
  - [#422](https://github.com/bounswe/bounswe2025group8/pull/422) – Fixed authentication logic
  - [#421](https://github.com/bounswe/bounswe2025group8/pull/421) – Fixed errors in request details, configured deployed IP
  - [#418](https://github.com/bounswe/bounswe2025group8/pull/418) – Fixed phone number being displayed when user is not assigned
  - [#814](https://github.com/bounswe/bounswe2025group8/pull/814) – Unit tests improved (mobile)
  - [#837](https://github.com/bounswe/bounswe2025group8/pull/837) – Fix flaky E2E tests (volunteer/login/registration flows)

- **PR Reviews / Merges (Majors)**
  - Reviewed and merged: [#719](https://github.com/bounswe/bounswe2025group8/pull/719), [#765](https://github.com/bounswe/bounswe2025group8/pull/765)
  - Reviewed: [#744](https://github.com/bounswe/bounswe2025group8/pull/744)
  - Merged/Reviewed/Closed: [#702](https://github.com/bounswe/bounswe2025group8/pull/702)

- **Conflicts & Resolutions**
  - Resolved minor merge conflicts during mobile branch integration; no major integration blockers occurred.


- **Additional Information**
  - Participated in planning discussions to translate milestone/customer feedback into actionable mobile priorities.
  - Contributed to overall demo readiness by ensuring mobile user flows were stable and testable.
  - Supported collaboration and integration by actively reviewing/merging PRs and tracking cross-team dependencies when needed.

### Musa Kaan Güney (Frontend Team)
- **Responsibilities:**  
  - **Frontend Development:** Led the implementation and refinement of user-facing features to ensure a seamless user experience.
  - **API Integration & Collaboration:** Integrated frontend components with backend APIs and coordinated with the backend team to define required endpoints.
  - **Quality Assurance:** Wrote and maintained end-to-end (E2E) Selenium test suites, fixed frontend bugs, and improved web accessibility.
  - **Code Quality & Review:** Reviewed frontend Pull Requests (PRs) and maintained technical documentation, including weekly reports.
  - **Backend Support:** Assisted in developing and debugging backend endpoints when required to support frontend features.  

- **Main Contributions:**  
  - **Feature Implementation:**
    - **Comment System:** Developed and deployed the comment section for requests.
    - **User Networking:** Implemented the "User Following" feature, enabling social interaction within the platform.
  - **Internationalization:** Successfully implemented Language Support infrastructure in the frontend.
  - **Code Refactoring:** Refactored core frontend components and pages to improve code maintainability and performance.
  - **Documentation:** Delivered updated milestone documentation and detailed weekly reports.
  - **Community Engagement:** Designed and proposed a creative "Badge System" concept to enhance user engagement.

- **Code-related Significant Issues:**  
  - [#688](https://github.com/bounswe/bounswe2025group8/issues/688)  – Add Commenting Feature to Requests
  - [#726](https://github.com/bounswe/bounswe2025group8/issues/726)  – Implement User Following Feature 
  - [#729](https://github.com/bounswe/bounswe2025group8/issues/729)  – Add Turkish Language Support

- **Non-code-related Significant Issues:**  
  - [#691](https://github.com/bounswe/bounswe2025group8/issues/691) – Propose Two Creative Badge Ideas for the App
  - [#717](https://github.com/bounswe/bounswe2025group8/issues/717) – "Revisit Requirements part" of LAB8 Report
  - [#761](https://github.com/bounswe/bounswe2025group8/issues/761) - Prepare Demo plan for "Lab 9: Milestone 3 Demo Preparation"


- **Pull Requests Created/Contributed:**
  - [#697](https://github.com/bounswe/bounswe2025group8/pull/697) – View the profile of the volunteer in select volunteer page feature
  - [#699](https://github.com/bounswe/bounswe2025group8/pull/699) – Feature that allows users to add comments under request pages.
  - [#742](https://github.com/bounswe/bounswe2025group8/pull/742) – Refactor feature that allows users to add comments under request pages.
  - [#762](https://github.com/bounswe/bounswe2025group8/pull/762) – User following endpoinst into frontend/development
  - [#764](https://github.com/bounswe/bounswe2025group8/pull/764) – [FRONTEND] Implement User following feature
  - [#767](https://github.com/bounswe/bounswe2025group8/pull/767) – [FRONTEND] Add Turkish Language Support
  - [#840](https://github.com/bounswe/bounswe2025group8/pull/840) – Added html and xml reports for unit-tests and E2E tests

  
- **Merged/Reviewed:**
  - [#654](https://github.com/bounswe/bounswe2025group8/pull/654) – fix: light mode wrong coloring for icons and some badge components
  - [#740](https://github.com/bounswe/bounswe2025group8/pull/740) – Ali sonmez/frontend/user search
  - [#741](https://github.com/bounswe/bounswe2025group8/pull/741) – fix: Frontend shows ISO codes instead of full location names
  - [#838](https://github.com/bounswe/bounswe2025group8/pull/838) – Ahmet eren/frontend/unit test



- **Conflicts & Resolutions:**  
  Resolved minor merge conflicts during integration to the `frontend/development` branch; no major conflicts occurred.

- **Additional Information:**  
  - Actively participated in team meetings and milestone planning.  
  - Thought thoroughly on what to do better than the previous milestone.

### Salih Erdem Koçak (Backend Team)

- **Responsibilities:**  
  - Contributed to project planning and milestone discussions
  - Developer in the **Backend/Mobile team**
  - Participated in demo preparation

- **Main Contributions:**  
  - Reviewed significant backend and mobile pull requests
  - Detected several bugs in mobile realted to translation
  - Contributed to **current compliance status** for Lab 8
  - Proposed **creative badge ideas** to enhance community engagement

- **Non-code-related Significant Issues:**  
  - [#673](https://github.com/bounswe/bounswe2025group8/issues/673) – Customer Feedback Notes
  - [#756](https://github.com/bounswe/bounswe2025group8/issues/756) – Propose Two Creative Badge Ideas for the App
  - [#716](https://github.com/bounswe/bounswe2025group8/issues/716) – Prepare Current Compliance Status part of LAB8 Report

  
- **Merged/Reviewed:**
  - [#771](https://github.com/bounswe/bounswe2025group8/pull/771) – Added new endpoint to retrieve tasks from followed users.
  - [#772](https://github.com/bounswe/bounswe2025group8/pull/772) – badge implementation of backend side
  - [#830](https://github.com/bounswe/bounswe2025group8/pull/830) – Implemented polling based notification fetching and pop-up notifications
  - [#813](https://github.com/bounswe/bounswe2025group8/pull/813) – Add community-guideline

  

- **Conflicts & Resolutions:**  
  Resolved several minor merge conflicts during integration to the `mobile/development` and `backend/development` branch; no major conflicts occurred.

- **Additional Information:**  
  - Maintained consistent code review practices, ensuring code quality and branch management across the mobile and backend team
  - Took part in the final demo scenarios as the admin user showcasing the admin's capabilities.

### Abdullah Rüzgar (Mobile Team)

- **Responsibilities:**
  - Developer in the **Mobile Team**.
  - Responsible for feature implementation, bug fixes, and backend integration for the mobile application.
  - Active contribution to project planning and milestone discussions, also acted as note-taker for Lab 9/Week 12.

- **Main Contributions:**
  - Implemented core mobile features including **Pop-up notifications**, **Follow user feature** and **Follower requests**.
  - Conducted critical bug fixes for **Translation issues**, **Task photo loading/optimization**, **Authentication/Log-out bug**, **Ratings**
  - Contributed to localization effort to implement **Turkish as a System Language** for mobile.
  - Managed technical debt by consistently updating the `mobile/development` branch with backend changes.
  - Contributed to documentation and planning through **User Experience Assessment** and **Demo planning** for Milestone 3.
  - Actively participated in meetings and contributed by sharing ideas and insights

- **Code-related Significant Issues:**
  - [#778](https://github.com/bounswe/bounswe2025group8/issues/778) – [MOBILE] Implement Badge feature
  - [#730](https://github.com/bounswe/bounswe2025group8/issues/730) – [MOBILE] Add Turkish Language Support
  - [#727](https://github.com/bounswe/bounswe2025group8/issues/727) – [MOBILE] Implement User Following Feature

- **Non-code-related Significant Issues:**
  - [#836](https://github.com/bounswe/bounswe2025group8/issues/836) – User Interface / User Experience for Final Milestone Report
  - [#761](https://github.com/bounswe/bounswe2025group8/issues/761) – Prepare Milestone 3 Demo Plan
  - [#715](https://github.com/bounswe/bounswe2025group8/issues/715) – User Experience Assessment for: Review & Acceptance Planning

- **Pull Requests Created/Contributed:**
  - [#765](https://github.com/bounswe/bounswe2025group8/pull/765) – [MOBILE] Fix: Search results not clickable (Author)
  - [#766](https://github.com/bounswe/bounswe2025group8/pull/766) – Update "mobile/development"s backend (Author)
  - [#781](https://github.com/bounswe/bounswe2025group8/pull/781) – Update "mobile/development"s backend  (Author)
  - [#793](https://github.com/bounswe/bounswe2025group8/pull/793) – [MOBILE] Follow, Requests from followed users (Author)
  - [#794](https://github.com/bounswe/bounswe2025group8/pull/794) – [MOBILE] fix: translation (Author)
  - [#795](https://github.com/bounswe/bounswe2025group8/pull/795) – [MOBILE] Optimize task photo loading & fix missing images (Author)
  - [#744](https://github.com/bounswe/bounswe2025group8/pull/744) – [MOBILE] feat(i18n): Implement Turkish as System Language (Code contribution, Review & Merge)
  - [#800](https://github.com/bounswe/bounswe2025group8/pull/800) - [MOBILE] fix address and logout bug  (Author)
  - [#813](https://github.com/bounswe/bounswe2025group8/pull/813) - [MOBILE] Add community-guideline (Author)
  - [#833](https://github.com/bounswe/bounswe2025group8/pull/833) - [MOBILE] fixed rating in profile page (Author)
  - [#830](https://github.com/bounswe/bounswe2025group8/pull/830) - [MOBILE] Implemented polling based notification fetching and pop-up notifications (Author)
  - [#828](https://github.com/bounswe/bounswe2025group8/pull/828) - [MOBILE] Fetch all users with pagination, fixed translation issues (Author)
  - [#822](https://github.com/bounswe/bounswe2025group8/pull/822) – [MOBILE] feat(mobile): fetch all tasks with pagination (Code contribution & review)


- **Pull Requests Merged/Reviewed:**
  - [#744](https://github.com/bounswe/bounswe2025group8/pull/744) – [MOBILE] feat(i18n): Implement Turkish as System Language (Code contribution, Review & Merge)
  - [#822](https://github.com/bounswe/bounswe2025group8/pull/822) – [MOBILE] feat(mobile): fetch all tasks with pagination (Code contribution & review)
  - [#821](https://github.com/bounswe/bounswe2025group8/pull/821) - [MOBILE] Badge Feature (Review)

- **Conflicts & Resolutions:**
  - Regularly synchronized the mobile development branch with the backend to resolve integration conflicts. No major conflicts occur during PR merges.

- **Additional Information:**
  - Took responsibility for mobile stability by regularly tracking backend updates, providing feedback to the backend team, and resolving integration issues.
  - Actively collaborated with backend and frontend teams to ensure consistent API usage across platforms.
  - Suggested new badge ideas to make our community more user attractive.
  - Maintained consistent code review practices, ensuring code quality across the mobile team 

### Ali Sonmez (Frontend Team)

- **Responsibilities:**  
   - Project planner
   - Communicator
   - Developer in the Frontend Team

- **Main Contributions:**  
   - Planning what to implement when
   - Organizing meetings
   - Reviewed frontend pull requests
   - Implemented Frontend features such as **Admin Page**, **Report**, **User Profiles**, etc.
   - Fixed critical bugs
   - Implemented E2E Tests using Selenium

- **Code-related Significant Issues:**
  - [#516](https://github.com/bounswe/bounswe2025group8/issues/516) – Start of the Admin feature. This issue contains only banning. However, Admin's privileges are extended to sending a warning as well.
  - [#692](https://github.com/bounswe/bounswe2025group8/issues/692) – Users can search a user via the searchbar.
  - [#777](https://github.com/bounswe/bounswe2025group8/issues/777) – Users obtain badges depending on their activities.

- **Non-code-related Significant Issues:**  
  - [#675](https://github.com/bounswe/bounswe2025group8/issues/675) – Prepare Milestone 2 Individual Contribution
  - [#693](https://github.com/bounswe/bounswe2025group8/issues/693) – Combine milestone review content into unified report
  - [#761](https://github.com/bounswe/bounswe2025group8/issues/761) – Prepare Demo plan for "Lab 9: Milestone 3 Demo Preparation"

- **Pull Requests Created/Contributed:**
  - [#731](https://github.com/bounswe/bounswe2025group8/pull/731) – `backend/development` merge into `frontend/development`
  - [#732](https://github.com/bounswe/bounswe2025group8/pull/732) – Implement handling for banned users across various components
  - [#810](https://github.com/bounswe/bounswe2025group8/pull/810) – Show the requests of the followed users at the Home page
  - [#812](https://github.com/bounswe/bounswe2025group8/pull/812) – Fix the bug related to navigate back button that is in some places such as request cards
  - [#815](https://github.com/bounswe/bounswe2025group8/pull/815) – Fix the bug related to data sync in profile photos
  - [#823](https://github.com/bounswe/bounswe2025group8/pull/823) – Admins can send warnings
  - [#825](https://github.com/bounswe/bounswe2025group8/pull/825) – Badges trigger notifications

- **Merged/Reviewed:**
  - [#724](https://github.com/bounswe/bounswe2025group8/pull/724) – Display banned users as *deleted and show their requests
  - [#736](https://github.com/bounswe/bounswe2025group8/pull/736) – User Search Functionality Backend Implementation
  - [#820](https://github.com/bounswe/bounswe2025group8/pull/820) – Admin can send users warnings
  - [#826](https://github.com/bounswe/bounswe2025group8/pull/826) – Carry latest changes to main from frontend

- **Conflicts & Resolutions:**  
  Resolved minor merge conflicts during integration to the `frontend/development` branch; no major conflicts occurred.

- **Additional Information:**  
   - Thought thoroughly on what to do better than the previous milestone.
   - Thought about the meeting agendas.
   - Thought about planning and how to optimize/improve our work.

### Hayrettin Eren Yildiz (Mobile Team)

- **Responsibilities:**  
  - Contributed to project planning and milestone discussions
  - Developer in the **Mobile Team**

- **Main Contributions:**  
  - Actively participated in meetings by contributing ideas and insights
  - Implemented **Turkish system-language support** on mobile
  - Implemented **report-to-admin** functionality on mobile
  - Fixed a **pagination issue** in the posts feed (backend endpoint was returning only the first page, preventing users from viewing all posts; updated the integration to correctly retrieve subsequent pages so the full feed is accessible)

- **Code-related Significant Issues:**
  - [#730](https://github.com/bounswe/bounswe2025group8/issues/730) – [MOBILE] Add Turkish Language Support
  - [#720](https://github.com/bounswe/bounswe2025group8/issues/720) – [MOBILE] Report To Admin Feature
  - [#778](https://github.com/bounswe/bounswe2025group8/issues/778) – [MOBILE] Implement Badge

- **Non-code-related Significant Issues:**  
  - [#715](https://github.com/bounswe/bounswe2025group8/issues/715) – User Experience Assessment for Lab8: Review & Acceptance Planning
  - [#761](https://github.com/bounswe/bounswe2025group8/issues/761) – Contribute to prepare Demo plan for "Lab 9: Milestone 3 Demo Preparation"
  - [#836](https://github.com/bounswe/bounswe2025group8/issues/836) – Write Section 4.5 Utilized Standards for the project report

- **Pull Requests Created/ Contributed** 
  - [#744](https://github.com/bounswe/bounswe2025group8/pull/744) – feat(i18n): Implement Turkish as System Language (mobile)
  - [#719](https://github.com/bounswe/bounswe2025group8/pull/719) – feat(admin): Implement report-to-admin feature in mobile
  - [#822](https://github.com/bounswe/bounswe2025group8/pull/822) – feat(mobile): fetch all tasks with pagination
  - [#814](https://github.com/bounswe/bounswe2025group8/pull/814) – Unit tests improved (mobile)
  - [#802](https://github.com/bounswe/bounswe2025group8/pull/802) – Improve E2E tests: layout fixes, keyboard handling, and network config
  - [#821](https://github.com/bounswe/bounswe2025group8/pull/821) – Badge feature enhancement (mobile)

- **Merged/Reviewed:** 
  - [#837](https://github.com/bounswe/bounswe2025group8/pull/837) – Fix flaky E2E tests: volunteer, login, and registration flows
  - [#833](https://github.com/bounswe/bounswe2025group8/pull/833) – Fixed rating in profile page (mobile)
  - [#830](https://github.com/bounswe/bounswe2025group8/pull/830) – Implemented polling-based notification fetching and pop-up notifications (mobile)
  - [#828](https://github.com/bounswe/bounswe2025group8/pull/828) – Fetched all users and fixed translation issues (mobile)
  - [#813](https://github.com/bounswe/bounswe2025group8/pull/813) – Add community-guideline (mobile)
  - [#805](https://github.com/bounswe/bounswe2025group8/pull/805) – Update `mobile/development` with main (mobile)
  - [#800](https://github.com/bounswe/bounswe2025group8/pull/800) – Fix address and logout bug (mobile)
  - [#795](https://github.com/bounswe/bounswe2025group8/pull/795) – Optimize task photo loading & fix missing images (mobile)
  - [#794](https://github.com/bounswe/bounswe2025group8/pull/794) – Fix translation issues (mobile)
  - [#793](https://github.com/bounswe/bounswe2025group8/pull/793) – Follow feature & requests from followed users (mobile)
  - [#781](https://github.com/bounswe/bounswe2025group8/pull/781) – Update `mobile/development` backend
  - [#765](https://github.com/bounswe/bounswe2025group8/pull/765) – Fix: search results not clickable (mobile)
  - [#702](https://github.com/bounswe/bounswe2025group8/pull/702) – Commenting feature to requests enhancement (mobile)


- **Conflicts & Resolutions:** Resolved minor merge conflicts during integration to the `mobile/development` branch; no major conflicts occurred.

- **Additional Information:**  
  - Took part in the **final demo scenarios** for the mobile application as **Emre YILDIZ**, similarly to my participation in the **MVP demo**, contributing to the presentation.
  - Helped decide the implementation plan based on **customer feedback collected after Milestone 2**, translating feedback into concrete development priorities.
  - Prepared the **User Experience Assessment** and proposed feature ideas and test scenarios during planning discussions.
  - Populated the database with meaningful sample content (requests, profiles, comments, and reviews) so the application was non-empty and user flows looked coherent and realistic during Demo.
  - Suggested new badge ideas to make our community more user attractive. 

### Eray Yüklü (Backend Team)
- **Responsibilities:**  
  - **Backend Development & API Design:** Led the implementation of critical backend features including user management, search functionality, following system, and badge mechanics. Designed and documented API endpoints to ensure seamless frontend-backend integration.
  - **System Architecture & Data Management:** Developed comprehensive mock data generation systems and managed database schema updates for new features.
  - **Deployment & DevOps:** Responsible for deployment infrastructure, managing GCP and Azure environments, configuring reverse proxy (Caddy), and resolving production environment issues.
  - **Security & Privacy:** Implemented privacy controls to mask sensitive user data and ensured proper access control across API endpoints.
  - **Quality Assurance:** Contributed to backend testing infrastructure and reviewed backend PRs to maintain code quality.
  - **Documentation & Planning:** Prepared API documentation, acceptance test plans, and demo strategies. Served as meeting note-taker to maintain team alignment.
  - **Cross-functional Support:** Collaborated with frontend and mobile teams to define requirements and troubleshoot integration issues.

- **Main Contributions:**  
  - **Feature Implementation:**
    - **Admin System:** Created admin user functionality with authentication and implemented admin warning system for user moderation.
    - **User Following System:** Developed complete backend infrastructure for user following, including follow/unfollow endpoints and followed users' task retrieval.
    - **Search Functionality:** Implemented user search backend to enable discovery features.
    - **Badge System:** Designed and implemented the full badge achievement system with automated notifications for user engagement.
    - **Comment Notifications:** Activated real-time notifications for comment interactions.
    - **Privacy Controls:** Masked sensitive user data (address & phone) in public API responses and handled banned user display logic.
  - **Infrastructure & Operations:**
    - **Mock Data Generation:** Built comprehensive script to generate realistic test data for demo environments.
    - **Deployment Management:** Managed multiple deployment cycles, resolved domain-specific image fetching issues, and successfully migrated infrastructure from GCP to Azure.
    - **Environment Configuration:** Fixed Caddyfile routing issues for proper media file handling.
  - **Documentation & Testing:**
    - **API Documentation:** Prepared detailed documentation for admin, user following, and badge features.
    - **Testing:** Added missing backend tests to improve coverage and reliability.
    - **Planning:** Contributed to Lab 8 acceptance test planning and Lab 9 demo data strategy.

- **Code-related Significant Issues:**  
  - [#735](https://github.com/bounswe/bounswe2025group8/issues/735) – Implement User Following System Backend
  - [#776](https://github.com/bounswe/bounswe2025group8/issues/776) – Implement Badge System Backend
  - [#819](https://github.com/bounswe/bounswe2025group8/issues/819) – Implement Admin Warnings System

- **Non-code-related Significant Issues:**  
  - [#647](https://github.com/bounswe/bounswe2025group8/issues/647) – Prepare Admin User API Documentation
  - [#763](https://github.com/bounswe/bounswe2025group8/issues/763) – Demo-data Strategy for Milestone 3 Demo Preparation
  - [#842](https://github.com/bounswe/bounswe2025group8/issues/842) – Migrate Deployment Infrastructure from GCP to Azure


- **Pull Requests Created/Contributed:**
  - [#645](https://github.com/bounswe/bounswe2025group8/pull/645) – Create admin user with authentication
  - [#670](https://github.com/bounswe/bounswe2025group8/pull/670) – Add missing backend tests
  - [#671](https://github.com/bounswe/bounswe2025group8/pull/671) – Fix Caddyfile media routing configuration
  - [#724](https://github.com/bounswe/bounswe2025group8/pull/724) – Display banned users as deleted with their requests
  - [#733](https://github.com/bounswe/bounswe2025group8/pull/733) – Mask sensitive user data in Task API responses
  - [#736](https://github.com/bounswe/bounswe2025group8/pull/736) – User search functionality backend implementation
  - [#738](https://github.com/bounswe/bounswe2025group8/pull/738) – User following backend implementation
  - [#759](https://github.com/bounswe/bounswe2025group8/pull/759) – Add comprehensive mock data generation system
  - [#771](https://github.com/bounswe/bounswe2025group8/pull/771) – Add endpoint to retrieve tasks from followed users
  - [#772](https://github.com/bounswe/bounswe2025group8/pull/772) – Badge system backend implementation
  - [#786](https://github.com/bounswe/bounswe2025group8/pull/786) – Add badge achievement notifications
  - [#818](https://github.com/bounswe/bounswe2025group8/pull/818) – Activate notifications for comments
  - [#820](https://github.com/bounswe/bounswe2025group8/pull/820) – Implement admin warnings backend
  - [#841](https://github.com/bounswe/bounswe2025group8/pull/841) – OpenAPI/Swagger API documentation

  
- **Merged/Reviewed:**
  - [#670](https://github.com/bounswe/bounswe2025group8/pull/670) – Backend tests addition
  - [#742](https://github.com/bounswe/bounswe2025group8/pull/742) – Refactor commenting feature
  - [#762](https://github.com/bounswe/bounswe2025group8/pull/762) – User following endpoints integration



- **Conflicts & Resolutions:**  
  Resolved minor merge conflicts during integration to the `backend/development` branch. Deployment-related conflicts were addressed through proper environment configuration and routing fixes. No major conflicts occurred due to proactive communication with team members.

- **Additional Information:**  
  - **Meeting Participation:** Actively attended all weekly meetings throughout Milestone 3 period (Issues [#676](https://github.com/bounswe/bounswe2025group8/issues/676), [#722](https://github.com/bounswe/bounswe2025group8/issues/722), [#768](https://github.com/bounswe/bounswe2025group8/issues/768)).
  - **Meeting Documentation:** Served as note-taker for [Meeting Notes - 11](https://github.com/bounswe/bounswe2025group8/wiki/451-Meeting-Notes-11), ensuring comprehensive documentation of decisions and action items.
  - **Deployment Leadership:** Took ownership of critical deployment tasks before Milestone 3 demo ([#835](https://github.com/bounswe/bounswe2025group8/issues/835)) and post-milestone infrastructure migration ([#842](https://github.com/bounswe/bounswe2025group8/issues/842)).
  - **Cross-Team Collaboration:** Worked closely with frontend team on API integration, created issues for coordinated feature development ([#725](https://github.com/bounswe/bounswe2025group8/issues/725), [#726](https://github.com/bounswe/bounswe2025group8/issues/726), [#728](https://github.com/bounswe/bounswe2025group8/issues/728), [#729](https://github.com/bounswe/bounswe2025group8/issues/729), [#730](https://github.com/bounswe/bounswe2025group8/issues/730)).
  - **Weekly Reporting:** Consistently maintained personal weekly reports ([#705](https://github.com/bounswe/bounswe2025group8/issues/705), [#746](https://github.com/bounswe/bounswe2025group8/issues/746), [#787](https://github.com/bounswe/bounswe2025group8/issues/787)) to track progress and blockers.
  - **Proactive Problem-Solving:** Identified and resolved critical production bugs independently, including image fetching issues ([#672](https://github.com/bounswe/bounswe2025group8/issues/672)) and privacy concerns ([#703](https://github.com/bounswe/bounswe2025group8/issues/703)).

## 6. Final Software Release & Setup
- **Release Tag:** `customer-milestone-3_cmpe451-fall2025`
- **Live Deployment:** https://neighborhelp.webhop.me/
- **README Instructions:** [README.md](https://github.com/bounswe/bounswe2025group8/blob/main/README.md)
- **Docker Setup:** [docker-compose.yml](https://github.com/bounswe/bounswe2025group8/blob/main/app/backend/docker-compose.yml)
- **Mobile APK:** You can see in the [assets](https://github.com/bounswe/bounswe2025group8/releases/tag/customer-milestone-3_cmpe451-fall2025)
