
Functional Requirement | Description | Backend | Web | Mobile
-- | -- | -- | -- | --
1.1. Registration And Login |   |   |   |  
1.1.1 | Register with a unique e-mail, username, and password. | Done ✅ | Done ✅ | Done ✅
1.1.2 | Provide profession/work title and current location during registration. | Done ✅ | Done ✅ | Done ✅
1.1.3 | Capture location data in a structured GeoLocation format. | Done ✅ | Done ✅ | Done ✅
1.1.4 | Require users to confirm they are over 18 via a checkbox. | Done ✅ | Done ✅ | Done ✅
1.1.5 | Log in using e-mail and password. | Done ✅ | Done ✅ | Done ✅
1.2. Authorization |   |   |   |  
1.2.1 | Three user roles: System Admin, Moderator, and Regular User. | Done ✅ | N/A | N/A
1.2.2 | Regular Users can create, join, and contribute to spaces. | Done ✅ | Done ✅ | Done ✅
1.2.3 | The moderator role is assigned on a per-space basis. | Done ✅ | Done ✅ | Done ✅
1.2.4 | Moderators can archive content within their assigned space. | Done ✅ | Done ✅ | N/A
1.2.5 | System Admin has universal privileges across the system. | Done ✅ | Done ✅ | N/A
1.2.6 | The creator of a space is automatically assigned as Moderator. | Done ✅ | N/A | N/A
1.2.7 | Moderators must provide a justification when archiving content. | Not Done | Not Done | Not Done
1.2.8 | System Admin can "soft delete" content and users. | Done ✅ | Done ✅ | N/A
1.2.9 | System Admin can restore previously archived content. | Done ✅ | Done ✅ | N/A
1.2.10 | System Admin can manage any user's role from the back-office. | Done ✅ | Done  ✅ | N/A
1.2.11 | Back-office dashboard for Admins to manage the system. | Done ✅ | Done ✅ | N/A
1.2.11 | Admins view comprehensive analytics, moderators view space-specific data. | Done ✅ | Done ✅ | N/A
1.3. Collaboration Spaces |   |   |   |  
1.3.1 | Create spaces with a title, description, and tags. | Done ✅ | Done ✅ | Done ✅
1.3.2 | Join existing spaces as a collaborator. | Done ✅ | Done ✅ | Done ✅
1.3.3 | Propose merging their space with another. | Not Done | Not Done | Not Done
1.3.4 | When merged, discussion threads are combined. | Not Done | N/A | N/A
1.3.5 | Reply to discussions in a joined space. | Done ✅ | Done ✅ | Done ✅
1.3.6 | A space has a title, graphical visualization, and discussion area. | Done ✅ | Done ✅ | Done ✅
1.3.7 | A space has tags for categorization and search. | Done ✅ | Done ✅ | Done ✅
1.3.8 | Store discussions with version history. | Not Done | N/A | N/A
1.3.9 | In-Space Activity Stream lists key events within each space. | Done ✅ | Done ✅ | In Progress
1.3.10 | The stream logs new collaborators, nodes, edges, and discussions. | Done ✅ | Done ✅ | In Progress
1.3.11 | Display the number of votes on space content. | Done ✅ | Done ✅ | Done ✅
1.3.12 | Report spaces, nodes, and comments for inappropriate content. | Done ✅ | Done ✅ | Done ✅
1.3.13 | Onboarding info in space details | N/A | Done ✅ | N/A
1.3.14 | Map visualization in space detail | Done ✅ | Done ✅ | N/A
1.3.15 | Map visualization for spaces in home page | Done ✅ | Done ✅ | N/A
1.4. Graph Presentation |   |   |   |  
1.4.1 | Graphical visualization of nodes and edges in a space. | Done ✅ | Done ✅ | Done ✅
1.4.2 | Add new nodes by connecting them to existing nodes. | Done ✅ | Done ✅ | Done ✅
1.4.3 | Show a bi-directional connection between two nodes as an edge. | Done ✅ | Done ✅ | Done ✅
1.4.4 | Show the relation property of an edge on the graph. | Done ✅ | Done ✅ | Done ✅
1.4.5 | Add, delete, or modify nodes in a joined space. | Done ✅ | Done ✅ | Done ✅
1.4.6 | Add or remove a connection between nodes. | Done ✅ | Done ✅ | Done ✅
1.4.7 | Add or edit Wikidata properties during Node creation | Done ✅ | Done ✅ | Done ✅
1.4.8 | System shall allow modification of properties | Done ✅ | Done ✅ | Done ✅
1.4.9 | Group properties with same id in node details & node creation | Done ✅ | Done ✅ | Done ✅
1.4.10 | Color distinguish nodes by instance type | Done ✅ | Done ✅ | N/A
1.4.11 | Filter nodes & highlight in space graph by instance type | Done ✅ | Done ✅ | N/A
1.4.12 | Space graph should support fullscreen mode | N/A | Done ✅ | N/A
1.5. In-Space Search |   |   |   |  
1.5.1 | Search in spaces by node title, node property, node property value and edge based on the depth | Done  ✅ | Done  ✅ | Not Done
1.5.2 | Apply a similarity search among nodes and edges. | Not Done | N/A | N/A
1.5.3 | Navigate to a node or edge from the in-space search result. | Done  ✅ | Done  ✅ | Not Done
1.5.4 | System shall support advanced search with supporting queries with nodes, edges, properties and relation level | Done  ✅ | Done  ✅ | N/A
1.5.5 | System shall support graph & list display for search results | Done  ✅ | Done  ✅ | N/A
1.6. In-App Search |   |   |   |  
1.6.1 | Search for spaces, nodes, edges, and profiles by text. | In Progress | Done ✅ | Done ✅
1.6.2 | Find related content using a similarity search. | Not Done | N/A | N/A
1.6.3 | Display search results according to the content type. | Done ✅ | Done ✅ | Done ✅
1.6.4 | Navigate to a profile from search results. | N/A | Done ✅ | Done ✅
1.6.5 | Navigate to a space from search results. | N/A | Done ✅ | Done ✅
1.7. Browsing |   |   |   |  
1.7.1 | Browse new spaces. | Done ✅ | Done ✅ | Done ✅
1.7.2 | Browse trending spaces. | Done ✅ | Done ✅ | Done ✅
1.8. User Profile |   |   |   |  
1.8.1 | Do not expose users’ sensitive information on their public profile. | Done ✅ | Done ✅ | Done ✅
1.8.2 | Show username, age, profession, and location on profiles. | Done ✅ | Done ✅ | Done ✅
1.8.3 | List a user's created spaces, collaborations, and activities. | Done ✅ | Done ✅ | Done ✅
1.8.4 | View other users' profile pages. | Done ✅ | Done ✅ | Done ✅
1.8.5 | Edit your own profile information. | Done ✅ | Done ✅ | Done ✅
1.9. Discussion |   |   |   |  
1.9.1 | Display the discussion of a space as an activity stream. | Done ✅ | Done ✅ | Done ✅
1.9.2 | Add comments to a discussion in a joined space. | Done ✅ | Done ✅ | Done ✅
1.9.3 | Vote up or down on discussions. | Done ✅ | Done ✅ | Done ✅
1.10. Analytics |   |   |   |  
1.10.1 | The space-level analytics dashboard is visible to moderators. | Done ✅ | Done ✅ | N/A
1.10.2 | The dashboard displays metrics on activity, content, and engagement. | Done ✅ | Done ✅ | N/A
1.10.3 | System-level analytics dashboard is visible only to System Admins. | Done ✅ | Done ✅ | N/A
1.10.4 | The dashboard displays platform-wide metrics on users and activity. | Done ✅ | Done ✅ | N/A
1.11. User Reputation |   |   |   |  
1.11.1 | Display a "Top Contributor" label on certain user profiles. | Display a "Top Contributor" label on certain user profiles. | Partially Done in Space Analytics | Not Done
1.11.2 | A full user scoring and reputation system in space details. | Done ✅ | Done ✅ | Not Done
1.12. Main Activity Stream |   |   |   |  
1.12.1 | Display a Main Activity Stream on the home page. | Done ✅ | Done ✅ | Done ✅
1.12.2 | The stream aggregates significant public events. | Done ✅ | N/A | N/A
1.12.3 | The stream shows new spaces, trending spaces, and highly-voted content. | Not Done | Not Done | In Progress
1.12.4 | The stream is not cluttered with minor events. | In Progress | N/A | N/A
1.12.5 | Each item in the stream is a direct link to the content. | Done ✅ | Done ✅ | Not Done
1.12.6 | Support mentioning users in activity stream items | Done ✅ | Done ✅ | Not Done
1.12.7 | System shall support navigation to user profile from activity stream item | Done ✅ | Done ✅ | Not Done
1.13. AI Summary of Space |   |   |   |  
1.13.1 | System shall support AI summary feature | Done ✅ | Done ✅ | N/A
1.13.2 | AI summary shall analyze graph structure, nodes, edges and their relations | Done ✅ | Done ✅ | Not Done
1.13.3 | AI summary shall analyze discussions, collaborators, analytics of space | Done ✅ | Done ✅ | Not Done
1.13.4 | System shall generate summaries that highlight key nodes, relations and insights | Done ✅ | Done ✅ | Not Done
1.13.5 | System shall support summary in Markdown format with sections | Done ✅ | Done ✅ | Not Done
1.13.6 | System shall include metadata metrics and statistics alongside summary | Done ✅ | Done ✅ | Not Done
1.14. Map Based Discovery |   |   |   |  
1.14.1 | The system shall provide a map view for browsing and discovering spaces | Done ✅ | Done ✅ | N/A
1.14.2 | The map view shall display spaces as markers on an interactive map | Done ✅ | Done ✅ | N/A
1.14.3 | The system shall cluster nearby spaces on the map when multiple spaces are located in close proximity | N/A | Done ✅ | N/A
1.14.4 | Users shall be able to click on space markers or clusters to view space details and navigate to the full space view | N/A | Done ✅ | N/A
1.14.5 | The map view shall support geocoding of spaces that have location information but lack precise coordinates, automatically converting location names to map coordinates. | Done ✅ | Done ✅ | N/A
1.14.6 | The system shall display space information in map popups, including space title, description preview, and location details. | Done ✅ | Done ✅ | N/A
