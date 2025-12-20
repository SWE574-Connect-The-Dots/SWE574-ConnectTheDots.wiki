# Individual Contributions

## Student Information

**Name:** Gamze Güneri

**Student ID:** 2023719159

**Project:** Connect The Dots

**Semester:** Fall 2025

## Executive Summary

This report documents my individual contributions to the Connect The Dots project, focusing primarily on community management infrastructure, back-office system design, AI-assisted features, advanced discovery mechanisms and overall product quality. Throughout the project, I contributed as a product owner, frontend and backend developer, system designer and active reviewer.

My most significant contribution was the conception, design and implementation of the Backoffice (Admin Dashboard), which enables moderation, analytics, reporting and governance for CTD communities. In addition, I proposed and co-developed the AI-powered Space Summary feature, contributed to advanced search and graph interaction improvements and actively participated in code review and quality assurance across the project lifecycle.

Rather than working in isolation within a single module, my contributions supported the project flow by shaping product direction, implementing critical features, validating system behavior and preparing the platform for final delivery.

---

## Demo

### Back-Office Administration Module

Description:
The back-office is a dedicated administration area designed to support platform moderation and management. It allows administrators and moderators to view platform analytics, manage users, review reports and handle archived content in a structured way. I designed and implemented this module from scratch, including its overall structure, navigation flow and individual pages. Throughout the process, I took on the roles of product owner, designer and developer, shaping both how the system works and how it feels to use.

Back Office Overview
<img width="1680" height="1004" alt="Screenshot 2025-12-20 at 23 35 51" src="https://github.com/user-attachments/assets/8aa7e294-6ade-47ab-91ac-ca71678bd670" />


Related Code:

BackOffice.jsx
Analytics.jsx
Overview.jsx
Users.jsx

Related Issues:

#48, #99, #200

### AI-Powered Space Summary

Description:
The AI-powered summarization feature helps users quickly understand complex spaces by generating a structured summary based on nodes, connections, discussions and user contributions. I worked on both the backend and frontend aspects of this feature, including API integration, loading and error states and UI presentation. The implementation also respects system rules, such as disabling summarization for archived spaces and includes unit tests to ensure reliability.


AI Summary Output
<img width="1680" height="1009" alt="Screenshot 2025-12-20 at 23 36 26" src="https://github.com/user-attachments/assets/ba9abe0f-c367-4b38-8647-1a2b440c49c6" />



Related Code:
Frontend: SpaceDetails.jsx (AI Summary UI)
Backend: views.py (AI endpoint)

Related Issues:
#189, #220, #222
---
## Challenges

### Challenge 1: Building the Archive Feature End-to-End

Implementing the archive feature was challenging because it required both backend and frontend work, along with careful permission handling. The system needed to support different content types such as spaces, nodes and discussions, while also respecting the differences between moderator and admin roles.

At first, some permission logic was inconsistent and could have caused unauthorized actions. I fixed this by clearly separating moderator and admin permissions and making sure API responses followed a consistent structure so frontend could integrate smoothly. I also added tests to cover edge cases.

This experience taught me how important it is to think about permissions early on and how valuable code reviews are for catching issues that are easy to miss when working alone.



### Challenge 2: Creating the Back-Office Without Clear Initial Requirements

The back-office module was not part of the original plan, so I had to define its purpose and structure from scratch. I needed to think ahead about moderation, analytics and user management while keeping the system simple and adaptable.

I started with a minimal structure focused on core needs and used a tab-based layout so new features could be added easily later. Using mock data early on helped me move forward without waiting for backend APIs and allowed the team to give feedback quickly.

From this process, I learned that starting from zero requires iteration, patience and clear ownership. Building something step by step and improving it with feedback is often more effective than trying to design everything perfectly from the beginning.

---
## Major Personal Efforts

#### Major Personal Effort 1: Back-Office Administration Module

**Related Requirement:**  
Administrative dashboard and content management

**Description:**  
One of my most significant contributions to the project was the design and development of the Back-Office Administration Module, which I built from scratch. I introduced the idea of having a dedicated back-office early in the project, recognizing that a large, collaborative community platform would require strong moderation, analytics and management capabilities to scale sustainably.

I designed the overall workflows, page hierarchy and user interactions for the admin dashboard and implemented the frontend components that allow administrators to monitor platform activity through analytics dashboards, manage users, review reports and control archived content. The back-office includes tab-based navigation, responsive layouts and mock data support to enable testing and iteration during early development stages.

Throughout this effort, I acted as the product owner, designer and developer, translating abstract needs into concrete features and ensuring the back-office remained aligned with both technical constraints and product vision.

**Related Issues:**  
- #48 – Back-office frontend initialization  
- #99 – Admin dashboard analytics page  
- #200 – User management list  

