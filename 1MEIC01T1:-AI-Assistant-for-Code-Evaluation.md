
## Vision

The “AI Assistant for Code Evaluation” provides a powerful tool that uses AI to automatically evaluate code with regard to established standards, providing feedback in practice to developers. By analyzing the code, the assistant can detect conformity to widely accepted coding guidelines. It would help developers not only to improve code quality, but also to simplify the review process, ensuring consistency, reducing human error and speeding up delivery. Such AI-driven assessment promotes high standards, improves maintainability and increases software assurance in a wide range of domains.

## Research

In the realm of V&V, Pylint, SonarQube, and Codacy are actually a very strong tools equipped with static code analysis to improve code quality and discover certain syntax errors, code smells, and the compliance situation with best practices. These tools are mostly used for the reason of coding standards enforcement and to also pinpoint the error before execution but the lack of their capability to look beyond the static analysis is their biggest disadvantage.

In contrast, our solution, using Gemini's ability to understand the code's logic and intent allows for more intelligent suggestions and potential improvements.

## Domain Analysis
![DS_classes](https://github.com/user-attachments/assets/f8bf23ef-8b58-4bc7-9622-df67035d03b0)

[comment]: <> (Include high-level class diagram with key domain concepts. Complement this diagram with other high-level diagrams has appropriate activity, sequence, etc...)

## Architecture and design

![DS_Architecture_withBackground](https://github.com/user-attachments/assets/d2c62cc2-7669-40d5-925b-435df7b58ff1)


## Technologies

### Python
Team chose Python as a backend due to the familiar with it within the team. It provides a simple and fast method to set up the APIs which is great for building the backend services we need. 

### Django 
As the backend framework as building robust web applications with it is very easy. One of its main advantages is its focus on clean and reusable code, that helps the project to sustain its usability as it continues to grow.

### React
The initial motivation to use React in front-end development was due the flexibility of React's component-based architecture that enables the codebase to be easily reused, thus facilitates the maintenance process.

### Docker
The use of Docker was done to guarantee the similarity of environments during all the stages of development, from local testing to production.

### Google Gemini (AI)
Enforced by the Stakeholders as the AI platform they wanted because this it is more affordable and flexible and align with the final product objectives. 

### Prototype
In Sprint 0, our prototype can request an evaluation of a code submitted using Python to make a request to the Gemini component which responds with the evaluation.
This setup was a proof of concept for the actual process of submitting the code, sending the evaluation request to the AI which in turn sends the responses.
The desired frontend was designed with [Figma](https://www.figma.com/design/ohElEcxnGY8rNo1kXovZz2/DS-Design-Guidelines?node-id=0-1&t=Ub9Oj4lMrga5junc-1). 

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
   * [Daniel Edim](factsheets/daniel_edim.md)
   * [Diogo Alves](factsheets/diogo_alves.md)
   * [João Malva](factsheets/joao_malva.md) (PO)
   * [Marcos Costa](factsheets/marcos_costa.md)
   * [Tomás Ramos](factsheets/tomas_ramos.md) (SM)