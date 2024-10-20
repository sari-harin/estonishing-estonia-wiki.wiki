## UC-2.1: Activity Description
| Use Case UC-2.1: | Viewing Activities - Activity Description |
| ---------------- | -------------------------- |
| Related Requirements: | [FR-2.1](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Functional-requirements---High-level#must-have) |
| Related Issues: | #15, #24, #75, #76 |
| Related Designs: | [Results Page](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Designs#results-page-activity-search), [Detailed View (Activity)](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Designs#detailed-view-activity) |
| Initiating Actor:  | User |
| Actor's Goal: | The user can see the detailed view of a listed activity. |
| Participating Actors: | None |
| Preconditions: | The user submitted an activity search and is on the results page, where at least one activity is displayed. |
| Postconditions: | The detailed view of the chosen activity is displayed. |
| Flow of Events for Main Success Scenario: | |
| -> | 1. The user chooses an activity from the list. |
| <- | 2. The system opens the detailed view of the activity, including a short description. |
| Flow of Events for Extensions (Alternate Scenarios): | |
| 2.a No description available in the database | |
| <- | 2.a.1 The system informs the user that a description for the activity is not available. |
| **Acceptance Tests** | | 
| **Test 1**: Main flow | |
| Test Description | Verify that the user can see the detailed view of a listed activity. |
| Steps | <ul><li>Submit a search request.</li><li>Click on an activity listed on the results page.</li></ul> |
| Expected Outcome | The website shows a short description of the activity. | 
| **Test 2**: Alternate Flow (No description available in the database) | |
| Test Description | Verify that there is an information by the system when a description is not available. |
| Steps | <ul><li>Submit a search request.</li><li>Find an activity without description by clicking on it.</li></ul> |
| Expected Outcome | The website shows the message "No description available." on the detailed view page of the activity. | 

## UC-2.2: Opening Hours
| Use Case UC-2.2: | Viewing Activities - Opening hours |
| ---------------- | -------------------------- |
| Related Requirements: | [FR-2.2](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Functional-requirements---High-level#must-have) |
| Related Issues: | #15, #25, #75, #76 |
| Related Designs: | [Results Page](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Designs#results-page-activity-search), [Detailed View (Activity)](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Designs#detailed-view-activity) |
| Initiating Actor:  | User |
| Actor's Goal: | The user is able to see up-to-date opening hours for an activity. |
| Participating Actors/ Systems: | Google Places API |
| Preconditions: | The user is on the results page and there is at least one activity in the list. |
| Postconditions: | The user is on the detailed view of a selected activity and opening hours for the activity are displayed. |
| Flow of Events for Main Success Scenario: | |
| -> | 1. The user selects an activity from the list. |
| <- | 2. The system requests the opening hours for this activity from the Google Places API. |
| <- | 3. The system receives and displays the up-to-date opening hours. |
| Flow of Events for Extensions (Alternate Scenarios): | |
| 3.a No opening hours available | | 
| <- | 3.a.1 The system displays "not available" in the opening hours section of the detailed activity view. |
| **Acceptance Tests** | | 
| **Test 1**: Main flow | |
| Test Description | Verify that the opening hours for an activity are shown on the detailed view page of the activity. |
| Steps | <ul><li>Submit a search request.</li><li>Click on one of the activities.</li></ul> |
| Expected Outcome | The opening hours are shown on the detailed view page of the activity. | 
| **Test 2**: Alternate Flow (No opening hours available) | |
| Test Description | Verify that there is a message displayed when no opening hours are available. |
| Steps | <ul><li>Submit a search request.</li><li>Find an activity with no opening hours displayed by clicking on the list element on the results page.</li></ul> |
| Expected Outcome | The system displays "not available" in the opening hours section of the detailed activity view. | 

## UC-2.3: Location
| Use Case UC-2.3: | Viewing Activities - Location |
| ---------------- | -------------------------- |
| Related Requirements: | [FR-2.3](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Functional-requirements---High-level#must-have) |
| Related Issues: | #15, #26, #75, #76 |
| Related Designs: | [Results Page](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Designs#results-page-activity-search), [Detailed View (Activity)](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Designs#detailed-view-activity) |
| Initiating Actor:  | User |
| Actor's Goal: | The user is able to see the location of an activity. |
| Participating Actors/ Systems: | Google Maps Embed API |
| Preconditions: | The user is on the results page and there is at least one activity in the list. |
| Postconditions: | The user is on the detailed view of a selected activity and the location of the activity is displayed. |
| Flow of Events for Main Success Scenario: | |
| -> | 1. The user selects an activity from the list. |
| <- | 2. The system requests the location for this activity from the Google Maps Embed API. |
| <- | 3. The system receives and displays the location. |
| Flow of Events for Extensions (Alternate Scenarios): | |
| 3.a No location available | |
| <- | 3.a.1 The system displays "not available" in the location section of the detailed activity view. |
| **Acceptance Tests** | | 
| **Test 1**: Main flow | |
| Test Description | Verify that the location for an activity is shown on the detailed view page of the activity. |
| Steps | <ul><li>Submit a search request.</li><li>Click on one of the activities.</li></ul> |
| Expected Outcome | The location is shown on the detailed view page of the activity. | 
| **Test 2**: Alternate Flow (No location available) | |
| Test Description | Verify that there is a message displayed when no location is available. |
| Steps | <ul><li>Submit a search request.</li><li>Find an activity with no location displayed by clicking on the list element on the results page.</li></ul> |
| Expected Outcome | The system displays "not available" in the opening hours section of the detailed activity view. | 