**Relevant URLs:**  
- BackOffice.jsx  
- Analytics.jsx  
- Users.jsx  
- Overview.jsx  
- Header.jsx (Admin navigation)

**Challenges:**  
Since the back-office did not exist at the beginning of the project, defining its scope and responsibilities required several iterations. Ensuring usability while supporting complex moderation workflows was a continuous design challenge.

**Outcome:**  
A fully functional administration system that enables effective community management and plays a central role in maintaining platform quality, safety and scalability.

---

#### Major Personal Effort 2: Archive Functionality with Backend Integration

**Related Requirement:**  
Content lifecycle management and moderation

**Description:**  
I implemented the **archive functionality** as a full-stack feature, enabling moderators and administrators to archive and restore spaces, nodes and discussions. This design allows content to be temporarily removed from active participation while preserving historical data and relationships.

On the backend, I contributed to database models, API endpoints, serializers and permission logic. On the frontend, I designed and implemented the archive management interface within the back-office, including filtering, search and restore actions. Role-based access control ensures that only authorized users can manage archived content.

**Related Issues:**  
- #127 – Archive module with backend & frontend implementation  

**Relevant URLs:**  
- Backend: `models.py`, `views.py`, `permissions.py`, `serializers.py`  
- Frontend: `Archive.jsx`

**Challenges:**  
Synchronizing backend permissions with frontend behavior required careful handling of edge cases to ensure archived items behaved consistently across the application.

**Outcome:**  
A robust archive system that strengthens moderation workflows and preserves long-term data integrity.

---

#### Major Personal Effort 3: Content Reporting System

**Related Requirement:**  
Community safety and content moderation

**Description:**  
I designed and implemented the **content reporting system**, enabling users to report inappropriate spaces, nodes, discussions, or users. The system includes a reusable reporting modal where users can select predefined reasons and optionally provide additional context.

On the administrative side, I developed interfaces that allow moderators to review incoming reports, evaluate user history and take appropriate actions through the back-office. The reporting system also supports multilingual usage through integration with the platform’s localization infrastructure.

**Related Issues:**  
- #115 – Report feature UI for users, spaces, nodes and comments  
- #126 – Display report list in admin dashboard with action buttons  

**Relevant URLs:**  
- `ReportModal.jsx`  
- `Reports.jsx`  
- `SpaceDetails.jsx` 
- `NodeDetailModal.jsx`
- `Profile.jsx`

**Challenges:**  
Balancing ease of reporting for users with the need to provide moderators sufficient context required thoughtful UI and flow design.

**Outcome:**  
A complete reporting and moderation pipeline that improves platform trust and community safety.

---

#### Major Personal Effort 4: Advanced Search Functionality

**Related Requirement:**  
Enhanced discovery and information retrieval

**Description:**  
I developed the **advanced search functionality** within spaces to help users explore large and complex graphs more effectively. The feature supports general text-based search as well as property-based filtering, allowing users to narrow results by node properties, edge properties, tags and Wikidata-related attributes.

I designed the search interface with collapsible panels, clear visual feedback and backend API integration to ensure accurate and responsive results, even in spaces with a high number of nodes.

**Related Issues:**  
- #180 – Advanced search UI and backend integration  

**Relevant URLs:**  
- `SpaceDetails.jsx`

**Challenges:**  
Designing a powerful yet approachable search experience required careful consideration to avoid overwhelming users.

**Outcome:**  
An effective discovery mechanism that improves navigation and understanding within complex knowledge spaces.

---

#### Major Personal Effort 5: AI-Powered Space Summarization

**Related Requirement:**  
Content understanding and onboarding support

**Description:**  
I proposed and co-developed the **AI-powered space summarization feature**, which generates structured summaries based on nodes, edges, discussions and user contributions within a space. This feature is designed to help users quickly grasp the context and key insights of a space, particularly during onboarding.

I contributed to both backend and frontend implementation, including API integration, loading states, error handling and UI presentation. The feature respects system states such as archived spaces and includes unit tests to validate functionality and edge cases.

**Related Issues:**  
- #189 – AI summary implementation  
- #220 – Disable summarize button for archived spaces  
- #222 – Unit tests for archive and report features  

**Relevant URLs:**  
- Backend: AI summarization endpoint
- Frontend: `SpaceDetails.jsx`  
- Tests: `test_archive.py`  

**Challenges:**  
Managing API usage limits while ensuring meaningful output and a smooth user experience required careful architectural decisions.

**Outcome:**  
An AI-assisted feature that significantly improves onboarding, comprehension and overall usability of the platform.

---

#### Major Personal Effort 6: Information Modals and UX Refinement

**Related Requirement:**  
User onboarding and interaction clarity

**Description:**  
I designed and implemented **information modals** across the application to explain how key space actions work, such as creating content, reporting, archiving and interacting with the graph. These modals provide contextual guidance and help new users understand system behavior without disrupting their workflow.

