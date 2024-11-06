The goal of the product is to generate architectural diagrams from descriptions of architectural patterns collected in software repositories, enabling developers to easily visualize, understand, and refine software architectures based on documented patterns and best practices.

## Vision

The product vision is to create a tool that empowers software development teams to automatically generate architectural diagrams from GitHub repositories. This tool will significantly streamline the process of understanding, designing, and maintaining complex software systems by reducing manual effort in creating and interpreting architectural diagrams.

By offering easy-to-use, AI-powered functionality, the tool ensures that software teams can spend less time on repetitive tasks and more on decision-making, enhancing productivity and clarity. It aims to bridge the gap between architecture description and visualization, allowing teams to focus on refining their designs rather than documenting them. The tool will also promote consistency by adhering to best practices when generating diagrams, thus ensuring that every team member and stakeholder has a clear understanding of the software architecture at any point in the development process.

In the long term, this tool will serve as a key asset in software development workflows, providing ongoing value as architectural patterns evolve and systems scale. The product will be adaptable to different types of repositories and patterns, making it an indispensable part of any modern software development toolkit.

## Research

The following are examples of projects that generate diagrams, analyzed in terms of their strengths and weaknesses compared to the envisioned product:

- **PlantUML**
  
  - **Pros**: Open-source, widely used, integrates with many tools like GitLab, and offers text-based diagram creation.
  - **Cons**: Requires manual updates, which can be tedious for complex projects.
- **Structurizr**
  
  - **Pros**: Automatically generates C4 diagrams, offers a SaaS platform, integrates with codebases.
  - **Cons**: Requires specific documentation structure to work, limiting flexibility.
- **Mermaid**
  
  - **Pros**: Integrates well with markdown and documentation platforms like GitHub, automating visual documentation to an extent.
    
  - **Cons**: Still requires structured, domain-specific syntax. Lacks deep integration for software repository analysis and natural language processing.
    
- **Lucidchart**
  
  - **Pros**: Highly flexible for creating diagrams and offers a user-friendly interface.
  - **Cons**: Not directly integrated with codebases, requires manual input.
- **Architexa**
  
  - **Pros**: Provides seamless IDE integration for real-time architecture visualization. Includes features for interactive exploration and easy sharing, which improves collaboration among development teams.
    
  - **Cons**: Requires manual configuration for creating initial diagrams, limiting automation. Primarily designed for specific IDEs, which restricts flexibility for teams using other development environments or tools.
    

Compared to these projects, our product differentiates by focusing on converting unstructured natural language descriptions from repository documentation into accurate diagrams, saving time and reducing manual overhead for developers, and such tools, according to our research, aren't available.

The main downside compared to some existing tools is that it may take longer to gather data to refine the model in order to recognize a wide range of architectural patterns.

## Domain Analysis - High-Level Overview of Architecture Diagram Generation from a GitHub Repository

1. **User Repository Selection:**
- The user selects a GitHub repository for which they want to see an architectural diagram.

2. **First GenAI Processing:**
- The first GenAI receives information about the selected GitHub repository, along with general documentation about architectural patterns.
- It analyzes this input to understand the repository’s structure and relevant architectural concepts, generating a description of the most suitable architecture for the repository.

3. **Second GenAI Processing:**
- The second GenAI receives the descriptive output from the first GenAI, as well as images of common architectural patterns with corresponding UML code for each pattern.
- Using this information, it creates a customized architectural diagram that aligns with the structure and patterns relevant to the selected repository.

4. **Final Output – Display of Architectural Diagram:**
 - The final result is a generated architectural diagram specific to the selected GitHub repository, which is then displayed to the user. This diagram includes structural details and pattern-based insights, making the repository’s architecture easier to understand.

This high-level overview highlights the two-step GenAI process, from initial repository analysis to the creation and display of a tailored architectural diagram.
The overall workflow and interaction between components are illustrated in *Figure 1*.

| *Figure 1: Domain Model* |
| :----------:|
| ![image](https://github.com/user-attachments/assets/88625b52-947a-4973-ae86-679d83ac9ef9) |


## Architecture and design

Our tool uses a modular architecture built upon the Django web framework, adhering to the Model-View-Controller (MVC) architectural pattern, specifically Django's Model-Template-View (MTV). This architecture ensures a clear separation of concerns, improving maintainability, scalability, and facilitating collaborative development.

The system is composed of three primary layers:

- *User Interface Layer* - handles all interactions with the user through a web-based interface.

- *Application Logic Layer* - serves as the core of the application, processing user requests and managing the workflow.

- *Data and AI Processing Layer* - handles data storage, repository processing, and integration with AI services.

| *Figure 2: Component Diagram* |
| :----------:|
| ![component_diagram](https://github.com/user-attachments/assets/4695eacb-7325-4ffc-bca2-a2e3d52ef306) |

In the future, it is antecipated that our tool will be be integrated as a microservice into a larger multi-tool application. To facilitate this integration, potential changes to our solution might include:

- Separating the frontend from the backend logic to create a headless service, this way enabling integration with various clients.

- Containerization of the application, aiming to assure consistency across different deployment environment.

- Standardizing the data formats of our API calls.

These future advancements might include new risks, like performance and scalability issues, as the tool might encounter performance bottlenecks from when interacting with other services, as well as possible data breaches when communicating with other tools.


## Technologies

Identify the main technologies, languages and frameworks used. Clearly identify which ones were restrictions imposed by the client and which were your own choices. Justify your choices and explain in your own words the motivation for the restrictions of your client.

### **Sprint 0 Prototype**

During Sprint 0, we implemented a base prototype that demonstrated the feasibility of generate UML diagrams with the assistance of OpenAI GPT-4-Turbo. We also explored the use of a vectorial database stored in SQLite to give the LLM some content about architectural patterns (not implemented in the prototype).

The base prototype can be seen in: [Sprint 0](https://github.com/FEUP-MEIC-DS-2024-25/T02_G01/tree/Prototype%5D-Sprint_0)

## Development guide

### Setup Instructions:

1. Install Dependencies: Run ```pip install -r requirements.txt``` to install the necessary Python dependencies.

2. Running the Server: Use ```python manage.py runserver``` to start the Django server.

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

- **Team 1**

  - [Eduardo Areias](https://github.com/EduardoAreias1906)
  - [Francisco Ribeiro](https://github.com/franciscoribeiro2003) (PO)
  - [José Costa](https://github.com/JaySuave)
  - [Marisa Azevedo](https://github.com/marisaazevedo) (SM)
  - [Tiago Simões](https://github.com/TiagoTavaresSimoes)