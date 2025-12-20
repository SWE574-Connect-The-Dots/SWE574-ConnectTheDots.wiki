# Mobile Test Cases

## LOGIN

### 1. Log in to the Registration Screen Test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Click on the "Sign Up" link at the bottom of the login screen | Registration screen displayed | Passed |

### 2. Login with empty credentials test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Leave the username or password field empty | - | - |
| Click the "Login" button | The error message is shown as "Please fill all fields." | Passed |

### 3. Pressing ok button in error should close the error dialog in the login test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Leave the username or password field empty | - | - |
| Click the "Login" button | The error message is shown as "Please fill all fields." | - |
| Click the "OK" button on the error dialog (or dismiss the error) | Dialog is closed, user stays on the same page | Passed |

### 4. Login with valid credentials test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Enter username: "esranrzm" in the username field | - | - |
| Enter password: "esra1234" in the password field | - | - |
| Click the "Login" button | User navigated to the home page | Passed |

### 5. Login with invalid credentials test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Enter username: "esranrzm" in the username field | - | - |
| Enter password: "esra123456" in the password field | - | - |
| Click the "Login" button | Error message is shown as "Invalid credentials" | Passed |

## REGISTER

### 1. Register with empty fields test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Click on "Sign Up" link at the bottom of the login screen | - | - |
| Leave email field empty | - | - |
| Leave username field empty | - | - |
| Leave password field empty | - | - |
| Leave profession field empty | - | - |
| Leave date of birth field empty | - | - |
| Do not select a country | - | - |
| Click the "Register" button | The error message is shown as "Please fill all fields." | Passed |

### 2. Register with invalid email test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Click on "Sign Up" link at the bottom of the login screen | - | - |
| Enter email: "invalidEmail.com" in the email field (missing @ symbol) | - | - |
| Enter username: "johnDoe" in the username field | - | - |
| Enter password: "john1234" in the password field | - | - |
| Enter profession: "Engineer" in the profession field | - | - |
| Click on date of birth field | date picker opens | - |
| Select date: "01/01/2000" | - | - |
| Click on country dropdown | country dropdown opens | - |
| Search and select "Turkey" from the country list | country is selected, city request is sent | - |
| Wait for cities to load | - | - |
| Click on city dropdown | city dropdown opens | - |
| Search and select "Istanbul" from the city list | city is selected | - |
| Click the "Register" button | The error message is shown as "Invalid email" | Passed |

### 3. Register with invalid profession test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Click on "Sign Up" link at the bottom of the login screen | - | - |
| Enter email: "john@example.com" | - | - |
| Enter username: "johnDoe" in the username field | - | - |
| Enter password: "john1234" in the password field | - | - |
| Enter profession: "123Engineer!" in the profession field (contains numbers and special characters) | - | - |
| Click on date of birth field | date picker opens | - |
| Select date: "01/01/2000" | - | - |
| Click on country dropdown | country dropdown opens | - |
| Search and select "Turkey" from the country list | country is selected, city request is sent | - |
| Wait for cities to load | - | - |
| Click on city dropdown | city dropdown opens | - |
| Search and select "Istanbul" from the city list | city is selected | - |
| Click the "Register" button | The error message is shown as "Invalid profession" | Passed |

### 4. Register with invalid age test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Click on "Sign Up" link at the bottom of the login screen | - | - |
| Enter email: "john@example.com" | - | - |
| Enter username: "johnDoe" in the username field | - | - |
| Enter password: "john1234" in the password field | - | - |
| Enter profession: "Engineer" in the profession field | - | - |
| Click on date of birth field | date picker opens | - |
| Select date: "01/01/2015" | - | - |
| Click on country dropdown | country dropdown opens | - |
| Search and select "Turkey" from the country list | country is selected, city request is sent | - |
| Wait for cities to load | - | - |
| Click on city dropdown | city dropdown opens | - |
| Search and select "Istanbul" from the city list | city is selected | - |
| Click the "Register" button | The error message is shown as "Age must be 18+" | Passed |

### 5. Register without country test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Click on "Sign Up" link at the bottom of the login screen | - | - |
| Enter email: "john@example.com" | - | - |
| Enter username: "johnDoe" in the username field | - | - |
| Enter password: "john1234" in the password field | - | - |
| Enter profession: "Engineer" in the profession field | - | - |
| Click on date of birth field | date picker opens | - |
| Select date: "01/01/2000" | - | - |
| Do not select a country (leave country field empty) | - | - |
| Click the "Register" button | The error message is shown as "Please select a country" | Passed |

### 6. Register with valid inputs and a successful response from the registration api test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Click on "Sign Up" link at the bottom of the login screen | - | - |
| Enter email: "john@example.com" | - | - |
| Enter username: "johnDoe" in the username field | - | - |
| Enter password: "john1234" in the password field | - | - |
| Enter profession: "Engineer" in the profession field | - | - |
| Click on date of birth field | date picker opens | - |
| Select date: "01/01/2000" | - | - |
| Click on country dropdown | country dropdown opens | - |
| Search and select "Turkey" from the country list | country is selected, city request is sent | - |
| Wait for cities to load | - | - |
| Click on city dropdown | city dropdown opens | - |
| Search and select "Istanbul" from the city list | city is selected | - |
| Click the "Register" button | User navigated to login | Passed |

