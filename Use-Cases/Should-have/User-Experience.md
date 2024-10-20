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