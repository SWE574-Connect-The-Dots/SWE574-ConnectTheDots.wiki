## Purpose

The purpose of this document is to present a detailed description of the “Connect The Dots” project. This document will explain the purpose, scope, boundaries, and features of the system. It contains the answers to questions such as what the system will do, how the system should react to external stimuli, and under which constraints the system should operate. This document is intended for both the stakeholders and developers of the system.

## Scope of The Project

The aim of this project is to provide an environment for users to study, research, gain, and share knowledge in a collaborative manner. Users will be able to create, contribute, and have discussions on any topic they are interested in. This project will provide data visualization of related discussion items in a connected manner.

## Glossary
* **Regular User:** A standard user who can create and participate in collaboration spaces.
* **Moderator User:** A more privileged user who can modify, or remove inappropriate content.
* **Admin User:** A privileged user with the ability to manage spaces, discussions, and user-generated content.
* **Space:** A collaborative environment where users can add nodes, create discussions, and interact.
* **Graph Visualization:** A visual representation of nodes and edges within a collaboration space.
* **Discussion:** A threaded conversation within a space where users can post, reply, and vote.
* **Node:** A graphical element in a space representing a concept, idea, or piece of information.
* **Edge:** A connection between two nodes, representing relationships in the graphical visualization.
* **Tag:** Keywords assigned to spaces for categorization and searchability.
* **Search:** A functionality allowing users to find spaces by title/tags and other users by username.
* **Report:** A functionality allowing users to flag inappropriate content for moderators to check.
* **Wikidata:** An external structured knowledge base integrated as a data source for the system.

## <a name="1-Functional-Requirements"></a> 1. Functional Requirements

### <a name="1-1-Registration And Login"></a> 1.1. Registration And Login
* **1.1.1.** Users shall be able to register to the system with an unique e-mail, unique username, password, age and profession information.
* **1.1.2.** Users shall be over 18 years old.
* **1.1.3.** Users shall be able to login using their e-mail and password.

### <a name="1-2-Authorization"></a> 1.2. Authorization
* **1.2.1.** There shall be three types of users in the system; admins, moderators and regular users.
* **1.2.2.** An admin shall be able to do everything a regular user can.
* **1.2.3.** An admin shall be able to delete any irrelevant, inappropriate or incorrect content throughout the app. Also, an admin shall be able to remove users from the system.
* **1.2.4.** A moderator shall be able to archive nodes, spaces, user comments throughout the system.
* **1.2.5.** An admin shall be able to re-include archived content to the system.
* **1.2.6.** An admin shall be able to manage users' role from profile page.
* **1.2.7.** The system shall provide a back-office dashboard for admins and moderators for content management.

### <a name="1-3-Collaboration Spaces"></a> 1.3. Collaboration Spaces
* **1.3.1.** A user shall be able to create spaces by providing title, description and tags.
* **1.3.2.** A user shall be able to join spaces as collaborator.
* **1.3.5.** A user shall be able to reply to discussions in a joined space.
* **1.3.6.** A space shall have a title, graphical visualization and discussion.
* **1.3.7.** A space should have tags to make it easier for users to categorize, search and find spaces in an easier manner.
* **1.3.8.** The system shall store discussions with version history.
* **1.3.9.** Users shall be able to view the recent activity in a space. This activity shall list recently added content, recent discussions, recently joined collaborators by chronological order.
* **1.3.10.** The system shall display number of votes in space content.
* **1.3.11.** The user shall be able to report spaces, nodes and user comments for inappropriate content.

### <a name="1-4-Graph Presentation"></a> 1.4. Graph Presentation
* **1.4.1.** The system shall layout the graphical visualization of a space which shows relation between contents of the space by nodes and edges.
* **1.4.2.** Users shall be able to add new nodes by connecting them to existing nodes in a space.
* **1.4.3.** The system shall show bi-directional connection between two nodes as an edge.
* **1.4.4.** The system shall show relation property of an edge on the graph representation.
* **1.4.5.** A user shall be able to add, delete or modify nodes in a joined space.
* **1.4.6.** A user shall be able to add or remove connection between nodes in a joined space.
* **1.4.7.** The system shall support mobile display in a user friendly and accessible way.

