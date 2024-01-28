## Project

### Name of project

Coursify

### List of team members

- Imaan Gill
- Donghoon Jeong
- Paul Oh
- Sky Ouyang

### Overview of the project goals

Create an efficient digital solution (desktop app) to allow students to take notes and track them on a per-course basis integrated with general course information such as course ratings, assignment grades, and general comments.

## Meeting Minutes

[Meeting Minutes](https://git.uwaterloo.ca/i29gill/cs346/-/wikis/Meeting-Minutes)

## Requirements

### Problem

Students don’t have an easy way of taking notes and tracking them on a per-course basis with their general course information.

### Target users

Students at the University of Waterloo.

### Role-Based Persona

Eris B. Grayrat

Age: 19 Occupation: Student Location: Waterloo Archetype: Learner Personality: Tech-savvy; Friendly; Ambitious

### Bio

Eris is a first-year Computer Science student at the University of Waterloo. Having successfully graduated high school with a high GPA, she aims to continue to stay organized and tackle courses in a well-structured manner throughout her post-secondary journey. As a dedicated and ambitious student, she loves leveraging digital apps and tools to stay organized and practice efficient study methods.

### Goals

Eris is passionate about CS and wants to excel greatly in her academic career. She values highly efficient and organized note-taking/tracking systems.

### Concerns

Eris has been using various note-taking apps and tools but finds them too segmented. She believes there's a need for a comprehensive, all-in-one app that can help her manage all her course-related information efficiently. Being able to seamlessly integrate information shown on places like UW Flow is a big pain point she’d like to see such an app address.

### Typical Day

Eris starts her day by attending her lectures, then she goes to study in the library and wraps up the day by working on assignments. She likes to keep an online calendar to help her manage her lecture schedule and other extracurricular activities. In her free time, she enjoys working on coding projects and participating in local coding events such as hackathons.

### Interview Feedback

"I'm always on the search for new apps to help me stay organized and on top of my coursework." - Nikhil Budathoki

"I love coding, but sometimes keeping track of assignments, projects, and deadlines can get overwhelming." - Diana Chung

### Major features of the project

1. Allow users to create courses and fill in course information manually.
2. Course pages contain an assignment table for users to keep track of their progress, a notes table to keep track of individual notes, user ratings, and reviews of their courses.
3. UW Open API integration to auto-fill course data including lecture time and course description if a corresponding Course Code exists within the UW database.
4. Markdown note editor that allows users to personalize their notes for each course.
5. Keyboard functionality for notes:

- Ctrl+b for bold
- Ctrl+i for italics
- Ctrl+5 for Strikethrough
- Ctrl+c for Copy
- Ctrl+v for paste
- Ctrl+z for undo

 6. Seamless navigation sidebar that allows users to switch between course pages and notes.
 7. Settings dialog with Help and Preferences section.
 8. User Preferences are saved to the user's local device and saved window size, location, and visual settings. User preferences persist between application launches.
 9. User data saves to the cloud including, courses, notes, and assignment information, and persists across multiple devices upon login.
10. User authentication and secure login and sign up using JWT Authorization.
11. Help section with GIFs for different user flows to use the app.
12. Different themes for UI for users to personalize their colour scheme of the app as desired.

## Design

### UI Design

Majority of UI decisions and designs are based on [figma](https://www.figma.com/file/FUEhYR6Id0fRLmblhjcYAs/Coursify-(CS346)?type=design&node-id=0-1&mode=design) created in Sprint 1.

### Class Diagram of Data Models

![image](https://github.com/DJHoon24/Coursify/assets/55905294/4bff7a53-3597-4afd-95d7-c42504e2d5a0)

The class UML diagram shows the data models that we used to create our app.

### Architecture Design

![image](https://github.com/DJHoon24/Coursify/assets/55905294/429b74b0-4b54-46af-a3cc-6bba9333abf0) The architecture design shows how our app is integrated. The frontend GUI of our app is linked to the data models, local persistence, and the singleton pattern. The singleton pattern gets the data from both the microservice backend and the UW Open API. The microservice backend built using Ktor is deployed on the cloud using Heroku and it communicates data between the MongoDB database and the frontend using REST APIs. The MongoDB database is also uploaded in the cloud on MongoDB's cloud platform.

### Discussion of significant design decisions

- User singleton was used to simplify integration between the cloud database and local user changes and managers' flow of data between the server and the client application. It also allowed us to update composables when the user singleton and helped manage the states that each composable would use to create the UI.
- For user flows between pages, a custom navigator was created that determines which composable page should be displayed in the window to give a seamless user experience when going through different pages.
- User preferences were kept local to the device to allow users to personalize their preferences specific to their device and with different resolutions and hardware specifications on their different devices. We found that user preferences would best be saved locally over users tied to the cloud DB.

## Discussion

### Best practices used

One of our good practices was to communicate very often between the team members. Since everyone has other courses and life matters to take care of, we set up a Discord (very similar to MS Teams) group online where we can easily communicate via text or call as a group. We could easily know each other's availability, conduct team meetings efficiently, and often do pair programming when we needed help. Team members would often help each other out when running into a problem by doing a quick call to do pair programming with our screenshared.

Another best practice we had was pivoting quickly and not sticking to an ineffective solution when we found a better one. For instance, we initially wanted our frontend GUI app to communicate directly to the database. However, when setting up the database, we found that we would have to send the entire database file from local to the cloud every time there was an update - which would cause race conditions in our data. Thus, we quickly pivoted to having a Ktor backend microservice that would directly communicate with the database to avoid such problems.

### What worked well for us

Scheduling a standup a day or two before the demo helped us wrap up our sprint work and determine how to best approach presenting our sprint's work. We used these meetings to sort merge conflicts, integrate our work together and ensure everyone was aligned on how each feature of the app worked. This definitely helped us stay on schedule and quickly resolve any issues anyone found.

Merge requests and the CI/CD pipeline worked very well for us. Oftentimes, when someone reviewed a PR they were able to find little issues or possible complications with other people's work. This helped alleviate any development debt that could arise if we just pushed blindly to our main branch. Furthermore, the CI/CD pipeline helped us ensure we were doing an ample amount of unit testing and to find any inadvertent bugs that may be caused by the continuous refactoring we did.

### What we would do differently

We would try to do more proof of concept research for functionality that we would like to add in the foreseeable future. Some features initially planned didn't take into account the cloud aspect of deployment. Specifically, our original implementation of persistence was done through a local DB file using SQLite. Upon further investigation later on in the sprint, we found a lot of issues with cloud deploying our SQLite DB and needed to pivot quickly to MongoDB. This pivot took a lot of refactoring and overriding of a lot of previous work. Although we did research in the first sprint for what DB we would use, we didn't do a deep enough dive into our cloud microservice. Next time, before we go head-on into implementing a specific feature of the library, we will do thorough research into the complications and consequences of the things we use in the scope of our goals for the project. Not only observing short-term goals but also long-term goals to avoid as much tech debt as possible.

We will try and continue to improve our time management skills to give space for bug fixes and integration of multiple features. In our first and second sprints, there were a couple of instances where we would wrap up our individual features near the time of the demo. As a result, we found some complications in getting all features merged into main and conflicting dependency issues. The resolution process took more time out of everyone's day and we had to cram finishing some tasks late into the night. Instead, next time we will aim to get our features merged into the main sooner or have our features ready sooner to alleviate some last-second cramming. This will give the team ample time to sort out any unforeseen issues or determine any compatibility issues between features being implemented earlier in the sprint.

### Incompleted features

Some features that we had initially proposed were limited by the API functionality or libraries used. For instance, UW Open API doesn't allow users to specifically fetch all their user data given a questID or personal identifier and we were unable to do any user-specific fetching of course data. We opted to allow users to use general course codes to pre-populate some data to make their experience easier. Additionally, we found complications with the markdown library and could not import images and show the images on the markdown window. This would have required a whole markdown compiler to be made from scratch and was out of the scope of the project requirements for our user.