### 7. Register with valid inputs and an unsuccessful response from the registration api test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Click on "Sign Up" link at the bottom of the login screen | - | - |
| Enter email: "john@example.com" | - | - |
| Enter username: "johnDoe" in the username field | - | - |
| Enter password: "john1234" in the password field | - | - |
| Enter profession: "Engineer" in the profession field | - | - |
| Click on date of birth field | date picker opens | - |
| Select date: "01/01/2000" | - | - |
| Click on country dropdown | country dropdown opens | - |
| Search and select "Turkey" from the country list | country is selected, city request is sent | - |
| Wait for cities to load | - | - |
| Click on city dropdown | city dropdown opens | - |
| Search and select "Istanbul" from the city list | city is selected | - |
| Click the "Register" button | The error message is shown as "Registration failed" | Passed |

### 8. Pressing OK button should close the error dialog in the registration screen test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Click on "Sign Up" link at the bottom of the login screen | User navigated to the registration screen | - |
| Leave all fields empty | - | - |
| Click the "Register" button | - | - |
| Click "OK" button on the error dialog | dialog is closed | Passed |

### 9. The login text button navigates to the login in registration test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Click on "Sign Up" link at the bottom of the login screen | User navigated to the registration screen | - |
| Click on the "Sign In" link at the bottom of the registration screen | User navigated to the login screen | Passed |

## PROFILE PAGE

### 1. Get Profile Details test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Login with valid credentials | user generated to home page | - |
| Click the profile button in the bottom navigation bar | user navigated to the profile screen | - |
| Profile data is loaded successfully | The user sees the profile details | Passed |

### 2. Get Profile Details failed api test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Login with valid credentials | user generated to home page | - |
| Click the profile button in the bottom navigation bar | user navigated to the profile screen | - |
| Profile data is could not loaded and received error from the service | The error message is shown as "Error fetching profile" | Passed |

### 3. Get Other User Profile Details test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click one space on the home screen | user navigated to the space screen | - |
| Click on the collaborators button on the screen | A dialog contains list of users is shown on the screen | - |
| Click one user from the list | User navigated to the clicked user's profile | - |
| Profile data is loaded successfully | The user sees the profile details | Passed |

### 4. Get other user profile details api failure test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click one space on the home screen | user navigated to the space screen | - |
| Click on the collaborators button on the screen | A dialog contains list of users is shown on the screen | - |
| Click one user from the list | User navigated to the clicked user's profile | - |
| Profile data is could not loaded and received error from the service | The error message is shown as "Error fetching profile" | Passed |

### 5. Load update profile data test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Login with valid credentials | user navigated to home page | - |
| Click the profile button in the bottom navigation bar | user navigated to the profile screen | - |
| Profile data is loaded successfully | The user sees the profile details | - |
| Click on the edit icon (pencil/edit button) at the top right of the profile screen | user navigated to edit profile screen and profile details fetched from backend | Passed |

### 6. Update profile test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Login with valid credentials | user navigated to home page | - |
| Click the profile button in the bottom navigation bar | user navigated to the profile screen | - |
| Profile data is loaded successfully | The user sees the profile details | - |
| Click on the edit icon (pencil/edit button) at the top right of the profile screen | user navigated to the edit profile screen | - |
| Wait for profile data and countries to load | Profile details fetched from the backend | - |
| Edit the profession field | - | - |
| Edit the bio field | - | - |
| Click the "Save" button at the bottom of the screen | user navigated to the profile screen | - |
| - | Updated values are seen on the profile screen | Passed |

## SETTINGS

### 1. Color blind theme should be false as default test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Login with valid credentials | user navigated to the home page | - |
| Click the settings button in the bottom navigation bar | user navigated to the settings screen | - |
| - | The radio button should stay at unchecked for color blind theme | Passed |

### 2. Color blind theme change test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Login with valid credentials | user navigated to the home page | - |
| Click the settings button in the bottom navigation bar | user navigated to the settings screen | - |
| Change the preference by clicking on the radio button | The theme is changed | Passed |

### 3. Logout test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Login with valid credentials | user navigated to the home page | - |
| Click the settings button in the bottom navigation bar | user navigated to the settings screen | - |
| Click on the logout button below the page | user navigated to login screen | Passed |

## REPORT

### 1. Report user test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click one space on the home screen | user navigated to the space screen | - |
| Click on the collaborators button on the screen | A dialog contains list of users is shown on the screen | - |
| Click one user from the list | User navigated to the clicked user's profile | - |
| Profile data is loaded successfully | - | - |
| Click on the "Report" button/text at the top right of the profile screen | - | - |
| The report's reasons are retrieved from the service | Report reason dropdown filled with retrieved reasons | - |
| Select one reason from the list | - | - |
| click submit report button | The report sent message is shown as a toast message on the screen | Passed |

### 2. Failed to report user test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click one space on the home screen | user navigated to the space screen | - |
| Click on the collaborators button on the screen | A dialog contains list of users is shown on the screen | - |
| Click one user from the list | User navigated to the clicked user's profile | - |
| Profile data is loaded successfully | - | - |
| Click on the "Report" button/text at the top right of the profile screen | - | - |
| The report's reasons are retrieved from the service | Report reason dropdown filled with retrieved reasons | - |
| Select one reason from the list | - | - |
| click submit report button | The error message is shown as "Failed to submit report" | Passed |

