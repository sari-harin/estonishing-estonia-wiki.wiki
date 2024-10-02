## UC-1.1: Send Search Request

![프레젠테이션1](uploads/f86a6f9d247079713477b1c004e49aff/%ED%94%84%EB%A0%88%EC%A0%A0%ED%85%8C%EC%9D%B4%EC%85%981.png)

| Use Case UC-1.1: | Filtering and Search for Activities - Send Search Request |
|------------------|-----------------------------------------------------------|
| Related Requirements: | #5 |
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

## UC1-3: Changing Filters