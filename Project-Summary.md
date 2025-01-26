## What went well
### a. Team and Collaboration
- Communication: We agreed on means of communication in the beginning and used these regularly and effectively. We met every week in person to update each other on the progress and to discuss and assign tasks. The communication with the customer was mainly conducted by our project manager. The customers were satisfied with it. 
- Roles and responsibilities: Clear roles were defined and tasks were distributed based on individual strengths.
- Goal Alignment: Shared objectives were established and every team member was aligned with the project’s vision and goals.
- Time management: We coordinated schedules, met most of the deadlines, and managed shared timelines effectively.

### b. Project development process
- Requirements Engineering: We used elicitation techniques (e.g., personas, interviews with the customer), which provided comprehensive and accurate requirements for the project. The personas and scenarios created during this stage helped us deeply understand user needs and align them with project goals. Collaborating with stakeholders ensured no critical requirement was overlooked, and feedback loops allowed for early corrections. Breaking requirements into user stories helped streamline the development process. We documented use cases to ensure that both functional and non-functional requirements were thoroughly addressed, serving as a foundation for testing and design. The prioritization of requirements using a MoSCoW (Must, Should, Could, Won’t) matrix helped focus on high-value features early.
- Design: Creating interactive mockups and wireframes (using tools like Figma) enabled rapid visualization of the UI/UX, gathering customer feedback quickly. The database schema design was based on use case requirements and user stories, ensuring a robust structure that scaled with our data needs. Frequent iterations between design and requirements ensured consistency and alignment, especially for changes introduced during development.
- Coding and Testing: We broke coding tasks into manageable modules, ensuring incremental progress and reduced complexity. We tried to adopt coding standards. We tried to implement at least unit tests for the core features.

## What should have been done differently
### a. Team and Collaboration
- Communication: We could have informed the customer more often about our progress by showing them the current working versions of the website. For that, dates for version delivery would have improved the process.
- Roles and responsibilities: The distribution of workload to each member was also distributed across iterations (requirement engineers and designers mainly worked in the first iterations, lead programmers worked more in the last iterations). There could have been more participation of some members in the respective iterations.
- Time management: Some deadlines were not met, so a better time management would have increased the satisfaction with the process.

### b. Project development process
- In general, we struggled with delivering the scope that was agreed upon with the customers. A better and clearer distribution of work could have helped.
- Coding and Testing: next time, we could try to apply test-driven development to improve code quality and reduce debugging time later. Also, regular code reviews could have improved effectiveness and thoroughness. Testing could have also been expanded to integration and end2end tests.

## What we learnt
- Coding skills: it was the first time for all of us to set up our own website with javascript and React/ Node.js. In the process, we learnt how to deploy a website including a database via a remote webserver. Part of it was setting up automated pipelines for deployment.
- Collaboration and communication: it was interesting to see how projects with real customers work. We learnt how to manage customer contact professionally. We also learnt how to use Gitlab effectively for documentation and code management.
- Time Management: We improved our planning, scheduling, and meeting deadlines within sprints. We also learnt how to prioritize tasks effectively to balance scope, quality, and deadlines.
- Domain-specific knowledge: Understanding stakeholder’s needs in the tourism sector in Estonia.
- Other skills: We adapted to new tools and technologies.

## Customer’s opinion
- Overall feedback: the customers highlighted our good organization and clear communication, but pointed out again that we couldn’t deliver everything in the scope.
- Future intentions and agreements: We will handover the source code in a compressed folder, with documentation and installation tutorial present. There are minor changes requested concerning the implemented features that we could not manage to resolve until the deadline unfortunately. 

## Member summaries
### Hanna
My roles in the project were Lead Requirements Engineer, Programmer, Designer and Tester.
In the first two iterations, I mainly addressed requirements engineering. This included requirements elicitation, analysis and specification. I contributed to collecting the functional and non-functional requirements and specifying them as user stories and use cases with main and alternative flows. I also wrote acceptence tests for most of the use cases. In this stage, communication with the client was also neccessary to agree on the features to be implemented. Additionally, I helped to build the wiki, with project plan and project vision among other pages, on Gitlab. In my role as a designer, I created basic wireframes for the core pages of the website and brought them into agreement with the clients. <br>

