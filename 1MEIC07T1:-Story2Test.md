**Story2Test** automates the conversion of User Stories into acceptance tests, revolutionizing the Agile development process. By streamlining this crucial task, this helps development teams save time and reduce errors while ensuring tests align with user requirements.

## Vision

Story2Test's objective is to revolutionize the Agile development process by automating the conversion of User Stories into Acceptance Tests (Gherkin syntax). Creating Acceptance Tests is critical but time-consuming, and its main goal is to ensure that the development aligns with the user intent. However, manual testing can cause many errors and inconsistencies, especially for large projects.

Our assistant solves this problem by using natural language processing (NLP) techniques, maintaining the user intent while automatically performing the transformation. By streamlining this process, development teams will save much time while reducing the potential for human errors. This will ensure that the user needs are always the number one priority, improving the efficiency and software quality of many developers.

We want to create a simple tool, yet very powerful, allowing users to almost effortlessly generate the tests. To achieve this, we will combine Django, the Gemini API, and RAG(Retrieval-Augmented Generation), ensuring our system is flexible enough to handle a complex variety of user stories, and generate more than one Acceptance Test for each User Story. We will guarantee that testing keeps up with the evolving Agile processes nowadays, making Teams much more productive and delivering high-quality software that meets user expectations.

## Research

Below is a survey of similar projects and how they compare to our Story2Test project:

**Cucumber:** 
Cucumber is a widely used behaviour-driven development (BDD) tool that helps teams define tests in plain language and then automate them using Gherkin.

* **Pros:** It has a very large community, lots of support, and complex and robust capabilities for writing/running tests across a variety programming languages.
* **Cons:** It requires manual writing of acceptance tests. Cucumber doesn’t automatically convert user stories into test cases, which can lead to a very time-consuming task.

**SpecFlow:** 
Similar to Cucumber (also a BDD tool), but specific to .NET environments.

* **Pros:** It integrates very well with the .NET framework, making it ideal for teams working in Microsoft technologies.
* **Cons:** Like Cucumber, it requires manual effort to write the tests and doesn't automate the process of converting user stories.

## Domain Analysis

### Class Diagram

<img src="https://github.com/user-attachments/assets/af3ba7f9-af8f-405d-aa2a-e02a5d86830d" alt="ClassDiagram" height="400"/>

### Activity Diagram

<img src="https://github.com/user-attachments/assets/9d6d3877-56e8-48fa-ae69-533f21b6f6c0" alt="ActivityDiagram" width="900"/>

### Sequence Diagram

<img src="https://github.com/user-attachments/assets/5f9b5bc8-1ae8-4f20-be1c-7c7ddd6cca8e" alt="SequenceDiagram" height="300"/>

## Architecture and design

Our current system architecture focus on three key components: Django, the Gemini API and Retrieval-Augmented Generation (RAG).

### Current Architecture

* **Django** provides the user-friendly interface for our project, as well as the database for storing User Stories and Acceptance Tests. It will also be responsible for the handling of user inputs, requests and responses.
* **Gemini** API is the brain of the system. It is responsible for parsing the User Stories and performing NLP tasks in order to convert the text in actionable items that will further be converted into tests.
* **RAG** (Retrieval-Augmented Generation) will allow the system to generate more accurate and robust acceptance tests, as it brings external knowledge to enrich the test cases.

### Future Architecture

As the project grows, we could improve it by using cloud-based services (e.g. Google Cloud) to handle scaling and enhance performance, especially if we need to process a larger number of activities, or if the system requires more sophisticated NLP capabilities.

### Risks and Choices

* **Risks:** The reliance on external APIs such as Gemini and RAG introduces some potential points of failure, especially if those services experience downtime or performance issues. There is also a risk associated with scalability if the system's usage grows rapidly as mentioned above.
* **Key Choices:** We decided to use Django by its ease of use and flexibility for web applications. Similarly, Gemini and RAG were chosen for their strengths in NLP and generating robust and high-quality outputs. These decisions aim to provide a solid foundation while keeping the architecture simple and maintainable.

### Diagram

![Architecture](https://github.com/user-attachments/assets/c7479044-1245-4746-834f-e5b4e1b97998)

## Technologies

* **Django** for web development, chosen for its robust framework and easy handling.
* **Gemini API** for interpreting User Stories, providing NLP processing for our project.
* **RAG** to enhance tests with knowledge retrieval, and improve the accuracy of the acceptance tests generated, making sure that they align with the user requirements.

**Prototype Implementation (Sprint 0):** During this sprint, we built a simplified version in order to validate the core transformation process. We used Django and Gemini to be able to send a request and receive the corresponding response, that majorly aligns with the requirements.

##  Development guide

**Setup**:
1. Clone the repository and navigate to the `story2test` folder.
2. Dependencies:

`Django==5.1.2`

`djangorestframework==3.15.2`

`google-generativeai==0.8.3`
  
3. Run the project with:
`python manage.py runserver`

**Testing** (we don't have any tests yet):
- Run tests using:
`python manage.py test`

### Gemini API

* Obtain an API key and include it in all requests.

* Refer to [**Gemini API**](https://ai.google.dev/gemini-api/docs) for detailed instructions on authentication, endpoints, and request/response formats.

### Coding Conventions and Guidelines

* **Code Style:** Follow PEP8 guidelines for Python code to maintain consistency.

* **Version Control:** Use Git for version control. Commit messages are but descriptive.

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

 * Team
   * [Manuel Alves](https://github.com/manuelcralves) (PO)
   * [Pedro Simões](https://github.com/gundar16)
   * [Diogo Santos](https://github.com/diogofpsantos23) (SM)
   * [Guilherme Martins](https://github.com/guize35)