### 3. Report user failure to retrieve reasons test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click one space on the home screen | user navigated to the space screen | - |
| Click on the collaborators button on the screen | A dialog contains list of users is shown on the screen | - |
| Click one user from the list | User navigated to the clicked user's profile | - |
| Profile data is loaded successfully | - | - |
| Click on the "Report" button/text at the top right of the profile screen | - | - |
| The report's reasons could not be retrieved from the service | The error message is shown as "Failed to load report reasons" | Passed |

### 4. Report space test steps

| STEP                                             | EXPECTED BEHAVIOR | RESULT |
|--------------------------------------------------|-------------------|--------|
| Open the application                             | Login screen displayed | - |
| Log in with valid credentials                    | user navigated to the home page | - |
| Click one space on the home screen               | user navigated to the space screen | - |
| Click the menu icon (three dots) at the top right | dropdown menu opens | - |
| Click "Report Space" from the menu               | The report dialog appears on the screen | - |
| Click the report reason dropdown                 | drop down opens with available options | - |
| Click on the "Submit Report" button              | The report is sent to the service | - |
| - | The success message is shown on the screen as a toast message | Passed |

### 5. Failed to report space test steps

| STEP                                             | EXPECTED BEHAVIOR                           | RESULT |
|--------------------------------------------------|---------------------------------------------|--------|
| Open the application                             | Login screen displayed                      | - |
| Log in with valid credentials                    | user navigated to the home page             | - |
| Click one space on the home screen               | user navigated to the space screen          | - |
| Click the menu icon (three dots) at the top right | dropdown menu opens                         | - |
| Click "Report Space" from the menu               | The report dialog appears on the screen     | - |
| Click the report reason dropdown                 | drop down opens with available options      | - |
| Click on the "Submit Report" button              | The report could not be sent to the service | - |
| - | An error message is shown on the screen with the message “Failed to submit report.”| Passed |

### 6. Get report space reasons test steps

| STEP                                              | EXPECTED BEHAVIOR | RESULT |
|---------------------------------------------------|-------------------|------|
| Open the application                              | Login screen displayed | - |
| Log in with valid credentials                     | user navigated to the home page | - |
| Click one space on the home screen                | user navigated to the space screen | - |
| Click the menu icon (three dots) at the top right | dropdown menu opens | - |
| Click "Report Space" from the menu                | The report dialog appears on the screen | - |
| - | reasons retrieved from the service | - |
| Click the report reason dropdown               | drop down opens with available options | Passed |


### 7. Failed to get report space reasons test steps

| STEP                                             | EXPECTED BEHAVIOR | RESULT |
|--------------------------------------------------|-------------------|------|
| Open the application                             | Login screen displayed | - |
| Log in with valid credentials                    | user navigated to the home page | - |
| Click one space on the home screen               | user navigated to the space screen | - |
| Click the menu icon (three dots) at the top right | dropdown menu opens | - |
| Click "Report Space" from the menu               | The report dialog appears on the screen | - |
| - | Reasons could not be retrieved from the service | - |
| - | An empty dropdown list for the report will be seen, and reporting will not be available| Passed |

### 8. Report node test steps

| STEP                                             | EXPECTED BEHAVIOR | RESULT |
|--------------------------------------------------|----------------------------------------|---|
| Open the application                             | Login screen displayed | - |
| Log in with valid credentials                    | user navigated to the home page | - |
| Click one space on the home screen               | user navigated to the space screen | - |
| Click on a node in the list                      | Space Node Details screen is displayed | - |
| Click the menu icon (three dots) at the top right | dropdown menu opens | - |
| Click "Report Node" from the menu                | The report dialog appears on the screen | - |
| Click the report reason dropdown                 | drop down opens with available options | - |
| Click on the "Submit Report" button              | The report is sent to the service | - |
| - | The success message is shown on the screen as a toast message | Passed |

### 9. Failed to report node test steps

| STEP                                             | EXPECTED BEHAVIOR | RESULT |
|--------------------------------------------------|----------------------------------------|---|
| Open the application                             | Login screen displayed | - |
| Log in with valid credentials                    | user navigated to the home page | - |
| Click one space on the home screen               | user navigated to the space screen | - |
| Click on a node in the list                      | Space Node Details screen is displayed | - |
| Click the menu icon (three dots) at the top right | dropdown menu opens | - |
| Click "Report Node" from the menu                | The report dialog appears on the screen | - |
| Click the report reason dropdown                 | drop down opens with available options | - |
| Click on the "Submit Report" button              | The report could not be sent to the service | - |
| - | An error message is shown on the screen with the message “Failed to submit report.” | Passed |


### 10. Get report node reasons test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|---|----------------------------------------|---|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click one space on the home screen | user navigated to the space screen | - |
| Click on a node in the list | Space Node Details screen is displayed | - |
| Click the menu icon (three dots) at the top right | dropdown menu opens | - |
| Click "Report Node" from the menu | The report dialog appears on the screen | - |
| - | reasons retrieved from the service | - |
| Click the report reason dropdown | drop down opens with available options | Passed |


## CREATE SPACE

