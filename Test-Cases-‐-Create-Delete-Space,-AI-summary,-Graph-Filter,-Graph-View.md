<h2>1. Creating a Space should create the space and redirect the user to the space details page</h2>

STEP | EXPECTED BEHAVIOR | RESULT
-- | -- | --
Open the application | Feed page is displayed | –
Log in with a valid account | User is logged in and header shows user menu | –
Click the Create Space button in the header | Create Space form/modal is displayed | –
Fill in the required fields (title, description, tags and location if applicable) | Form accepts inputs and required fields are validated | –
Click the Create Space button | Space is created successfully | –
Observe the page after creation | User is redirected to the newly created space’s details page | –
Verify the space appears in lists | Space appears in Feed/My Spaces | Passed



<h2>2. Creating a Space with missing required fields should show validation errors and block submission</h2>

STEP | EXPECTED BEHAVIOR | RESULT
-- | -- | --
Open the Create Space form | Create Space form is displayed | –
Leave a required field empty (title) | Field remains empty | –
Click Create Space button | Submission is blocked | –
Observe validation message | Fill out the field message is displayed for the missing fields | –
Fill the missing required fields | Error message disappears | –
Click Create Space again | Space creation proceeds successfully | Passed



<h2>3. Deleting a Space should remove it from the application and space lists</h2>

STEP | EXPECTED BEHAVIOR | RESULT
-- | -- | --
Log in with the space owner account | User is logged in | –
Open the space details page for a space owned by the user | Space details page is displayed | –
Open Space Actions dropdown | Dropdown menu is displayed | –
Click Delete Space | Confirmation dialog is displayed | –
Confirm deletion (click Delete) | Space is deleted successfully | –
Observe the page after deletion | User is redirected to Feed page | –
Search for the deleted space in Feed/My Spaces | Space is no longer visible in listings | Passed





<h2>4. Deleting a Space should require confirmation and cancel should keep the space unchanged</h2>

STEP | EXPECTED BEHAVIOR | RESULT
-- | -- | --
Log in with the space owner account | User is logged in | –
Open a space details page owned by the user | Space details page is displayed | –
Open Space Actions dropdown and click Delete Space | Confirmation dialog is displayed | –
Click Cancel the dialog | Dialog closes | –
Verify the space still exists | User remains on the same space page and the space is unchanged | Passed




<h2>5. AI Summary should generate and display a formatted summary for a space</h2>

STEP | EXPECTED BEHAVIOR | RESULT
-- | -- | --
Log in with a valid account | User is logged in | –
Open a space details page | Space details page is displayed | –
Click the Summarize button | Loading state is shown | –
Wait until generation completes | Summary modal opens automatically | –
Review the summary content | Summary displays structured sections and includes key statistics | –
Close the summary modal | Modal closes and user returns to space page | Passed




<h2>6. AI Summary should handle errors gracefully and keep the page usable</h2>

STEP | EXPECTED BEHAVIOR | RESULT
-- | -- | --
Open a space details page | Space details page is displayed | –
Trigger AI summary while API is unavailable | Request fails | –
Observe UI feedback | User-friendly error message is shown | –
Verify page stability | Space page remains usable; no crash or broken UI | –
Click close on the error message | Error dialog closes, user stays on the space page | Passed



<h2>7. Fullscreen Graph should open and close correctly</h2>

STEP | EXPECTED BEHAVIOR | RESULT
-- | -- | --
Open a space and scroll to Space Graph | Graph is displayed | –
Click the Fullscreen button | Graph opens in fullscreen mode | –
Verify visibility | Graph takes the full screen and is readable | –
Exit fullscreen | Fullscreen closes | –
Verify state after exit | User returns to the space page at the graph section | Passed




<h2>8. Dragging nodes should reposition them and keep edges connected correctly</h2>

STEP | EXPECTED BEHAVIOR | RESULT
-- | -- | --
Open a space and locate the graph | Graph is displayed | –
Click and drag a node to a new position | Node moves smoothly | –
Observe connected edges during drag | Edges stay attached to the node and update in real time | –
Release the node | Node remains in the new position | –
Continue exploring | Graph remains responsive and stable | Passed




<h2>9. Expanding the graph container using side arrows should increase graph viewing space</h2>

STEP | EXPECTED BEHAVIOR | RESULT
-- | -- | --
Open a space and scroll to Space Graph | Graph is displayed | –
Click the arrow control next to the graph to expand the graph area | Graph container expands and takes more space | –
Verify readability | More of the graph is visible without horizontal crowding | –
Click the arrow again to collapse | Graph container returns to default size | –
Verify UI layout | Sidebar/other panels render correctly without overlap | Passed




