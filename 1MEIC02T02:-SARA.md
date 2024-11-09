Our Software Architecture Repository Analyser (SARA) analyses text-based artifacts (source code, etc.) in software repositories and automatically detects architectural patterns.

Below are more details about the SARA, including the product vision, market research and domain analysis.

## Vision

In a world where software projects are being developed at an unprecedented scale, it is important to ask foundational questions when creating a new project or expanding on an existing one: _What architecture best addresses this problem?_ or _What architectural patterns am I working with?_

This task can be quite challenging, especially when developers do not have complete context for the problem.

In recent years, to address this issue, software engineers have increasingly turned to AI to help interpret their projects, as it saves time and can provide a helpful, though not always precise or correct, starting point for the team. However, it can be a hassle to switch between different tools just to get these answers, especially when they may not be the most specialized AIs for addressing this question.

With these problems in mind, we’ve developed SARA, the Software Architectural Repository Analyzer. Available as a VSCode extension, SARA uses Generative AI (such as GPT, Gemini, etc.) to analyze your code directly from your remote repository and deliver a report on the existing architecture.

SARA focuses on accessibility by integrating directly into your code environment, a valuable feature for us developers. Our product vision states:

> A quick, on-the-go tool with easy access, helping you understand the architectural patterns in your code.

## Research

During the planning phase of SARA, keeping in mind our idea and proposal, we researched several existing tools to better understand the current market offerings and identify gaps where our product could provide value.

1. Structure101

    Pros:

        - Advanced management and visualization of all code structures.

    Cons:

        - Requires a separate interface, lacking easy access;

        - Focuses on a direct approach, while the flexibility of SARA can sometimes be more suitable.


2. SonarQube

    Pros:

        - Can give good coverage on code quality and security, alongside architecture analysis;

        - Supports multiple languages.

    Cons:

        - Not specifically focused on architecture;

        - Requires a separate server, lacking easy access.


3. Lattix Architect

    Pros:

        - Suitable for large-scale systems, with dependency mapping and modeling.

    Cons:

        - Requires a complex setup and different environment, lacking easy access;

        - Not flexible, focusing on a direct approach.

As can be seen, most common tools, although offering rich features and different approaches to analyzing code, generally lack the flexibility that Generative AI can provide, as well as ease of access, often requiring additional interfaces, servers, or setups.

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

SARA is integrated with GitHub Apps, requiring users to grant access through their GitHub accounts. Note that SARA will perform actions on the user's repository, but these actions will be done under SARA's name. We made sure to request only the permissions needed for this project, following the principle of least privilege.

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

