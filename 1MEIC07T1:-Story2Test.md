**Story2Test** automates the conversion of User Stories into acceptance tests, revolutionizing the Agile development process. By streamlining this crucial task, this helps development teams save time and reduce errors while ensuring tests align with user requirements.

## Vision

Story2Test's objective is to revolutionize the Agile development process by automating the conversion of User Stories into Acceptance Tests (Gherkin syntax). Creating Acceptance Tests is critical but time-consuming, and its main goal is to ensure that the development aligns with the user intent. However, manual testing can cause many errors and inconsistencies, especially for large projects.

Our assistant solves this problem by using natural language processing (NLP) techniques, maintaining the user intent while automatically performing the transformation. By streamlining this process, development teams will save much time while reducing the potential for human errors. This will ensure that the user needs are always the number one priority, improving the efficiency and software quality of many developers.

We want to create a simple tool, yet very powerful, allowing users to almost effortlessly generate the tests. To achieve this, we will combine Django, the Gemini API, and RAG(Retrieval-Augmented Generation), ensuring our system is flexible enough to handle a complex variety of user stories, and generate more than one Acceptance Test for each User Story. We will guarantee that testing keeps up with the evolving Agile processes nowadays, making Teams much more productive and delivering high-quality software that meets user expectations.

## Research

Below is a survey of similar projects and how they compare to our Story2Test project:

**Cucumber:** 
Cucumber is a widely used behaviour-driven development (BDD) tool that helps teams define tests in plain language and then automate them using Gherkin.

* **Pros:** It has a very large community, lots of support, and complex and robust capabilities for writing/running tests across a variety programming languages.
* **Cons:** It requires manual writing of acceptance tests. Cucumber doesn’t automatically convert user stories into test cases, which can lead to a very time-consuming task.

**SpecFlow:** 
Similar to Cucumber (also a BDD tool), but specific to .NET environments.

* **Pros:** It integrates very well with the .NET framework, making it ideal for teams working in Microsoft technologies.
* **Cons:** Like Cucumber, it requires manual effort to write the tests and doesn't automate the process of converting user stories.

## Domain Analysis

### Class Diagram

<img src="https://github.com/user-attachments/assets/af3ba7f9-af8f-405d-aa2a-e02a5d86830d" alt="ClassDiagram" height="400"/>

### Activity Diagram

<img src="https://github.com/user-attachments/assets/9d6d3877-56e8-48fa-ae69-533f21b6f6c0" alt="ActivityDiagram" width="900"/>

### Sequence Diagram

<img src="https://github.com/user-attachments/assets/5f9b5bc8-1ae8-4f20-be1c-7c7ddd6cca8e" alt="SequenceDiagram" height="300"/>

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

 * [Team 1](factsheets/team1.md)
   * [Manuel Alves](factsheets/john_doe.md) (PO)
   * [João Simões](factsheets/jane_doe.md)
   * [Diogo Santos](factsheets/richard_doe.md) (SM)
   * [Guilherme Martins](factsheets/jane_doe.md)