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
