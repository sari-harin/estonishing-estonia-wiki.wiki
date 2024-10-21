## UC-10.1: Rating Activities
| Use Case UC-10.1: | Ratings - Rating Activities |
| ---------------- | -------------------------- |
| Related Requirements: | [FR-10.1](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Functional-requirements---High-level#could-have) |
| Related Issues: | #15, #86 |
| Related Designs: | [Detailed Activity View Page](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Designs#detailed-view-activity) |
| Initiating Actor:  | Registered User |
| Actor's Goal: | Rate an activity with up to five stars to influence future personalized recommendations. |
| Participating Actors: | None |
| Preconditions: |  1. The user is logged in.| 
||2. The user has navigated to the detailed view page of an activity.|
| Postconditions: | The user’s rating is stored, and their future recommendations are updated based on this rating. |
| Flow of Events for Main Success Scenario: | |
| -> | 1. The user navigates to the detailed view page of the activity they want to rate. |
|| 2. The user selects a rating between one and five stars and submits it. |
| <- | 3. The system stores the rating and confirms it has been submitted. |
|| 4. The system updates the user's personalized recommendations based on their rating. |
| Flow of Events for Extensions (Alternate Scenarios): | |
| 2.a The user submits a rating without being logged in. | |
| <- | 2.a.1 The system prompts the user to log in or create an account to submit the rating. |
| **Acceptance Tests** | | 
| **Test 1**: Main flow | |
| Test Description |  Verify that a registered user can rate an activity with up to five stars and that the rating is stored in the system. |
| Steps | <ul><li>Log in with a registered test user.</li><li>Navigate to the detailed view page of an activity.</li><li>Select a rating between one and five stars.</li><li>Submit the rating.</li></ul> |
| Expected Outcome | The system stores the rating, confirms the submission, and updates the user's future recommendations based on the rating. | 
| **Test 2**: Alternate Flow (Without Logging In) | |
| Test Description | Verify that an unregistered or logged-out user cannot submit a rating and is prompted to log in or create an account. |
| Steps | <ul><li>Navigate to the detailed view page of an activity without logging in.</li><li>Select a rating between one and five stars.</li><li>Attempt to submit the rating.</li></ul>  |
| Expected Outcome |  The system prompts the user to log in or create an account before allowing the rating submission. |



## UC-10.2: Liking Stories
| Use Case UC-10.2: | Ratings - Liking Stories |
| ---------------- | -------------------------- |
| Related Requirements: | [FR-10.2](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Functional-requirements---High-level#could-have) |
| Related Issues: | #15, #86 |
| Related Designs: | [Detailed Story View Page](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Designs#detailed-view-story) |
| Initiating Actor:  | Registered User |
| Actor's Goal: | Mark stories with a thumbs up to improve personalized recommendations based on their preferences. |
| Participating Actors: | None |
| Preconditions: |  1. The user is logged in.| 
||2. The user has navigated to the detailed view page of a story.|
| Postconditions: | The user's "like" (thumbs up) is recorded, and future recommendations are updated to reflect this preference.|
| Flow of Events for Main Success Scenario: | |
| -> | 1. The user navigates to the detailed view page of a story they are interested in.|
|| 2. The user clicks the thumbs up (like) button to indicate they like the story. |
| <- | 3. The system records the user's like and confirms the action. |
|| 4. The system updates the user's personalized recommendations based on this preference. |
| Flow of Events for Extensions (Alternate Scenarios): | |
| 2.a The user attempts to like a story without being logged in. | |
| <- | 2.a.1 The system prompts the user to log in or create an account to like the story. |
| **Acceptance Tests** | | 
| **Test 1**: Main flow | |
| Test Description |  Verify that a registered user can like a story by clicking the thumbs up button and that the system records this action. |
| Steps | <ul><li>Log in with a registered test user.</li><li>Navigate to the detailed view page of a story.</li><li>Click the thumbs up (like) button to like the story.</li></ul> |
| Expected Outcome | The system records the user's like, confirms the action, and updates the user's future recommendations based on this preference. | 
| **Test 2**: Alternate Flow (Without Logging In) | |
| Test Description | Verify that an unregistered or logged-out user cannot like a story and is prompted to log in or create an account. |
| Steps | <ul><li>Navigate to the detailed view page of a story without logging in.</li><li>Attempt to like the story by clicking the thumbs up button.</li></ul>  |
| Expected Outcome |  The system prompts the user to log in or create an account before allowing the like to be recorded. |