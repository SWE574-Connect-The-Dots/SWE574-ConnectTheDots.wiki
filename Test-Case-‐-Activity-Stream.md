Test Case 1: Viewing Activity Stream

| Step                               | Expected Behavior                                                                 | Result |
|------------------------------------|-----------------------------------------------------------------------------------|--------|
| Open the application               | Login screen displayed                                                            | -      |
| Login to the application           | Home page displayed                                                               | -      |
| Navigate to Home page or Dashboard | Activity Stream section visible                                                   | -      |
| Check activity feed display        | Recent activities displayed in chronological order (newest first)                 | -      |
| Verify activity information        | Each activity shows actor, action type, object, summary, and timestamp            | Success  |


Test Case 3: Activity Stream Without Authentication
| Step                                                       | Expected Behavior                                               | Result |
|------------------------------------------------------------|-----------------------------------------------------------------|--------|
| Open the application                                       | Login screen displayed                                          | -      |
| Attempt to access activity stream URL directly without login | Redirected to login page or access denied                       | -      |
| Login to the application                                   | Home page with activity stream displayed                        | -      |
| Verify authentication requirement                          | Activity stream only accessible when authenticated              | Passed |


Test Case 3: Activity Payload Information

| Step                                             | Expected Behavior                                                     | Result |
|--------------------------------------------------|------------------------------------------------------------------------|--------|
| Perform various actions (create space, add node, etc.) | Activities are logged                                                  | -      |
| Check activity details via API                   | Each activity includes payload with context (space_id, node_id, etc.) | -      |
| Verify space activity payload                    | Contains space_id and space_title                                     | -      |
| Verify node activity payload                     | Contains space_id, node_id, and node_label                             | -      |
| Verify edge activity payload                     | Contains edge_id, source_id, and target_id                             | Passed |


Test Case 4: Real-Time Activity Updates

| Step                                   | Expected Behavior                                             | Result |
|----------------------------------------|---------------------------------------------------------------|--------|
| Open activity stream                   | Current activities displayed                                  | -      |
| Perform a new action (create a space) | New activity does not appear automatically (no real-time) | -      |
| Refresh the page                       | New activity now appears at the top of the feed               | -      |
| Verify manual refresh requirement      | Real-time updates require page refresh                        | Passed |

Test Case 5: Activity Stream Empty State
| Step                              | Expected Behavior                                      | Result |
|-----------------------------------|--------------------------------------------------------|--------|
| Login with a brand new user account| Home page displayed                                    | -      |
| Navigate to Activity Stream       | Empty state message displayed: "No activitiy yet"     | -      |
| Join a space                      | Activity appears in the feed                           | -      |
| Verify initial empty state        | Appropriate message shown when no activities exist     | Passed |

Test Case 6: Real-Time Activity Updates
| Step                                   | Expected Behavior                                             | Result     |
|----------------------------------------|---------------------------------------------------------------|------------|
| Open activity stream                   | Current activities displayed                                  | -  |
| Perform a new action (create a space) | New activity does not appear automatically (no real-time) | -  |
| Refresh the page                       | New activity now appears at the top of the feed               | Failed  |
| Verify manual refresh requirement      | Real-time updates require page refresh                        | Blocked |


