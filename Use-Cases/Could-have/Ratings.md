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