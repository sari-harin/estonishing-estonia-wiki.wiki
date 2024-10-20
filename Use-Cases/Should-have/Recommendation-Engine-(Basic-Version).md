## UC-6.1: Story Recommendations
| Use Case UC-6.1: | Recommendation Engine - Story Recommendations |
| ---------------- | -------------------------- |
| Related Requirements: | [FR-6.1](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Functional-requirements---High-level#should-have) |
| Related Issues: | #15, #35, #82, #83 |
| Related Designs: | [Home Page](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Designs#home-page) |
| Initiating Actor:  | User |
| Actor's Goal: | The user wants to see recommended stories on the home page. |
| Participating Actors: | None |
| Preconditions: | The system has access to stored data of user search history and preferences, e.g. via cookies or user account control. |
| Postconditions: | Relevant stories are displayed on the home page. |
| Flow of Events for Main Success Scenario: | |
| -> | 1. The user navigates to the home page. |
| <- | 2. The system detects the user's activity search behavior (e.g., searches for activities, bookmarks, viewed activity details). |
| <- | 3. The system's recommendation engine processes the user's behaviour and determines relevant stories. |
| <- | 4. The system displays relevant stories on the home page. |
| Flow of Events for Extensions (Alternate Scenarios): | |
| 2.a No previous search behaviour available | |
| <- | 2.a.1 The system displays most popular stories on the home page. |
| **Acceptance Tests** | | 
| **Test 1**: Main flow | |
| Test Description | Verify that user can see recommended stories. |
| Steps | <ul><li>Log in with a registered test user.</li></ul> |
| Expected Outcome | Stories displayed on the Home Page match user's interests. | 
| **Test 2**: Alternate Flow (No previous search behaviour available) | |
| Test Description | Verify that most popular stories are displayed. |
| Steps | <ul><li>Register and log in with a new test user.</li></ul> |
| Expected Outcome | Stories displayed on the Home Page are the most popular stories. | 

## UC-6.2: Marking Done Activities
| Use Case UC-6.2: | Recommendation Engine - Marking Done Activities |
| ---------------- | -------------------------- |
| Related Requirements: | [FR-6.2](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Functional-requirements---High-level#should-have) |
| Related Issues: | #15, #36, #75, #76 |
| Related Designs: | [Detailed View (Activity)](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Designs#detailed-view-activity) |
| Initiating Actor:  | User |
| Actor's Goal: | The user wants to mark an activity as done. |
| Participating Actors: | None |
| Preconditions: | The user is logged in. |
| Postconditions: | The desired activity is marked as done and will be considered in the user's search behaviour by the recommendation engine. |
| Flow of Events for Main Success Scenario: | |
| -> | 1. The user navigates to the detailed view of an activity (via search results page, trips page or bookmarks page). |
| <- | 2. The system displays a "mark as done" button. |
| -> | 3. The user clicks the "mark as done" button. |
| <- | 4. The system asks the user to confirm the action. |
| -> | 5. The user confirms the action. |
| <- | 6. The system adds the activity to the user data in the database. |
| Flow of Events for Extensions (Alternate Scenarios): | |
| 5.a Action cancellation | |
| -> <br> <- | 5.a.1 The user cancels the action. <br> 5.a.2 The system closes the confirmation dialogue and shows the detailed activity view again. |
| **Acceptance Tests** | | 
| **Test 1**: Main flow | |
| Test Description | Verify that activities can be marked as done. |
| Steps | <ul><li>Log in with a registered test user.</li><li>Navigate to the detailed view of a bookmarked activity.</li><li>Click the "mark as done" button.</li><li>Confirm.</li></ul> |
| Expected Outcome | The activity is added to the user data in the database. | 
| **Test 2**: Alternate Flow (Action cancellation.) | |
| Test Description | Verify that Marking as Done can be cancelled. |
| Steps | <ul><li>Log in with a registered test user.</li><li>Navigate to the detailed view of a bookmarked activity.</li><li>Click the "mark as done" button.</li><li>Cancel.</li></ul> |
| Expected Outcome | Everything is kept in the previous state. | 