In the third iteration, I participated in coding as well. My task was to implement user account management, which means login and logout functionality and also update and delete profile. I had some difficulties there, but I could make the backend work in the end.
I also implemented unit tests for user account management. On top of that, I set up the CI/CD pipeline by adding the gitlab runner to the deployment server and configuring the yaml-file. <br>

In the last iteration, I started implementing the basic recommendation engine, including cookie management for storing searches in the browser. Unfortunately, it only worked locally and was not deployed on the webserver.
In the end, I tidied up the repository to make it presentable and useful for further work on the project.

### Anna
1. Project management
     - As the project manager, I made sure the team stayed organized and productive throughout the development process.
     - Coordinated team meetings to encourage collaboration and track progress.
     - Managed the team’s workflow, clarified tasks when needed and motivated team members to stay on schedule and complete their assignments.
     - Actively tracked the progress of the project to make sure we met deadlines and addressed any delays or blocks.

2. Client communication
     - Maintained regular communication with the clients to gather feedback and clarify requirements.
     - Presented the team’s progress to the clients during meetings and demo sessions.
     - Acted as the main point of contact, ensuring that the clients were informed about project updates and addressing any concerns.

3. Requirements engineering
     - Contributed to the creation of requirements and use cases by getting information from the clients about their needs and expectations for the platform.
     - Collaborated with the team to analyze and specify features, ensuring they were aligned with the project goals.

4. Design
     - Developed the design prototype of the website.
      ![image](uploads/35347f4d1bea8be9c5de614b96347096/image.png){width=729 height=338}

5. Manual testing
     - Conducted manual testing of the platform 
     - Checked for design inconsistencies and overall usability.
     - Reported bugs and issues to the team for resolution and ensured they were fixed.



### Harin
I worked for Lead Programmer, Requirements Engineer, and Tester.

Lead Programmer
- Worked as the main frontend developer: Implement pages designed by the team exactly as they were on the web.
- Immediately incorporated customer feedback provided by the project manager.
- Communicate effectively within the team, and helped fellow programmers resolve any errors they encountered.
- During peer reviews, primarily conduct code reviews for other team.
- Review code from other team members and identify errors.

Requirements Engineer
- Make and document about one of the main user cases
- Review and make revisions to the user stories, and performed classification tasks.
- Based on meetings with the client, provide suggestions on what could be developed within the relatively short project timeline and what might be difficult to develop, offering compromise solutions.

Tester
- Write test codes related to the frontend and use cases.

Tasks
- Managed GitLab issues.
- Provide guidance to team members on how to use GitLab(clone repository, tokens...).
- Collaborate with the team to design the overall architecture of the project.
- Server security management (minor responsibility).


### Theo
**What went well**

Good communication during all the semester between us. Everyone fulfilled its role correctly so that teamwork was efficient. 

**What should have been done differently**

Nothing to say about team and collaboration part. 

For development process: 
- Create a Docker configuration: it should have been much easier for the local installation and setup (dependencies) for our website, but I discovered how works Docker only at the end of the semester. 
- Use environment variables since the beginning: in order to simplify the switch configuration between local and server, I would have preferred to define environment variables since the beginning rather than hard coded parts. Because of that, we lost a certain amount of time to always switch the configuration with replacing hard coded parts in every files. 
- Use Node backend components: for the Sign Up feature, I first started to create php files, in a very standard manner. It took me more than a whole week of work to make it work, because I didn’t know anything about that. Afterwards, I discovered Node components which were much easier to use (especially for the connection with frontend). 

**What I learnt**

As for me, all were completely new in this course. That is why I struggled a lot, but I have at the same time learned plenty of things, especially technically (Gitlab repository, Nodejs, React, creating a server and hosting a website on it…). It was also the first time I worked for a client, so it was nice to experience how to work in this context. 


Summary Théo:

During the project, I mostly worked on the technical stuff of the website. It was a risky bet since I have never experienced that beforehand, but I wanted to take the opportunity to improve my technical skills. That is the reason why it was extremely difficult for me at the beginning to understand how all the things worked. However, it became more and more easier along the semester. Some tasks took me more than a week to achieve during the first half of classes, whereas it only took a few hours to complete at the end. In this way, I understood that I really improved my technical skills, so that my goal has been reached. 
It was also the first time I worked for a client, so it was nice to experience how to work in this context. If I had to do this again, things would definitely go much faster than what it was this semester. 
