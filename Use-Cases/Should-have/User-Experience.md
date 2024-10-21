## UC-9.1: Seeing a Picture for Each Activity
| Use Case UC-9.1: | User Experience - Seeing a Picture for Each Activity |
| ---------------- | -------------------------- |
| Related Requirements: | [FR-9.1](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Functional-requirements---High-level#should-have) |
| Related Issues: | #15, #45, #75, #76  |
| Related Designs: | [Detailed Activity View Page](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Designs#detailed-view-activity) |
| Initiating Actor:  | User |
| Actor's Goal: | Displaying a picture of the activity on the respective detailed view page of the activity. |
| Participating Actors: | None |
| Preconditions: | The user is on the results page. |
| Postconditions: | A picture of the activity is visible on the detailed view page. |
| Flow of Events for Main Success Scenario: | |
| -> | 1. The user navigates to the detailed view page by clicking on an activity. |
| <- | 2. The system displays at least one image on the page. |
| Flow of Events for Extensions (Alternate Scenarios): | |
| 2.a No images in the database. | |
| <- | 2.a.1 The system displays a placeholder image. |
| **Acceptance Tests** | | 
| **Test 1**: Main flow | |
| Test Description | Verify that the system displays at least one image on the detailed view page of an activity. |
| Steps | <ul><li>Navigate to the activity search results page.</li><li>Select an activity from the results list and click to view the detailed page.</li><li>Check if an image of the activity is displayed on the detailed view page.</li></ul> |
| Expected Outcome | The system displays at least one image for the activity on the detailed view page. | 
| **Test 2**: Alternate Flow (No Images Available) | |
| Test Description |  Verify that the system displays a placeholder image when no images are available in the database for an activity. |
| Steps | <ul><li>Navigate to the activity search results page.</li><li>Select an activity that does not have any images in the database.</li><li>Check if a placeholder image is displayed on the detailed view page.</li></ul>  |
| Expected Outcome | The system displays a placeholder image when no images are available for the activity. |

## UC-9.2: Changing Languages  
| Use Case UC-9.2: | User Experience - Changing Languages |
| ---------------- | -------------------------- |
| Related Requirements: | [FR-9.2](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Functional-requirements---High-level#should-have) |
| Related Issues: | #15, #46 |
| Related Designs: | [Any Page](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Designs) |
| Initiating Actor:  | User |
| Actor's Goal: | The user wants to select a language to change to. |
| Participating Actors: | None |
| Preconditions: | None |
| Postconditions: | The website is displayed in the selected language. |
| Flow of Events for Main Success Scenario: | |
| -> | 1. The user selects another language from the list (EE, FI, EN). |
| <- | 2. The system reloads the webpage and displays it in the chosen language. |
| Flow of Events for Extensions (Alternate Scenarios): | |
| - | |
| **Acceptance Tests** | | 
| **Test 1**: Main flow | |
| Test Description | Verify that the user can change the language of the website to one of the available options (Estonian, Finnish, English). |
| Steps | <ul><li>Click on the language selection dropdown or list on the navigation top bar.</li><li>Select a different language from the options (Estonian, Finnish, or English).</li><li>Observe if the website content updates to the selected language.</li></ul> |
| Expected Outcome | The website reloads and displays content in the chosen language. | 

## UC-9.3: Most Popular Activities
| Use Case UC-9.3: | User Experience - Most Popular Activities |
| ---------------- | -------------------------- |
| Related Requirements: | [FR-9.3](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Functional-requirements---High-level#should-have) |
| Related Issues: | #15, #47 |
| Related Designs: | [Home Page](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Designs#home-page) | 
| Initiating Actor:  | User |
| Actor's Goal: | The user wants to see 10 most popular activities on the home page. |
| Participating Actors: | User |
| Preconditions: | None |
| Postconditions: | 10 most popular activities are displayed on the home page. |
| Flow of Events for Main Success Scenario: | |
| -> | 1. The user navigates to the home page. |
| <- | 2. The system determines the 10 activities that are most viewed/ liked and displays them. |
| Flow of Events for Extensions (Alternate Scenarios): | |
| 2.a Less than 10 activities in the database | |
| <- | 2.a.1 The system displays all available activities on the home page. |
| **Acceptance Tests** | | 
| **Test 1**: Main flow | |
| Test Description | Verify that the 10 most popular activities are displayed on the home page based on user engagement (views, ratings). |
| Steps | <ul><li>Open the home page.</li><li>Observe the "Most Popular Activities" section.</li><li>Count the number of displayed activities.</li></ul> |
| Expected Outcome | The system displays exactly 10 activities in the "Most Popular" section on the home page. | 