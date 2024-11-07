The goal of this project is to develop an Visual Studio Code plugin that utilizes AI to suggest refactoring techniques to the user, based on what could be improved in his code.

## Vision

ModifAI is designed to revolutionize the way software developers approach code quality and maintenance by seamlessly integrating AI-driven refactoring suggestions directly into their development environment. Through its innovative capabilities, ModifAI acts as a powerful, intelligent assistant within VS Code, providing real-time analysis and personalized recommendations to help developers create cleaner, more efficient, and sustainable code. By leveraging the power of artificial intelligence, ModifAI enhances the developer's workflow, reducing the cognitive load associated with manual refactoring and empowering developers to focus on building innovative features instead of worrying about repetitive code optimizations.

The primary goal of ModifAI is to enable developers to write high-quality code with minimal effort, leading to enhanced productivity, faster development cycles, and long-term code maintainability. By offering context-aware suggestions based on the specific needs of a project, ModifAI ensures that each recommendation aligns with the developer's coding style and the project's overall goals, making the refactoring process intuitive and non-intrusive.

ModifAI is more than just a tool — it's a collaborative assistant that acts as a co-pilot in the development process, helping developers make better decisions while writing code. By automating and simplifying the refactoring process, ModifAI empowers developers to continuously improve the quality of their code, allowing them to focus on the more creative and complex aspects of software design and implementation.

## Research

This project's idea originated from [LiveRef](https://github.com/saracouto1318/LiveRef). LiveRef is a live code refactoring extension for IntelliJ IDEA that analyzes refactoring options in real-time utilizing heuristics.

[Refact](https://github.com/smallcloudai/refact) is an open-source extension for multiple IDEs that is very similar to our project vision but requires users to type certain commands to instruct the AI assistant on how to proceed. 

Pros:

- As our project is a VSCode plugin, it will be available to use for all languages, while IntelliJ is primarily focused on Java.
- Our project will allow users to have a more intuitive interaction with the AI by typing custom prompts without needing to memorize the extension's commands.

Cons:

- Our project will have many dependencies.
- Because our project makes requests to different API's over the network, there might be some related security concerns.

## Domain Analysis

### High-level Class Diagram

![UMLDiagram](https://github.com/user-attachments/assets/3b765a40-16c4-44fc-8c8f-2bbc45ba82c6)

### Sequence Diagram

![Sequence Diagram drawio](https://github.com/user-attachments/assets/ec303348-ca37-41ed-af22-2a87a0d1823c)

## Architecture and design

The user, having VSCode and a code file opened and the ModifAI extension installed, will call the extension by clicking the badge available in the user interface's sidebar. After selecting (or not) the code the user wants to be refactored, and inputting a prompt, the extension will call Rest API to deliver that prompt to Gemini's API through the network, which in turn will return the answer to the prompt with the code and explanation, sending it back to the extension and will display it to the user.

### Component Diagram

![ComponentDiagram](https://github.com/user-attachments/assets/b9d3dc73-5ee1-45cb-adce-9e405370c8dc)

[//]: # (Identify main risks and justify the most important choices to show the soundness of the architecture and design that you have implemented or plan to implement.)

## Technologies

- [Gemini Developer API](https://ai.google.dev) was our elected chatbot, due to the client's requirement of a free-to-use AI assistant.

- [VSCode Extension](https://code.visualstudio.com/api/get-started/your-first-extension)

- [Docker](https://docs.docker.com) to help with scalability, portability and consistency.

So far, we've done a very basic integration of the plugin to VSCode, allowing the user to make requests to the assistant.

##  Development guide

For now, we do not have a development guide.

The team is adopting the following code conventions:

- camelCase for methods and variables (snake_case for Python)
- PascalCase for classes
- ALL_CAPS for constants
- Consistent Identation (1 tab)
- `const` and `let` instead of `var` in JavaScript/TypeScript

## Security concerns
As the project is still in an early phase, we have not identified any security concerns yet.

## Quality assurance

[//]: # (Describe which tools are used for quality assurance and link to relevant resources. Namely, provide access to reports for coverage and mutation analysis, static analysis, and other tools that may be used for QA.)

To assure the quality of this project, the group is thinking about using these tools for testing in the future:

### Security Testing

- [OWASP ZAP](https://www.zaproxy.org/getting-started/) is an open-source security tool that allows you to identify all accessible endpoints and interaction points, such as API endpoints, that the chatbot, automatically running penetration tests, looking for vulnerabilities like cross-site scripting (XSS), SQL injection, and more. 

### CI/CD

- [Jenkins](https://www.jenkins.io/doc/book/) allows you to automate deployment and testing processes

## How to use

[//]: # (Explain how to use your tool from an user standpoint. This can include short videos, screenshots, or API documentation, depending on what makes sense for your particular software and target users. If needed, link to external resources or additional markdown files with further details, please add them to this wiki)

Head to the Extensions section in Virtual Studio Code. Search for `ModifAI` and click `Install`. The ModifAI badge should show on your environment's sidebar. Whilst having a code file opened, click it, write a prompt and wait for a response.

### Mockup

![ModifAI Mockup](https://github.com/FEUP-MEIC-DS-2024-25/T08_G03/blob/main/images/ModifAI_Mockup.gif)

## How to contribute

[//]: # (Explain what a new developer should know in order to develop the tool, including how to build, run and test it in a development environment. Defer technical details to the technical documentation below, which should include information and decisions on architectural, design and technical aspects of the tool.) 

If you want to help us develop this project, contact the Scrum Master (SM).

## Contributions

 * [Team 3](https://github.com/orgs/FEUP-MEIC-DS-2024-25/teams/1meic08t3)
   * [Diogo Silveira Viana](https://github.com/DSV8) (PO)
   * [Gonçalo Martins](https://github.com/gcsam11)
   * [Sofia Minnemann](https://github.com/Lauranea) (SM)
   * [João Silva](https://github.com/jpvds1)
   * [Bernardo Pinto](https://github.com/bernardoup31)
   * [Bruno Machado](https://github.com/brunomac3)