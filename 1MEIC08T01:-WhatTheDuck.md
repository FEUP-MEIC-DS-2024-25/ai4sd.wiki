**WhatTheDuck** is an AI-powered assistant designed to boost your refactoring experience in VSCode. Not only is it a powerful tool, but it also takes the form of a Rubber Duck: the iconic problem-solving companion every developer needs.

<div align="center">
	<img src="https://github.com/user-attachments/assets/f7d3ab3b-9fa4-46d6-a6a3-b1695d04d1e7">
</div>


## Vision

Explain in few paragraphs what is the product vision that will guide the development of your product. Keep within ~1500 characters and user as reference the _Vision_ pattern in [The Scrum Book](http://scrumbook.org/).

## Research

Survey of similar projects and analysis of their pros and cons when compared to the product to be developed. 


## Domain Analysis

Include high-level class diagram with key domain concepts. Complement this diagram with other high-level diagrams has appropriate (activity, sequence, etc.).

## Architecture and design

Describe the architecture and design of the tool. Use component/deployment diagrams. If needed, resort to package diagrams to organize them into more manageable parts. 

Be clear about what is the current architecture/design and what is the one you envision in the future, in case they are different. 
Identify main risks and justify the most important choices to show the soundness of the architecture and design that you have implemented or plan to implement.

## Technologies

The client did not impose any restrictions on the frameworks to be used, so we chose Express as our web framework to develop the backend API, which is built in the Node.js runtime, meaning there is a vast ecosystem of libraries available which will allow us to fearlessly extend the functionalities . It’s also an excellent choice for building robust and fast APIs, which aligns with our project’s goals. Although javascript is a garbage collected interpreted language, the main bottlenecks of our system are I/O operations so the performance difference between a compiled and interpreted language would not be that noticeable.
The only languages which are supported for the development of Visual Studio Code extensions are JavaScript and TypeScript. We chose TypeScript due to its superior features, such as static typing.
The client required that the AI model be free. With this restriction in mind, we compared both locally hosted and remotely hosted options. We arrived at the conclusion that hosting the model ourselves would be too resource intensive. Instead, we found Gemini to be the best solution. It allows for up to 15 requests per minute and 1500 per day, and has a well documented API.
Finally, we plan to use Docker to ensure consistency across various environments.

*Explain the prototype or base implementation that you have implemented in Sprint 0, and how that has informed the rest of the development.*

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

This project is being equally developed by:

 * [Team 1](https://github.com/orgs/FEUP-MEIC-DS-2024-25/teams/1meic08t1)
   * [João Fernandes](https://github.com/joaonevesf)
   * [Pedro Madureira](https://github.com/pramadureira) (PO)
   * [Sofia Pinto](https://github.com/SofiaViP) (SM)
   * [Tomás Gaspar](https://github.com/Tomas-Gaspar)
   * [Tomás Palma](https://github.com/tomaspalma)
