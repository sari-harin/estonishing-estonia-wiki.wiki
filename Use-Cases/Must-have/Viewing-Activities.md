## UC-2.1: Recommended Activity Description
| Use Case UC-2.1: | Viewing Activities - Recommended Activity Description |
| ---------------- | -------------------------- |
| Related Requirements: | As a user, I want to access a short description of a recommended activity so that I can retrieve more information about it. |
| Related Issues: | #15, #24 |
| Initiating Actor:  | User |
| Actor's Goal: | The user can see the detailed view of a listed activity. |
| Participating Actors: | None |
| Preconditions: | The user submitted an activity search and is on the results page, where at least one activity is displayed. |
| Postconditions: | The detailed view of the chosen activity is displayed. |
| Flow of Events for Main Success Scenario: | |
| -> | 1. The user chooses an activity from the list. |
| <- | 2. The system opens the detailed view of the activity, including a short description. |
| Flow of Events for Extensions (Alternate Scenarios): | |
| <- | 2.a No description available in the database. <br> 2.a.1 The system informs the user that a description for the activity is not available. <br> 2.a.2 The system prompts the user to go back to the results page. |

## UC-2.2: Opening Hours
| Use Case UC-2.2: | Viewing Activities - Opening hours |
| ---------------- | -------------------------- |
| Related Requirements: | As a user, I want to access up-to-date information about opening hours so that I can plan my trip accordingly. |
| Related Issues: | #15, #25 |
| Initiating Actor:  | User |
| Actor's Goal: | The user is able to see up-to-date opening hours for an activity. |
| Participating Actors/ Systems: | Google Places API |
| Preconditions: | The user is on the results page and there is at least one activity in the list. |
| Postconditions: | The user is on the detailed view of a selected activity and opening hours for the activity are displayed. |
| Flow of Events for Main Success Scenario: | |
| -> | 1. The user selects an activity from the list. |
| <- | 2. The system requests the opening hours for this activity from the Google Places API. |
| <- | 3. The system receives and displays the up-to-date opening hours. |

## UC-2.3: Location