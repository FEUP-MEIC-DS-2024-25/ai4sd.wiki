LavraAI, your companion on code visualization.

With LavraAI, you can visualize the flowchart of your application with the click of a button.

## Vision
Users like to abstract theories and knowledge into visual representation, so why not save "cpu resources" in understanding the code and finding problems or things that are complicating the flow of the work? This product envisions a code flow that is easy to understand and easy to pick up for users that are new to its development or those who want a fluid experience.

Our product LavraAI is a VSCode extension embedded with AI that will surely save all the user's stress in understanding what other developers did, unlike the traditional boring IDE experience where they have to adventure by themselves in this jungle of function calls and branches. In just a few clicks of the mouse, they can see clearly what is going on in the big picture with a sequence diagram. And if they wish to check for the details they can expand each of the functions into flow diagrams of the control flow context.

## Research

There is a VSCode extension that currently makes it possible to render a **PlantUML** in the VSCode IDE. However, that extension does not give the user the ability to translate a piece of code into the UML representation, which is the main selling point of our product.

Survey of similar projects and analysis of their pros and cons when compared to the product to be developed. 


## Domain Analysis

- **Code Selection**: The user selects a block of code via the frontend and chooses the type of diagram he wishes to view.
- **Code Translation**: The backend sends a request to the Gemini LLM so that it translates the code into PlantUML language.
- **Diagram Generation**: The backend generates the diagram and makes it appear on the frontend.

#### High-Level Class Diagram

![high level class diagram](https://i.imgur.com/HjGBDix.png)

#### Activity Diagram

![activity diagram](https://i.imgur.com/18Pahg8.png)
 

Include high-level class diagram with key domain concepts. Complement this diagram with other high-level diagrams has appropriate (activity, sequence, etc.).

## Architecture and design

#### Component Diagram

![component diagram](https://i.imgur.com/zNBgnRi.png)

Describe the architecture and design of the tool. Use component/deployment diagrams. If needed, resort to package diagrams to organize them into more manageable parts. 

Be clear about what is the current architecture/design and what is the one you envision in the future, in case they are different. 
Identify main risks and justify the most important choices to show the soundness of the architecture and design that you have implemented or plan to implement.

## Technologies

Identify the main technologies, languages and frameworks used. Clearly identify which ones were restrictions imposed by the client and which were your own choices. Justify your choices and explain in your own words the motivation for the restrictions of your client.

Explain the prototype or base implementation that you have implemented in Sprint 0, and how that has informed the rest of the development.

##  Development guide
Explain what a new developer to the project should know in order to develop the system, including who to build, run and test it in a development environment. 

Document any APIs, formats and protocols needed for development (but don't forget that public APIs should also be accessible from the "How to use" above).

Describe coding conventions and other guidelines adopted by the team(s).

## Security concerns
Identify potential security vulnerabilities classes and explain what the team has done to mitigate them.

## Quality assurance
Describe which tools are used for quality assurance and link to relevant resources. Namely, provide access to reports for coverage and mutation analysis, static analysis, and other tools that may be used for QA.

## How to use

Explain how to use your tool from an user standpoint. This can include short videos, screenshots, or API documentation, depending on what makes sense for your particular software and target users. If needed, link to external resources or additional markdown files with further details (please add them to this wiki).

## How to contribute

Explain what a new developer should know in order to develop the tool, including how to build, run and test it in a development environment. 

Defer technical details to the technical documentation below, which should include information and decisions on architectural, design and technical aspects of the tool.

<!--
## Contributions

Link to the factsheets of each team and of each team-member. For example:

 * [Team 1](factsheets/team1.md)
   * [João](factsheets/john_doe.md) (PO)
   * [HaoChang Fu](factsheets/jane_doe.md)
   * [Tiago Ribeiro](factsheets/richard_doe.md) (SM)
->