### 1. Create space with no tags and location test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click one Create Space button on the home screen | user navigated to the create space screen | - |
| Enter space title: "Quantum Computing Applications" | - | - |
| Enter space description: "Exploring practical applications of quantum computing..." | - | - |
| Click on create space button | User directed to space details screen | Passed |

### 2. Create space failure test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click the Create Space button on the home screen | The user navigated to the create space screen | - |
| Enter space title: "Quantum Computing Applications." | - | - |
| Enter space description: "Exploring practical applications of quantum computing..." | - | - |
| Click on create space button | space could not be created | - |
| - | The error message is shown as "Failed to create space." | Passed |

### 3. The tag search button should be disabled when the query is empty test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click the Create Space button on the home screen | The user navigated to the create space screen | - |
| Click on the "Add Tags with Wikidata" button | The search text box is shown on the screen | - |
| - | The search button is shown on the screen | - |
| leave the field empty | The search button should be disabled | Passed |

### 4. The tag search button should be disabled when the query is blank test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click one Create Space button on the home screen | user navigated to the create space screen | - |
| Click on "Add Tags with wikidata" button | The search text box is shown on the screen | - |
| - | The search button is shown on the screen | - |
| Type "     " | The search button should be disabled | Passed |

### 5. The tag search button should be enabled when the query is valid test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click one Create Space button on the home screen | user navigated to the create space screen | - |
| Click on "Add Tags with wikidata" button | The search text box is shown on the screen | - |
| - | The search button is shown on the screen | - |
| Type "technology" | The search button should be enabled | - |
| Click on the search button | The service call is triggered, and a loading dialog is shown to the user | - |
| - | Results are listed below the search button | Passed |

### 6. The tag search result is empty test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click one Create Space button on the home screen | user navigated to the create space screen | - |
| Click on "Add Tags with wikidata" button | The search text box is shown on the screen | - |
| - | The search button is shown on the screen | - |
| Type "111111111111888" | The search button should be enabled | - |
| Click on the search button | The service call is triggered, and a loading dialog is shown to the user | - |
| - | No result found, no tag list shown on screen | Passed |

### 7. The tag search should be cleared when tag selected test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click one Create Space button on the home screen | user navigated to the create space screen | - |
| Click on "Add Tags with wikidata" button | The search text box is shown on the screen | - |
| - | The search button is shown on the screen | - |
| Type "technology" | The search button should be enabled | - |
| Click on the search button | The service call is triggered, and a loading dialog is shown to the user | - |
| - | Results are listed below the search button | - |
| Select one item from the list | search text is cleared, search button is disabled, tag is added to the Tags section | Passed |

### 8. Delete added tag test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click the Create Space button on the home screen | The user navigated to the create space screen | - |
| Click on the "Add Tags with Wikidata" button | The search text box is shown on the screen | - |
| - | The search button is shown on the screen | - |
| Type "technology" | The search button should be enabled | - |
| Click on the search button | The service call is triggered, and a loading dialog is shown to the user | - |
| - | Results are listed below the search button | - |
| Select one item from the list | search text is cleared, search button is disabled, tag is added to the Tags section | - |
| Click on the trash icon on the added tag item card | The tag is deleted | Passed |

### 9. Hiding Wikidata tag search test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click the Create Space button on the home screen | The user navigated to the create space screen | - |
| Click on the "Add Tags with Wikidata" button | The search text box is shown on the screen | - |
| - | The search button is shown on the screen | - |
| Click on the "Hide Tag Search" button | The text box is hidden, and the search button is hidden | - |
| - | The button text is changed to "Add Tags with Wikidata." | Passed |

## SPACE DETAILS

### 1. Seeing space details and discussions successfully test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click on a space on the home screen | The user navigated to the space details screen | - |
| - | space details are fetched from the service | - |
| - | space discussions are fetched from the service | - |
| - | All details are loaded an shown on screen | Passed |

### 2. Could not seeing space details and discussions due to api error test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click on a space on the home screen | The user navigated to the space details screen | - |
| - | Space details could not be fetched from the service | - |
| - | space discussions could not be fetched from the service | - |
| - | Related error message is shown on error dialog on screen | Passed |

### 3. Add discussion to space test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click on a space that you enrolled in on the home screen | The user navigated to the space details screen | - |
| Scroll to the "Join Discussion" section at the bottom | Discussion edit text box is seen | - |
| Enter a discussion text in the comment input field | - | - |
| Click the "Share" button | - | - |
| - | Discussion is added | - |
| - | The newly added discussion is seen on top of the discussions | Passed |

### 4. Failure in adding discussion to the space test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click on a space that you enrolled in on the home screen | The user navigated to the space details screen | - |
| Scroll to the "Join Discussion" section at the bottom | Discussion edit text box is seen | - |
| Enter a discussion text in the comment input field | - | - |
| Click the "Share" button | - | - |
| - | Discussion could not be added | - |
| - | An error dialog is shown on screen with the message "Failed to add discussion." | Passed |

### 5. Enrolling in a space test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click on a space that you are not enrolled in on the home screen | The user navigated to the space details screen | - |
| Click the "Join Space" button at the top of the screen | - | - |
| - | user joins the space and becomes a collaborator | - |
| - | The screen is refreshed | Passed |

### 6. Failed to enroll in the space test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click on a space that you are not enrolled in on the home screen | The user navigated to the space details screen | - |
| Click the "Join Space" button at the top of the screen | - | - |
| - | The user could not join the space | - |
| - | An error dialog is shown on screen with the error message "Join failed." | Passed |

