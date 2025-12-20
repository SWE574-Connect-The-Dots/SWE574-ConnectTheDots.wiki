## Archive

| Content Type | Can Be Archived | Effect                                                      |
|--------------|----------------|-------------------------------------------------------------|
| Space        | Yes          | Becomes read-only; no new content can be added              |
| Node         | Yes          | Cannot be modified or deleted                               |
| Profile      | Yes          | User cannot perform any actions                             |
| Discussion   | No           | Use Delete instead                                          |
| Edge         | No           | Indirect (archived when source/target node is archived)     |

### 1 Archiving a Space

1.1 Navigate to the Reports Dashboard in Back Office.

1.2 Locate the space you want to archive from the Reports section.

1.3 Click the "Archive" button.

1.4 Confirm the action if prompted.

1.5 The following occurs automatically:

All open reports for the space are moved to "Archived" status

The space becomes read-only with the following restrictions:
* Cannot add new nodes or edges

* Cannot add new discussions

* Cannot join or leave the space

* Cannot create snapshots

* Cannot update space details

* Cannot delete the space

### Permissions :

Admins: Can archive any space

Moderators: Can archive spaces in their assigned areas only

### 2 Archiving a Node

2.1 Navigate to the Reports from the admin dashboard.

2.2 Locate the node you want to archive(reported).

2.3 Click the "Archive" button (admin/moderator action).

3.4 The following occurs automatically:

All open reports for the node are moved to "Archived" status

The node becomes read-only:
* Cannot be modified or deleted
* Cannot update properties or location
* Edges connected to this node cannot be modified
* Node remains visible but marked as archived

### Permissions : 

Admins: Can archive any node

Moderators: Can archive nodes in their assigned spaces only

### 3 Archiving a Profile

3.1 Navigate to the Reports Dashboard in admin dashboard.

3.2 Locate the profile report you want to archive.

3.3 Click the "Archive" button.

3.4 The following occurs automatically:

All open reports for the profile are moved to "Archived" status

The user account becomes restricted:
* Cannot create spaces
* Cannot join or leave spaces
* Cannot add nodes, edges, or discussions
* Cannot update profile
* Can only view content (read-only access)
