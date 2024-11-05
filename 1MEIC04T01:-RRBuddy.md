**RRBuddy** streamlines the requirements classification process and integrates with Gemini and Chat GPT. It automates report generation using a design template and supports requirements prioritization to aid in the decision-making process. 

## Vision

RRBuddy aims to revolutionize the requirements classification by offering an intelligent, automated solution that seamlessly integrates with Gemini and Chat GPT. The often time-consuming task of analyzing, categorizing, and reporting on requirements will be streamlined through intelligent automation.

Our platform will act as a focal point for product managers, developers, and stakeholders, providing them with a report of the requirements organized as Functional and Non-Functional, and between the Non-Functional the requirements will be classified as Performance, Scalability, Portability, Compatibility, Reliability, Maintainability, Availability, Security, Usability. 

This automation will guarantee consistency throughout the project lifespan, lessen manual labor, and improve transparency. The prioritization feature supports better decision-making, ensuring that teams can focus on the most impactful tasks, improving project delivery timelines, and aligning with strategic goals. 

Ultimately, RRBuddy will become an indispensable tool for teams looking to optimize their processes, with the potential for integration into a broader ecosystem of development tools. RRBuddy will develop over time with ongoing learning and feedback, offering ever more accurate and context-aware suggestions to promote success in the contemporary digital environment.


## Research

We discovered the following when investigating and investigating AI tools that might be relevant to our work:
### Chat GPT
#### What it is
Based on prompts, ChatGPT, an AI language model created by OpenAI, can comprehend and produce text that appears human. It can be used to write material, answer queries, and help with brainstorming and knowledge summarization, among other things.

#### Pros
* **Automation of Repetitive Tasks**: Requirements engineers can save time by automating the requirements classification process with ChatGPT. It facilitates the rapid classification of needs into functional, non-functional, technical, and business requirements.
* **Consistency**: ChatGPT can offer reliable classifications based on training data or pre-established criteria, which lowers human error and variability in requirement classification.
* **Flexible and Adaptive**: It can be adjusted or modified to meet the needs of a particular project or domain and gradually increase accuracy.

#### Cons
* **Accuracy Limitations**: ChatGPT might not always classify data with high accuracy, particularly if the requirements are very technical or domain-specific. Complex or unclear requirements could be difficult for it to handle.
* **Lack of Context**: It might overlook contextual details that a human analyst might notice. For instance, it could be difficult to comprehend connections between requirements or implicit needs.


### BERT
#### What it is
BERT is a bidirectional transformer that examines words by considering both left-to-right and right-to-left sentence contexts. It is trained using a technique called masked language modeling (MLM) by randomly masking words in a sentence and having the program predict the missing words based on the context.

#### Pros
* **Domain Adaptability**: The accuracy of BERT's comprehension of terms, phrases, and sentence patterns found in requirement documents can be increased by fine-tuning it on domain-specific corpora.
* **Better Classification Accuracy**: Because of its deep representation of language semantics, BERT frequently outperforms other conventional machine learning or rule-based techniques in requirement categorization.

#### Cons
* **Computationally Intensive**: BERT is computationally intensive and huge, particularly when employing versions such as BERT-huge. Large hardware resources (such as GPUs or TPUs) may be needed for training or even optimizing BERT on requirement classification, which could be prohibitive for smaller applications.

* **Latency in Real-Time Applications**: BERT's processing time may cause delays if requirement classification must be done instantly because it can be slower than lighter models.


## Domain Analysis

Include high-level class diagram with key domain concepts. Complement this diagram with other high-level diagrams has appropriate (activity, sequence, etc.).

## Architecture and design

<p align="center" id="architecture-uml">
    <img src="https://github.com/user-attachments/assets/6b951feb-04a0-4015-8dfe-75aefafa4c31">
    <p align="center">Figure 1: Architecture UML</p>
</p>

The architecture consists of four primary components, each fulfilling a specific role within the application:
- **Frontend**: The frontend is the user interface, developed with React, and integrated with the AI4SD main platform. Through this interface, users can interact with RRBuddy, sending requests and customizing them to achieve the desired outcomes. The frontend offers an intuitive and responsive design, ensuring a smooth and efficient user experience.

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

Explain how to use your tool from an user standpoint. This can include short videos, screenshots, or API documentation, depending on what makes sense for your particular software and target users. If needed, link to external resources or additional markdown files with further details (please add them to this wiki).

## How to contribute

Explain what a new developer should know in order to develop the tool, including how to build, run and test it in a development environment. 

Defer technical details to the technical documentation below, which should include information and decisions on architectural, design and technical aspects of the tool.

## Contributions

Link to the factsheets of each team and of each team-member.

 * [Team 1](factsheets/team1.md)
   * [Carolina Gonçalves](factsheets/john_doe.md)
   * [João Costa](factsheets/jane_doe.md) (PO)
   * [Marco Costa](factsheets/richard_doe.md) 
   * [Rafael Teixeira](factsheets/richard_doe.md) (SM)
 
