<h2><strong>Test Cases for Registration and Login Functionality</strong></h2>
<h3><strong>Test Scenario 1.1.1: Users shall be able to register to the system with a unique e-mail, unique username, and password.</strong></h3>

Step | Instructions | Expected | Result | Notes
-- | -- | -- | -- | --
1 | Navigate to the application homepage | Registration page is accessible | Pass ✅ | Verify page loads correctly
2 | Click on "Register" button at the bottom | Registration form is displayed | Pass ✅ | Form should show all required fields
3 | Enter a unique username: "testuser123" | Username field accepts input | Pass ✅ | Username should be alphanumeric
4 | Enter a unique email address: "testuser123@example.com" | Email field accepts input | Pass ✅ | Email format should be validated
5 | Enter a password: "TestPass123!” | Password field accepts input | Pass ✅ | Password should be masked
6 | Fill in all other required fields (profession, date of birth, location) | All fields accept input | Pass ✅ | Verify all required fields are present
7 | Click "Register" button | Registration is successful | Pass ✅ | Success message should appear
8 | Attempt to register with the same username | Error message displayed | Pass ✅ | Should show "A user with that username already exists."
9 | Attempt to register with the same email | Error message displayed | Fail ❌ | Should show "Email already exists"
10 | Attempt to register with an invalid email format | Error message displayed | Pass ✅ | Should validate email format


<!-- notionvc: 816e0d6d-8603-4905-8337-5e94b9e3db9c -->## **Test Cases for Registration and Login Functionality**

### **Test Scenario 1.1.1: Users shall be able to register to the system with a unique e-mail, unique username, and password.**

| Step | Instructions | Expected | Result | Notes |
| --- | --- | --- | --- | --- |
| 1 | Navigate to the application homepage | Registration page is accessible | Pass ✅ | Verify page loads correctly |
| 2 | Click on "Register" button at the bottom | Registration form is displayed | Pass ✅ | Form should show all required fields |
| 3 | Enter a unique username: "testuser123" | Username field accepts input | Pass ✅ | Username should be alphanumeric |
| 4 | Enter a unique email address: "[[testuser123@example.com](mailto:testuser123@example.com)](mailto:testuser123@example.com)" | Email field accepts input | Pass ✅ | Email format should be validated |
| 5 | Enter a password: "TestPass123!” | Password field accepts input | Pass ✅ | Password should be masked |
| 6 | Fill in all other required fields (profession, date of birth, location) | All fields accept input | Pass ✅ | Verify all required fields are present |
| 7 | Click "Register" button | Registration is successful | Pass ✅ | Success message should appear |
| 8 | Attempt to register with the same username | Error message displayed | Pass ✅ | Should show "A user with that username already exists." |
| 9 | Attempt to register with the same email | Error message displayed | Fail ❌ | Should show "Email already exists" |
| 10 | Attempt to register with an invalid email format | Error message displayed | Pass ✅ | Should validate email format |

### **Test Scenario 1.1.2: As part of the registration, users shall be required to provide their profession/work title and their current location.**

| Step | Instructions | Expected | Result | Notes |
| --- | --- | --- | --- | --- |
| 1 | Navigate to registration page | Registration form is displayed | Pass ✅ | Form should be visible |
| 2 | Fill in username, email, and password | Fields accept input | Pass ✅ | Basic fields work correctly |
| 3 | Leave profession field empty | Profession field is required | Pass ✅ | Field should be marked as required |
| 4 | Leave location fields empty | Location is required | Pass ✅ | Location should be required |
| 5 | Enter profession: "Software Engineer” | Profession field accepts input | Pass ✅ | Should accept text input |
| 6 | Select country from dropdown | Country dropdown works | Pass ✅ | Should show list of countries |
| 7 | Select city from dropdown | City dropdown populated based on country | Pass ✅ | Cities should load after country selection |
| 8 | Fill all required fields including profession and location | Form submission allowed | Pass ✅ | Registration should proceed |

### **Test Scenario 1.1.3: The system shall capture location data in a structured GeoLocation format (e.g., latitude, longitude, or standardized place name).**

| Step | Instructions | Expected | Result | Notes |
| --- | --- | --- | --- | --- |
| 1 | Navigate to registration page | Registration form is displayed | Pass ✅ | Form should be visible |
| 2 | Allow browser geolocation permission | System attempts to get location | Pass ✅ | Browser should prompt for permission |
| 3 | Grant geolocation permission | Location is automatically filled | Pass ✅ | Latitude/longitude should be captured |
| 4 | Deny geolocation permission | Manual location selection appears | Pass ✅ | Country/city dropdowns should appear |
| 5 | Select country manually: "Turkey" | Country is selected | Pass ✅ | Country value is stored |
| 6 | Select city manually: "Istanbul" | City is selected | Pass ✅ | City value is stored |
| 7 | Complete registration with manual location | Location data is saved | Pass ✅ |  |
| 8 | Complete registration with geolocation | Coordinates are saved | Pass ✅ | Latitude and longitude should be stored |
| 9 | Check user profile after registration | Location is displayed correctly | Pass ✅ | Location should show in structured format |

### **Test Scenario 1.1.5: Users shall be able to log in using their e-mail and password.**

| Step | Instructions | Expected | Result | Notes |
| --- | --- | --- | --- | --- |
| 1 | Navigate to the application homepage | Homepage is displayed | Pass ✅ | Page should load correctly |
| 2 | Click on "Login" button | Login form is displayed | Pass ✅ | Login form should appear |
| 3 | Enter registered username: testuser123 | Username field accepts input | Pass ✅ |  |
| 4 | Enter correct password: TestPass123! | Password field accepts input | Pass ✅ | Password should be masked |
| 5 | Click "Login" button | User is logged in successfully | Pass ✅ | Should redirect to home page |
| 6 | Verify user is authenticated | User session is active | Pass ✅ | Token should be stored |
| 7 | Enter incorrect username | Error message displayed | Pass ✅ | Should show "Login failed. Please check your credentials." |
| 8 | Enter incorrect password | Error message displayed | Pass ✅ | Should show "Login failed. Please check your credentials." |
| 9 | Leave username field empty | Form validation error | Pass ✅ | Should show required field error |
| 10 | Leave password field empty | Form validation error | Pass ✅ | Should show required field error |

### **Test Scenario: Logout Functionality**

| Step | Instructions | Expected | Result | Notes |
| --- | --- | --- | --- | --- |
| 1 | Log in to the system | User is authenticated | Pass ✅ | User should be logged in |
| 2 | Click on username in header | Dropdown menu appears | Pass ✅ | Menu should show profile, admin (if applicable), logout |
| 3 | Click "Logout" button | User is logged out | Pass ✅ | Should redirect to login page |
| 4 | Verify authentication token is cleared | Token is removed | Pass ✅ | localStorage should be cleared |
| 5 | Verify user cannot access protected pages | Access is denied | Pass ✅ | Should redirect to login |
| 6 | Verify username is cleared from header | Username not displayed | Pass ✅ | Header should show login/register buttons |
| 7 | Verify user role data is cleared | Role data is removed | Pass ✅ | is_staff, is_superuser should be cleared |
| 8 | Attempt to access previous page after logout | Redirected to login | Pass ✅ | Should not allow access |