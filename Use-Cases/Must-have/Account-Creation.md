## **UC-3.1: Sign Up**

![UC3-1 diagram](uploads/fb7fc5c91e50e8df630e015ea437dcd6/UC3-1.png){width="455" height="207"}

| Use Case UC-3.1: | Account Creation - Sign Up |
| ---------------- | -------------------------- |
| Related Requirements: | [FR-3.1](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Functional-requirements---High-level#must-have) |
| Related Issues: | #6, #11, #12 |
| Related Designs: | [Sign Up Page](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Designs#sign-up-page) |
| Initiating Actor:  | User |
| Actor's Goal: | The user must have the possibility to sign up with different ways (mail, Facebook or Google account) in order to have its own personal account on the website. |
| Participating Actors: | None |
| Preconditions: | The user must have: <br> * A valid mail address; or <br> * A Google account; or <br> * A Facebook account. |
| Postconditions: | The user created its own personal account on the website.|
| Flow of Events for Main Success Scenario: | |
| -> | 1. The user navigates to the sign up page. |
| <- | 2. The website redirects the user to the sign up page. |
| -> | 3. The user enters their first name, last name, email and password and submits it. |
| <- | 4. The system creates an account for the user, logs the user in and redirects them to the home page. |
| Flow of Events for Extensions (Alternate Scenarios): | |
| 3.a Facebook registration | |
| -> <br> <- <br> -> <br> <- | 3.a.1 The user chooses Facebook registration. <br> 3.a.2 The website redirects the user to the Facebook sign up form. <br> 3.a.3 The user logs in to their Facebook account. <br> 3.a.4 The system logs in the user and redirects them to the home page of the website. |
| 3.b Google registration | |
| -> <br> <- <br> -> <br> <- | 3.b.1 The user chooses Google registration. <br> 3.b.2 The website redirects the user to the Google sign up form. <br> 3.b.3 The user logs in to their Google account. <br> 3.b.4 The system logs in the user and redirects them to the home page of the website.  |
| 3.c Password does not meet requirements | |
| <- <br> <br> -> | 3.c.1 The system informs the user that the password has to be between 8 and 20 characters and prompts them to create a new password. <br> 3.c.2 The user creates a new password. Continue with 4. |
| **Acceptance Tests** | | 
| **Test 1**: Main flow | |
| Test Description | Verify that a personal account is created by filling and submitting the sign up form. |
| Steps | <ul><li>Navigate to Sign Up Page.</li><li>Enter first name=John, last name=Doe, email=john.doe@gmail.com and choose a password between 8 and 20 characters.</li><li>Submit the inputs.</li></ul> |
| Expected Outcome | In the database, there is a new entry for John Doe. John Doe is logged in and redirected to the Home Page. | 
| **Test 2**: Alternate Flow (Facebook registration) | |
| Test Description | Verify that Facebook registration works as an alternative to email sign up. |
| Steps | <ul><li>Navigate to Sign Up Page.</li><li>Click on Facebook registration.</li><li>Sign up with a valid Facebook account.</li></ul> |
| Expected Outcome | The new user is saved to the database. The user is logged in and redirected to the Home Page. | 
| **Test 3**: Alternate Flow (Google registration) | |
| Test Description | Verify that Google registration works as an alternative to email sign up. |
| Steps | <ul><li>Navigate to Sign Up Page.</li><li>Click on Google registration.</li><li>Sign up with a valid Google account.</li></ul> |
| Expected Outcome | The new user is saved to the database. The user is logged in and redirected to the Home Page. | 
| **Test 4**: Alternate Flow (Password does not meet requirements) | |
| Test Description | Verify that a message is displayed when password does not meet requirements. |
| Steps | <ul><li>Navigate to Sign Up Page.</li><li>Enter first name=John, last name=Doe, email=john.doe@gmail.com and choose a password under 8 characters.</li><li>Submit the inputs.</li></ul> |
| Expected Outcome | The user is prompted to choose a new password and is able to refill the password field. | 
