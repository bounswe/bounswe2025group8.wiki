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

## Additional Links to Design

- [Revised Software Requirements Specification](https://github.com/bounswe/bounswe2025group8/wiki/Requirements)
- [Revised Software Design](https://github.com/bounswe/bounswe2025group8/wiki#-diagrams)
- [Communication Plan](https://github.com/bounswe/bounswe2025group8/wiki/Communication-Plan)
- [Git Development Policies](https://github.com/bounswe/bounswe2025group8/wiki#-git-standards)
- [Project Plan](https://github.com/orgs/bounswe/projects/117/views/4)
- [Weekly Reports](https://github.com/bounswe/bounswe2025group8/wiki#-team) _(You can click to Efforts and Contributions)_
- [Meeting Notes](https://github.com/bounswe/bounswe2025group8/wiki#-meeting-notes)
