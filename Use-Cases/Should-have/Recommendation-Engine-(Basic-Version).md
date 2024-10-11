## UC-6.1: Story Recommendations
| Use Case UC-6.1: | Recommendation Engine - Story Recommendations |
| ---------------- | -------------------------- |
| Related Requirements: | [FR-6.1](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Functional-requirements---High-level#should-have) |
| Related Issues: | #15, #35 |
| Initiating Actor:  | User |
| Actor's Goal: | The user wants to see recommended stories. |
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

## UC-6.2: Marking Done Activities