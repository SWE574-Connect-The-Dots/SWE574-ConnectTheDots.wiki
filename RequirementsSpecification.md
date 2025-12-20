## **Software Requirements Specification: Connect The Dots**

### **Purpose**

The purpose of this document is to present a detailed description of the “Connect The Dots” project. This document will explain the purpose, scope, boundaries, and features of the system. It contains the answers to questions such as what the system will do, how the system should react to external stimuli, and under which constraints the system should operate. This document is intended for both the stakeholders and developers of the system.

### **Scope of The Project**

The aim of this project is to provide an environment for users to study, research, gain, and share knowledge in a collaborative manner. Users will be able to create, contribute, and have discussions on any topic they are interested in. This project will provide data visualization of related discussion items in a connected manner.

### **Glossary**

- **Regular User**: A standard user who can create and participate in collaboration spaces.
- **Moderator User**: A privileged user who can modify or remove inappropriate content within a specific, assigned space.
- **Admin User**: A privileged user with the ability to manage spaces, discussions, and user-generated content across the entire system.
- **Space**: A collaborative environment where users can add nodes, create discussions, and interact.
- **Graph Visualization**: A visual representation of nodes and edges within a collaboration space.
- **Discussion**: A threaded conversation within a space where users can post, reply, and vote.
- **Node**: A graphical element in a space representing a concept, idea, or piece of information.
- **Edge**: A connection between two nodes, representing relationships in the graphical visualization.
- **Tag**: Keywords assigned to spaces for categorization and searchability.
- **Search**: A functionality allowing users to find spaces by title/tags and other users by username.
- **Report**: A functionality allowing users to flag inappropriate content for moderators to check.
- **Analytics**: A functionality collects and visualizes application data to provide insights for admins and moderators.
- **Wikidata**: An external structured knowledge base integrated as a data source for the system.

---

### **1. Functional Requirements**

### **1.1. Registration And Login**

- 1.1.1. Users shall be able to register to the system with a unique e-mail, unique username, and password.
- 1.1.2. As part of the registration, users shall be required to provide their profession/work title and their current location.
- 1.1.3. The system shall capture location data in a structured GeoLocation format (e.g., latitude, longitude, or standardized place name).
- 1.1.4. The system shall require users to confirm they are over 18 years old via a mandatory checkbox.
- 1.1.5. Users shall be able to log in using their e-mail and password.

### **1.2. Authorization**

- 1.2.1. There shall be three types of user roles in the system: System Admin, Moderator, and Regular User.
- 1.2.2. A Regular User is a standard user who can create spaces, join spaces, and contribute content.
- 1.2.3. A Moderator is a role assigned on a per-space basis. A user can be a Moderator in one space and a Regular User in another.
- 1.2.4. A Moderator shall have all the privileges of a Regular User within their assigned space, plus the ability to archive nodes, discussions, and comments within that space.
- 1.2.5. A System Admin shall have universal privileges across the entire system, including all abilities of a Regular User and a Moderator in any space.
- 1.2.6. The creator of a space will be automatically assigned as Moderator by the system and shall be able to assign or revoke the Moderator role to any other collaborator within that space.
- 1.2.7. When a Moderator archives content, the system shall require them to provide a brief justification for the action.
- 1.2.8. A System Admin shall be able to archive any content (spaces, nodes, comments) or remove users from the system. This action will function as a "soft delete," making the content invisible to users but restorable from the back-office.
- 1.2.9. A System Admin shall be able to restore previously archived content, making it visible within the system again.
- 1.2.10. A System Admin shall be able to manage any user's role (e.g., promote a user to be another System Admin) from the back-office.
- 1.2.11. The system shall provide a back-office dashboard for Admins to manage users, roles, and review archived or reported content.
- 1.2.11. The system shall allow administrators to view comprehensive application analytics data, including user activity, content trends, and performance metrics, while moderators shall only be able to view analytics specific to the spaces they moderate.


### **1.3. Collaboration Spaces**

- 1.3.1. A user shall be able to create spaces by providing a title, description, and tags.
- 1.3.2. A user shall be able to join existing spaces as a collaborator.
- 1.3.3. Within the discussion area of a space, a collaborator shall be able to propose merging their space with another similar space.
- 1.3.4. When two spaces are merged, the discussion threads from both spaces shall be combined and displayed in a single, chronologically sorted thread.
- 1.3.5. A user shall be able to reply to discussions in a joined space.
- 1.3.6. A space shall have a title, graphical visualization, and discussion area.
- 1.3.7. A space shall have tags to make it easier for users to categorize, search, and find spaces.
- 1.3.8. The system shall store discussions with version history.
- 1.3.9. The system shall display an In-Space Activity Stream within each space, listing key events relevant to that space in reverse chronological order.
- 1.3.10. The In-Space Activity Stream shall log, at a minimum, the following event types:
    - A new collaborator joining the space.
    - A new node being added.
    - A new edge (connection) being created.
    - A new discussion comment being posted.
    - A space being formed from a merge, naming the source spaces.
