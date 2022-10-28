# 1) OVERVIEW

This was the second sprint planning meeting with the client. We discussed the requirements that needed to be met within sprint 3. We are working on an online project and team managing platform. This will be something like Trello, Taiga or Asana.

### Success Criteria
We need to meet all the client’s requirements within this sprint

### User Stories
1. As a user, I want to be able to see my user stories in a task board format so it’s easier to visualize the objectives
2. As a user, I want to be able to update the progress of the user stories so it’s easier to track the progress of the project
3. As a user, I want to be able to see the insights of the project so that I can see how much work my team has
4. As a user, I want to be to upload documents to the project so they’re always safe on the project database
5. As a user, I want to be able to add new team members to my project so more people can work on it

### User Acceptance Tests
1. Given that I am a user, when I view my user stories then I must see them in a task board format so it’s easier to visualize
2. Given that I am a user, when I am done with a certain user story in a certain stage then I must be able to update its progress to the next or final stage
3. Given that I am a user, when I click on the insights tab then I must be able to see the insights for the project and my team members
4. Given that I am a user, when I want to save a document to a project database then I must be able to upload it so it’s safe
5. Given that I am a user, when I want more people to work on the project then I must be able to add them using their email address


### Requirements
• Create visual task board for user stories

• Allow users to add new members to project

• Allow users to see team members on project

• Allow users to update user stories progress

• Allow users to upload documents to the database


# 2) HIGH-LEVEL ARCHITECTURE

## _UML DIAGRAMS_

We are going to describe the high-level architecture of our software system. We would be using the 4+1 Architectural View Model, which is used for describing the architecture of the software-intensive system based on the use of multiple, concurrent views. Those views are Logical View, Development View, Process View, Physical View, and Scenarios.

###    a) Logical View
This view is concerned with the functionality provided to the users, and 
below we used two diagrams for this view, which are:

* **State Diagram**

This view gives the dynamic view of objects, it also defines states for each 
object and how objects transition between states.

