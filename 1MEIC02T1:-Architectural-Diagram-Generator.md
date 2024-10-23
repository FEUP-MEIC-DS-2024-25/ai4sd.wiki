The goal of the product is to generate architectural diagrams from descriptions of architectural patterns collected in software repositories, enabling developers to easily visualize, understand, and refine software architectures based on documented patterns and best practices.

## Vision

The product vision is to create a tool that empowers software development teams to automatically generate architectural diagrams from text descriptions of patterns found in software repositories. This tool will significantly streamline the process of understanding, designing, and maintaining complex software systems by reducing manual effort in creating and interpreting architectural diagrams.

By offering easy-to-use, AI-powered functionality, the tool ensures that software teams can spend less time on repetitive tasks and more on decision-making, enhancing productivity and clarity. It aims to bridge the gap between architecture description and visualization, allowing teams to focus on refining their designs rather than documenting them. The tool will also promote consistency by adhering to best practices when generating diagrams, thus ensuring that every team member and stakeholder has a clear understanding of the software architecture at any point in the development process.

In the long term, this tool will serve as a key asset in software development workflows, providing ongoing value as architectural patterns evolve and systems scale. The product will be adaptable to different types of repositories and patterns, making it an indispensable part of any modern software development toolkit.

## Research

The following are examples of similar projects, analyzed in terms of their strengths and weaknesses compared to the envisioned product:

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

## Domain Analysis

The domain model, as illustrated in the attached image, involves two key calls to Google Gemini for pattern detection and diagram generation. In the **first call** to Gemini, the system receives a vector database containing embedded architectural patterns information along with data from the software repository. Gemini processes this data to detect architectural patterns and returns a detailed description of the identified patterns.

Following this, a **second call** to Gemini occurs. Here, Gemini receives the detailed description from the first call along with a vector database containing architectural diagrams and their respective UML code. This step, allows Gemini to generate and return the corresponding UML diagrams based on the architectural patterns detected earlier. This dual interaction with Gemini, first for pattern recognition and then for diagram generation, is central to the system’s functionality as shown in the diagram.

| *Figure 1: Domain Model* |
| :----------:|
| <img width="1425" alt="ds-diagram" src="https://github.com/user-attachments/assets/3bb323ef-0010-47f8-b495-fbb483491c7d"> |

## Architecture and design

The current architecture consists of the following key components:

- **Django**: Backend framework for managing requests and database interactions.

- **SQLite**: Used as the vectorial database to store and retrieve architectural pattern embeddings.

- **Google Gemini**: AI component that processes the repository data, detects architectural patterns, and generates diagrams.

- **PlantUML**: Generates architectural diagrams based on pattern retrieval and analysis.

### **Sprint 0 Prototype**

During Sprint 0, we implemented a base prototype that demonstrated the feasibility of using a vectorial database stored in SQLite and RAG to process software repository documentation, extract architectural patterns, and generate corresponding UML diagrams with the assistance of Google Gemini.

## Technologies

Identify the main technologies, languages and frameworks used. Clearly identify which ones were restrictions imposed by the client and which were your own choices. Justify your choices and explain in your own words the motivation for the restrictions of your client.

Explain the prototype or base implementation that you have implemented in Sprint 0, and how that has informed the rest of the development.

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