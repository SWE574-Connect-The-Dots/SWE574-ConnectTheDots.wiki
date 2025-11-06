<h2>Meeting Details</h2>
<pre><code>Date: 06.11.2025
Time: 20:00-21:50
Location: Classroom
</code></pre>
<h2>Attendees</h2>
<ol>
<li>Batuhan Cömert</li>
<li>Gamze Güneri</li>
<li>Esra Nur Özüm</li>
<li>Yasemin Tangül</li>
<li>Yusuf Bayam</li>
</ol>

<h2>Discussion Points</h2>
<ol>

<li>Activity Stream Details</li>

>- We will introduce a dedicated Activity table as an outbox for all AS2-compatible events.
>- Every domain mutation (node/edge/discussion/space operations) will produce a corresponding AS2 Activity.
>- Activity insertion will be executed atomically within the same DB transaction as the domain change for consistency.

<li>Backoffice&Archive</li>

>- Frontend and backend will be fully aligned with new role-based actions (archive, restore, report, analytics visibility).
>- Grafana will be integrated; backend will provide SQL-based metrics; frontend/backoffice will display time-based graphs for users, spaces, nodes, and per-space activity (collaborators, nodes, comments).
>- Implement soft delete for spaces, users, nodes and hard delete for discussions; frontend, backoffice, and mobile will support archive views and restore functionality; archived content becomes read-only (no voting).
>- Add report endpoints for all entity types; prevent duplicate user reports; show report counts; backoffice will manage reported content with dismiss/delete actions on both web and mobile.

<li>Notification</li>

>- A notification framework might be designed to replace or complement the homepage activity stream. Users will receive notifications when their nodes are updated, when new nodes are added to spaces they contribute to, when their discussions are upvoted or downvoted, and when any of their created content or their profile is archived or deleted.
<h2>Actions List</h2>

Done | Item | Responsible | Due date
-- | -- | -- | --
  | Display reports list at back office using reports endpoint | Gamze | 09.11.2025
  | Backoffice archive backend and frontend integration, and archive listing endpoints and restore functionality for backend and connect to frontend  | Gamze | 09.11.2025
  | BUGFIX: Investigate and fix space creator doesn’t see Admin Dashboard button in dropdown list | Yusuf | 09.11.2025
  | Implement activity stream for space details backend & frontend | Batuhan | 09.11.2025
  | For mobile report functionality | Esra | 09.11.2025
  | For mobile space, node and edge display & functionality | Esra | 09.11.2025
  | Space analytics should be handled for backend & frontend | Yasemin | 09.11.2025
  | API documentation with Swagger or OpenAPI | Yusuf | 09.11.2025
  | Refactor space actions to be dropdown | ? | 19.11.2025
  | On frontend web, make nodes bigger if they have large number of connections | Yusuf | 09.11.2025

</ol>

