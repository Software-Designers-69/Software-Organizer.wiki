# HIGH-LEVEL ARCHITECTURE

## 1) UML DIAGRAMS

We are going to describe the high-level architecture of our software system. We would be using the 4+1 Architectural View Model, which is used for describing the architecture of the software-intensive system based on the use of multiple, concurrent views. Those views are Logical View, Development View, Process View, Physical View, and Scenarios.

###    a) Logical View
This view is concerned with the functionality provided to the users, and 
below we used two diagrams for this view, which are:

* **State Diagram**

This view gives the dynamic view of objects, it also defines states for each 
object and how objects transition between states.

![stateDiagram](https://github.com/Software-Designers-69/Software-Organizer/blob/main/soft/src/Sprint1_UML/UML_Diagrams/Logical%20View/stateDiagram.png)

         The diagram above shows the authentication of a user's account,
         where the user would have to sign up or sign in by entering the required
         details so that they can log into our system.

![stateDiagramCREATE](https://github.com/Software-Designers-69/Software-Organizer/blob/main/soft/src/Sprint1_UML/UML_Diagrams/Logical%20View/stateDiagramCREATE.png)

          The diagram above shows how the user creates a dev Team if they want to 
          create one. It shows that they have to click the 'Create Team' button,enter
          the required details for creating a team, and then confirm that they
          want to create a dev Team.

![stateDiagramJOIN](https://github.com/Software-Designers-69/Software-Organizer/blob/main/soft/src/Sprint1_UML/UML_Diagrams/Logical%20View/stateDiagramJOIN.png)

           The diagram above shows how the user joins another dev Team if they want 
           to join one. It shows that the user will get an invite or request to 
           join a dev Team, the Team Admin will either send an invitation to the
           user, then the user will accept, or the Team Admin will approve or not
           the request made by another user that they want to join the Team.

* **Class Diagram**  
     
This diagram describes the types of objects in the system and the different 
kinds of relationships that exist among them. It is used to construct and 
visualize the object model design of the system.
![ClassDiagram](https://github.com/Software-Designers-69/Software-Organizer/blob/main/soft/src/Sprint1_UML/UML_Diagrams/Logical%20View/classDiagram.png)

###    b) Development View
This view is concerned with software administration from the point of view 
of the programmer.

* **Component Diagram**

           This diagram shows how different components in a system interact. This 
           the diagram is drawn to help model implementation details and double-check 
           that every aspect of the system's required functions is covered by planned 
           development.
![ComponentDiagram](https://github.com/Software-Designers-69/Software-Organizer/blob/main/soft/src/Sprint1_UML/UML_Diagrams/Development%20View/final_componentDiagram.png)

             The diagram above shows what happens when the user search for a dev Team 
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
![activityAUTH](https://github.com/Software-Designers-69/Software-Organizer/blob/main/soft/src/Sprint1_UML/UML_Diagrams/Process%20View/activityDiagram.png)

          Become A Team Admin:
          The diagram below shows how the user creates a dev Team if they want to 
          create one. It shows that they have to click the 'Create Team' button, enter
          the required details for creating a team, and then confirm that they
          want to create a dev Team.
![createTeam](https://github.com/Software-Designers-69/Software-Organizer/blob/main/soft/src/Sprint1_UML/UML_Diagrams/Process%20View/activityDiagramCREATE.drawio.png)

          Join A dev Team:
          The diagram below shows how the user joins another dev Team if they want 
          to join one. It shows that the user will get an invite or request to 
          join a dev Team, the Team Admin will either send an invitation to the
          user, then the user will accept, or the Team Admin will approve or not
          the request made by another user that they want to join the Team.

![activityJOIN](https://github.com/Software-Designers-69/Software-Organizer/blob/main/soft/src/Sprint1_UML/UML_Diagrams/Process%20View/activityDiagramJOIN.drawio.png)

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

![SequenceRegister](https://github.com/Software-Designers-69/Software-Organizer/blob/main/soft/src/Sprint1_UML/UML_Diagrams/Process%20View/registerSequence.drawio.png)

        Login:

         The diagram below shows how the user will log into our system, the user would 
         again input the required details, and the system will verify the user's inputs and
         check into our database if the user once signed up. If they are not, it will 
         display an error to the user on what the error is.

![SequenceLogin](https://github.com/Software-Designers-69/Software-Organizer/blob/main/soft/src/Sprint1_UML/UML_Diagrams/Process%20View/finaleLoginSeq.drawio.png)

        Join OR Create A dev Team:
      
         The Sequence diagram below shows how the user will create or join a dev Team
         of their choice.

![SequenceCreateJoin](https://github.com/Software-Designers-69/Software-Organizer/blob/main/soft/src/Sprint1_UML/UML_Diagrams/Process%20View/SequenceJOIN_CREATE.png)

###    d) Physical View

 This view is concerned with the physical distribution of the system, as well as
 the physical connections between distributed parts.

* **Deployment Diagram**

        These diagram model the physical deployment of artifacts(software components)
        on nodes (hardware components).

![DeploymentDiagram](https://github.com/Software-Designers-69/Software-Organizer/blob/main/soft/src/Sprint1_UML/UML_Diagrams/Physical%20View/DeploymentDiagram.drawio.png)

###    e) Scenarios

 This view describe the system's architecture through use cases

* **Use Case Diagram**

       This diagram maps the interactions between users and systems to show the 
       interactions between them.  

![UseCaseDiagram](https://github.com/Software-Designers-69/Software-Organizer/blob/main/soft/src/Sprint1_UML/UML_Diagrams/Scenario/UseCaseDiagram.drawio.png)
          


           

          

           

      

