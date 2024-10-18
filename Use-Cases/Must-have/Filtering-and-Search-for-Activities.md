## UC-1.1: Send Search Request

![프레젠테이션1](uploads/f86a6f9d247079713477b1c004e49aff/%ED%94%84%EB%A0%88%EC%A0%A0%ED%85%8C%EC%9D%B4%EC%85%981.png)

| Use Case UC-1.1: | Filtering and Search for Activities - Send Search Request |
|------------------|-----------------------------------------------------------|
| Related Requirements: | [FR-1.1](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Functional-requirements---High-level#must-have) | 
| Related Issues: | #5, #10, #56 |
| Related Designs: | [Home Page](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Designs#home-page), [Results Page](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Designs#results-page-activity-search) |
| Initiating Actor: | User |
| Actor's Goal: | The user finds a list of activities that match with the search request. |
| Participating Actors: | None |
| Preconditions: | The user is on the home page. |
| Postconditions: | The user receives a list of activities that match with their search request. |
| Flow of Events for Main Success Scenario: |  |
| \-\> | 1\. The user specifies search qualifiers (interests, season, duration, location, places to eat, social aspects) and submits the search request.  |
| \<- | 2\. The system processes the user's search request by searching for matching activities in the database and displays a list of activities on the results page. |
| Flow of Events for Extensions (Alternate Scenarios): |  |
| 2.a No search results | 
| \<- | 2.a.1 The system informs the user that no activites match their search request and prompts them to go back to the home page. |

## UC-1.2: Search for All Available Activities
| Use Case UC-1.2:| Filtering and Search for Activities - Search for All Available Activities|
| --------------- | --------------------------|
| Related Requirements: | As a user, I want to search for all available activities so that I do not limit the recommendations. | 
| Related Issues: | #15, #22, #10 |
| Related Designs: | [Home Page](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Designs#home-page), [Results Page](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Designs#results-page-activity-search) |
| Initiating Actor:        |  User |
| Actor's Goal:            |  The user finds a list of all available activities. |
| Participating Actors:    |  None |
| Preconditions:           |  The user is on the home page or the results page of the system where they see the search button. |
| Postconditions:          |  The user is directed to the results page where all available activities are listed. |
| Flow of Events for Main Success Scenario: | |
| -> |1. The user clicks the search button in the search mask. |
| <- |2. The system retrieves all activities from the database and displays them in a list on the results page. |
| Flow of Events for Extensions (Alternate Scenarios): | |
| 2.a No activities available. | |
| <- <br> <- | 2.a.1 The system informs the user that no activities are available. <br> 2.a.2 The system prompts the user to check back later. |

## UC-1.3: Changing Filters
| Use Case UC-1.3: | Filtering and Search for Activities - Changing Filters |
| ---------------- | -------------------------- |
| Related Requirements: | As a user, I want to change filters after committing the search request so that I can add or delete filters on the go. |
| Related Issues: | #15, #23 |
| Related Designs: | [Results Page](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Designs#results-page-activity-search) |
| Initiating Actor:  | User |
| Actor's Goal: | The user finds an updated list of filtered activities. |
| Participating Actors: | None |
| Preconditions: | The user submitted a search request and is on the results page. |
| Postconditions: | The results page is updated according to the newly set filters. |
| Flow of Events for Main Success Scenario: | |
| -> | 1. The user deletes or adds at least one of the following qualifiers: Interests, season, duration, location, places to eat, social aspects and sends the updated search request. |
| <- | 2. The system displays activities accordingly. |
| Flow of Events for Extensions (Alternate Scenarios): | |
| 1.a User clears all filters | |
| <- | 1.a.1  The system displays a list of all available activities without any filters applied, effectively resetting the search. |
| 2.a No activity matches filters. | |
| <- <br> <- | 2.a.1 The system informs the user that there is no suitable activity available. <br> 2.a.2 The system prompts the user to change filters again. |
