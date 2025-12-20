Test Case 1: Upvote a Discussion Successfully and Verify Persistence
| Step | Expected Behavior                                             | Result   |
|------|---------------------------------------------------------------|----------|
| Open the application | Login screen displayed | - |
| Login to the application | Home page displayed | - |
| Navigate to a space with discussions | Space detail page displayed with Discussions section | - |
| Locate a discussion comment          | Discussion text, author, and vote buttons visible    | - |
| Click the upvote button (👍) next to a discussion | Upvote button highlighted/activated | - |
| Check the upvote count               | Upvote count increases by 1                          | - |
| Verify vote persistence              | Refresh page; upvote button remains highlighted      | Passed |

Test Case 2: Upvote a Discussion When Login Fails
| Step | Expected Behavior                                             | Result      |
|------|---------------------------------------------------------------|-------------|
| Open the application | Login screen displayed                        | -   |
| Login to the application | Home page displayed                       |  Failed   |
| Navigate to a space with discussions | Space detail page displayed with Discussions section | Blocked |
| Locate a discussion comment | Discussion text, author, and vote buttons visible |  Blocked |
| Click the upvote button (👍) next to a discussion | Upvote button highlighted/activated |  Blocked |
| Check the upvote count | Upvote count increases by 1                  | Blocked |
| Verify vote persistence | Refresh page; upvote button remains highlighted | Blocked |


| Step                                         | Expected Behavior                                              | Result       |
|----------------------------------------------|----------------------------------------------------------------|--------------|
| Open the application                         | Login screen displayed                                         | -    |
| Login to the application                     | Home page displayed                                            | Failed    |
| Navigate to a space with discussions         | Space detail page displayed with Discussions section           | Blocked  |
| Locate a discussion comment that is not voted on | Discussion with down vote buttons visible               | Blocked  |
| Click the downvote button (👎) next to a discussion | Downvote button highlighted/activated                     | Blocked  |
| Check the downvote count                     | Downvote count increases by 1                                  | Blocked  |
| Verify vote persistence                      | Refresh page; downvote button remains highlighted              | Blocked  |

Test Case 4: Downvote a Discussion Successfully and Verify Persistence
| Step | Expected Behavior | Result |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Login to the application | Home page displayed | - |
| Navigate to a space with discussions | Space detail page displayed with Discussions section | - |
| Locate a discussion comment that is not voted on | Discussion with down vote buttons visible | - |
| Click the downvote button (👎) next to a discussion | Downvote button highlighted/activated | - |
| Check the downvote count | Downvote count increases by 1 | - |
| Verify vote persistence | Refresh page; downvote button remains highlighted | Passed |


