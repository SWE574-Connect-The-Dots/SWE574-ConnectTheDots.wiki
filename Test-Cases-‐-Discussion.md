Test Case 1: Sending Comment While Being a Collabrator in a Space (Success)

| Step | Expected Behavior | Result |
|-----|-------------------|--------|
| Open the application | Login screen displayed | - |
| Login to the application | Home page displayed | - |
| Navigate to a space where you are a collaborator | Space detail page displayed with Discussions section | - |
| Scroll to the Discussions section | Comment input box visible at the top of the discussion section | - |
| Type a comment in the text field | Text appears in the input box | - |
| Click the "Post Comment" button | Comment is posted and appears in the discussion list | - |
| Verify comment details | Comment shows your username, text, and timestamp | - |
| Check input field | Comment input field is cleared automatically | Passed |

Test Case 2: Sending Comment Without Being a Collaborator (Success)

| Step | Expected Behavior | Result |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Login to the application | Home page displayed | - |
| Navigate to a space where you are NOT a collaborator | Space detail page displayed with Discussions section | - |
| Scroll to the Discussions section | Comment input box should be disabled | Success |


### Test Case 3: Sending Empty Comment (Success)

| Step | Expected Behavior                                                     | Result      |
|------|-----------------------------------------------------------------------|-------------|
| Open the application | Login screen displayed                                     | -   |
| Login to the application | Home page displayed                                     | -   |
| Navigate to a space where you are a collaborator | Space detail page displayed with Discussions section | -  |
| Scroll to the Discussions section | Comment input box visible at the top of the discussion           | - |
| Leave the comment text field empty | Input field remains empty                            | - |
| Click the "Post Comment" button | Empty message will not be displayed in the discussion section  | -   |
| Verify no comment is posted | Discussion list remains unchanged                     | Success  |

