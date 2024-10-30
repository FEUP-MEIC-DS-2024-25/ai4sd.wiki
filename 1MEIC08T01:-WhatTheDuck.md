**WhatTheDuck** is an AI-powered assistant designed to boost your refactoring experience in VSCode. Not only is it a powerful tool, but it also takes the form of a Rubber Duck: the iconic problem-solving companion every developer needs.

<div align="center">
	<img src="https://github.com/user-attachments/assets/f7d3ab3b-9fa4-46d6-a6a3-b1695d04d1e7">
</div>


## Vision

Have you ever felt the urge to get an answer back from your Rubber Duck after you shower him with all your questions and thoughts? Well, now, thanks to **WhatTheDuck**, you can!

It will lend you the friendly wing you need when your code is in desperate need of refactoring. By preserving functionality and adhering to coding conventions, **WhatTheDuck** promises a revolutionary way of refactoring with AI integration.

Our main goals can be summarized in three simple statements:
 - Improve the overall readibility of the code
 - Save developer's time
 - Avoid future bugs due to bad code written today

## Research

While surveying similar projects to ours, we found out about the following applications:

- [ReSharper](https://www.jetbrains.com/resharper/promo/?source=google&medium=cpc&campaign=EMEA_en_WEST_ReSharper_Search&term=visual%20studio%20code%20refactoring%20tools&content=504452609692&gad_source=1&gbraid=0AAAAADloJzhblW4LxJjJ4bGAt-iB4WMLZ&gclid=CjwKCAjw9p24BhB_EiwA8ID5Bnm0ueFoS85F6D1QwHRCVRzZj8i9k9wZZXQnRW5l-CkDS46k0AHZahoC6LUQAvD_BwE) is a powerful tool that provides features such as coding analysis, code generation, code smells and error elimination, and more. However, it is designed for Visual Studio and not Visual Studio Code.

- [Refactoring](https://code.visualstudio.com/docs/editor/refactoring) is a built-in Visual Studio Code feature that provides refactoring options for TypeScript and JavaScript code. Nevertheless, it does not use Artificial Intelligence to generate its refactorings, contrary to **WhatTheDuck**.

- [Refact](https://marketplace.visualstudio.com/items?itemName=smallcloud.codify) is an open-source AI coding assistant that provides multiple options to increase the developers' productivity. Nonetheless, it can become confusing with such a variety of possibilities. Moreover, there is a need to type your desired refactoring command, which might not be ideal.

Therefore, we can conclude that none of these implements precisely the same aspects as **WhatTheDuck** promises. We are proud to be presenting an innovative solution to such a well-known problem!

## Domain Analysis

Include high-level class diagram with key domain concepts. Complement this diagram with other high-level diagrams has appropriate (activity, sequence, etc.).

## Architecture and design

![DS Architecutre drawio](https://github.com/user-attachments/assets/f6ed7de7-ab5a-40b5-8ea3-9423aebe935d)


## Technologies

Since the client did not impose any specific restrictions on any of the technologies we could use, we were free to choose whichever we wanted.

For implementing the backend, we chose [ExpressJS](https://expressjs.com/), which is a server framework built on the [NodeJS](https://nodejs.org/en) runtime in order to develop the backend API. By choosing ExpressJS, it means that there is a vast ecosystem of libraries available which will allow us to fearlessly extend the functionalities of the backend of our system. In addition, ExpressJS is an excellent choice for building robust and fast APIs, which aligns with our project’s goals. 

We could have chosen another language for our backend other than javascript citing performance issues. However, even though javascript is a garbage collected interpreted language, the main bottlenecks of our system are I/O operations so the performance difference between a compiled and interpreted language would not be that noticeable.

For the visual studio code extension, since VSCode is an electron app, making it a website inside a desktop app, it is easier to program an extension to it using either typescript, which we chose because of features it has than javascript does not such as a more complex type system that can help us make less mistakes during development.

In addition, the client required that the AI model be free. We then compared both locally hosted and remotely hosted options, arriving at the conclusion that hosting the model ourselves would be too resource intensive for the available resources that we are going to have available to us. So we looked for an AI model that had a good free plan which lead us to find Gemini to be the best solution. It allows for up to 15 requests per minute and 1500 per day, and has a well documented API.

Another technology we are going to be using is [Docker](https://www.docker.com/) in order to ensure consistency in package versions as well as replication between the computers of the people developing these projects. Also, by containerizing early on we make our product more easy to deploy in the cloud or in our own infraestructure.

*Explain the prototype or base implementation that you have implemented in Sprint 0, and how that has informed the rest of the development.*

##  Development guide

In order to further develop our system, there are some aspects one should take into consideration.

### Prerequisites

- [Docker](https://www.docker.com): it is important to install it, for the purpose of running the backend.

- [TypeScript](https://www.typescriptlang.org): our project uses TypeScript to prevent certain errors. It can be installed globally by running:

    ```bash
    npm install -g typescript
    ```

- [VSCode Extension Host](https://code.visualstudio.com/api/advanced-topics/extension-host) and [VSCode API](https://code.visualstudio.com/api/references/vscode-api): for the development of the plugin.

- API key: Run the following command:

    ```bash
    cp .env.example .env
    ```
    And add the API key to the `.env` file.


### Running

After installing Docker, to run the backend, navigate to the project root directory and run the following command:

```bash
docker compose up
```

This will set up and launch the backend in a containerised environment.

Once Docker is running, you can simulate the current state of development by opening Visual Studio Code and choosing the option "Start Debugging" from the menu (or simply press F5). This will allow you to debug the application directly and see how the system behaves.


### Coding Conventions

We follow some standard coding conventions:

- camelCase for variables and methods
- PascalCase for classes
- Consistent identation (4 spaces)

## Security concerns
Identify potential security vulnerabilities classes and explain what the team has done to mitigate them.

## Quality assurance
Describe which tools are used for quality assurance and link to relevant resources. Namely, provide access to reports for coverage and mutation analysis, static analysis, and other tools that may be used for QA.

## How to use

As our system is still under development, there is currently no way of taking advantage of it.

However, our plugin will be available to everyone under the Extensions tab of VSCode.

Following the installation, you will need to open the file containing the code you wish to refactor. After selecting that portion of code, you can choose one of the refactoring options available and let WhatTheDuck do its magic ✨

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