### 7. Leaving a space test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click on a space that you are enrolled in on the home screen | The user navigated to the space details screen | - |
| Click the "Leave Space" button at the top of the screen | - | - |
| - | The user leaves the space and is removed from the collaborators list | - |
| - | The screen is refreshed | Passed |

### 8. Failed to leave a space test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click on a space that you are enrolled in on the home screen | The user navigated to the space details screen | - |
| Click the "Leave Space" button at the top of the screen | - | - |
| - | The user could not leave the space | - |
| - | An error dialog is shown on screen with the error message "Leave failed." | Passed |

### 9. Deleting a space test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click on a space that you are enrolled in on the home screen | The user navigated to the space details screen | - |
| Click the menu icon (three dots) at the top right | dropdown menu opens | - |
| Click "Delete Space" from the menu | Confirmation dialog opens on the screen | - |
| Click the "Delete Space" button in the confirmation dialog | Dialog is closed | - |
| - | The loading dialog is shown during api process | - |
| - | Space is deleted, and the user is navigated to the home screen | Passed |

### 10. Failed to delete a space test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click on a space that you are enrolled in on the home screen | The user navigated to the space details screen | - |
| Click the menu icon (three dots) at the top right | dropdown menu opens | - |
| Click "Delete Space" from the menu | Confirmation dialog opens on the screen | - |
| Click the "Delete Space" button in the confirmation dialog | Dialog is closed | - |
| - | The loading dialog is shown during api process | - |
| - | Space could not be deleted, and the user stays on the same page | - |
| - | An error dialog is shown on screen with a message "Delete failed." | Passed |

### 11. Adding a vote on the discussion in the space test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click on a space that you are enrolled in on the home screen | The user navigated to the space details screen | - |
| Scroll to the Discussion section | - | - |
| Click the upvote or downvote button on a discussion | - | - |
| - | upvote/downvote icon becomes blue, vote count increases | passed |

### 12. Failed to add a vote on the discussion in the space test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click on a space that you are enrolled in on the home screen | The user navigated to the space details screen | - |
| Scroll to the Discussion section | - | - |
| Click the upvote or downvote button on a discussion | - | - |
| - | The vote could not be added, and the error "Vote failed" is shown in the error dialog to the user | passed |

## HOME SCREEN

### 1. Loading all trending spaces test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| - | The loading dialog is shown while loading the spaces | - |
| - | All retrieved spaces are shown in cards on the screen | Passed |

### 2. Loading all new spaces test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click on the new tab on the screen | - | - |
| - | The loading dialog is shown while loading the spaces | - |
| - | All retrieved spaces are shown in cards on the screen | Passed |

### 3. Failed to load all trending spaces test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| - | The loading dialog is shown while loading the spaces | - |
| - | Spaces could not be loaded | - |
| - | An error dialog is shown on screen with the service response about the issue | Passed |

### 4. Failed to load all new spaces test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| - | The loading dialog is shown while loading the spaces | - |
| - | Spaces could not be loaded | - |
| - | An error dialog is shown on screen with the service response about the issue | Passed |

### 5. Search spaces test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| - | The loading dialog is shown while loading the spaces | - |
| - | All retrieved spaces are shown in cards on the screen | - |
| Enter a search query in the search bar | text-based search begins (tags, descriptions, titles) | - |
| - | Matching spaces are listed on screen | Passed |

### 6. Join space test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| - | The loading dialog is shown while loading the spaces | - |
| - | All retrieved spaces are shown in cards on the screen | - |
| Click the Join space button on a space card | user joins the space | - |
| - | user is navigated to the space details | Passed |

### 7. Failed to join space test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| - | The loading dialog is shown while loading the spaces | - |
| - | All retrieved spaces are shown in cards on the screen | - |
| Click the Join space button on a space card | The user could not join the space | - |
| - | The error message "Join failed" is shown inside the error dialog to the user | Passed |

### 8. Leave space test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| - | The loading dialog is shown while loading the spaces | - |
| - | All retrieved spaces are shown in cards on the screen | - |
| Click the Leave space button on a space card | user leaves the space | - |
| - | user stays in the same page | Passed |

### 9. Failed to leave space test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| - | The loading dialog is shown while loading the spaces | - |
| - | All retrieved spaces are shown in cards on the screen | - |
| Click the leave space button on a space card | The user could not leave the space | - |
| - | The error message "Leave failed" is shown inside the error dialog to the user | Passed |

### 10. See space details test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| - | The loading dialog is shown while loading the spaces | - |
| - | All retrieved spaces are shown in cards on the screen | - |
| Click on one of the space cards | User navigated to the space details screen | Passed |

## SPACE NODES

### 1. Loading all nodes of the space test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click on one of the space cards | User navigated to the space details screen | - |
| Click the "See Space Graph" button | The user navigated to the space nodes screen | - |
| - | Nodes are retrieved from the service | - |
| - | The loading dialog is shown on screen while the request is in progress | - |
| - | The retrieved nodes is listen on the screen | Passed |

