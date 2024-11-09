The goal of our AI assistant is to use large language models (LLMs) to analyze architectural diagrams and other visual information in software repositories, enabling the inference and identification of architectural patterns present in the system.

More details about the product should be found here below, including the product vision, market research and domain analysis.

## Vision

Our product is primarily aimed at users in the software development industry, especially professionals working in software development. We believe that other professionals in the industry can also use it, even if out of curiosity. University students will also benefit from a tool to further their knowledge in this area. It can be more difficult for users outside of this domain to use the product, not because of its complexity, but for technical reasons related to the field.

The goal of our product is to analyze architecture diagrams in repositories like GitHub, with the goal of finding patterns that are current. To achieve this, we will use artificial intelligence through Google’s Gemini and other LLMs. For each diagram, we will also provide a description of the observed pattern. It is important to note that the description will be general and will not examine specific details of the diagram provided.

This will allow users to quickly identify architectural examples in their diagrams, facilitating understanding and communication of best practices. Students will be able to learn about software architectures and patterns through interaction with the plugin, providing a practical approach to theoretical knowledge. Finally, those without technical experience learn even with artificial intelligence users can quickly and easily access information about software architecture.

## Research

Several tools assist in visualising and documenting software architecture. While none fully integrate AI or LLMs for automatic pattern inference, they offer valuable features. The third tool, Enterprise Architect, is the closest to aligning with our project’s goals.

### Structure101 

* **Pros:** Focused on visualising code dependencies and architectural structure, allowing teams to have a clear view of dependencies and potential areas for refactoring.
* **Cons:** Does not offer analysis or automatic inference of architectural patterns and does not integrate LLMs for detailed or interactive explanations. Lacks support for images or architectural diagrams.

### PlantUML

* **Pros:** Allows the creation of UML diagrams from text, assisting in the development of architectural and software structure diagrams.
* **Cons:** Does not perform inferences or analyses on the created diagrams. It is purely a visualisation tool without AI integration for interpreting or explaining patterns.

### Enterprise Architect

**Pros**: 
* Offers a wide range of features for UML modelling, including class diagrams, sequence diagrams, component diagrams, and other architectural diagrams. 
* Has good capabilities for generating automatic documentation from diagrams.
* Allows dependency analysis and generates detailed reports on system design.
* Supports the identification of architectural patterns such as MVC, service layer, and other well-known design patterns.

**Cons**:
* Does not use AI or LLMs to generate detailed or interactive explanations of diagrams or architectural patterns.
* Architectural pattern analysis is limited to those predefined in the system, with no robust capability to infer new patterns from unstructured data.
* Lacks native support for analysing visual diagrams that are not UML-based, such as 3D architectural diagrams or unstructured images.

## Domain Analysis

In the **domain diagram** below, we identify the main entities that are part of our system and their relationships.

![Domain diagram](https://github.com/user-attachments/assets/3fe8955a-2603-439d-bec8-967319e5d96e)

* **User**: Represents the person who interacts with the tool, submitting images or repositories for analysis.  
* **Repository**: A software repository that contains images and other relevant visual information for analysis.  
* **Chat**: A communication channel between the user and the language model for conversations and inquiries about results.  
* **Large Language Model**: The language model that analyses repositories and images, inferring architectural patterns and answering questions.  
* **Pattern**: Represents architectural patterns inferred by the LLM, with associations to practical examples.  
* **Image**: Images that the user can submit directly or that are contained in a repository for analysis.

The **sequence diagram** of the main functionality of our system is presented below: detecting architectural patterns from diagram images. In this case, the user provides a repository for the system.

![Sequence diagram](https://github.com/user-attachments/assets/8938617c-a815-4c22-a023-0968df201ff4)


## Architecture and design

Describe the architecture and design of the tool. Use component/deployment diagrams. If needed, resort to package diagrams to organize them into more manageable parts. 

Be clear about what is the current architecture/design and what is the one you envision in the future, in case they are different. 
Identify main risks and justify the most important choices to show the soundness of the architecture and design that you have implemented or plan to implement.

![DS_diagrama](https://github.com/user-attachments/assets/ee37af7f-1d55-4910-b654-0d7ce79e143b)

* **Frontend**: This container is responsible for providing a client interface, handling user interactions, communicating the backend API and is composed of 4 components: 
    * **ChatPage.js**: Chat page initializes and is composed by Chat.js and Input.js
    * **Chat.js**: Chat component is responsible for rendering user and server responses
    * **Input.js**: Input component is responsible for rendering input box and sending user inputs to the backend
    * **Home.js**: Home page component contains informations regarding our AI assistant
* **Backend**: This container is responsible for business logic, data management and handling integrations with third-party services like Gemini or other microservices. It is composed of 4 components:
    * **models.py**: This component is responsible for defining the data models.
    * **model_setup.py**: This component is reponsible for providing gemini with the necessary prompts to prepare it to provide the best possible responses.
    * **urls.py**: This component is responsible for routing the urls to the correct views.
    * **views.py**: This component contains the logic and handles requests and responses.
* **DB**: This container is responsible for storing Chats.


## Technologies

Identify the main technologies, languages and frameworks used. Clearly identify which ones were restrictions imposed by the client and which were your own choices. Justify your choices and explain in your own words the motivation for the restrictions of your client.

Explain the prototype or base implementation that you have implemented in Sprint 0, and how that has informed the rest of the development.

##  Development guide
Explain what a new developer to the project should know in order to develop the system, including who to build, run and test it in a development environment. 

Document any APIs, formats and protocols needed for development (but don't forget that public APIs should also be accessible from the "How to use" above).

![DS_diagrama](https://github.com/user-attachments/assets/ee37af7f-1d55-4910-b654-0d7ce79e143b)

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

 * [Team 2](factsheets/team1.md)
   * [David Cordeiro](factsheets/john_doe.md) (PO)
   * [Manuel Serrano](factsheets/jane_doe.md) (SM)
   * [Ana Sofia Teixeira](factsheets/richard_doe.md)
   * [Eva Carvalho](factsheets/richard_doe.md)
   * [Tomás Ribeiro](factsheets/richard_doe.md)

