# Iterations
## Iteration I: Requirements Engineering (3 weeks, 60 hours)
**Goal**: The goal of this iteration is gathering and refining all the necessary functional and non-functional requirements for the Estonishing Estonia website.

### Activities:
- Requirements Elicitation:
    - Create personas and scenarios. #1
    - First customer meeting
    - Second customer meeting
    
- Requirements Analysis:
    - Document functional and non-functional requirements as user stories. #2, #3
    - Group user stories into features and prioritize them. #4

- Requirements Specification:
    - Use case specification for two user stories. #5, #6

- Further project documentation:
    - Create product vision and project plan. #7

- Collaboration infrastructure:
    - Setup GitLab repository
    - Create basic project structure. #8

### Deliverables:
- Product vision 
- Functional requirements (High Level)
- Use cases
- Non-functional requirements
- Project plan and scope
- Collaboration infrastructure
- Use case diagram

## Iteration II: Complete use case specification, Implementation of Core Features (3 weeks, 60 hours)
**Goal**:  The main goals of this iteration are (i) to implement the core functionalities for user account creation and activity search, and (ii)to complete the use case specifications.

### User Stories / Use Cases to Implement:
1. Filtering and Search for Activities
     1. As a user, I want to send a search request so that I receive a list of suitable activities.
2. Account Creation
     1. As a user, I want to be able to sign up to the system via Google, Facebook or email so that I can make my own profile on the website.

### Tasks:
1. Filtering and Search for Activities:
     * Task 1.1: Backend Development for Search Feature #56 
     * Task 1.2: Frontend Development for Search Form. #10 
2. Account Creation:
     * Task 2.1: Backend Development for Sign-Up Feature. #11 
     * Task 2.2: Frontend Development for Sign-Up Form. #12 
3. Wireframe and Mockup Creation:
     * Task 3.1: Wireframe Design. #13 
     * Task 3.2: Mockup Creation. #14 
4. Continuous Integration (CI) Setup:
     * Task 4.1: Automate Build and Test Processes #18 
5. Privacy and Security Setup:
     * Task 5.1: Privacy Policy and Cookie Consent #73 #74 
6. Use Case Specifications. #15 

### Deliverables:
* Functional **Activity Search** module(UI+Backend).
* Functional **Account Creation** module(UI+Backend).
* Wireframes and Mockups for core pages.
* CI Pipeline Setup for automated builds and testing.
* Privacy Policy and Cookie Banner.
* Updated Wiki Documentation including use cases, wireframes, and unit test reports.
* Release Notes documenting supported features and any known issues.
* Use Case Specifications

## Iteration III: Implementation of most of the functionality (3 weeks)
**Goal**: The main goal of this iteration is to implement most of the core functionality, ensuring that essential features are working end-to-end.

### User Stories to Implement:
1. Viewing Activities:
      * As a user, I want to access a short description of a recommended activity.
      * As a user, I want to access up-to-date information about opening hours.
      * As a user, I want to see the location of an activity on Google Maps.
2. User Account Management:
      * As a registered user, I want to log in, log out, update profile information, reset my password, and delete my account.
3. Bookmarks Management:
      * As a registered user, I want to mark favorite activities, save them to different planned trips, and view all bookmarks.


### Tasks

* Backend and frontend development for activity viewing. #75, #76
* Backend and frontend development for user account management. #77, #78
* Implement bookmark management for saving and organizing activities.#79, #80
* Conduct testing and validation for completed features. #81

### Deliverables:
* Functional modules for viewing activities and account management.
* Bookmark management system.
* Testing reports and release notes for implemented features.

## Iteration IV: : Final Features and Cleanup (3 weeks)
**Goal**: The goals of this iteration are to inalize all functionalities, to implement remaining features, to conduct thorough testing, and to 
clean up.

### **Update Notice (18.11.24)**

This scope has been updated to match the current progress of the project. Changes were made to focus on completing the most important features within the available time. Some planned features were removed due to time limits.


### User Stories / Use Cases to Implement:
1. Recommendation Engine (Basic Version)
   - As a user, I want to specify qualifiers to receive personalized recommendations.
   
2. Bookmarks Management
   - As a registered user, I want to mark favorite activities and view them later.
 
3. User Experience Enhancements
   - View **most popular activities** on the homepage.

### **User Stories Removed from Scope:**

1. Planning and Building Trips
   - As a registered user, I want to plan and view trips, as well as add activities.

2. Ratings
   - As a registered user, I want to rate an activity and mark stories that I like.

3. User Experience Enhancements
   - Implement **language choice** between English, Estonian, and Finnish.


4. Additional Features
   - Access to **podcasts**, **FAQ**, and **tram adventures**.

### Tasks:
1. Recommendation Engine:
   - Task 1.1: Backend Development for Basic Recommendations #82
   - Task 1.2: Frontend Development for Recommendations #83

2. Bookmarks:
   - Backend and frontend development for bookmarks functionality #79, #80
   - _**This task is carried over from 3rd iteration.**_

3. Testing:
   - Conduct testing and validation for completed features. #81 
   - _**This task is carried over from 3rd iteration.**_

4. UI and Content Finalization:
   - Ensure the design is consistent with mockups and integrate collected content. #95 



### Deliverables:
- Fully functional system with core features.
- Testing reports covering automated, internal acceptance, performance, and usability testing. 
- Release notes, and updated documentation.
- Final presentation and handover of the product to the customer.