### 2. Failed to load all nodes of the space test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click on one of the space cards | User navigated to the space details screen | - |
| Click the "See Space Graph" button | The user navigated to the space nodes screen | - |
| - | Nodes could not be retrieved from the service | - |
| - | The loading dialog is shown on screen while the request is in progress | - |
| - | An error dialog is shown on screen with the message "Failed to load nodes." | Passed |

### 3. Searching nodes of the space test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click on one of the space cards | User navigated to the space details screen | - |
| Click the "See Space Graph" button | The user navigated to the space nodes screen | - |
| - | Nodes are retrieved from the service | - |
| - | The loading dialog is shown on screen while the request is in progress | - |
| - | The retrieved nodes is listen on the screen | - |
| Enter a search query in the search bar | Nodes are filtered with the search query (node name, node location) | - |
| - | The resulting list is shown on screen | Passed |

### 4. Ordering the nodes of the space with respect to the date_asc test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click on one of the space cards | User navigated to the space details screen | - |
| Click the "See Space Graph" button | The user navigated to the space nodes screen | - |
| - | Nodes are retrieved from the service | - |
| - | The loading dialog is shown on screen while the request is in progress | - |
| - | The retrieved nodes is listen on the screen | - |
| Click the sort/filter icon button at the top right | Sort dropdown opens | - |
| Select "Date (Oldest First)" from the dropdown | Nodes are ordered by their creation date | Passed |

### 5. Ordering the nodes of the space with respect to the date_desc test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click on one of the space cards | User navigated to the space details screen | - |
| Click the "See Space Graph" button | The user navigated to the space nodes screen | - |
| - | Nodes are retrieved from the service | - |
| - | The loading dialog is shown on screen while the request is in progress | - |
| - | The retrieved nodes is listen on the screen | - |
| Click the sort/filter icon button at the top right | Sort dropdown opens | - |
| Select "Date (Newest First)" from the dropdown | Nodes are ordered by their creation date | Passed |

## SPACE NODE DETAILS

### 1. Getting node details test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click on one of the space cards | User navigated to the space details screen | - |
| Click the "See Space Graph" button | The user navigated to the space nodes screen | - |
| - | Nodes are retrieved from the service | - |
| - | The loading dialog is shown on screen while the request is in progress | - |
| - | The retrieved nodes are listed on the screen | - |
| Click see details button on a node | The user navigated to the node details screen | - |
| - | Node details are fetched from the service | - |
| - | The loading dialog is shown while retrieving the details | - |
| - | Retrieved details are shown on screen | Passed |

### 2. Failed to get node details test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click on one of the space cards | User navigated to the space details screen | - |
| Click the "See Space Graph" button | The user navigated to the space nodes screen | - |
| - | Nodes are retrieved from the service | - |
| - | The loading dialog is shown on screen while the request is in progress | - |
| - | The retrieved nodes are listed on the screen | - |
| Click see details button on a node | The user navigated to the node details screen | - |
| - | Node details could not be fetched from the service | - |
| - | The loading dialog is shown while retrieving the details | - |
| - | An error dialog is shown on screen with the message "Failed to get node details." | Passed |

### 3. Delete node test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click on one of the space cards | User navigated to the space details screen | - |
| Click the "See Space Graph" button | The user navigated to the space nodes screen | - |
| Click see details button on a node | The user navigated to the node details screen | - |
| Click the menu icon (three dots) at the top right | The node options dropdown opens | - |
| Click "Delete Node" from the menu | The delete confirmation dialog appears | - |
| Confirm deletion | node deleted, and user navigated to the node list screen | Passed |

### 4. Failed to delete node test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click on one of the space cards | User navigated to the space details screen | - |
| Click the "See Space Graph" button | The user navigated to the space nodes screen | - |
| Click see details button on a node | The user navigated to the node details screen | - |
| Click the menu icon (three dots) at the top right | The node options dropdown opens | - |
| Click "Delete Node" from the menu | The delete confirmation dialog appears | - |
| Confirm deletion | The node could not be deleted, and the user stays on the same screen | Passed |

### 5. Searching for a node property test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click on one of the space cards | User navigated to the space details screen | - |
| Click the "See Space Graph" button | The user navigated to the space nodes screen | - |
| Click see details button on a node | The user navigated to the node details screen | - |
| - | Retrieved details are shown on screen | - |
| Scroll down to the "Edit Node Properties" tab | - | - |
| Type "instance of" in the search box | The search result is shown inside the box | Passed |

### 6. Adding a new property to the node test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click on one of the space cards | User navigated to the space details screen | - |
| Click the "See Space Graph" button | The user navigated to the space nodes screen | - |
| Click see details button on a node | The user navigated to the node details screen | - |
| - | Retrieved details are shown on screen | - |
| Scroll down to the "Edit Node Properties" tab | - | - |
| Type "instance of" in the search box | The search result is shown inside the box | - |
| Check the box next to the property name | The box is checked | - |
| Click on the "Save Property" button | Property is added and is shown on the Node Properties tab | Passed |

### 7. Failed to add a new property to the node test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click on one of the space cards | User navigated to the space details screen | - |
| Click the "See Space Graph" button | The user navigated to the space nodes screen | - |
| Click see details button on a node | The user navigated to the node details screen | - |
| - | Retrieved details are shown on screen | - |
| Scroll down to the "Edit Node Properties" tab | - | - |
| Type "instance of" in the search box | The search result is shown inside the box | - |
| Check the box next to the property name | The box is checked | - |
| Click on the "Save Property" button | Property could not be added | - |
| - | An error message is shown on error dialog on the screen | Passed |

