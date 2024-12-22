**WhatTheDuck** is an AI-powered assistant designed to boost your refactoring experience in VSCode. Not only is it a powerful tool, but it also takes the form of a Rubber Duck: the iconic problem-solving companion every developer needs.

<div align="center">
	<img src="https://github.com/user-attachments/assets/f7d3ab3b-9fa4-46d6-a6a3-b1695d04d1e7">
</div>


## Vision

Have you ever felt the urge to get an answer back from your Rubber Duck after you shower him with all your questions and thoughts? Well, now, thanks to **WhatTheDuck**, you can!

It will lend you the friendly wing you need when your code is in desperate need of refactoring. By preserving functionality and adhering to coding conventions, **WhatTheDuck** promises a revolutionary way of refactoring with AI integration.

Our main goals can be summarized in three simple statements:
 - Improve the overall readability of the code
 - Save developer's time
 - Avoid future bugs due to bad code written today

## Research

While surveying similar projects to ours, we found out about the following applications:

- [ReSharper](https://www.jetbrains.com/resharper/promo/?source=google&medium=cpc&campaign=EMEA_en_WEST_ReSharper_Search&term=visual%20studio%20code%20refactoring%20tools&content=504452609692&gad_source=1&gbraid=0AAAAADloJzhblW4LxJjJ4bGAt-iB4WMLZ&gclid=CjwKCAjw9p24BhB_EiwA8ID5Bnm0ueFoS85F6D1QwHRCVRzZj8i9k9wZZXQnRW5l-CkDS46k0AHZahoC6LUQAvD_BwE) is a powerful tool that provides features such as coding analysis, code generation, code smells and error elimination, and more. However, it is designed for Visual Studio and not Visual Studio Code.

- [Refactoring](https://code.visualstudio.com/docs/editor/refactoring) is a built-in Visual Studio Code feature that provides refactoring options for TypeScript and JavaScript code. Nevertheless, it does not use Artificial Intelligence to generate its refactorings, contrary to **WhatTheDuck**.

- [Refact](https://marketplace.visualstudio.com/items?itemName=smallcloud.codify) is an open-source AI coding assistant that provides multiple options to increase the developers' productivity. Nonetheless, it can become confusing with such a variety of possibilities. Moreover, there is a need to type your desired refactoring command, which might not be ideal.

Therefore, we can conclude that none of these implements precisely the same aspects as **WhatTheDuck** promises. We are proud to be presenting an innovative solution to such a well-known problem!

## Domain Analysis

**High-level class diagram**

![image](https://github.com/user-attachments/assets/02bcdd67-9873-4a0b-b2d3-13a270325c24)

**Activity diagram**

![DS Architecutre-Page-2 drawio (2)](https://github.com/user-attachments/assets/f1b0fcb3-be2e-4328-87e4-770a0ebfc79d)

## Architecture and design

Below, we present the architecture and design of our system, with the corresponding module explanations:

- Gemini AI (Software System): This module represents the AI platform, utilising the Gemini API from Google AI Studio.

- REST API (Container: ExpressJS with TypeScript): Serves as the intermediary service that facilitates interaction between external components and the AI system.

- VSCode Extension (Container: JavaScript): This module enables user interaction with the AI model directly within the Visual Studio Code environment.

![DS Architecutre drawio](https://github.com/user-attachments/assets/11e5d034-2869-485a-bc12-5e189aedfbad)

## Technologies

Since there were no restrictions imposed by the client on the technologies we could use, we were free to choose at our own will.

To build the backend API, we chose [ExpressJS](https://expressjs.com/), which is a server framework based on [NodeJS](https://nodejs.org/en) runtime. By choosing ExpressJS, it means that there is a vast ecosystem of libraries available which will allow us to fearlessly extend the functionalities of the backend of our system. In addition, ExpressJS is an excellent choice for building robust and fast APIs, which aligns with our project's goals. 

We could have chosen another language for our backend other than JavaScript, citing performance issues. However, even though JavaScript is a garbage collected interpreted language, the main bottlenecks of our system are I/O operations, so the performance difference between a compiled and interpreted language would not be that noticeable.

Since VSCode is an electron app (i.e. a website inside a desktop app) we had two options for programming the Visual Studio Code extension: TypeScript or JavaScript. We ended up choosing the first one, due to its more complex type system that can help us avoid mistakes during development.

In addition, the client required the AI model to be free, since this is only one of 32 projects that is being developed. Therefore, we compared both locally and remotely hosted options and concluded that hosting the model ourselves would be too resource intensive. Then, we searched for an AI model with a good free plan and settled on [Gemini](https://gemini.google.com). It allows for up to 15 requests per minute and 1500 per day, plus it has a well documented API.

Another technology we will be using is [Docker](https://www.docker.com/), in order to ensure consistency in package versions as well as replication between developers' computers. Also, by containerizing early on, we make our product easier to deploy in the cloud or in our own infrastructure.

The prototype we implemented for Sprint 0 follows the exact decisions that were mentioned above. Moreover, we expect that no changes will be needed in the area of technology throughout development.

##  Development guide

In order to further develop our system, there are some aspects one should take into consideration.

### Prerequisites

- [Docker](https://www.docker.com): it is important to install it, for the purpose of running the backend.

- [TypeScript](https://www.typescriptlang.org): our project uses TypeScript to prevent certain errors. It can be installed globally by running:

    ```bash
    npm install -g typescript
    ```

- [VSCode Extension Host](https://code.visualstudio.com/api/advanced-topics/extension-host) and [VSCode API](https://code.visualstudio.com/api/references/vscode-api): for the development of the plugin.

- API key: Navigate to the *backend* folder and run the following command:

    ```bash
    cp .env.example .env
    ```
    Then, add the API key (that can be generated [here](https://ai.google.dev/gemini-api/docs/api-key)) to the `.env` file.


### Running

After installing Docker, to run the backend, navigate to the project root directory and run the following commands:

```bash
docker compose build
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

For now, we have yet to identify any security vulnerabilities as the development is still in its initial phase. However, we will be attentive to these concerns and document them in this section in the event they arise.

## Quality assurance

Every pull request is reviewed by two team members (other than the code developer), which represents an extra layer of quality assurance during the development process. Moreover, and although we did not build formal tests, our application was extensively tested during the development process.

## How to use

Our plugin is currently available under the Extensions tab of VSCode. Simply search for **WhatTheDuck** and feel free to install it!

Following the installation, you will need to open the file containing the code you wish to refactor. After selecting that portion of code, you can choose one of the refactoring options available and let **WhatTheDuck** do its magic ✨

## How to contribute

First of all, we are delighted by your interest in contributing to **WhatTheDuck**!

You should start by contacting our [Scrum Master](up2021088682@up.pt), so that she can guide you in your new journey.

However, keep in mind that there are some aspects which you may be asked to do:

- Develop new refactoring operations
- Improve already implemented refactoring options
- Expand the refactorings to other programming languages

## Features

**WhatTheDuck** is capable of applying one or multiple refactorings at once to a particular Java file, namely:

 - Rename Variables
 - [Inline Temporary Variables](https://refactoring.guru/inline-temp)
 - [Extract Variables](https://refactoring.guru/extract-variable)
 - [Extract Methods](https://refactoring.guru/extract-method)
 - [Rename Methods](https://refactoring.guru/rename-method)
 - [Inline Methods](https://refactoring.guru/inline-method)
 - [Replace Temp with Query](https://refactoring.guru/replace-temp-with-query)
 - [Remove Assignments to Parameters](https://refactoring.guru/remove-assignments-to-parameters)
 - [Remove Parameter](https://refactoring.guru/remove-parameter)
 - [Replace Magic Number with Symbolic Constant](https://refactoring.guru/replace-magic-number-with-symbolic-constant)
 - [Consolidate Duplicate Conditionals](https://refactoring.guru/consolidate-duplicate-conditional-fragments)
 - [Remove Nested Conditionals](https://refactoring.guru/replace-nested-conditional-with-guard-clauses)

It also features capabilities that allow the user to analyze/refactor:
 - Multiple Files;
 - Space Complexity;
 - Time Complexity;
 - Highlight Expensive Operations, such as Nested Loops;

Moreover, it is possible to preview **WhatTheDuck**'s changes before applying them to your code! You can then accept or reject those changes. Below, we present a preview of **WhatTheDuck**'s capabilities so far:

![Example](https://github.com/user-attachments/assets/7c727736-e86f-44ea-bd17-4b5bddab7dd7)

## Sprint Retrospective

### Sprint 1

#### Begin
 
<img width="1440" alt="Screenshot 2024-11-25 at 12 33 25" src="https://github.com/user-attachments/assets/4eabfcd9-a8bd-4140-a7b2-a36cbe30f200">

#### End

<img width="1440" alt="Screenshot 2024-11-25 at 12 44 51" src="https://github.com/user-attachments/assets/19de7e25-dd76-41dd-9e5a-a1d10482a9b0">

#### Retrospectives

 * What went well
    * Multiple refactoring options were added
    * It is possible to select one or multiple refactoring options to apply at once to your Java file
    * You can now preview the changes before accepting or rejecting them
    * This means that we successfully completed all the predefined US for this sprint
   
  * What went wrong
    * We tended to leave tasks until the last minute, so we need to improve our time management moving forward

  * What is still a problem
    * We have detected no problems so far on our development

### Sprint 2

#### Team 8.1.

##### Begin

![image](https://github.com/user-attachments/assets/dd3fd5ed-f3ef-4536-8c65-060e4dd8929f)

##### End

![image](https://github.com/user-attachments/assets/12980737-be06-4cc2-ac2a-9da51f590093)

##### Retrospectives

* What went well
  * The Java Conventions are now taken into account
* What went wrong
  * We had troubles with the integration of WhatTheDuck
  * We couldn't do the User Story to add specific input to be taken account into account in the refactoring and finish the User Story to generate a new refactoring suggestion
* What is still a problem
  * The lack of secrets in the integration

#### Team 8.3.

##### Begin

##### End

##### Retrospectives

- What went well:
  * **Good Pace**: The team maintained a steady and effective workflow pace throughout the iteration.
  * **High-Quality Work**: The work produced was of excellent quality, well-developed, and met the project's standards and expectations.
- What went wrong:
  * **PR Management Issues**: Pull Requests (PRs) were not reviewed promptly, causing delays in development. 
  * **Coordination Challenges**: When three groups merged into one, PRs required approval from other sub-groups, leading to a bottleneck.
- What is still a problem:
  * **Approval Workflow**: The dependency on other groups for PR approvals remains an unresolved issue, hindering progress and team collaboration.

#### Team 8.4.

##### Begin

![image](https://github.com/user-attachments/assets/ac03d424-a1d1-47ee-a1a9-ac1ff28135a2)

##### End

![image](https://github.com/user-attachments/assets/9603a760-e49b-4e83-ad84-b67652986e81)

##### Retrospectives

 * What went well
    * Managed to complete all USs and Work Items
  * What went wrong
    * Had some issues with pull requests, as the new code depended on old code that was altered as the project progressed
  * What is still a problem
    * Slight bugs in the implementations

### Sprint 3

#### Team 8.1.

##### Begin

![image](https://github.com/user-attachments/assets/fa5c48a3-5b48-474f-9551-00518947e151)

##### End

![image](https://github.com/user-attachments/assets/80c552ee-1915-4a66-8943-dca9d5f13c65)

##### Retrospectives

 * What went well
    * We managed to fulfil all the US
  * What went wrong
    * Besides the "secret's issue" we believe that nothing went particularly wrong during this sprint
  * What is still a problem
    * There are no problems to solve anytime in the future

#### Team 8.3.

##### Begin

##### End

##### Retrospectives

- What went well
    * **High Efficiency**: Tasks were completed effectively, with most features delivered on time and meeting the expected standards.
    * **Team Collaboration**: The team worked well together, showcasing strong communication and coordination during development.
- What went wrong
    * **Integration Delay**: The integration of the extension took longer than what was expected initially, preventing the implementation of two planned features within the sprint timeline.
- What is still a problem
    * **Feature Refinement**: Some features could still be refined to improve usability and performance.
    * **Gemini API Dependency**: Many features rely heavily on the Gemini API, which introduces a risk of bottlenecks or issues if the API does not perform as expected.

#### Team 8.4.

##### Begin

![beginning](https://github.com/user-attachments/assets/257d1683-16c0-4453-a24d-3d3890510a6d)

##### End

![end](https://github.com/user-attachments/assets/f383e3ef-77d0-4b5f-ad8d-d952efa19519)

##### Retrospectives

 * What went well
    * Managed to implement all USs
  * What went wrong
    * Lack of git flow made it difficult to merge pull requests
  * What is still a problem
    * Some features could still be refined/improved

## Contributions

This project is being equally developed by:

 * [Team 1](https://github.com/orgs/FEUP-MEIC-DS-2024-25/teams/1meic08t1)
   * [João Fernandes](https://github.com/joaonevesf)
   * [Pedro Madureira](https://github.com/pramadureira) (PO)
   * [Sofia Pinto](https://github.com/SofiaViP) (SM)
   * [Tomás Gaspar](https://github.com/Tomas-Gaspar)
   * [Tomás Palma](https://github.com/tomaspalma)

 * [Team 3](https://github.com/orgs/FEUP-MEIC-DS-2024-25/teams/1meic08t3)
   * [Diogo Silveira Viana](https://github.com/DSV8) (PO)
   * [Gonçalo Martins](https://github.com/gcsam11)
   * [Sofia Minnemann](https://github.com/Lauranea) (SM)
   * [João Silva](https://github.com/jpvds1)
   * [Bernardo Pinto](https://github.com/bernardoup31)
   * [Bruno Machado](https://github.com/brunomac3)

 * [Team 4](https://github.com/FEUP-MEIC-DS-2024-25/T08_G04)
   * [João Coelho](https://github.com/Jcoelho13) (PO)
   * [Vasco Oliveira](https://github.com/up202108881) (SM)
   * [João Mota](https://github.com/Joao-Mota)
   * [Pedro Oliveira](https://github.com/PedroOliveira021)
   * [Ricardo Vieira](https://github.com/sxneca44)
   * [David Castro]()
