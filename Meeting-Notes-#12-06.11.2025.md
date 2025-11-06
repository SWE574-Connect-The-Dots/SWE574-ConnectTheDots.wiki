<h2>Meeting Details</h2>
<pre><code>Date: 06.11.2025
Time: 20:00-21:30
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

>- Frontend and backend will be fully aligned with new role-based actions (archive, restore, report, analytics visibility).>- There are good stories in this subject.
>- Grafana will be integrated; backend will provide SQL-based metrics; frontend/backoffice will display time-based graphs for users, spaces, nodes, and per-space activity (collaborators, nodes, comments).
>- Implement soft delete for spaces, users, nodes and hard delete for discussions; frontend, backoffice, and mobile will support archive views and restore functionality; archived content becomes read-only (no voting).
>- Add report endpoints for all entity types; prevent duplicate user reports; show report counts; backoffice will manage reported content with dismiss/delete actions on both web and mobile.



</ol>