### 8. Deleting a new property from the node test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click on one of the space cards | User navigated to the space details screen | - |
| Click the "See Space Graph" button | The user navigated to the space nodes screen | - |
| Click see details button on a node | The user navigated to the node details screen | - |
| - | Retrieved details are shown on screen | - |
| Scroll down to the "Node Properties" tab | - | - |
| Click on the trash icon next to the property | The property is deleted from the node | - |
| - | The success message is shown below the screen as a toast message | Passed |

### 9. Failed to delete a new property from the node test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click on one of the space cards | User navigated to the space details screen | - |
| Click the "See Space Graph" button | The user navigated to the space nodes screen | - |
| Click see details button on a node | The user navigated to the node details screen | - |
| - | Retrieved details are shown on screen | - |
| Scroll down to the "Node Properties" tab | - | - |
| Click on the trash icon next to the property | The property could not be deleted from the node | - |
| - | An error message is shown on error dialog on the screen | Passed |

### 10. Update node location test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click on one of the space cards | User navigated to the space details screen | - |
| Click the "See Space Graph" button | The user navigated to the space nodes screen | - |
| Click see details button on a node | The user navigated to the node details screen | - |
| - | Retrieved details are shown on screen | - |
| Click on the "Edit Location" button | Location Dialog opens | - |
| Select the country "Turkey" from the dropdown list | The country is selected | - |
| Select the city "Istanbul" from the dropdown list | The city is selected | - |
| Click the "Get Coordinates from Address" button | Coordinates are retrieved from the service | - |
| Click the "Save Changes" button | Location is updated and shown on the node details screen | Passed |

### 11. Get node connections test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click on one of the space cards | User navigated to the space details screen | - |
| Click the "See Space Graph" button | The user navigated to the space nodes screen | - |
| Click see details button on a node | The user navigated to the node details screen | - |
| - | Retrieved details are shown on screen | - |
| Click the "Connections" tab | User navigated to the node connections screen | - |
| - | Node connections are retrieved from the service | - |
| - | The loading dialog is shown on screen while retrieving the connections | - |
| - | Retrieved results are shown on screen | Passed |

### 12. See edge details test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click on one of the space cards | User navigated to the space details screen | - |
| Click the "See Space Graph" button | The user navigated to the space nodes screen | - |
| Click see details button on a node | The user navigated to the node details screen | - |
| - | Retrieved details are shown on screen | - |
| Click the "Connections" tab | User navigated to the node connections screen | - |
| - | Node connections are retrieved from the service | - |
| - | The loading dialog is shown on screen while retrieving the connections | - |
| - | Retrieved results are shown on screen | - |
| Click the "See details" button for an edge | Edge details are retrieved from the service | - |
| - | The loading dialog is shown on screen while retrieving the edge details | - |
| - | Edge details are shown on screen | Passed |

### 13. Failed to retrieve edge details test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click on one of the space cards | User navigated to the space details screen | - |
| Click the "See Space Graph" button | The user navigated to the space nodes screen | - |
| Click see details button on a node | The user navigated to the node details screen | - |
| - | Retrieved details are shown on screen | - |
| Click the "Connections" tab | User navigated to the node connections screen | - |
| Click the "See details" button for an edge | Edge details could not be retrieved from the service | - |
| - | An error message is shown on error dialog on the screen | Passed |

### 14. Update edge details test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click on one of the space cards | User navigated to the space details screen | - |
| Click the "See Space Graph" button | The user navigated to the space nodes screen | - |
| Click see details button on a node | The user navigated to the node details screen | - |
| Click the "Connections" tab | User navigated to the node connections screen | - |
| Click the "See details" button for an edge | Edge details are retrieved from the service | - |
| Change edge label | Wiki search is being done in every change | - |
| - | Matched results are listed below the edit text box | - |
| Select an option from the list | edge label changed | - |
| Change edge direction | button color and text direction changed | - |
| Click the "Update Edge Details" button | The success message is shown on the screen as a toast message | Passed |

### 15. Delete edge test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click on one of the space cards | User navigated to the space details screen | - |
| Click the "See Space Graph" button | The user navigated to the space nodes screen | - |
| Click see details button on a node | The user navigated to the node details screen | - |
| Click the "Connections" tab | User navigated to the node connections screen | - |
| Click the "See details" button for an edge | Edge details are retrieved from the service | - |
| Click the menu icon (three dots) at the top right | Edge options open as a dropdown | - |
| Click the "Delete Edge" button | Confirm deletion opens on the screen | - |
| Click the "Yes" button | edge deleted | - |
| - | User is directed to the edge list screen | Passed |

## ADD NODE

### 1. Add node test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click on one of the space cards that you enrolled in | User navigated to the space details screen | - |
| Click the "See Space Graph" button | The user navigated to the space nodes screen | - |
| Click the "Add Node" button at the top right corner | The user navigated to the add new node screen | - |
| Enter a search query in the "Search for entity" field (for example, "Galatasaray") | Search button enabled | - |
| Click the "Search" button | The loading dialog is shown on screen while the search is in progress | - |
| Select one of the options listed below the search edit text box | The selected entity text area appears on the screen | - |
| - | Related properties are shown on screen for the selected entity | - |
| Select related and available properties for the node | selected properties has checked box next to them | - |
| Click the "Create Node" button | The loading dialog is shown on the screen while the service process is being done | - |
| - | Node added to the space, and the user navigated to the node list screen | Passed |

