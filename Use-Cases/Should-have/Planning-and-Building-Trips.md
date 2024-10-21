## UC-8.1: Create New Trip
| Use Case UC-8.1: | Planning and Building Trips - Create New Trip |
| ---------------- | -------------------------- |
| Related Requirements: | [FR-8.1](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Functional-requirements---High-level#should-have) |
| Related Issues: | #15, #42, #84, #85 |
| Related Desings: | [My Trips Page](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Designs#my-trips-page-under-profile) |
| Initiating Actor:  | User |
| Actor's Goal: | The user wants to create a new trip containing some selected bookmarks. |
| Participating Actors: | None |
| Preconditions: | The user is registered and logged in. |
| Postconditions: | A new trip is created, containing the bookmarks that the user selected. |
| Flow of Events for Main Success Scenario: | |
| -> | 1. The user navigates to the My Trips page. |
| <- | 2. The system displays all planned trips and a "create new trip" button. |
| -> | 3. The user clicks the "create new trip" button. |
| <- | 4. The system opens a dialogue with the user's bookmarked activities from which the user can choose. |
| -> | 5. The user chooses at least one activity and creates the trip. |
| <- | 6. The system adds the selected activities to the trip and displays the trip on the My Trips page. |
| Flow of Events for Extensions (Alternate Scenarios): | |
| 5.a No activity chosen | |
| <- | 5.a.1 The system creates a trip with no activities.|
| 5.b Process cancellation by user | |
| -> <br> <- | 5.b.1 The user cancels the process. <br> 5.b.2 The system closes the dialogue and returns to the My Trips page. |
| **Acceptance Tests** | | 
| **Test 1**: Main flow | |
| Test Description | Verify that the user can create a new trip by selecting bookmarked activities. |
| Steps | <ul><li>Log in with a registered test user.</li><li>Navigate to the trips page.</li><li>Click the "add a trip" option.</li><li>Enter a name for the trip.</li><li>Select one or more bookmarked activities from the displayed list.</li><li>Confirm the trip creation.</li></ul> |
| Expected Outcome | A new trip is created with the selected activities, and the system displays the newly created trip with its name and associated activities. | 
| **Test 2**: Alternate Flow (No Activities Chosen) | |
| Test Description | Verify that the system allows the user to create a trip without selecting any activities. |
| Steps | <ul><li>Log in with a registered test user.</li><li>Navigate to the trips page.</li><li>Click the "add a trip" option.</li><li>Do not select any bookmarked activities.</li><li>Confirm the trip creation.</li></ul>  |
| Expected Outcome | The system creates a trip without activities and displays it on the My Trips page. |
| **Test 3**: Alternate Flow (Cancelling the Trip Creation Process) | |
| Test Description | Verify that the user can cancel the trip creation process. |
| Steps | <ul><li>Log in with a registered test user.</li><li>Navigate to the trips page.</li><li>Click the "add a trip" option.</li><li>Click the "cancel" button before confirming the trip creation.</li></ul>  |
| Expected Outcome | The system cancels the process, closes the dialogue, and returns to the My Trips page without creating a new trip. |


## UC-8.2: Mark Trip as Done
| Use Case UC-8.2: | Planning and Building Trips - Mark Trip as Done |
| ---------------- | -------------------------- |
| Related Requirements: | [FR-8.2](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Functional-requirements---High-level#should-have) |
| Related Issues: | #15, #43, #84, #85 |
| Related Desings: | [My Trips Page](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Designs#my-trips-page-under-profile) | 
| Initiating Actor:  | User |
| Actor's Goal: | The user wants to distinguish between past and planned trips on the My Trips page. |
| Participating Actors: | None |
| Preconditions: | The user is logged in and on the My Trips page. |
| Postconditions: | The specified trip moves to the Past Trips section. |
| Flow of Events for Main Success Scenario: | |
| -> | 1. The user marks a trip as done via the "mark as done" button. |
| <- | 2. The system asks the user to confirm the action. |
| -> | 3. The user confirms the action. |
| <- | 4. The system displays the trip in the Past Trips section of the page. |
| Flow of Events for Extensions (Alternate Scenarios): | |
| 3.a Cancellation by user | |
| -> <br> <- | 3.a.1 The user cancels the action. <br> 3.a.2 The system closes the confirmation dialogue and goes back to the Planned Trips section. |
| **Acceptance Tests** | | 
| **Test 1**: Main flow | |
| Test Description | Verify that the user can mark a planned trip as done and move it to the Past Trips section. |
| Steps | <ul><li>Log in with a registered test user.</li><li>Navigate to the trips page.</li><li>Select a planned trip.</li><li>Click the "mark as done" button.</li><li>Confirm the action.</li></ul> |
| Expected Outcome | The trip is successfully moved from the Planned Trips section to the Past Trips section. | 
| **Test 2**: Alternate Flow (Cancelling the Action) | |
| Test Description | Verify that the user can cancel the action of marking a trip as done. |
| Steps | <ul><li>Log in with a registered test user.</li><li>Navigate to the trips page.</li><li>Select a planned trip.</li><li>Click the "mark as done" button.</li><li>Cancel the action when prompted for confirmation.</li></ul>  |
| Expected Outcome | The trip remains in the Planned Trips section, and the system cancels the action without any changes. |

## UC-8.3: Planning a Route (Google Maps)
| Use Case UC-8.3: | Planning and Building Trips - Planning a Route (Google Maps) |
| ---------------- | -------------------------- |
| Related Requirements: | [FR-8.3](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Functional-requirements---High-level#should-have) |
| Related Issues: | #15, #44, #84, #85 |
| Related Desings: | [Plan a Trip Page](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Designs#plan-a-trip-page) |
| Initiating Actor:  | User |
| Actor's Goal: | The user wants to plan the route for a trip using Google Maps. |
| Participating Actors: | Google Maps |
| Preconditions: | The user is registered and logged in. |
| Postconditions: | The user successfully planned their route in Google Maps. |
| Flow of Events for Main Success Scenario: | |
| -> | 1. The user navigates to the Plan a Trip page.  |
| -> | 2. The user chooses which trip from their planned trips to plan a route for. |
| <- | 3. The system redirects the user to Google Maps in a new tab and transfers all activities from the trip as stops for the route. |
| -> | 4. The user plans their trip via the Google Maps UI and closes the tab. |
| Flow of Events for Extensions (Alternate Scenarios): | |
| 2.a No planned trips to choose from | |
| <- | 2.a.1 The system prompts the user to plan a trip via the My Trips page. |
| **Acceptance Tests** | | 
| **Test 1**: Main flow | |
| Test Description | Verify that the user can plan a route for a selected trip using Google Maps.  |
| Steps | <ul><li>Log in with a registered test user.</li><li>Navigate to the trips page.</li><li>Select a planned trip.</li><li>Click the "Plan Route" button.</li><li>The system redirects to Google Maps, showing the activities as route stops.</li></ul> |
| Expected Outcome | The user is redirected to Google Maps in a new tab, with the activities automatically added as stops for the route. | 
| **Test 2**: Alternate Flow (No Planned Trips Available) | |
| Test Description | Verify that the system handles the case when no trips are available to plan a route for.|
| Steps | <ul><li>Log in with a registered test user.</li><li>Navigate to the trips page.</li><li>Observe that there are no trips available.</li><li>The system provides a message prompting the user to create a trip.</li></ul>  |
| Expected Outcome | The system informs the user that there are no planned trips and redirects them to the My Trips page to create a trip. |

## UC-8.4: Delete Planned Trip
| Use Case UC-8.4: | Planning and Building trips - Delete Planned Trip |
| ---------------- | -------------------------- |
| Related Requirements: | [FR-8.4](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Functional-requirements---High-level#should-have) |
| Related Issues: | #15, #87, #84, #85 |
| Related Designs: | [My Trips Page](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Designs#my-trips-page-under-profile) |
| Initiating Actor:  | User |
| Actor's Goal: | The user wants to remove a planned trip from the My Trips page. |
| Participating Actors: | None |
| Preconditions: | The user is logged in and on the My Trips page. There is at least one planned trip on the page. |
| Postconditions: | The selected trip is removed from the list of planned trips. |
| Flow of Events for Main Success Scenario: | |
| -> | 1. The user selects to delete a trip. |
| <- | 2. The system prompts the user for confirmation. |
| -> | 3. The user confirms. |
| <- | 4. The system deletes the trip from the list. |
| Flow of Events for Extensions (Alternate Scenarios): | |
| 3.a Process cancelllation by user. | |
| -> <br> <- | 3.a.1 The user cancels the process. <br> 3.a.2 The system closes the confirmation dialogue. |
| **Acceptance Tests** | | 
| **Test 1**: Main flow | |
| Test Description | Verify that the user can delete a planned trip from the My Trips page. |
| Steps | <ul><li>Log in with a registered test user.</li><li>Navigate to the trips page.</li><li>Select a planned trip.</li><li>Click the "Delete" button for the selected trip.</li><li>Confirm the deletion when prompted.</li></ul> |
| Expected Outcome |  The trip is successfully removed from the list of planned trips, and the user no longer sees the deleted trip on the My Trips page. | 
| **Test 2**: Alternate Flow (Cancellation of Trip Deletion) | |
| Test Description | Verify that the user can cancel the deletion process without removing the trip. |
| Steps | <ul><li>Log in with a registered test user.</li><li>Navigate to the trips page.</li><li>Select a planned trip from the list.</li><li>Click the "Delete" button for the selected trip.</li><li>When prompted, cancel the deletion.</li></ul>  |
| Expected Outcome | The trip remains in the list of planned trips, and no changes are made. |

## UC-8.5: Delete Activity from Planned Trip
| Use Case UC-8.5: | Planning and Building Trips - Delete Activity from Planned Trip |
| ---------------- | -------------------------- |
| Related Requirements: | [FR-8.5](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Functional-requirements---High-level#should-have) |
| Related Issues: | #15, #88, #84, #85 |
| Related Designs: | [My Trips Page](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Designs#my-trips-page-under-profile) |
| Initiating Actor:  | User |
| Actor's Goal: | The user wants to remove an activity from a planned trip. |
| Participating Actors: | None |
| Preconditions: | The user is logged in and on the My Trips page. There is at least one planned trip with at least on activity. |
| Postconditions: | The activity is removed from the activity list of the trip, but not from the bookmarks list. |
| Flow of Events for Main Success Scenario: | |
| -> | 1. The user selects an activity in the list to delete. |
| <- | 2. The system prompts the user for confirmation. |
| -> | 3. The user confirms the action. |
| <- | 4. The system deletes the activity from the list. |
| Flow of Events for Extensions (Alternate Scenarios): | |
| 3.a Process cancelllation by user. | |
| -> <br> <- | 3.a.1 The user cancels the process. <br> 3.a.2 The system closes the confirmation dialogue. |
| **Acceptance Tests** | | 
| **Test 1**: Main flow | |
| Test Description | Verify that the user can delete an activity from a planned trip. |
| Steps | <ul><li>Log in with a registered test user.</li><li>Navigate to the trips page.</li><li>Select a planned trip that contains activities.</li><li>Select an activity from the list within the trip.</li><li>Click the "Delete" button for the activity.</li><li>Confirm the deletion when prompted.</li></ul> |
| Expected Outcome |  The activity is removed from the list of activities in the planned trip, but remains in the user's bookmarks list. | 
| **Test 2**: Alternate Flow (Cancellation of Activity Deletion) | |
| Test Description | Verify that the user can cancel the deletion process without removing the activity from the trip. |
| Steps | <ul><li>Log in with a registered test user.</li><li>Navigate to the trips page.</li><li>Select a planned trip that contains activities.</li><li>Select an activity from the list within the trip.</li><li>Click the "Delete" button for the activity.</li><li>When prompted, cancel the deletion.</li></ul>  |
| Expected Outcome | The activity remains in the list of activities in the planned trip, and no changes are made. |