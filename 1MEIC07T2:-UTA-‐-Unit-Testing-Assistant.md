Our software aims to facilitate the process of unit testing with the help of an AI assistant.

# Vision
Our software provides various ways to facilitate working on unit testing.
- Firstly, the system provides an option to evaluate the current unit tests, and try to improve them or even add extra ones. These suggestions can be implemented in the files by the assistant itself.
- Secondly, when the user doesn't have ideas on how to test something, there's the option of asking the assistant what types of unit tests to apply on a file. From the selected aspects, the user will get unit tests covering those and can choose which ones to implement.
- Finally, the user will be able to freely chat with the assistant and ask any specific questions that might not be possible through the other options.

Any additional features added should be in favor of making these 3 bigger features, and facilitating even more the user experience. For instance, being able to send files in the chatbox is something that would facilitate the process for the user. After making the 3 main features functional, our main goal will be to find and develop quality of life improvements such as that one.

# Research
The following were the project's primary research areas:
- Web Frameworks: Because of its ease of use and interoperability with Python applications, Flask was selected as the backend framework.
- Environment management: To handle API keys securely, use the dotenv package.
- Front-end technologies: Using JavaScript, HTML, and CSS to create an intuitive user interface.
The team also discovered that, when using similar products, the user often needs to have a good idea of what types of unit tests they want to do or give a detailed explanation of the context. Our tool aims to hold the hand of user's who are a bit more lost in this process by providing constructive evaluations and brainstorming suggestions on where to get started in the testing. Moreover, when speaking to most AI chatbots, usually the user has to copy and paste the suggested changes on to their files, our product aims to cover that process, cutting down even more time.

# Domain Analysis
Include high-level class diagram with key domain concepts. Complement this diagram with other high-level diagrams has appropriate (activity, sequence, etc.).

# Architecture and design
The client-server model serves as the foundation for the architecture:
- Client: An online interface that lets users put their code and initiate the creation of tests.
- Server: A Flask application that responds to HTTP requests, interacts with the Gemini model, and provides the tests that have been generated.
- AI integration: The backend and the Gemini model are linked by the google.generativeai library.

## Class Diagram
![Class Diagram](https://github.com/FEUP-MEIC-DS-2024-25/T07_G02/blob/main/media/class_diagram.png)

## Activity Diagram

## Sequence Diagram

# Main Uses of Technologies
- Routes and API interactions are managed by the Flask application.
- Gemini API integration: Uses a secure API key to configure generative AI.
- Simple interface with a text field and a button to transfer code is known as the front-end interface.
- Prompt building: Provides the AI with customised prompts to direct the creation of pertinent tests.
- HTTP POST request: JavaScript uses the /generate_tests endpoint to submit the code to the Flask server.
- API setup: The server initialises the Gemini model and loads the API key using dotenv.
- AI response: After receiving the created tests, the server creates a prompt and transmits it to the Gemini model.
- Client response: A JSON response containing the tests is sent back by the server.


# Development guide

Explain what a new developer to the project should know in order to develop the system, including who to build, run and test it in a development environment.

Document any APIs, formats and protocols needed for development (but don't forget that public APIs should also be accessible from the "How to use" above).

Describe coding conventions and other guidelines adopted by the team(s).

# Security concerns
Identify potential security vulnerabilities classes and explain what the team has done to mitigate them.

# Quality assurance
Describe which tools are used for quality assurance and link to relevant resources. Namely, provide access to reports for coverage and mutation analysis, static analysis, and other tools that may be used for QA.

# How to use
Below is the Figma prototype done during Sprint 0, which aims to illustrate how the user would take advantage of the 3 main functions of the product.
## Evaluations (Prototype)
![Evaluations](https://github.com/FEUP-MEIC-DS-2024-25/T07_G02/blob/main/media/prot1.gif)
## Suggestions (Prototype)
![Suggestions](https://github.com/FEUP-MEIC-DS-2024-25/T07_G02/blob/main/media/prot2.gif)
## Chatting (Prototype)
![Chatting](https://github.com/FEUP-MEIC-DS-2024-25/T07_G02/blob/main/media/prot3.gif)

# How to contribute
Explain what a new developer should know in order to develop the tool, including how to build, run and test it in a development environment.

Defer technical details to the technical documentation below, which should include information and decisions on architectural, design and technical aspects of the tool.

# Contributions
[Team 2](https://github.com/FEUP-MEIC-DS-2024-25/ai4sd/wiki/factsheets/john_doe.md)
- [Ahamd Imran](https://github.com/FEUP-MEIC-DS-2024-25/ai4sd/wiki/factsheets/john_doe.md)
- [António Matos](https://github.com/FEUP-MEIC-DS-2024-25/ai4sd/wiki/factsheets/john_doe.md) (PO)
- [Anu Atolagbe](https://github.com/FEUP-MEIC-DS-2024-25/ai4sd/wiki/factsheets/john_doe.md)
- [Luís Tavares](https://github.com/FEUP-MEIC-DS-2024-25/ai4sd/wiki/factsheets/john_doe.md)
- [Pedro Paixão](https://github.com/FEUP-MEIC-DS-2024-25/ai4sd/wiki/factsheets/john_doe.md) (SM)