### 2. Add node with connection test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click on one of the space cards that you enrolled in | User navigated to the space details screen | - |
| Click the "See Space Graph" button | The user navigated to the space nodes screen | - |
| Click the "Add Node" button at the top right corner | The user navigated to the add new node screen | - |
| Enter a search query in the "Search for entity" field (for example, "Galatasaray") | Search button enabled | - |
| Click the "Search" button | The loading dialog is shown on screen while the search is in progress | - |
| Select one of the options listed below the search edit text box | The selected entity text area appears on the screen | - |
| - | Related properties are shown on screen for the selected entity | - |
| Select related and available properties for the node | selected properties has checked box next to them | - |
| Click on the "Select a node" box | Other nodes in the space will be listed in the shown dropdown | - |
| Select one node to connect with the current node | The selected node name is written in the box | - |
| Select the direction of the added connection | The button color and text are changed with respect to the selected direction | - |
| Type edge label | Wiki search is being done on each character change | - |
| Select one of the options from the result list for the edge label | The edge label is written on the label text box | - |
| Click the "Create Node" button | The loading dialog is shown on the screen while the service process is being done | - |
| - | Node added to the space, and the user navigated to the node list screen | Passed |

### 3. Add node with location test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click on one of the space cards that you enrolled in | User navigated to the space details screen | - |
| Click the "See Space Graph" button | The user navigated to the space nodes screen | - |
| Click the "Add Node" button at the top right corner | The user navigated to the add new node screen | - |
| Enter a search query in the "Search for entity" field (for example, "Galatasaray") | Search button enabled | - |
| Click the "Search" button | The loading dialog is shown on screen while the search is in progress | - |
| Select one of the options listed below the search edit text box | The selected entity text area appears on the screen | - |
| - | Related properties are shown on screen for the selected entity | - |
| Select related and available properties for the node | selected properties has checked box next to them | - |
| Click the "Add Location" button | The location dialog is shown on the screen | - |
| Select country "Turkey." | The selected country is written in the box | - |
| Select City as "İstanbul" | The selected city is written in the box | - |
| Click the "Get Coordinates from Address" button | Address details retrieved from the service | - |
| Click the "Save" button | Location is saved | - |
| Click the "Create Node" button | The loading dialog is shown on the screen while the service process is being done | - |
| - | Node added to the space, and the user navigated to the node list screen | Passed |

### 4. Failed to add node test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click on one of the space cards that you enrolled in | User navigated to the space details screen | - |
| Click the "See Space Graph" button | The user navigated to the space nodes screen | - |
| Click the "Add Node" button at the top right corner | The user navigated to the add new node screen | - |
| Enter a search query in the "Search for entity" field (for example, "Galatasaray") | Search button enabled | - |
| Click the "Search" button | The loading dialog is shown on screen while the search is in progress | - |
| Select one of the options listed below the search edit text box | The selected entity text area appears on the screen | - |
| - | Related properties are shown on screen for the selected entity | - |
| Select related and available properties for the node | selected properties has checked box next to them | - |
| Click the "Create Node" button | The loading dialog is shown on the screen while the service process is being done | - |
| - | Node could not be added to the space, and the user stays on the same screen | - |
| - | An error dialog is shown on the screen with the message "Node creation failed." | Passed |

## ACTIVITY STREAM

### 1. Load activity stream test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click the "Activity Stream" option in the bottom navigation bar | The user navigated to the activity stream screen | - |
| - | activity stream fetches the activities | - |
| - | The loading dialog is shown on the screen while handling the fetch operation | - |
| - | Retrieved activities are listed on the screen | Passed |

### 2. Failed to load activity stream test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click the "Activity Stream" option in the bottom navigation bar | The user navigated to the activity stream screen | - |
| - | activity stream fetches the activities | - |
| - | The loading dialog is shown on the screen while handling the fetch operation | - |
| - | Activities could not be retrieved | - |
| - | An error dialog is shown on the screen with the message "Network error." | Passed |

### 3. No activity found test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click the "Activity Stream" option in the bottom navigation bar | The user navigated to the activity stream screen | - |
| - | activity stream fetches the activities | - |
| - | The loading dialog is shown on the screen while handling the fetch operation | - |
| - | Zero activity found | - |
| - | "No activities found" message is displayed on the screen | Passed |

### 4. Refreshing the activity stream screen test steps

| STEP | EXPECTED BEHAVIOR | RESULT |
|------|-------------------|--------|
| Open the application | Login screen displayed | - |
| Log in with valid credentials | user navigated to the home page | - |
| Click the "Activity Stream" option in the bottom navigation bar | The user navigated to the activity stream screen | - |
| - | activity stream fetches the activities | - |
| - | The loading dialog is shown on the screen while handling the fetch operation | - |
| - | Retrieved activities are listed on the screen | - |
| Click the "Refresh" button at the top right of the screen | Fetching activities from the service | - |
| - | The loading dialog is shown on the screen while fetching the activities | - |
| - | Refreshed activities are loaded and shown on the screen | Passed |
