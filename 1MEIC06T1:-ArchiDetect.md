# Overview

The primary goal of this product is to develop an analysis tool that assesses the probability of specific architectural patterns existing within a software repository by examining various data points from GitHub. The end product will support decision-making by analyzing GitHub data, flagging possible patterns, and generating reports that highlight findings for developers, architects, and project managers. Below, you can find an index to quickly browse this page.

* [Vision](#vision)
* [Research](#research)
* [Domain Analysis](#domain-analysis)
* [Architecture and design](#architecture-and-design)
* [Technologies](#technologies)
* [Development guide](#development-guide)
* [Security concerns](#security-concerns)
* [Quality assurance](#quality-assurance)
* [How to use](#how-to-use)
* [Process of Development](#process-of-development)
* [Happiness Metrics](#happiness-metrics)
* [How to contribute](#how-to-contribute)
* [Contributions](#contributions)

## Vision

**ArchiDetect** empowers developers to swiftly uncover and analyze architectural patterns within their GitHub repositories, effortlessly integrating with their Visual Studio workflow. By integrating seamlessly with Visual Studio, we’re transforming architecture analysis from a complex, time-consuming process into a seamless part of the developer’s day-to-day.

With this tool, developers and stakeholders gain instant visibility into architectural trends and potential design challenges, allowing teams to align on a clear, data-backed understanding of a project’s needs. This means smarter, faster decisions that prevent issues before they escalate and help ensure every project is built on a solid architectural foundation.

For our team, this product represents a game-changing solution in a space currently underserved by existing tools. By automating architecture pattern detection and providing actionable insights, we’re helping development teams everywhere build stronger, more sustainable software—driving quality and innovation forward with every release.

## Research

We found some projects that share similar purposes with ArchiDetect, namely:

> **CodeMaat**, an open-source command-line tool, this product uses version control logs to produce data on coupling, complexity and module ownership.
>  * **Pros**: Analyses author contributions, modules that change together (logical coupling) and change rate (churn), and other aspects of development to then offer helpful insight into code quality issues.
>  * **Cons**: Doesn’t detect architectural patterns specifically.

> **CodeCharta**,  another open-source tool, this time focused on converting software metrics into interactive maps, offers a visualization of the codebase in a 3D cityscape format.
>  * **Pros**: Helps with code maintainability and highlights large or complex areas that may be candidates for refactoring.
>  * **Cons**: Doesn’t detect architectural patterns specifically.

> **SonarQube** flags code issues, such as bugs, vulnerabilities, code smells, and it’s vastly used for continuous code quality and security analysis.
>  * **Pros**: Supports architectural rule definitions and dependencies, helping to maintain structural quality.
>  * **Cons**: Focuses only on static analysis of code and rule-based architectural checks, rather than identifying architectural patterns through repository activity and story points like ArchiDetect proposes to do.

## Domain Analysis

### Physical Diagram

![Physical Diagram](https://github.com/user-attachments/assets/42d6f101-79d1-4f72-9fa5-7b345089d73f)

After sprint 0, Nexus was introduced as a component of the AI4SD architecture, which is a source of repositories data. So, the application will retrieve the repository data from Nexus in order to avoid relying on the Github API:

![Physical Diagram 2](https://github.com/user-attachments/assets/7d7f5d77-3418-417b-bafd-8685444d8b6f)


### Sequence Diagram

![Sequence Diagram](https://github.com/user-attachments/assets/76d09087-0ab7-4115-9d20-b06323bdbe32)


## Architecture and design

**ArchiDetect**, as described above, is a simple tool that follows a modular design. 
- The frontend, where the input data is inserted and the output data displayed. 
- The backend, responsible for gathering data on one's repository, communicating with *Nexus*, and building the prompts to send to the LLM.
- *Nexus*, that scrapes data from one's repository
- The LLMs, that will recognize architectural patterns from the backend's information on one's repository.

In the future, the app is expected to use several LLMs when recognizing architectural patterns, so it can cross-reference various results, making the conclusions more solid.

Moreover, the user will also be able to select which data is to be fed to the LLM, allowing them to filter out "noisy" data (for example, bad commit messages), in case they recognize it is a problem in one's repository.

## Technologies

Identify the main technologies, languages and frameworks used. Clearly identify which ones were restrictions imposed by the client and which were your own choices. Justify your choices and explain in your own words the motivation for the restrictions of your client.

Explain the prototype or base implementation that you have implemented in Sprint 0, and how that has informed the rest of the development.

##  Development guide
Explain what a new developer to the project should know in order to develop the system, including who to build, run and test it in a development environment. 

Document any APIs, formats and protocols needed for development (but don't forget that public APIs should also be accessible from the "How to use" above).

Describe coding conventions and other guidelines adopted by the team(s).

## Security concerns

ArchiDetect is designed to be safe and is free of prompt injection vulnerabilities. To ensure this, we have implemented strict input validation and specified JSON schemas for communication between components. This structured approach ensures that only well-formed and expected data is processed, minimizing the risk of malicious input influencing system behavior.

## Quality assurance

Continuous Integration/Continuous Deployment (CI/CD): Automated pipelines are configured using tools like GitHub Actions to enforce testing and quality gates before merging code.

Peer Code Reviews: All code changes undergo peer review to maintain coding standards and improve design.

User Feedback: Collecting user feedback during early releases (e.g., alpha/beta versions) to identify usability issues and enhance features.

## How to use

ArchiDetect integrates with Visual Studio to provide a seamless experience. Here is a step-by-step guide for users:

### Installation:

Download the ArchiDetect plugin from the Visual Studio Marketplace.

Install the plugin following the prompts.

### Running an Analysis:

Open a project in Visual Studio,

<img width="720" alt="Screenshot 2024-12-23 at 15 19 16" src="https://github.com/user-attachments/assets/cc8734e6-891c-4780-ba0d-20aa5d969445" />
<img width="720" alt="Screenshot 2024-12-23 at 15 28 35" src="https://github.com/user-attachments/assets/5549fd39-640e-4147-9bdc-862a2efff4be" />
<img width="720" alt="Screenshot 2024-12-23 at 15 28 41" src="https://github.com/user-attachments/assets/1a336df9-6a35-4c36-9cd6-9208c9dca62c" />
<img width="720" alt="Screenshot 2024-12-23 at 15 28 46" src="https://github.com/user-attachments/assets/bdb2c660-3b72-43e4-9a6d-f6d453ce7345" />

### Click "Run Analysis."

<img width="720" alt="Screenshot 2024-12-23 at 15 28 53" src="https://github.com/user-attachments/assets/6875f841-4dc5-4f5b-9890-0b5c3fffb451" />

### Viewing Results:

<img width="720" alt="Screenshot 2024-12-23 at 15 29 20" src="https://github.com/user-attachments/assets/f035e908-3347-4d7e-a049-f1ee47d9d4dc" />


## Process of Development

### Sprint 0

### Sprint 1 Retrospective

At the end of Sprint 1, it is the team's overall opinion that we worked well. However, some aspects should be improved to increase the agility of our process of development, such as clearly defining some tasks that aren't so easily perceived using user stories and assigning them to members of the team, beginning to work on the sprint backlog sooner as to review the work done more thoroughly.

At this point, there are still some doubts regarding the integration of the work developed by the teams with the AI4SD tool.

We decided to implement changes regarding the first aspect, so that Sprint 2 can begin with increased productivity among the team.

![board_sprint1](https://github.com/user-attachments/assets/3f859759-5232-4247-bea7-ee38177baa41)
![board_sprint1_02](https://github.com/user-attachments/assets/edfd869f-28da-4987-8c1d-8cef9c9acb80)
>Boards at the end of Sprint 1

### Sprint 2 Retrospective

In this Sprint, the team feels the planning was too optimistic, and, with more work pilling up from other courses, the time management was a little chaotic.

For Sprint 3, we are implementing team meetings more often, so there is a closer objective to work towards. 

![board_sprint2](https://github.com/user-attachments/assets/b0d85427-e89b-482b-9e61-41c194562990)
![board_sprint2_02](https://github.com/user-attachments/assets/bfd0c8f7-7470-485d-9905-c04f62056bf9)
>Boards at the end of Sprint 2

### Sprint 3

This is how the workload of our team is looking like at the beginning of the last Sprint of this project. We noticed that the Product Backlog had an item that was already in progress (Issue #11), so we moved it into the "In Progress" board.

![board_sprint3_init](https://github.com/user-attachments/assets/13283f4c-4557-476f-a59a-585fe4b2dcd3)
![board_sprint3_init_02](https://github.com/user-attachments/assets/1bddf92a-0497-4038-8dc2-276c711c9436)
>Boards at the beginning of Sprint 3

### Sprint 3 Retrospective

During the Sprint, we decided to catalog each remaining issue with its value (Must, Should, Could, and Would not), so we could easily assess how much work we had to accomplish. The only issues not completed are tagged with "Could" or "Would not".

As we end this sprint, the team agrees that it was the best one as of yet, with communication flowing between members like never before. The work was accomplished and brings value to AI4SD. Another improvement was how well time was managed from the beginning of the sprint, even with other projects at hand.

The team feels that there is still room to improve on following internal milestones, better workload division and time management.

We are excited to see where this project will venture next, and we expect to see great things come from this big team!

![board_sprint3_final](https://github.com/user-attachments/assets/eced2d60-1896-4077-9daf-f499580bd714)
![board_sprint3_final_02](https://github.com/user-attachments/assets/c5335067-9f6a-491c-bfed-0f0e6baede5a)
>Boards at the end of Sprint 3


## Happiness Metrics

Here we have a table representing the level of happiness between team members in all 3 Sprints. The vertical axis has the member evaluating, and the horizontal axis the member who is being evaluated.

We use 🤠 as the best possible evaluation!

![metrics](https://github.com/user-attachments/assets/562aaa35-e6aa-4622-b38b-8c36b05a2f6e)

## How to contribute

Explain what a new developer should know in order to develop the tool, including how to build, run and test it in a development environment. 

Defer technical details to the technical documentation below, which should include information and decisions on architectural, design and technical aspects of the tool.

## Contributions

Link to the factsheets of each team and of each team-member:

 * Team 1
   * [Carlota Leite](https://github.com/carlotaleite) (PO)
   * [Davide Teixeira](https://github.com/Davide64-dev) (SM)
   * [Eduardo Sousa](factsheets/jane_doe.md)
   * [Pedro Oliveira](https://github.com/pfpo)
   * [Tomás Vicente](https://github.com/tomasvicente3)