- 1.3.11. The system shall display the number of votes on space content.
- 1.3.12. The user shall be able to report spaces, nodes, and user comments for inappropriate content.
- 1.3.13. The system shall provide an informational onboarding interface within space details that explains key features and functionality of the space, including graph visualization, search capabilities, activity streams, and location features.
- 1.3.14. The system shall display a map visualization within space details showing the geographical locations associated with nodes in the space, when location data is available.
- 1.3.15. The system shall provide a map view for browsing and discovering spaces, displaying spaces as markers on an interactive map based on their location data.

### **1.4. Graph Presentation**

- 1.4.1. The system shall lay out the graphical visualization of a space which shows the relation between contents of the space by nodes and edges.
- 1.4.2. Users shall be able to add new nodes by connecting them to existing nodes in a space.
- 1.4.3. The system shall show a bi-directional connection between two nodes as an edge.
- 1.4.4. The system shall show the relation property of an edge on the graph representation.
- 1.4.5. A user shall be able to add, delete, or modify nodes in a joined space.
- 1.4.6. A user shall be able to add or remove a connection between nodes in a joined space.
- 1.4.7. A user shall be able to create and edit properties associated with nodes within a joined space.
- 1.4.8. The system shall allow users to select and modify properties from available Wikidata properties when creating or editing nodes.
- 1.4.9. The system shall group node properties by their property ids for improved organization and display.
- 1.4.10. The system shall visually distinguish nodes by applying color coding based on their instance type groups, making it easier to identify different categories of entities in the graph.
- 1.4.11. The system shall provide filtering functionality that allows users to filter nodes by their instance type, enabling focused exploration of specific entity categories within the graph.
- 1.4.12. The system shall provide a full-screen mode for the space graph visualization, allowing users to view and interact with the graph in an expanded view for better visibility and navigation.

### **1.5. In-Space Search**

- 1.5.1. A user shall be able to search in spaces by title, description, and tags.
- 1.5.2. The system shall apply a similarity search among nodes and edges of that space according to user input.
- 1.5.3. A user shall be able to navigate to a node or edge result using the in-space search result.
- 1.5.4. The system shall provide advanced search functionality within spaces that allows users to construct complex queries using node properties, edge properties and specifying relation level between queries.
- 1.5.6. The system shall display advanced search results in a graph layout which highlights the path between results and a list of results including nodes, edges and properties.

### **1.6. In-App Search**

- 1.6.1. A user shall be able to search for spaces, nodes, edges, and profiles by text or keyword.
- 1.6.2. The system shall find related content using a similarity search.
- 1.6.3. The system shall display search results according to the matching type of content (space, node, etc.).
- 1.6.4. A user shall be able to navigate to a profile from search results.
- 1.6.5. A user shall be able to navigate to a space from search results.

### **1.7. Browsing**

- 1.7.1. A user shall be able to browse new spaces.
- 1.7.2. A user shall be able to browse trending spaces.

### **1.8. User Profile**

- 1.8.1. The system shall not expose users’ sensitive information, such as their email address, on their public profile.
- 1.8.2. The system shall show users’ application-related information such as username, age, profession, and location.
- 1.8.3. The system shall list a user's created spaces, collaborations, and activities on their profile screen.
- 1.8.4. A user shall be able to view other users' profile pages.
- 1.8.5. A user shall be able to edit their own profile information.

### **1.9. Discussion**

- 1.9.1. The system shall display the discussion of a space in the format of an activity stream.
- 1.9.2. Users shall be able to add comments to a discussion in a joined space.
- 1.9.3. A user shall be able to vote up or down on discussions in a joined space.

### **1.10. Analytics**

- 1.10.1. The system shall provide a space-level analytics dashboard visible to the moderators.
- 1.10.2. The space-level dashboard shall display key metrics, including collaborator activity, number of new nodes and discussions over time, and content engagement (votes, replies).
- 1.10.3. The system shall provide a system-level analytics dashboard visible only to System Admins.
- 1.10.4. The system-level dashboard shall display platform-wide metrics, including new user registration rates, total number of active spaces, and overall user activity trends.

### **1.11. User Reputation**

