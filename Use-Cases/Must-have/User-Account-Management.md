## UC-4.1: Log In
| Use Case UC-4.1: | User Account Managment - Log In |
| ---------------- | -------------------------- |
| Related Requirements: | As a registered user, I want to log in to the system so that I manage my bookmarked activities. |
| Related Issues: | #15, #28 |
| Initiating Actor:  | Registered user |
| Actor's Goal: | The user logs in to the system using either email, Google or Facebook account. |
| Participating Actors/ Systems: | External Authentication Providers (Facebook, Google) |
| Preconditions: | The user has created an account. |
| Postconditions: | The user is logged in successfully and is redirected to the home page. |
| Flow of Events for Main Success Scenario: | |
| -> | 1. The user navigates to the login page. |
| -> | 2. The user selects one of the login options (email, Facebook, Google). |
| Using email | |
| -> | 3. The user enters their email address and password and clicks the login button. |
| <- | 4. The system verifies the credentials by checking the database. |
| <- | 5. The system logs the user in and redirects them to the home page. | 
| Using Facebook/ Google account | |
| <- | 3. The system redirects the user to the Facebook/ Google external authentication provider. |
| <- | 4. The system receives validation by the Facebook/ Google external authentication provider. | 
| <- | 5. The system logs the user in and redirects them to the home page. | 
| Flow of Events for Extensions (Alternate Scenarios): | |
| Using email | |
| <- | 4.a Invalid password. <br> 4.a.1 The system informs the user that the password is incorrect. <br> 4.a.2  The system prompts the user to re-enter loging credentials or use "forgot password" option. (UC-4.4: User Account Management - Reset Password) |
| <- | 4.b Account not registered. <br> 4.b.1 The system informs the user that the email is not associated with any account. <br> 4.b.2 The system provides a link to the sign-in and sign-up page, respectively. |
| Using Facebook/ Google | |
| <- | 4.c Social login failure <br> 4.c.1 The system informs the user that social login failed due to invalid credentials. <br> 4.c.2 The system prompts the user to retry or use another login method. |

## UC-4.2: Log Out

## UC-4.3: Updating Profile Information

## UC-4.4: Reset Password

## UC-4.5: Delete Account