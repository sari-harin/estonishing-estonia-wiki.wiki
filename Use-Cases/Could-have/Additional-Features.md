## UC-11.1: Tram Lines
| Use Case UC-11.1: | Additional Features - Tram Lines |
| ---------------- | -------------------------- |
| Related Requirements: | [FR-11.1](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Functional-requirements---High-level#could-have) |
| Related Issues: | #15 |
| Related Designs: | [Home Page](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Designs#home-page) |
| Initiating Actor:  | User |
| Actor's Goal: | Accessing information about tram lines and stops for easy exploration of the city via tram. |
| Participating Actors: | None |
| Preconditions: |  The user is on the website. | 
| Postconditions: | The user is able to view detailed information about the city's tram lines and stops. |
| Flow of Events for Main Success Scenario: | |
| -> | 1. The user navigates to the website. |
|| 2. The user clicks on the “Tram Adventures” link in the top bar navigation. |
| <- | 3. The system displays a page with detailed tram information, including tram routes and stops |
| Flow of Events for Extensions (Alternate Scenarios): | |
| 2.a The user tries to access tram information on a mobile device. | |
| <- | 2.a.1 The system adjusts the tram information page for mobile-friendly viewing (responsive design). |

## UC-11.2: Podcasts
| Use Case UC-11.2: | Additional Features - Podcasts |
| ---------------- | -------------------------- |
| Related Requirements: | [FR-11.2](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Functional-requirements---High-level#could-have) |
| Related Issues: ||
| Related Designs: ||
| Initiating Actor:  | User |
| Actor's Goal: | Access podcasts created by locals to learn about authentic experiences. |
| Participating Actors: | None |
| Preconditions: |  The user is on the website, and podcasts have been uploaded and are available for viewing. | 
| Postconditions: | The user can listen to or download podcasts from locals. |
| Flow of Events for Main Success Scenario: | |
| -> | 1. The user navigates to the website. |
|| 2. The user clicks on the “Podcasts” link in the navigation bar. |
| <- | 3. The system displays a page with a list of podcasts organized by categories (e.g., food, travel, culture). |
| -> | 4. The user clicks on a specific podcast. |
| <- | 5. The system loads the podcast page with a play button and additional details (e.g., duration, author). |
| -> | 6. The user clicks play and listens to the podcast. |
| Flow of Events for Extensions (Alternate Scenarios): | |
| 4.a The podcast the user selected is unavailable. | |
| <- | 4.a.1 The system displays a message stating, “This podcast is currently unavailable. Please try again later.” |
| <- | 4.a.2 The system suggests related podcasts that the user might find interesting. |



## UC-11.3: FAQ
| Use Case UC-11.3: | Additional Features - FAQ |
| ---------------- | -------------------------- |
| Related Requirements: | [FR-11.3](https://gitlab.ut.ee/hanna.junk/estonishing-estonia/-/wikis/Functional-requirements---High-level#could-have) |
| Related Issues: | |
| Related Designs: ||
| Initiating Actor:  | User |
| Actor's Goal: | Access the FAQ to get answers to the most commonly asked questions. |
| Participating Actors: | None |
| Preconditions: |  The user is on the website, and the FAQ page is accessible via the footer. | 
| Postconditions: | The user has accessed the FAQ page and found answers to their questions. |
| Flow of Events for Main Success Scenario: | |
| -> | 1. The user navigates to the website. |
| | 2. The user scrolls to the footer and clicks on the “FAQ” link. |
| <- | 3. The system displays the FAQ page with a list of categorized questions and answers. |
| Flow of Events for Extensions (Alternate Scenarios): | |
| 3.a The user’s question is not listed in the FAQ. | |
| <- | 3.a.1 The system displays a message: “Didn’t find what you were looking for? Contact us here.” |