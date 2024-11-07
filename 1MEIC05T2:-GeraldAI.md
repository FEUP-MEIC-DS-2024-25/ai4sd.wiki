GeraldAI is a project management assistant designed to help teams organize and analyze project data effectively. It can process various inputs, such as text files (e.g., meeting minutes), software engineering Q&A, GitHub repositories, and, potentially in the future, Google Drive and audio files, to provide insights into the project's current state and suggest next steps based on the collected information.

More details about the product should be found here below, including the product vision, market research and domain analysis.

## Vision

GeraldAI's vision is to empower project teams by providing a clear understanding of their project's current state and guiding them on the most effective next steps. It aims to be a comprehensive project management assistant that seamlessly integrates with the user's workflow, transforming how teams plan, track, and execute their tasks. By leveraging AI capabilities, GeraldAI will analyze diverse inputs like audio recordings from meetings and text files such as minutes, transforming raw data into valuable insights that can inform decision-making.

The focus of GeraldAI is on delivering maximum value to users by helping them stay aligned with their project goals and objectives. The assistant's core purpose is to reduce the cognitive load on teams by organizing complex information, highlighting potential roadblocks, and suggesting actionable steps to maintain momentum in the development process. It aims to adapt to the unique needs of each project, providing personalized support that evolves as the project progresses.

Looking ahead, GeraldAI's development will emphasize continuous learning and adaptability, ensuring that the assistant grows alongside the user's needs. With plans to incorporate more advanced features, such as deeper integration with external tools and enhanced audio processing capabilities, GeraldAI aims to be a vital partner in the user's journey toward project success.

## Research

Survey of similar projects and analysis of their pros and cons when compared to the product to be developed. 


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
Identify potential security vulnerabilities classes and explain what the team has done to mitigate them.

## Quality assurance
Describe which tools are used for quality assurance and link to relevant resources. Namely, provide access to reports for coverage and mutation analysis, static analysis, and other tools that may be used for QA.

## How to use


### Installation 

#### Prerequisites

- [`Docker`](https://www.docker.com)
- [`Docker Compose`](https://www.docker.com)

#### Installing Docker

The best approach to install `docker` is to follow the offical guide [here](https://docs.docker.com/install/linux/docker-ce/ubuntu/#install-using-the-repository). 

Please follow the steps in `Install using the repository` section.

Next, follow [these](https://docs.docker.com/install/linux/linux-postinstall/) steps to configure docker access with non sudo permissions in the `Manage Docker as a non-root user` section.

#### Installing Docker Compose

The best approach to install `docker-compose` is to follow the offical guide [here](https://docs.docker.com/compose/install/#install-compose). 

### Usage

#### Development

Firstly you must build a dev server. 

```bash
docker compose build
```
If you have already built the images/containers before you can simply run:
```bash
docker compose up
```
