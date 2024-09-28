<table>
<tr>
<th>Use Case UC-3.1:</th>
<th>Account Creation - Sign Up</th>
</tr>
<tr>
<td>Related Requirements:</td>
<td>#US13</td>
</tr>
<tr>
<td>Initiating Actor:</td>
<td>User.</td>
</tr>
<tr>
<td>Actor's Goal:</td>
<td>The user must have the possibility to sign up with different ways (mail, Facebook or Google account) in order to have its own personal account on the website.</td>
</tr>
<tr>
<td>Participating Actors:</td>
<td>User.</td>
</tr>
<tr>
<td>Preconditions:</td>
<td>

The user must have:

* A valid mail address; or
* A Google account; or
* A Facebook account.
</td>
</tr>
<tr>
<td>Postconditions:</td>
<td>The user created its own personal account on the website.</td>
</tr>
<tr>
<td>Flow of Events for Main Success Scenario:</td>
<td>

</td>
</tr>
<tr>
<td>

\-\>
</td>
<td>

1. The user clicks on the registration page.
</td>
</tr>
<tr>
<td>

\<-
</td>
<td>

2. The website redirects the user to the registration page.

   The user must see two buttons:
   * "Facebook": sign in with a Facebook account
   * "Gmail": sign in with a Google account

   and one hollow field to enter its email.
</td>
</tr>
<tr>
<td>

\-\>
</td>
<td>

3. a. The user clicks on the email field, writes its mail and clicks on the "Send a link for registration" button.
</td>
</tr>
<tr>
<td>

\<-
</td>
<td>

4. a. The website sends a registration link to the given email address. 
</td>
</tr>
<tr>
<td>

\-\> 
</td>
<td>

5. a. The user clicks on the given link.
</td>
</tr>
<tr>
<td>

\<-
</td>
<td>

6. a. The link redirects the user to the website and confirms the registration.
</td>
</tr>
<tr>
<td>

\-\>
</td>
<td>

3. b. The user clicks on the "Facebook" button.
</td>
</tr>
<tr>
<td>

\<-
</td>
<td>

4. b. The website redirects the user to the Facebook sign up form.
</td>
</tr>
<tr>
<td>

\-\>
</td>
<td>

5. b. The user logs in to its Facebook account.
</td>
</tr>
<tr>
<td>

\<-
</td>
<td>

6. b. The user is redirected to the website and confirms the registration.
</td>
</tr>
<tr>
<td>

\-\>
</td>
<td>

3. c. The user clicks on the "Google" button.
</td>
</tr>
<tr>
<td>

\<-
</td>
<td>

4. c. The website redirects the user to the Google sign up form.
</td>
</tr>
<tr>
<td>

\-\>
</td>
<td>

5. c. The user logs in to its Google account.
</td>
</tr>
<tr>
<td>

\<-
</td>
<td>

6. c. The user is redirected to the website and confirms the registration.
</td>
</tr>
<tr>
<td>Flow of Events for Extensions (Alternate Scenarios):</td>
<td>

</td>
</tr>
<tr>
<td>

\-\>
</td>
<td>1.a</td>
</tr>
<tr>
<td>

\-\>
</td>
<td>1.b</td>
</tr>
<tr>
<td>

\<-
</td>
<td>2.a</td>
</tr>
<tr>
<td>

\-\>
</td>
<td>3.a</td>
</tr>
<tr>
<td>

NB: The arrows on the left indicate the direction of interaction: -\> Actor's Action; \<- System's reaction
</td>
<td>

</td>
</tr>
</table>

| Use Case UC-1.1:| Filtering and Search for Activities - Search Request|
| --------------- | --------------------------|
|Related Requirements:    | I want to send a search request so that I receive a list of suitable activities.                   |
|Initiating Actor:        | User                  |
|Actor's Goal:            | The user finds a list of activities that match the search criteria.                  |
|Participating Actors:    | None                  |
|Preconditions:           | The search input field is visible to the user.                  |
|Postconditions:          | The user receives a list of activities that match their search request. The system provides a response based on the user's search query.                  |
|Flow of Events for Main Success Scenario:    |
|->|1. The user enters a search query in the search input field.                                       |
|<-|2. The system processes the search request and queries the activity database.                                       |
|<-|3. The system returns a list of suitable activities that match the search criteria, displaying them to the user.                                       |
|Flow of Events for Extensions (Alternate Scenarios):|         |
|->|1.a The user submits the search request without entering any keywords.                                      |
|->|2.a The user enters a search query, but no activities match the search criteria.                                      |
|<-|1.b The system prompts the user to enter a valid search query.                                      |
|<-|2.b The system displays a message: "No results found" and suggests alternative actions (e.g., adjusting the search query).                                      |
|NB: The arrows on the left indicate the direction of interaction: -> Actor's Action; <- System's reaction|