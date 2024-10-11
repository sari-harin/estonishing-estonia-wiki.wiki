## UC-7.1: Favorite Activities from the List
| Use Case UC-7.1: | Bookmarks Management - Favorite Activities from the List |
| ---------------- | -------------------------- |
| Related Requirements: | [FR-7.1](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Functional-requirements---High-level#should-have) |
| Related Issues: | #15, #37  |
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
| Related Issues: | #15, #38  |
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

## UC-7.4: Selecting Bookmarks

## UC-7.5: Saving Bookmarks