In addition to information modals, I actively contributed to broader UX refinements across the application. This included improving layout consistency, refining interaction feedback and ensuring visual clarity across complex views like graphs and dashboards.

During development, I consistently used **localization (i18n) translations** and **centralized color variables** to dynamically enhance the system. This approach ensured language flexibility, visual consistency, accessibility compliance and easier future maintenance.

**Relevant URLs:**  
- Information modal components  
- Localization files (`i18n`)  
- Theme and color variables

**Challenges:**  
Providing guidance without overwhelming users required careful wording and placement of informational elements.

**Outcome:**  
Improved onboarding experience, clearer user interactions and a more consistent, accessible and maintainable UI across the entire platform.


## Documentation

### WebMockups Page
- **Wiki Page:** [WebMockups](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/wiki/WebMockups)

I created and maintained the WebMockups wiki page where I documented the visual designs and mockups for web. This included:
- **Back Office Initial Designs:** Added screenshots of the admin dashboard, analytics page, user management and reports interface that I designed and implemented
- **Reporting Feature:** Documented the UI designs for reporting spaces, nodes and discussion comments with screenshots showing the modal designs
- **Activity Stream:** Added mockups for the activity stream feature
- **Space Specific Analytics:** Documented the analytics dashboard designs showing metrics and visualizations

This page served as a reference for the team during development and helped maintain design consistency across the back-office features.

---

### Requirements Specification
- **Wiki Page:** [RequirementsSpecification](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/wiki/RequirementsSpecification)

I contributed to the Requirements Specification with some modifications, particularly around the back-office administration features, content moderation workflows and reporting system requirements. Helped refine the functional requirements to ensure they accurately reflected what we needed to build.

---

### Development Workflow Page
- **Wiki Page:** [DevelopmentWorkflow](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/wiki/DevelopmentWorkflow)

I contributed to the development workflow documentation, helping establish and document our team's development practices. This included guidelines for branching strategies, PR processes and how we coordinate between frontend and backend development.


## Code Review

### Code Reviews Provided

