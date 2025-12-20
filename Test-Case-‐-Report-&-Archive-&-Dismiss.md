## Report

### Test Case 1 : Reporting a Space
| Step | Expected Behavior | Result |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Login to the application | Home page displayed | - |
| Navigate to a space | Space detail page displayed | - |
| Click the "Space Actions" button on the right corner | Dropdown menu appears | - |
| Click "Report" from the dropdown | Report modal opens with space information | - |
| Verify modal shows content type | Modal displays "Content Type: Space" | - |
| Select a reason from dropdown ("Spam") | Reason selected in dropdown | - |
| Click "Submit Report" button | Report submitted successfully | - |
| Check for confirmation message | Success message displayed | - |
| Verify modal closes | Modal closes automatically | Passed |


### Test Case 2 : Reporting a Discussion

| Step | Expected Behavior | Result |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Login to the application | Home page displayed | - |
| Navigate to a space with discussions | Space detail page displayed | - |
| Locate a discussion comment | Discussion visible | - |
| Click "Report" button in the comment | Report modal opens | - |
| Verify modal content | Discussion preview displayed | - |
| Select a reason ( "Off-topic") | Reason selected | - |
| Click "Submit Report" | Report submitted successfully | Passed |

### Test Case 3: Reporting a Node

| Step | Expected Behavior | Result |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Login to the application | Home page displayed | - |
| Navigate to a space with nodes | Graph visualization displayed | - |
| Click on a node | Node details or menu appears | - |
| Select "Report" | Report modal opens | - |
| Verify node label | Node label displayed | - |
| Select a reason | Reason selected | - |
| Click "Submit Report" | Report submitted | Passed |

### Test Case 4: Reporting a Profile

| Step | Expected Behavior | Result |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Login to the application | Home page displayed | - |
| Navigate to user profile from activity stream | Profile page displayed | - |
| Locate "Report" button | Report button visible | - |
| Click "Report" | Report modal opens | - |
| Select a reason | Reason selected | - |
| Click "Submit Report" | Report submitted | Passed |

### Test Case 6: Report Without Selecting Reason

| Step | Expected Behavior | Result |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Login to the application | Home page displayed | - |
| Navigate to user profile from activity stream | Profile page displayed | - |
| Locate "Report" button | Report button visible | - |
| Open report modal | Modal displayed | - |
| Leave reason unselected | No reason selected | - |
| Click "Submit Report" | Error message shown | - |
| Verify submit disabled | Button disabled until reason selected | - |
| Select reason and submit | Report submitted | Passed |

### Test Case 7: Viewing Reports as Admin

| Step | Expected Behavior | Result |
|------|-------------------|--------|
| Login as Admin | Home page displayed | - |
| Click to Admin button from the right corner of the application | Drop down list appeared | - |
| Select "Admin Dashboard" from the drop down list | Admin dashboard displayed | - |
| Open Reports section from the left menu | Reports list displayed | - |
| Verify grouping | Reports grouped by content | - |
| Check report details | Full report info visible | - |
| Verify actions | Dismiss & Archive available | Passed |

### Test Case 8: Dismissing a Report as Admin

| Step | Expected Behavior | Result |
|------|-------------------|--------|
| Login as Admin | Home page displayed | - |
| Click to Admin button from the right corner of the application | Drop down list appeared | - |
| Select "Admin Dashboard" from the drop down list | Admin dashboard displayed | - |
| Open Reports section from the left menu | Reports list displayed | - |
| Locate report group | Report visible | - |
| Click "Dismiss" | Reports dismissed | - |
| Verify status | Status changed to Dismissed | - |
| Verify flags | report_count reset, is_reported false | Passed |

### Test Case 9: Archiving a Report as Admin

| Step | Expected Behavior | Result |
|------|-------------------|--------|
| Login as Admin | Home page displayed | - |
| Click to Admin button from the right corner of the application | Drop down list appeared | - |
| Select "Admin Dashboard" from the drop down list | Admin dashboard displayed | - |
| Open Reports section from the left menu | Reports list displayed | - |
| Click "Archive" button for a reported group| Confirmation requested | - |
| Confirm archive | Reports archived | - |
| Click the "Archive" button from the left menu| Archived items listed | - |
| Verifiy archived item is visible in the list| Archived item is in the archive list | Passed |






