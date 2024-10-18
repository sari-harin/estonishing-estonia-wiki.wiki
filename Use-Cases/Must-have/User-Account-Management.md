## UC-4.1: Log In
| Use Case UC-4.1: | User Account Managment - Log In |
| ---------------- | -------------------------- |
| Related Requirements: | [FR-4.1](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Functional-requirements---High-level#must-have) |
| Related Issues: | #15, #28, #77, #78 |
| Related Designs: | [Login Page](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Designs#login-page) | 
| Initiating Actor:  | Registered user |
| Actor's Goal: | The user logs in to the system using either email, Google or Facebook account. |
| Participating Actors/ Systems: | External Authentication Providers (Facebook, Google) |
| Preconditions: | The user has created an account. |
| Postconditions: | The user is logged in successfully and is redirected to the home page. |
| Flow of Events for Main Success Scenario: | |
| -> | 1. The user navigates to the login page. |
| -> | 2. The user enters their email address and password and clicks the login button. |
| <- | 3. The system verifies the credentials by checking the database. |
| <- | 4. The system logs the user in and redirects them to the home page. | 
| Flow of Events for Extensions (Alternate Scenarios): | |
| 2.a Using Facebook/ Google account | |
| -> <br> <- <br> <- <br> <- | 2.a.1 The user chooses Facebook/ Google login <br> 2.a.2 The system redirects the user to the Facebook/ Google external authentication provider. <br> 2.a.3 The system receives validation by the Facebook/ Google external authentication provider. <br> 2.a.4 The system logs the user in and redirects them to the home page. |
| 4.a Invalid password | |
| <- <br> <- | 4.a.1 The system informs the user that the password is incorrect. <br> 4.a.2  The system prompts the user to re-enter loging credentials or use "forgot password" option. (UC-4.4: User Account Management - Reset Password) |
| 4.b Account not registered.
| <- <br> <- | 4.b.1 The system informs the user that the email is not associated with any account. <br> 4.b.2 The system provides a link to the sign-in and sign-up page, respectively. |

## UC-4.2: Log Out
| Use Case UC-4.2: | User Account Management - Log Out |
| ---------------- | -------------------------- |
| Related Requirements: | [FR-4.2](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Functional-requirements---High-level#must-have) |
| Related Issues: | #15, #29, #77, #78 |
| Related Designs: | [Any page](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Designs) |
| Initiating Actor:  | Registered user |
| Actor's Goal: | The user logs out of the system. |
| Participating Actors: | None |
| Preconditions: | The user is logged in. |
| Postconditions: | The user is successfully logged out and redirected to the previous page. |
| Flow of Events for Main Success Scenario: | |
| -> | 1. The user clicks on the logout button. |
| <- | 2. The system prompts the user to confirm the intent of logging out. |
| -> | 3. The user confirms the intent of logging out. |
| <- | 4. The system logs the user out and redirects them to the previous page. |
| Flow of Events for Extensions (Alternate Scenarios): | |
| 3.a Cancellation of logout | |
| -> <br> <- | 3.a.1 The user cancels the logout. <br> 3.a.2 The system redirects the user to the previous page. |

## UC-4.3: Updating Profile Information
| Use Case UC-4.3: | User Account Management - Updating Profile Information |
| ---------------- | -------------------------- |
| Related Requirements: | [FR-4.3](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Functional-requirements---High-level#must-have) |
| Related Issues: | #15, #30, #77, #78 |
| Related Designs: | [Profile Page](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Designs#profile-page) |
| Initiating Actor:  | Registered user |
| Actor's Goal: | The user changes the first or last name saved in the profile. |
| Participating Actors: | None |
| Preconditions: | The user is logged in. |
| Postconditions: | The users profile information is updated successfully. |
| Flow of Events for Main Success Scenario: | |
| -> | 1. The user selects the profile page. |
| <- | 2. The system displays the profile information. |
| -> | 3. The user clicks on 'change profile information'. |
| <- | 4. The system provides a form with editable first and last name. |
| -> | 5. The user edits either or both the first and last name, then clicks on 'update'. |
| <- | 6. The system updates the information in the database and displays the updated profile page. |
| Flow of Events for Extensions (Alternate Scenarios): | |
| 5.a Cancellation of update | |
| -> <br> <- | 5.a.1 The user cancels updating the profile information. <br> 5.a.2 The system displays the unchanged profile page. |

## UC-4.4: Reset Password
| Use Case UC-4.4: | User Account Management - Reset Password |
| ---------------- | -------------------------- |
| Related Requirements: | [FR-4.4](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Functional-requirements---High-level#must-have) |
| Related Issues: | #15, #31, #77, #78 |
| Related Designs: | [Login Page](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Designs#login-page) |
| Initiating Actor: | Registered user |
| Actor's Goal: | The user chooses a new password. |
| Participating Actors/ Systems: | User's email provider |
| Preconditions: | The user is registered and the system has prompted the user to use the "forgot password" option. |
| Postconditions: | The new password is saved in the database and the user is able to login with the new password. |
| Flow of Events for Main Success Scenario: | |
| -> | 1. The user selects the "forgot password" option. |
| <- | 2. The system prompts the user to confirm their email. |
| -> | 3. The user confirms the email address. |
| <- | 4. The system sends a link to the confirmed email address. |
| -> | 5. The user opens the link via their email provider. |
| <- | 6. The system directs the user to a form with two password fields (new password and repeat password). |
| -> | 7. The user types in a new password twice. |
| <- | 8. The system verifies that both passwords coincide. |
| <- | 9. The system redirects the user to the login page. |
| Flow of Events for Extensions (Alternate Scenarios): | |
| 3.a User does not confirm email address. |
| <- <br> -> | 3.a.1 The system prompts the user to update the email address <br> 3.a.2 The user updates the email adress in the corresponding field. <br> Continue with 2. |
| 5.a User does not open link within 24 hours | |
| <- | 5.a.1. The system keeps the old password in the database. |
| 8.a Password not coinciding | |
| <- <br> <- | 8.a.1 The system informs the user that passwords are not coinciding. <br> 8.a.2 The system prompts the user to adjust the passwords. |

## UC-4.5: Delete Account
| Use Case UC-4.5: | User Account Management - Delete Account |
| ---------------- | -------------------------- |
| Related Requirements: | [FR-4.5](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Functional-requirements---High-level#must-have) |
| Related Issues: | #15, #32, #77, #78 |
| Related Designs: | [Profile Page](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Designs#profile-page) |
| Initiating Actor:  | Registered user |
| Actor's Goal: | The user is able to delete their account. |
| Participating Actors: | None |
| Preconditions: | The user is registered and logged in. |
| Postconditions: | The user is logged out and their account is deleted from the database. The user is redirected to the home page. |
| Flow of Events for Main Success Scenario: | |
| -> | 1. The user navigates to the profile page. |
| <- | 2. The system displays the profile information and a "delete account" button. |
| -> | 3. The user clicks on "delete account". |
| <- | 4. The system asks for confirmation of the user's intent. |
| -> | 5. The user confirms their intent to delete the account. |
| <- | 6. The system logs out the user and deletes their account from the database. | 
| <- | 7. The system redirects the user to the home page. |
| Flow of Events for Extensions (Alternate Scenarios): | |
| 5.a Process termination by user | |
| -> <br> <- | 5.a.1 The user cancels the deletion process. <br> 5.a.2 The system redirects the user to the profile page. |

## UC-4.6: Change Password
| Use Case UC-4.6: | User Account Managment - Change Password |
| ---------------- | -------------------------- |
| Related Requirements: | [FR-4.6](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Functional-requirements---High-level#must-have) |
| Related Issues: | #15, #58, #77, #78 |
| Related Designs: | [Profile Page](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Designs#profile-page) |
| Initiating Actor:  | User |
| Actor's Goal: | The user wants to change their password via the profile page. |
| Participating Actors: | None |
| Preconditions: | The user is logged in. |
| Postconditions: | The old password is replaced by the new one in the database. |
| Flow of Events for Main Success Scenario: | |
| -> | 1. The user navigates to the profile page.|
| <- | 2. The system displays the profile information and a "change password" button. |
| -> | 3. The user clicks the "change password" button. |
| <- | 4. The system displays a form with two password fields (new password and repeat password). |
| -> | 5. The user types in a new password twice. |
| <- | 6. The system verifies that both passwords coincide. |
| -> | 7. The user confirms to change the password. |
| <- | 8. The system saves the new password to the database. |
| Flow of Events for Extensions (Alternate Scenarios): | |
| 6.a Passwords do not coincide | |
| <- <br> <- | 6.a.1 The system informs the user that passwords are not coinciding. <br> 6.a.2 The system prompts the user to adjust the passwords. |
| 7.a Process cancellation | |
| -> <br> <- | 7.a.1 The user cancels the process. <br> 7.a.2 The system closes the password form. |