![stateDiagram](https://github.com/Software-Designers-69/Software-Organizer/blob/main/src/Sprint4_UML/UML_Diagrams/Logical%20View/stateDiagram.png)

         The diagram above shows the authentication of a user's account,
         where the user would have to sign up or sign in by entering the required
         details so that they can log into our system.

![stateDiagramCREATE](https://github.com/Software-Designers-69/Software-Organizer/blob/main/src/Sprint4_UML/UML_Diagrams/Logical%20View/stateDiagramCREATE.png)

          The diagram above shows how the user creates a dev Team if they want to 
          create one. It shows that they have to click the 'Create Team' button, enter
          the required details for creating a team, and then confirm that they
          want to create a dev Team.

![stateDiagramJOIN](https://github.com/Software-Designers-69/Software-Organizer/blob/main/src/Sprint4_UML/UML_Diagrams/Logical%20View/stateDiagramJOIN.png)

           The diagram above shows how the user joins another dev Team if they want 
           to join one. It shows that the user will get an invite or request to 
           join a dev Team, the Team Admin will either send an invitation to the
           user, then the user will accept, or the Team Admin will approve or not
           the request made by another user that they want to join the Team.

![stateDiagramFORGOT](https://github.com/Software-Designers-69/Software-Organizer/blob/main/src/Sprint4_UML/UML_Diagrams/Logical%20View/stateDiagramFORGOTPASS.drawio.png)

           The diagram above shows what happens when the user forgot their password and
           how they would reset it. The user will click the forgot password button,
           then they will have to enter their email to get the reset link.

![stateDiagramAddDoc](https://github.com/Software-Designers-69/Software-Organizer/blob/main/src/Sprint4_UML/UML_Diagrams/Logical%20View/AddDocStateDiag.drawio.png)

           The diagram above shows what happens when the user adds a document of
           their choice or UML diagrams they drew.

![stateDiagDeletePro](https://github.com/Software-Designers-69/Software-Organizer/blob/main/src/Sprint4_UML/UML_Diagrams/Logical%20View/DeleteProStateDiag.drawio.png)

           The diagram above shows what happens when the user decides to delete their project.

![stateDiagAddMem](https://github.com/Software-Designers-69/Software-Organizer/blob/main/src/Sprint4_UML/UML_Diagrams/Logical%20View/AddMemberStateDiag.drawio.png)

           The diagram above shows how the user can add new team members to their project
           by entering their email address.

![stateDeleteDoc](https://github.com/Software-Designers-69/Software-Organizer/blob/main/src/Sprint4_UML/UML_Diagrams/Logical%20View/stateDeleteDoc.drawio.png)

           The diagram above shows the deletion of the document after being uploaded




* **Class Diagram**  
     
This diagram describes the types of objects in the system and the different 
kinds of relationships that exist among them. It is used to construct and 
visualize the object model design of the system.
![ClassDiagram](https://github.com/Software-Designers-69/Software-Organizer/blob/main/src/Sprint4_UML/UML_Diagrams/Logical%20View/classDiagram.png)

###    b) Development View
This view is concerned with software administration from the point of view 
of the programmer.

* **Component Diagram**

           This diagram shows how different components in a system interact. This 
           the diagram is drawn to help model implementation details and double-check 
           that every aspect of the system's required functions is covered by planned 
           development.
![ComponentDiagram](https://github.com/Software-Designers-69/Software-Organizer/blob/main/src/Sprint4_UML/UML_Diagrams/Development%20View/final_componentDiagram.png)

             The diagram above shows what happens when the user searches for a dev Team 
             the want to join, how would they be approved after requesting to join a 
             group, and last but not least it shows what happens when the user wants 
             to sign in or sign up into our system, how the authentication is going 
             to be managed.

###    c) Process View

           This view is concerned with the dynamic aspects of the system, explaining 
           the system processes and how they communicate. It also focuses on the 
           runtime behavior of the system.

* **Activity Diagram**
 
            These diagrams show a series of actions or flow of control in a system 
            similar to a flowchart or a data flow diagram.

            Authentication:

            The diagram below shows the authentication of a user's account,
            where the user would have to sign up or sign in by entering the required
            details so that they can log into our system.
![activityAUTH](https://github.com/Software-Designers-69/Software-Organizer/blob/main/src/Sprint4_UML/UML_Diagrams/Process%20View/activityDiagram.png)

          Become A Team Admin:
          The diagram below shows how the user creates a dev Team if they want to 
          create one. It shows that they have to click the 'Create Team' button, enter
          the required details for creating a team, and then confirm that they
          want to create a dev Team.
![createTeam](https://github.com/Software-Designers-69/Software-Organizer/blob/main/src/Sprint4_UML/UML_Diagrams/Process%20View/activityDiagramCREATE.drawio.png)

          Join A dev Team:
          The diagram below shows how the user joins another dev Team if they want 
          to join one. It shows that the user will get an invite or request to 
          join a dev Team, the Team Admin will either send an invitation to the
          user, then the user will accept, or the Team Admin will approve or not
          the request made by another user that they want to join the Team.

![activityJOIN](https://github.com/Software-Designers-69/Software-Organizer/blob/main/src/Sprint4_UML/UML_Diagrams/Process%20View/activityDiagramJOIN.drawio.png)


          Forgot Password:
          The diagram above shows what happens when the user forgot their password and
          how they would reset it. The user will click the forgot password button,
          then they will have to enter their email to get the reset link.

![ForgotPassword](https://github.com/Software-Designers-69/Software-Organizer/blob/main/src/Sprint4_UML/UML_Diagrams/Process%20View/activityDiagFORGOTPASS.drawio.png)
//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

![stateDiagramAddDoc](https://github.com/Software-Designers-69/Software-Organizer/blob/main/src/Sprint4_UML/UML_Diagrams/Process%20View/AddDocActivDiag.drawio.png)

           The diagram above shows what happens when the user adds a document of
           their choice or UML diagrams they drew.

![stateDiagDeletePro](https://github.com/Software-Designers-69/Software-Organizer/blob/main/src/Sprint4_UML/UML_Diagrams/Logical%20View/DeleteProStateDiag.drawio.png)

           The diagram above shows what happens when the user decides to delete their project.

![stateDiagAddMem](https://github.com/Software-Designers-69/Software-Organizer/blob/main/src/Sprint4_UML/UML_Diagrams/Logical%20View/AddMemberStateDiag.drawio.png)

           The diagram above shows how the user can add new team members to their project
           by entering their email address.

![stateDeleteDoc](https://github.com/Software-Designers-69/Software-Organizer/blob/main/src/Sprint4_UML/UML_Diagrams/Logical%20View/stateDeleteDoc.drawio.png)

           The diagram above shows the deletion of the document after being uploaded


* **Sequence Diagram**

  This diagram shows how components and objects in a system interact
  over time. It shows object interactions arranged in time sequence in the field of 
  software engineering.
  It depicts the objects involved in the scenario and the sequence of messages 
  exchanged between the 
  objects needed to carry out the functionality of the scenario

         Registration:

          The diagram below shows how our system will register a new user, they would have
          to input the required details, then the system will validate their inputs,
          if they are valid they will be added to our database and if not,
          the system will display an error to the user.

![SequenceRegister](https://github.com/Software-Designers-69/Software-Organizer/blob/main/src/Sprint4_UML/UML_Diagrams/Process%20View/registerSequence.drawio.png)

        Login:

         The diagram below shows how the user will log into our system, the user would 
         again input the required details, and the system will verify the user's inputs and
         check into our database if the user once signed up. If they are not, it will 
         display an error to the user on what the error is.

![SequenceLogin](https://github.com/Software-Designers-69/Software-Organizer/blob/main/src/Sprint4_UML/UML_Diagrams/Process%20View/finaleLoginSeq.drawio.png)

        Join OR Create A dev Team:
      
         The Sequence diagram below shows how the user will create or join a dev Team
         of their choice.

![SequenceCreateJoin](https://github.com/Software-Designers-69/Software-Organizer/blob/main/src/Sprint4_UML/UML_Diagrams/Process%20View/SequenceJOIN_CREATE.png)

###    d) Physical View

 This view is concerned with the physical distribution of the system, as well as
 the physical connections between distributed parts.

* **Deployment Diagram**

        These diagram model the physical deployment of artifacts(software components)
        on nodes (hardware components).

![DeploymentDiagram](https://github.com/Software-Designers-69/Software-Organizer/blob/main/src/Sprint4_UML/UML_Diagrams/Physical%20View/DeploymentDiagram.drawio.png)

###    e) Scenarios

 This view describes the system's architecture through use cases

* **Use Case Diagram**

       This diagram maps the interactions between users and systems to show the 
       interactions between them.  

![UseCaseDiagram](https://github.com/Software-Designers-69/Software-Organizer/blob/main/src/Sprint4_UML/UML_Diagrams/Scenario/UseCaseDiagram.drawio.png)

# 3) ARCHITECTURAL STYLES

## The Architectural Styles We Used:

 ### 1. Multi-Tier Architecture

* We used this client-server architecture because the presentation, application processing
  and data management functions are physically separated, it's extended to a 3-tier model.

* We also used it for **faster development** where each tier can be developed
  simultaneously by different teams, an organization can bring the 
  application to market faster and programmers can use the best
  languages and tools for each tier.
* It was also because it was easier to maintain, there is improved 
  **scalability**, improved **security** because the presentation tier
  and data tier can't communicate directly, preventing
  malicious exploits.

**In our web application, the tiers have different names but perform similar functions:**

      - The WEB SERVER is the presentation tier and provides the user interface.
        In our web application, this is where the user joins the dev Team they want
        , create the dev Team, adds dev Team details and 
        team members. 
        This was developed using HTML, CSS, and Javascript.

      - The APPLICATION SERVER corresponds to the middle tier, housing the 
        business logic used to process user inputs. this is the tier that 
        queries the dev Team database to return all the dev Team in our system, or
        adds details to a user's profile. This layer is often developed using
        React and Javascript.
 
      - The DATABASE SERVER is the data or backend tier of a web application.
        It runs on database management software, which is Firebase.

### 2. Model-View-Controller

* We used this architecture because it helps you break up the frontend and backend
  code into separate components.
  In this way, it is much easier to manage and make changes to either side without
  them interfering with each other.

* This architecture is also easy to modify and has low coupling where components
  are separate, interact only through specific interfaces

**We have 3 components for Model-View-Controller which are:**
  - **MODEL** - manages data and system logic
     * Firebase
  - **VIEW** - HTML and CSS rendered on the client's browser
  - **CONTROLLER** - The brains of the application that controls how data is displayed
                     which is a Javascript script passed from the server to the client.


### 3. Microkernel Architecture

* We used **Microkernel Architecture** because it allows you to add 
  additional application features as plug-ins to the core application,
  providing extensibility as well as feature separation and isolation.

* Also **Microkernel** systems lend themselves to better performance.

**React Libraries**
* CORE SYSTEM is React itself and any core libraries.
* Libraries like Routing, Code formatting(Prettier),
  State Management and Links 

### 4. Microservices

* We used **Microservices** because it divides a system into a number of
  separately deployed, independent service components.
* Reduces the complexity of software and makes their maintenance and updating easier.

![microService](https://github.com/Software-Designers-69/Software-Organizer/blob/main/src/Sprint4_UML/UML_Diagrams/microservice.drawio.png)


# 4) VIEWPOINTS

This section presents our catalog of five core viewpoints for information systems architecture: the Context, Functional, Information, Development, Deployment, and Operational viewpoints.


### Context
Allows users to view their projects and teams by just loading up the page. These projects and teams' details are stored in a Firebase database hosted by Google Firebase. That is the backend data tier of the site. The site fetches the necessary data for whichever context it is in. User authentication is also enabled due to Firebase Authentication. The users can then sign up or log in and work on existing projects or create new ones and teams. The data is rendered on the site in real-time so the user is always up to date.

### Functional
The performance is good, as once the requested data is loaded up, it is stored in the local state. This cuts the time of information requests down significantly. Due to using Google’s backend, the site is also secure as the routing to pages are then the home, log in and sign-up pages that require authorized access. The site deals with the tasks it’s required namely, logging in, signing in, viewing, creating, and managing projects and teams, rather well. There are no performance bottlenecks even as the database grows. It is designed to scale well.

### Information
The site only requires three instances of external data, that being who is logged in and the teams and projects they are currently involved in. All the other information and data are managed and distributed on the local site. 

### Development
Test-driven development is in play here. The user stories gathered all have success criteria. This enables the developers to be mindful of not only the solution needed but how it needs to be delivered. Each task is worked on in its own branch and only when the code has been thoroughly tested and peer-reviewed, a pull request is initiated to merge the feature to the main branch. This reduces the likeliness of errors and bugs.

### Deployment
The site is run on local machines for now. In full deployment, it shall be run on a server that is accessible to anyone anywhere in the world. This can be accomplished by Google Firebase as it does enable secure hosting.

### Operational
The site is fully autonomous. It was designed to require minimal to no human administration. All the processes and information gathering and passing are event-driven.

