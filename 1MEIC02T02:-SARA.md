Our Software Architectural Repository Analyser (SARA) will be responsible for analysing text-based artifacts (source-code, etc.) in software repositories and automatically detecting architectural patterns.

More details about the product should can be found here below, including the product vision, market research and domain analysis.

## Vision

In a world where software projects are being created/developed in an immeasurable way, it is important to keep in mind, when creating a new project/developing on an already solid project: What architecture should I be using to address this problem? / What architecture am I working on?

This task can be quite challenging, especially in a context when the developer does not have a perfect context for the problem.

In the past few years, to address this issue, developers tend to use AIs to interpret their projects, as it saves some time and can give a nice, although not always precise and correct, as those AIs (normally LLMs) are not perfect, starting point to the path a team should go on that issue. But, on the contrary, it can be quite a pain to jump from software to software to just get those answers, adding the fact that it may not be the most specialized one AIs to address this question.

With those problems in mind, we have SARA, a Software Architectural Repository Analyser, available by a VSCode Extension, which, with the help of a GenAI (Generative Artificial Intelligence, such as GPT, Gemini, etc...), gets all of your code from your remote repository and retrieves a report on the existing architecture.

SARA focuses on his access, directly from your code environment, which for us, developers, is always a welcome accessibility feature. As your product vision says:

"To be used as a "quick on the go" tool, easy access, that can quickly help you understand architectural patterns of your code."

## Research

During the project planning of SARA, keeping in mind our idea and proposal, we researched several tools, already in the market, that can help us understand the offering and the lack of products in the market.

1. Structure101

    Pros:

        - Advanced management and visualization of all code structures.

    Cons:

        - Requires a separate interface, and lacks in the easy access.

        - Focuses on a direct approach, which the flexibility of SARA can sometimes be more suitable.


2. SonarQube

    Pros:

        - Can give good coverage on code quality and security, alongside the architecture.

        - Can support multiple languages.

    Cons:

        - It is not focused on architecture.

        - Requires a separate server, also lacks easy access.


3. Lattix Architect

    Pros:

        - It is more suitable for large-scale systems, with dependency mapping and modelling.

    Cons:

        - Requires a complex setup and different environment, lacks in the easy access too.

        - Not flexible, focusing on a direct approach.

As it can be seen, most common tools, although very rich in features and different approaches to the same code, lack the flexibility, which a Generative AI can offer and also in accessibility, requiring other interfaces, servers and setups.

## Domain Analysis

Include high-level class diagram with key domain concepts. Complement this diagram with other high-level diagrams has appropriate (activity, sequence, etc.).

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

Sara is incorporated on GitHub Apps, as the user has to accept it on its GitHub account. With that in mind, it is notable to know that SARA will perform some actions on user's repository, although, that is configured to perform those actions under SARA's name. To note that it was important to grant SARA only the needed information for this project. We followed the principle of least privilege. 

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
   * [João Fernandes](factsheets/john_doe.md) (PO)
   * [Igor Andrade](factsheets/jane_doe.md)
   * [Mª Rita Lopes](factsheets/richard_doe.md) (SM)
   * [João Sequeira](factsheets/jane_doe.md)
   * [Henrique Silva](factsheets/jane_doe.md)

