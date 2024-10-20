## UC-5.1: View Privacy Policy
| Use Case UC-5.1: | Privacy/ Security - View Privacy Policy |
| ---------------- | -------------------------- |
| Related Requirements: | [FR-5.1](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Functional-requirements---High-level#must-have) |
| Related Issues: | #15, #33, #73 |
| Related Designs: | [Privacy Policy Page](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Designs#privacy-policy-page)
| Initiating Actor:  | User |
| Actor's Goal: | The user can access website's privacy policy and terms of service. |
| Participating Actors: | None |
| Preconditions: | None |
| Postconditions: | The user is redirected to the page where they came from. |
| Flow of Events for Main Success Scenario: | |
| -> | 1. The user clicks "Privacy policy and terms of service" at the bottom of the page. |
| <- | 2. The system redirects the user to the policy and terms page. |
| -> | 3. The user returns to the previous page by clicking on "return". |
| <- | 4. The system redirects the user to the previous page. |
| **Acceptance Tests** | | 
| **Test 1**: Main flow | |
| Test Description | Verify that user can access privacy policy and terms of service. |
| Steps | <ul><li>Click on "Privacy policy and terms of service" from the Home Page.</li><li>After looking at the policies, click "return"</li></ul> |
| Expected Outcome | User is redirected to Home Page. | 
 

## UC-5.2: Cookies
| Use Case UC-5.2: | Privacy/ Security - Cookies |
| ---------------- | -------------------------- |
| Related Requirements: | [FR-5.2](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Functional-requirements---High-level#must-have) |
| Related Issues: | #15, #34, #74 |
| Related Designs: | [Home Page](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Designs#home-page) |
| Initiating Actor: | User |
| Actor's Goal: | The user is able to manage cookies when accessing the website. |
| Participating Actors: | None |
| Preconditions: | None. |
| Postconditions: | The user either declined or accepted cookies, which is reflected in the user data collected by the system. |
| Flow of Events for Main Success Scenario: | |
| -> | 1. The user accesses the website. |
| <- | 2. The system prompts the user to accept the cookie policy. |
| -> | 3. The user accepts the cookie policy. |
| <- | 4. The system saves the user's preference and redirects the user to the home page. |
| Flow of Events for Extensions (Alternate Scenarios): | |
| 3.a User declines cookies | |
| <- | 3.a.1 The system saves the user's preference and redirects them to the home page. |
| **Acceptance Tests** | | 
| **Test 1**: Main flow | |
| Test Description | Verify that cookies can be accepted and preference is stored in the database. |
| Steps | <ul><li>Access the website.</li><li>Accept cookie policy.</li></ul> |
| Expected Outcome | User's preference is stored in the database and cookies are used. User is redirected to the Home Page. | 
| **Test 2**: Alternate Flow (User declines cookies) | |
| Test Description | Verify that cookies can be declined and preference is stored in the database. |
| Steps | <ul><li>Access the website.</li><li>Decline cookie policy.</li></ul> |
| Expected Outcome | User's preference is stored in the database and cookies are not used for the session. User is redirected to the Home Page. | 
