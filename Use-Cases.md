![UC3-1 diagram](uploads/fb7fc5c91e50e8df630e015ea437dcd6/UC3-1.png){width="455" height="207"}

UC3.1 Diagram: Sign Up

<table>
<tr>
<th>Use Case UC-3.1:</th>
<th>Account Creation - Sign Up</th>
</tr>
<tr>
<td>Related Requirements:</td>
<td>

#6 
</td>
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

\<-
</td>
<td>

2. a. The user is not redirected to the registration page.

   An error occured, and the redirection leads to a blank page.
</td>
</tr>
<tr>
<td>

\<-
</td>
<td>

2. b. The "Facebook" button is not visible.

   The user cannot sign in using its Facebook account.
</td>
</tr>
<tr>
<td>

\<-
</td>
<td>

2. c. The "Google" button is not visible.

   The user cannot sign in using its Google account.
</td>
</tr>
<tr>
<td>

\<-
</td>
<td>

2. d. The email field is not visible.

   The user cannot sign in using its mail.
</td>
</tr>
<tr>
<td>

\<-
</td>
<td>

3. aa. The "Send a link for registration" button is not visible.

   The user cannot sign in using its mail.
</td>
</tr>
<tr>
<td>

\-\>
</td>
<td>

3. ab. When the user clicks on the "Send a link for registration" button, nothing happens.

   The user cannot sign in using its mail.
</td>
</tr>
<tr>
<td>

\<-
</td>
<td>

4. aa. The website does not send a registration link to the given email address, nothing happens.

   The user cannot sign in using its mail.

   He must try to send again the registration link.
</td>
</tr>
<tr>
<td>

\-\>
</td>
<td>

5. aa. The user cannot click on the given link.

   The user cannot sign in using its mail.

   He must try to send again the registration link.
</td>
</tr>
<tr>
<td>

\<-
</td>
<td>

6. aa. The link does not redirect the user to the website, so he cannot confirm the registration.

   He must try to send again the registration link.
</td>
</tr>
<tr>
<td>

\<-
</td>
<td>

6. ab. The link redirects the user to the website, but the registration failed.

   He must try to send again the registration link and start again the procedure.
</td>
</tr>
<tr>
<td>

\-\>
</td>
<td>

3. ba. The user cannot click on the "Facebook" button.

   The user cannot sign in using its Facebook account.
</td>
</tr>
<tr>
<td>

\<-
</td>
<td>

3. bb. The "Facebook" button is not visible.

   The user cannot sign in using its Facebook account.
</td>
</tr>
<tr>
<td>

\<-
</td>
<td>

4. ba. The website does not redirect the user to the Facebook sign up form.

   The user cannot sign in using its Facebook account.
</td>
</tr>
<tr>
<td>

\-\>
</td>
<td>

5. ba. The user is not able to log in to its Facebook account.

   He must create an account using an alternative method (mail or Google).
</td>
</tr>
<tr>
<td>

\<-
</td>
<td>

6. ba. The user is not redirected to the website, so he cannot confirm the registration.

   He must try again the procedure.
</td>
</tr>
<tr>
<td>

\-\>
</td>
<td>

3. ca. The user cannot click on the "Google" button.

   The user cannot sign in using its Google account.
</td>
</tr>
<tr>
<td>

\<-
</td>
<td>

3. cb. The "Google" button is not visible.

   The user cannot sign in using its Google account.
</td>
</tr>
<tr>
<td>

\<-
</td>
<td>

4. ca. The website does not redirect the user to the Google sign up form.

   The user cannot sign in using its Google account.
</td>
</tr>
<tr>
<td>

\-\>
</td>
<td>

5. ca. The user is not able to log in to its Google account.

   He must create an account using an alternative method (mail or Facebook).
</td>
</tr>
<tr>
<td>

\<-
</td>
<td>

6. ca. The user is not redirected to the website, so he cannot confirm the registration.

   He must try again the procedure.
</td>
</tr>
<tr>
<td>

NB: The arrows on the left indicate the direction of interaction: -\> Actor's Action; \<- System's reaction
</td>
<td>

</td>
</tr>
</table>

![프레젠테이션1](uploads/f86a6f9d247079713477b1c004e49aff/프레젠테이션1.png)

| Use Case UC-1.1:| Filtering and Search for Activities - Search Request|
| --------------- | --------------------------|
|Related Requirements:    | I want to send a search request so that I receive a list of suitable activities.                  |
|Initiating Actor:        | User                  |
|Actor's Goal:            | The user finds a list of activities that match with the search request.                  |
|Participating Actors:    | None.                  |
|Preconditions:           | The input field for search request is available for the user.                  |
|Postconditions:          | The user receives a list of activities that match with their search request.                  |
|Flow of Events for Main Success Scenario:    |
|->|1. The user writes the keyword they want in the input field(search box), and click "Search" button.                                      |
|<-|2. The system processes the user's search requrest in the database for activities in server.                                       |
|<-|3. The system returns(displays) a list of activities that match with the user's search request.                               |
|Flow of Events for Extensions (Alternate Scenarios):|         |
|->|1.a. The user sends an empty search request.                                      |
|->|1.b. The user sends an invalid search request(wrong language, random number etc.)                                      |
|->|1.c. The user sends a search request but there are no activities that match with search request.                                      |
|<-|2.a. The system informs that the user can't send request with empty input.                                      |
|<-|2.b. The system informs the user to send a valid search request.                                       |
|<-|2.c. The system returns and displays the "No results found" message and suggests other activities that is similar to the search request.                                       |