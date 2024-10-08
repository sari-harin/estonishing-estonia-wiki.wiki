## UC-1.1: Send Search Request

![프레젠테이션1](uploads/f86a6f9d247079713477b1c004e49aff/%ED%94%84%EB%A0%88%EC%A0%A0%ED%85%8C%EC%9D%B4%EC%85%981.png)

| Use Case UC-1.1: | Filtering and Search for Activities - Send Search Request |
|------------------|-----------------------------------------------------------|
| Related Requirements: | As a user, I want to send a search request so that I receive a list of suitable activities. | 
| Related Issues: | #5 |
| Initiating Actor: | User |
| Actor's Goal: | The user finds a list of activities that match with the search request. |
| Participating Actors: | None. |
| Preconditions: | The input field for search request is available for the user. |
| Postconditions: | The user receives a list of activities that match with their search request. |
| Flow of Events for Main Success Scenario: |  |
| \-\> | 1\. The user writes the keyword they want in the input field(search box), and click "Search" button. |
| \<- | 2\. The system processes the user's search requrest in the database for activities in server. |
| \<- | 3\. The system returns(displays) a list of activities that match with the user's search request. |
| Flow of Events for Extensions (Alternate Scenarios): |  |
| \-\> | 1.a. The user sends an empty search request. |
| \-\> | 1.b. The user sends an invalid search request(wrong language, random number etc.) |
| \-\> | 1.c. The user sends a search request but there are no activities that match with search request. |
| \<- | 2.a. The system informs that the user can't send request with empty input. |
| \<- | 2.b. The system informs the user to send a valid search request. |
| \<- | 2.c. The system returns and displays the "No results found" message and suggests other activities that is similar to the search request. |

## UC-1.2: Search for All Available Activities
| Use Case UC-1.2:| Filtering and Search for Activities - Search for All Available Activities|
| --------------- | --------------------------|
| Related Requirements: | As a user, I want to search for all available activities so that I do not limit the recommendations. | 
| Related Issues: | #15, #22, #10 |
| Initiating Actor:        |  User |
| Actor's Goal:            |  The user finds a list of all available activities. |
| Participating Actors:    |  None |
| Preconditions:           |  The user is on the home page or the results page of the system where they see the search button. |
| Postconditions:          |  The user is directed to the results page where all available activities are listed. |
| Flow of Events for Main Success Scenario: | |
| -> |1. The user clicks the search button in the search mask. |
| <- |2. The system retrieves all activities from the database and displays them in a list on the results page. |
| Flow of Events for Extensions (Alternate Scenarios): | |
| <- | 2.a No activities available. <br> 2.a.1 The system informs the user that no activities are available. <br> 2. The system prompts the user to check back later. |
| <- | 2.b Database error: The system fails to retrieve activities. <br> 2.b.1 The system informs the user about the database error. <br> 2.b.2 The system suggests to try again later. |
| <- | 2.c The system takes too long to retrieve activites. <br> 2.c.1 The system informs the user that the search took too long. <br> 2.c.2 The system prompts the user to retry the search. |

## UC-1.3: Changing Filters
| Use Case UC-1.3: | Filtering and Search for Activities - Changing Filters |
| ---------------- | -------------------------- |
| Related Requirements: | As a user, I want to change filters after committing the search request so that I can add or delete filters on the go. |
| Related Issues: | #15, #23 |
| Initiating Actor:  | User |
| Actor's Goal: | The user finds an updated list of filtered activities. |
| Participating Actors: | None |
| Preconditions: | The user submitted a search request and is on the results page. |
| Postconditions: | The results page is updated according to the newly set filters. |
| Flow of Events for Main Success Scenario: | |
| -> | 1. The user deletes or adds at least one of the following qualifiers: Interests, season, duration, location, places to eat, social aspects and sends the updated search request. |
| <- | 2. The system displays activities accordingly. |
| Flow of Events for Extensions (Alternate Scenarios): | |
| -> <br> <- | 1.a User clears all filters <br> 1.a.1  The system displays a list of all available activities without any filters applied, effectively resetting the search. |
| <- <br> <- <br> <- | 2.a No activity matches filters. <br> 2.a.1 The system informs the user that there is no suitable activity available. <br> 2.a.2 The system prompts the user to change filters again. |

