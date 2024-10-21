## UC-7.1: Favorite Activities from the List
| Use Case UC-7.1: | Bookmarks Management - Favorite Activities from the List |
| ---------------- | -------------------------- |
| Related Requirements: | [FR-7.1](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Functional-requirements---High-level#should-have) |
| Related Issues: | #15, #37, #79, #89 |
| Related Designs: | [Results Page](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Designs#results-page-activity-search) |
| Initiating Actor:  | User |
| Actor's Goal: | The user wants to bookmark an activity starting from the results page. |
| Participating Actors: | None |
| Preconditions: | The user is logged in and at the results page where at least one activity is displayed, containing a bookmarks sign. |
| Postconditions: | Only specified activities are added to the user's bookmarks list. |
| Flow of Events for Main Success Scenario: | |
| -> | 1. The user clicks on the bookmarks sign of one activity in the results list. |
| <- | 2. The system marks the activity as bookmarked and adds it to the user's bookmark list. |
| Flow of Events for Extensions (Alternate Scenarios): | |
| 1.a Undo | |
| -> <br> <- | 1.a.1 The user clicks the sign again to undo his action. <br> 1.a.2 The system marks the activity as NOT bookmarked and deletes it from the user's bookmarks list. |
| **Acceptance Tests** | | 
| **Test 1**: Main flow | |
| Test Description | Verify that activities can be successfully bookmarked from the results page. |
| Steps | <ul><li>Log in with a registered test user.</li><li>Navigate to the search results page where activities are displayed.</li><li>Click on the bookmark icon of one activity.</li><li>Verify that the activity is added to the user’s bookmark list.</li></ul> |
| Expected Outcome | The activity is marked as bookmarked, and the activity is added to the user's bookmark list in the database. | 
| **Test 2**: Alternate Flow (Action cancellation) | |
| Test Description | Verify that bookmarking an activity can be undone. |
| Steps | <ul><li>Log in with a registered test user.</li><li>Navigate to the search results page where activities are displayed.</li><li>Click on the bookmark icon of a bookmarked activity to un-bookmark it.</li><li>Verify that the activity is removed from the user’s bookmark list.</li></ul>  |
| Expected Outcome | The activity is marked as not bookmarked, and it is removed from the user's bookmark list in the database. | 

## UC-7.2: Favorite Activities from the Detailed View
| Use Case UC-7.2: | Bookmarks Management - Favorite Activities from the Detailed View |
| ---------------- | -------------------------- |
| Related Requirements: | [FR-7.2](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Functional-requirements---High-level#should-have) |
| Related Issues: | #15, #38, #79, #89 |
| Related Designs: | [Detailed Activity View](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Designs#detailed-view-activity) |
| Initiating Actor:  | User |
| Actor's Goal: | The user wants to bookmark an activity starting from the detailed activity view page. |
| Participating Actors: | None |
| Preconditions: | The user is logged in and at the detailed view page of an activity. The activity is not bookmarked yet. |
| Postconditions: | The activity is added to the user's bookmarks list. |
| Flow of Events for Main Success Scenario: | |
| -> | 1. The user clicks on the bookmarks sign of the activity. |
| <- | 2. The system marks the activity as bookmarked and adds it to the user's bookmark list. |
| Flow of Events for Extensions (Alternate Scenarios): | |
| 1.a Undo | |
| -> <br> <- | 1.a.1 The user clicks the sign again to undo his action. <br> 1.a.2 The system marks the activity as NOT bookmarked and deletes it from the user's bookmarks list. |
| **Acceptance Tests** | | 
| **Test 1**: Main flow | |
| Test Description | Verify that activities can be bookmarked from the detailed activity view page. |
| Steps | <ul><li>Log in with a registered test user.</li><li>Navigate to the detailed view page of an activity.</li><li>Click on the bookmark icon of one activity.</li><li>Verify that the activity is added to the user’s bookmark list.</li></ul> |
| Expected Outcome | The activity is marked as bookmarked, and the activity is added to the user's bookmark list in the database. | 
| **Test 2**: Alternate Flow (Undo Bookmarking) | |
| Test Description | Verify that bookmarking an activity can be undone from the detailed activity view page. |
| Steps | <ul><li>Log in with a registered test user.</li><li>Navigate to the detailed view page of a bookmarked activity.</li><li>Click on the bookmark icon again to remove the bookmark.</li><li>Verify that the activity is removed from the user’s bookmark list.</li></ul>  |
| Expected Outcome | The activity is marked as not bookmarked, and it is removed from the user's bookmark list in the database. |

## UC-7.3: All Bookmarks
| Use Case UC-7.3: | Bookmarks Managagement - All Bookmarks |
| ---------------- | -------------------------- |
| Related Requirements: | [FR-7.3](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Functional-requirements---High-level#should-have) |
| Related Issues: | #15, #39, #79, #80 |
| Related Designs: | [Bookmarks Page](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Designs#bookmarks-page-under-profile) |
| Initiating Actor:  | User |
| Actor's Goal: | The user wants to access a list of all their bookmarked activitites. |
| Participating Actors: | None |
| Preconditions: | The user is logged in. |
| Postconditions: | A list of bookmarked activities is displayed. |
| Flow of Events for Main Success Scenario: | |
| -> | 1. The user navigates to the bookmarks page. |
| <- | 2. The system shows all activities bookmarked by the user in a list. |
| Flow of Events for Extensions (Alternate Scenarios): | |
| 2.a No activities bookmarked. | |
| <- <br> <- | 2.a.1 The system informs the user that no activities were bookmarked so far. <br> 2.a.2 The system prompts the user to return to the activity search. |
| **Acceptance Tests** | | 
| **Test 1**: Main flow | |
| Test Description | Verify that a list of all bookmarked activities is displayed on the bookmarks page. |
| Steps | <ul><li>Log in with a registered test user.</li><li>Navigate to the bookmarks page.</li><li>Verify that a list of all bookmarked activities is displayed.</li></ul> |
| Expected Outcome | The system displays a list of all activities bookmarked by the user. | 
| **Test 2**: Alternate Flow (No Activities Bookmarked) | |
| Test Description | Verify the system behavior when the user has no bookmarked activities. |
| Steps | <ul><li>Log in with a registered test user.</li><li>Navigate to the bookmarks page where no activities are bookmarked.</li><li>Verify that the system informs the user that no activities have been bookmarked.</li><li>Verify that the system provides a prompt to return to the activity search page.</li></ul>  |
| Expected Outcome | The system shows a message that no activities were bookmarked and provides a link to the activity search page. |

## UC-7.4: Selecting Bookmarks
| Use Case UC-7.4: | Bookmarks Management - Selecting Bookmarks |
| ---------------- | -------------------------- |
| Related Requirements: | [FR-4.4](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Functional-requirements---High-level#should-have) |
| Related Issues: | #15, #40, #79, #80 |
| Related Designs: | [Bookmarks Page](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Designs#bookmarks-page-under-profile) |
| Initiating Actor:  | User |
| Actor's Goal: | The user wants to select bookmarks in order to refine them. |
| Participating Actors: | None |
| Preconditions: | The user is logged in and currently at the bookmarks page. |
| Postconditions: | The selected bookmark is refined (deleted or added to a trip). |
| Flow of Events for Main Success Scenario: | |
| -> | 1. The user selects at least one bookmark. |
| <- | 2. The system displays the options "delete" and "add to trip".|
| -> | 3. The user selects the "delete" option. |
| <- | 4. The system deletes the selected bookmarks from the list. |
| Flow of Events for Extensions (Alternate Scenarios): | |
| 3.a Add to trip | |
| -> <br> <- <br> -> <br> <- | 3.a.1 The user selects the "add to trip" option. <br> 3.a.2 The system opens a dialogue with saved trips from which the user can choose one. <br> 3.a.3 The user chooses a trip. <br> 3.a.4 The system adds the selected activities to the trip and closes the dialogue. |
| **Acceptance Tests** | | 
| **Test 1**: Main flow | |
| Test Description | Verify that the user can select bookmarks and delete them from the list. |
| Steps | <ul><li>Log in with a registered test user.</li><li>Navigate to the bookmarks page.</li><li>Select one or more bookmarks.</li><li>Click the "delete" option.</li><li>Confirm the deletion.</li></ul> |
| Expected Outcome | The system displays a list of all activities bookmarked by the user. | 
| **Test 2**: Alternate Flow (Adding Bookmark to a Trip) | |
| Test Description | Verify that the user can select bookmarks and add them to an existing trip. |
| Steps | <ul><li>Log in with a registered test user.</li><li>Navigate to the bookmarks page.</li><li>Select one or more bookmarks.</li><li>Click the "add to trip" option.</li><li>Select a trip from the provided list.</li><li>Confirm the addition of bookmarks to the trip.</li></ul>  |
| Expected Outcome | The selected bookmarks are added to the chosen trip, and the system updates the trip details. |

## UC-7.5: Saving Bookmarks to Trips
| Use Case UC-7.5: | Bookmarks Management - Saving Bookmarks to Trips |
| ---------------- | -------------------------- |
| Related Requirements: | [FR-7.5](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Functional-requirements---High-level#should-have) |
| Related Issues: | #15, #41, #84, #85 |
| Related Designs: | [Bookmarks Page](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Designs#bookmarks-page-under-profile) |
| Initiating Actor:  | User |
| Actor's Goal: | The user wants to save bookmarks to different planned trips from the trips page. |
| Participating Actors: | None |
| Preconditions: | The user is logged in. |
| Postconditions: | The user constructed a new trip with activities from their bookmarks list. |
| Flow of Events for Main Success Scenario: | |
| -> | 1. The user navigates to the trips page. |
| <- | 2. The system shows all planned trips and an "add a trip" option. |
| -> | 3. The user chooses the "add a trip" option. |
| <- | 4. The system prompts the user to add a name to the trip. |
| -> | 5. The user enters a trip name. |
| <- | 6. The system displays the list of bookmarked activities to choose from. |
| -> | 7. The user selects at least one activity from the list and adds it to the trip. |
| <- | 8. The system displays the new trip with all selected activities. | 
| Flow of Events for Extensions (Alternate Scenarios): | |
| 5.a Trip name already taken in planned trips | |
| <- <br> -> | 5.a.1 The system informs the user that they have already a planned trip with the same name and prompts them to enter a new name. <br> 5.a.2 Continue with 5. |
| 6.a No activities bookmarked by the user | |
| -> | 6.a.1 The system informs the user that they have not bookmarked any activities and prompts them to return to the home page. |
| **Acceptance Tests** | | 
| **Test 1**: Main flow | |
| Test Description | Verify that the user can create a new trip by adding activities from the bookmarks list. |
| Steps | <ul><li>Log in with a registered test user.</li><li>Navigate to the trips page.</li><li>Click the "add a trip" option.</li><li>Enter a name for the trip.</li><li>Select one or more bookmarked activities from the displayed list.</li><li>Add the selected activities to the trip.</li></ul> |
| Expected Outcome | A new trip is created with the selected activities, and the system displays the newly created trip with its name and associated activities. | 
| **Test 2**: Alternate Flow (Trip Name Already Taken) | |
| Test Description | Verify that the system handles the case where the user enters a duplicate trip name. |
| Steps | <ul><li>Log in with a registered test user.</li><li>Navigate to the trips page.</li><li>Click the "add a trip" option.</li><li>Enter a trip name that already exists in the planned trips list.</li><li>Attempt to proceed with the creation of the trip.</li></ul>  |
| Expected Outcome | The system prompts the user to enter a different trip name and does not proceed until a unique name is provided. |