#### 1. Review for Mehmet Yusuf Bayam - Report Functionality Backend
- **Pull Request:** [PR #123](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/pull/123) | **Issue:** [#118](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/118)

I reviewed the backend reporting API since I was building the admin dashboard. Suggested adding more metadata to serializers (report_count) for better display, improving permission checks to distinguish user roles, grouping reports by content and better status validation. Yusuf updated the code accordingly and it integrated well with my frontend.

---

#### 2. Review for Mehmet Yusuf Bayam - Language Support Foundation
- **Pull Request:** [PR #117](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/pull/117) | **Issue:** [#87](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/87)

Reviewed the i18n implementation. Suggested organizing translation keys by feature, adding a language switcher in the header, fixing remaining hardcoded strings, using namespaces and adding fallback text. Yusuf restructured the files and added all the improvements.

---

#### 3. Review for Mehmet Yusuf Bayam - Dismiss Report and Delete Discussion
- **Pull Request:** [PR #151](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/pull/151) | **Issues:** [#148](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/148), [#149](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/149)

Reviewed admin moderation features. Suggested confirmation dialogs, reason fields for dismissals, soft deletion with messages, undo functionality and activity logs. Yusuf added confirmations, soft deletion and audit logging. Made the moderation workflow safer.

---

### Code Reviews Received

#### 1. Review from Mehmet Yusuf Bayam - Archive Module Implementation
- **Pull Request:** [PR #158](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/pull/158) | **Issue:** [#127](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/127)

Yusuf reviewed my archive module implementation that I built for spaces, nodes and discussions. He caught several issues with permission logic that needed refinement for moderator access and inconsistent API response formats. I improved permission checks, standardized responses and added better test coverage.

---

#### 2. Review from Team - Information Box for Space View
- **Pull Request:** [PR #195](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/pull/195) | **Issue:** [#192](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/192)

The team reviewed my information modal component that provides contextual help in the space view. Received feedback on improving the modal's localization texts. I updated the component with proper translation labels and improved the styling for better visibility.

---

#### Summary

I actively participated in code reviews throughout the project, providing feedback for backend and frontend features while receiving valuable reviews. The review process helped catch bugs early and improve code quality across the team.


## Pull Requests

| PR # | Issue | Title | Link |
|------|-------|-------|------|
| #19 | - | Initial contribution | [PR #19](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/pull/19) |
| #70 | #48 | Initialize back office frontend | [PR #70](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/pull/70) |
| #94 | #93 | Fix space card clickable & home page lint error | [PR #94](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/pull/94) |
| #98 | #96 | Fix 400 error while creating space with existing tag | [PR #98](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/pull/98) |
| #100 | #99 | Admin dashboard analytics page | [PR #100](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/pull/100) |
| #111 | #108 | Add useClickOutside hook to reuse cancel modal function | [PR #111](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/pull/111) |
| #116 | #115 | Add report feature UI for users, spaces, nodes and comments | [PR #116](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/pull/116) |
| #152 | #126 | Add display report list in admin dashboard and action button | [PR #152](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/pull/152) |
| #158 | #127 | Add archive module with backend & frontend implementation | [PR #158](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/pull/158) |
| #182 | #180 | Advanced search UI and backend integration | [PR #182](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/pull/182) |
| #193 | #191 | Refactor edge details modal with more informative UI | [PR #193](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/pull/193) |
| #195 | #192 | Add information modal to space view | [PR #195](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/pull/195) |
| #197 | #196 | Fix dashboard top contributed spaces width truncated | [PR #197](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/pull/197) |
| #201 | #200 | Add user management list in back-office | [PR #201](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/pull/201) |
| #204 | #203 | Fix space with many tags overflows the card view | [PR #204](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/pull/204) |
| #210 | #189 | Add AI summary implementation | [PR #210](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/pull/210) |
| #215 | #212 | Space graph layout improvements | [PR #215](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/pull/215) |
| #218 | #216 | Add top contributors list to collaborator dropdown | [PR #218](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/pull/218) |
| #221 | #220 | Fix disabling the summarize button when space is archived | [PR #221](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/pull/221) |
| #223 | #222 | Add archive and report pages improvements and unit tests | [PR #223](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/pull/223) |
| #226 | #225 | Add full screen space graph view | [PR #226](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/pull/226) |
| #235 | #233 | Add logo, login/register and overall styling improvements | [PR #235](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/pull/235) |
| #238 | #237 | Fix edge property search dropdown cancel | [PR #238](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/pull/238) |
| #240 | #239 | Add filter and search functionality to backoffice | [PR #240](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/pull/240) |
| #241 | #236 | Add outside click hook to edge detail modal | [PR #241](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/pull/241) |


## Issues Created

| Issue # | Title | Related PR | Link |
|---------|-------|------------|------|
| #48 | Back-office frontend initialization | #70 | [Issue #48](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/48) |
| #93 | Fix space card clickable & home page lint error | #94 | [Issue #93](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/93) |
| #96 | Fix 400 error while creating space with existing tag | #98 | [Issue #96](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/96) |
| #99 | Admin dashboard analytics page | #100 | [Issue #99](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/99) |
| #108 | Add useClickOutside hook to reuse cancel modal function | #111 | [Issue #108](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/108) |
| #115 | Add report feature UI for users, spaces, nodes and comments | #116 | [Issue #115](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/115) |
| #126 | Add display report list in admin dashboard and action button | #152 | [Issue #126](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/126) |
| #127 | Add archive module with backend & frontend implementation | #158 | [Issue #127](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/127) |
| #180 | Advanced search UI and backend integration | #182 | [Issue #180](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/180) |
| #191 | Refactor edge details modal with more informative UI | #193 | [Issue #191](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/191) |
| #192 | Add information modal to space view | #195 | [Issue #192](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/192) |
| #196 | Fix dashboard top contributed spaces width truncated | #197 | [Issue #196](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/196) |
| #200 | Add user management list in back-office | #201 | [Issue #200](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/200) |
| #203 | Fix space with many tags overflows the card view | #204 | [Issue #203](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/203) |
| #212 | Space graph layout improvements | #215 | [Issue #212](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/212) |
| #216 | Add top contributors list to collaborator dropdown | #218 | [Issue #216](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/216) |
| #220 | Fix disabling the summarize button when space is archived | #221 | [Issue #220](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/220) |
| #222 | Add archive and report pages improvements and unit tests | #223 | [Issue #222](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/222) |
| #225 | Add full screen space graph view | #226 | [Issue #225](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/225) |
| #233 | Add logo, login/register and overall styling improvements | #235 | [Issue #233](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/233) |
| #236 | Add outside click hook to edge detail modal | #241 | [Issue #236](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/236) |
| #237 | Fix edge property search dropdown cancel | #238 | [Issue #237](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/237) |
| #239 | Add filter and search functionality to backoffice | #240 | [Issue #239](https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots/issues/239) |



## HONOR CODE
Related to the submission of all the project deliverables for the SWE574 Fall 2025 semester project reported in this report, I Gamze Güneri declare that:
- I am a student in the Software Engineering MS program at Bogazici University and am registered for SWE574 course during the Fall 2025 semester.
- All the material that I am submitting related to my project (including but not limited to the project repository, the final project report and supplementary documents) have been exclusively prepared by myself.
- I have prepared this material individually without the assistance of anyone else with the exception of permitted peer assistance, which I have explicitly disclosed in this report.

**Name:** Gamze Güneri

**Signature** 