- 1.11.1. The system shall identify and display a "Top Contributor" label on the profiles of users who demonstrate high levels of positive engagement within a space (e.g., frequent valuable contributions, receiving upvotes, participating in discussions).
- 1.11.2. A full user scoring and reputation system is planned for a future release and is not included in the initial version of the project.

### **1.12. Main Activity Stream**

- 1.12.1. The system shall display a Main Activity Stream on the application's home page.
- 1.12.2. This stream shall aggregate and display significant public events from across the entire platform to encourage discovery.
- 1.12.3. The Main Activity Stream shall show events such as:
    - The creation of a new public space.
    - A space that is rapidly gaining collaborators or content ("trending").
    - Highly-voted discussions or significant nodes from public spaces.
- 1.12.4. The stream shall not be cluttered with minor events (e.g., individual comments, minor node edits) unless they meet a significance threshold (like numerous upvotes).
- 1.12.5. Each item listed in the Main Activity Stream shall be a direct link that allows the user to navigate to the corresponding space or content.
- 1.12.6. The system shall support mentioning users in activity stream entries, allowing users to be referenced in activity summaries through clickable username links.
- 1.12.7. When a user is mentioned in an activity stream entry, the system shall make the username clickable, enabling navigation to the mentioned user's profile.

### **1.13. AI-Powered Space Summarization**

- 1.13.1. The system shall provide an AI-powered summarization feature that generates comprehensive summaries of collaboration spaces.
- 1.13.2. The AI summary shall analyze the space's graph structure, including nodes, edges, and their relationships, to provide insights about the knowledge graph.
- 1.13.3. The AI summary shall incorporate information about the space's discussions, collaborators, and activity to provide context about collaboration and engagement.
- 1.13.4. The system shall generate summaries that highlight key entities, relationships, patterns, and insights within the space.
- 1.13.5. The AI summary shall be formatted in a readable markdown format with organized sections for overview, key entities, relationships, insights, and activity metrics.
- 1.13.6. The system shall display metadata alongside the AI summary, including the number of nodes, edges, and collaborators in the space.

### **1.14. Map-Based Space Discovery**

- 1.14.1. The system shall provide a map view for browsing and discovering spaces based on their geographical locations.
- 1.14.2. The map view shall display spaces as markers on an interactive map, positioned according to their location data (city, country, or coordinates).
- 1.14.3. The system shall cluster nearby spaces on the map when multiple spaces are located in close proximity, improving map readability and performance.
- 1.14.4. Users shall be able to click on space markers or clusters to view space details and navigate to the full space view.
- 1.14.5. The map view shall support geocoding of spaces that have location information but lack precise coordinates, automatically converting location names to map coordinates.
- 1.14.6. The system shall display space information in map popups, including space title, description preview, and location details.

---

### **2. Non-functional Requirements**

### **2.1. Performance**

- 2.1.1. The system should have a responsive UI to support using the project on mobile devices.
- 2.1.2. Page load times for typical spaces shall be under 3 seconds.

### **2.2. Reliability**

- 2.2.1. The system shall ensure 99.9% uptime.

### **2.3. Security**

- 2.3.1. All user passwords shall be securely hashed using a modern algorithm (e.g., bcrypt).
- 2.3.2. All personally identifiable information (PII), such as user emails, shall be encrypted at rest.
- 2.3.3. The system shall use HTTPS for all client-server communication.

### **2.4. Accessibility**

- 2.4.1. The system shall have English as the main language.
- 2.4.2. The system shall have localization for different languages.
- 2.4.3. The system shall provide an activity stream in compliance with W3C standards.
- 2.4.4. The system shall present content in a format that is accessible and easily distinguishable for users with color vision deficiency.
- 2.4.5. The system shall allow users to customize font and content size to enhance readability and usability.
- 2.4.6. The system shall support speech-to-text input for core content creation, including adding new nodes, creating connections (edges) between nodes, and posting comments in discussions.
- 2.4.7. The system shall include audible feedback functionality that reads on-screen content aloud, enabling users with visual impairments to interact with the interface through audio output.

---

### **3. System Architecture**

### **3.1. Architecture**

- 3.1.1. The system shall be available as a web & Android application.
- 3.1.2. The system shall have a backend with Django Python or Spring Boot Java.
- 3.1.3. The system shall use a relational database, PostgreSQL, to store data such as users, spaces, and discussions.
- 3.1.4. The system shall have two different deployment environments: one for development & testing and one for production.
- 3.1.5. The system shall be deployed on an AWS EC2 Instance.
- 3.1.6. The system for the Android client shall be distributed as an APK through Firebase App Distribution.

### **3.2. Integration**

- 3.2.1. The system shall utilize Wikidata as a data source.