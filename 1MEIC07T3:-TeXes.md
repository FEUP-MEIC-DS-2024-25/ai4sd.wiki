**TeXes** main objective is to explain unit tests and give feedback.

## Vision

In the future we are going to develop an artificial intelligence chatbot that would offer recommendations to the users in a bid to enhance their testing techniques. This product would allow users to send their tests to AI, get detailed assessments with previous data around the case, and modify their tests based on the suggestions submitted. The primary objective is to provide an environment where tests are done in the most efficient manner, targeting the most essential aspects of the system through relentless feedbacks and involvement from the AI.

The system will be able to review the test history, learn from the failures, recommend changes and the areas with the highest prospective of failures. In addition, artificial intelligence would be able to identify and mark outdated tests, enforcing their applicability even after changes to the systems. Artificial intelligence will also assist in the creation of functional non-functional test cases which address various metrics and ensure that the system is fully assessed.

This product implements business principles based on agile’s philosophy where there is improvement and adaptation for better performance. By addressing the perspectives of the users, AI will take part in facilitating the generation of tests and contributing to possible scenarios improving the overall test performance progression.

## Research

Survey of similar projects and analysis of their pros and cons when compared to the product to be developed. 

## Domain Analysis

Include high-level class diagram with key domain concepts. Complement this diagram with other high-level diagrams has appropriate (activity, sequence, etc.).

### Class Diagram

![classDiagramDS](https://github.com/user-attachments/assets/d08da54e-bdc0-4804-be53-856243399ee6)

* User: Describes the people who interact with the AI. An individual can submit several tests (List).
* Evaluation: Contains data such as evaluationID, concise description and evaluationType (which can be practical or theoretical). A single user can submit several tests, with each test being directly linked to the user.
* Chatbot: The AI that analyses the evaluations and provides answers. It takes advantage of the test record to provide more relevant suggestions.
* Feedback: Consists of feedbackID, description and focusArea (which can be criticism or suggestions for improvement), giving suggestions based on analysing the test.
* HistoryTest: Is a collection of previous tests that helps the chatbot analyse previous mistakes and improve feedback.

### Activity Diagram

![ActivityDiagram](https://github.com/user-attachments/assets/cb44d654-c80a-4876-9349-4ffcaa6e5ae0)

The Activity Diagram represents the flow of workflow of the AI Chatbot System from the moment when the user submits a test right to getting feedback. It emphasizes major decision points, such as checking if a test is in history, and subsequent actions, such as generating feedback and returning it to the user. In this diagram, the process will clearly be viewed to ensure that each and every step is documented and understood.

### Sequence Diagram

![SequenceDiagram](https://github.com/user-attachments/assets/610b9bea-c3ea-4723-a3c3-c0e3d8f0043c)

It provides insight into the interaction of the User with major components of the Chatbot, TestHistory, and Feedback within the system. This diagram represents how these will interact in the processing of a test, pulling up historical data, and generating feedback pertinent to said test. This diagram, in essence, helps one to understand the temporal flow of messages, showing the order of operations and how data flows through the system.

## Architecture and design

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

## Contributions

Link to the factsheets of each team and of each team-member. For example:

 * [Team 3](factsheets/team3.md)
   * [Artur Oliveira](factsheets/jane_doe.md)
   * [João Teixeira](factsheets/jane_doe.md)
   * [Pedro Plácido](factsheets/john_doe.md) (PO)
   * [Ruben Esteves](factsheets/richard_doe.md) (SM)
   * [Rui Silveira](factsheets/jane_doe.md)