### <a name="1-5-In-Space Search"></a> 1.5. In-Space Search
* **1.5.1.** A user shall be able to search in spaces by title, description and tags.
* **1.5.2.** The system shall apply similarity search among nodes and edges of that space according to user input.
* **1.5.3.** A user shall be able to navigate to a node or edge result using in-space search result.

### <a name="1-6-In-App Search"></a> 1.6. In-App Search
* **1.6.1.** A user shall be able to search for spaces, nodes, edges and profile by text or keyword.
* **1.6.2.** The system shall find related content using similarity search.
* **1.6.3.** The system shall display search result according to matching type of content(space, node etc).
* **1.6.4.** A user shall be able to navigate to a profile from search results.
* **1.6.5.** A user shall be able to navigate to a space from search results.

### <a name="1-7-Browsing"></a> 1.7. Browsing
* **1.7.1.** A user shall be able to browse new spaces.
* **1.7.2.** A user shall be able to browse trending spaces.

### <a name="1-8-User Profile"></a> 1.8. User Profile
* **1.8.1.** The system shall not expose users’ real name or any sensitive information.
* **1.8.2.** The system shall show users’ information related to the application such as username, age and profession.
* **1.8.3.** The system shall list users’ spaces, collaborations, activities on profile screen.
* **1.8.4.** A user shall be able to view other users' profile page.
* **1.8.5.** A user shall be able to edit their profile information.

### <a name="1-9-Discussion"></a> 1.9. Discussion
* **1.9.1.** The system shall display discussion of a space in format of activity stream.
* **1.9.2.** Users shall be able to add comments to discussion in a joined space.
* **1.9.3.** A user shall be able to vote up or down on discussions in a joined space.

## <a name="2-Non-functional Requirements"></a> 2. Non-functional Requirements

### <a name="2-1-Performance"></a> 2.1. Performance
* **2.1.1.** The system should have a responsive UI to support using the project on mobile devices.
* **2.1.2.** The system shall have smooth and accessible UI/UX.

### <a name="2-2-Reliability"></a> 2.2. Reliability
* **2.2.1.** The system shall ensure 99.9% uptime.

### <a name="2-3-Security"></a> 2.3. Security
* **2.3.1.** The collected sensitive data shall be encrypted and then saved in database.
* **2.3.2.** The system shall use HTTPS as communication protocol.

### <a name="2-4-Accessibility"></a> 2.4. Accessibility
* **2.4.1.** The system shall have English as main language.
* **2.4.2.** The system shall have localization for different languages.
* **2.4.3.** The system shall provide activity stream in compliance of W3C standards.
* **2.4.4.** The system shall present content in a format that is accessible and easily distinguishable for users with color vision deficiency.
* **2.4.5.** The system shall allow users to customize font and content size to enhance readability and usability.
* **2.4.6.** The system shall support voice-based search through speech-to-text input.
* **2.4.7.** The system shall include audible feedback functionality that reads on-screen content aloud, enabling users with visual impairments interact with the interface through audio output.

## <a name="3-System Architecture"></a> 3. System Architecture

### <a name="3-1-Architecture"></a> 3.1. Architecture
* **3.1.1.** The system shall be available as a web & Android application.
* **3.1.2.** The system shall have backend with Django Python or Spring Boot Java.
* **3.1.3.** The system shall use a relational database Postgre SQL to store data such as user, space and discussions.
* **3.1.4.** The system shall have two different deployment environments, one for development & testing and one for production.
* **3.1.5.** The system shall be deployed on AWS EC2 Instance.
* **3.1.6.** The system for Android client shall be distributed as APK through Firebase App Distribution.

### <a name="3-2-Integration"></a> 3.2. Integration
* **3.2.1.**  The system shall utilize Wikidata as data source.
