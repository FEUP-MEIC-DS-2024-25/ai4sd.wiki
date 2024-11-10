The goal of our product is to produce and improve mutation tests based on a set of tests provided by the user. These tests are selected based on information given by the user.

## Vision

Our vision is to create an AI chatbot that transforms the mutation testing. The chatbot will suggest improvements and cover weaknesses in the set that was provided and enhance the robustness and reliability of software.

Our product will receive two prompts provided by the user. The first one being the context of the already developed code and what needs improvement in its tests and the second, the existing unit tests set. The chatbot then analyzes these inputs, identifies potential limitations and suggests refinements. It also generates more test cases that address uncovered scenarios, ensuring total coverage.

As an AI assistant, the goal is to generate an extensive set of mutation tests and then select the most pertinent ones according to the user's input.



## Research

There are several existing tools used for mutation testing, some of the most notable are:

**PIT:** PIT is one of the most widely used mutation testing tools for Java.

- **Pros:** Uses selective mutation to reduce the time to run tests, has good integration with popular Java build tools, and has a strong community support.

- **Cons:** It's limited to Java, and configuring PIT for large or complex projects can take time.

**Stryker:** Stryker is a popular cross-platform mutation testing framework that supports JavaScript, TypeScript, C# and Scala.

- **Pros:** Multi-language support, ease of use, fast performance, and integration with some popular frameworks.

- **Cons:** Configuration can be complex, especially when using multiple languages.

**Mutmut:** Mutmut is a mutation testing tool for Python that focuses on being simple and fast.

- **Pros:** Good Pytest integration, terminal-based reporting.

- **Cons:** Limited features compared to other tools, and smaller user base.

## Domain Analysis

### Class Diagram

![TwisterAI UML class](https://github.com/user-attachments/assets/91552947-da7f-479b-b227-9c5502ddddef)

### Sequence Diagram

![TwisterAI Sequence diagram](https://github.com/user-attachments/assets/bdc82853-c83e-4bd6-8265-7f634eaa95f9)

## Architecture and design

![TwisterAI Component Diagram](https://github.com/user-attachments/assets/9188d283-a39d-452f-aa11-d3f72c491898)

This tool is built around three components: **WebApp**, which is the front-end, **Mutation testing tool**, which (for now) is one of Mutmut (for Python) and Stryker (for JavaScript), and **Gemini** which is an AI that will be used to choose the most pertinent mutation tests.

### Risks and choices

- **Risks**: Using external tools like Gemini poses a risk, since we are relying on the reliability and up-time of other services.

- **Key Choices**: We chose Python and JavaScript as the first languages to implement, since they are widely used and it felt easy enough to make a prototype from them and prove our concept.

## Technologies

Since the client didn't impose any restrictions, we explored existing mutation testing tools for Python and JavaScript, choosing the most well-known and widely used ones so we could have as much information and community support as possible.

To run the mutation tests in Python, we made use of MutPy and Mutmut, since they seemed like the most used tools for this language.

We used NodeJs as our environment in JavaScript and Stryker was the tool chosen to run mutation testing.

To ensure a good understanding of our product, we designed mockups using Figma, since this is a complete and easy to use tool that also allows us to make prototypes to navigate between different pages.

### Prototype from Sprint 0

Sprint 0 served as a proof-of-concept phase, and we were able to generate mutation tests for Python and JavaScript. We did mockups for the frontend, allowing us to think about the user interaction with the product and how everything will fit together.

The following image is one of our mockups:<br>
![image](https://github.com/user-attachments/assets/6cc136c5-e3c8-4ab8-bb7d-fd7a29a2a8be)

##  Development guide
*Explain what a new developer to the project should know in order to develop the system, including who to build, run and test it in a development environment.*

*Document any APIs, formats and protocols needed for development (but don't forget that public APIs should also be accessible from the "How to use" above).*

*Describe coding conventions and other guidelines adopted by the team(s).*

## Security concerns
Some people may be working on confidential code, so it's important to make sure the code submitted to our tool isn't accessible by anyone else.

## Quality assurance
*Describe which tools are used for quality assurance and link to relevant resources. Namely, provide access to reports for coverage and mutation analysis, static analysis, and other tools that may be used for QA.*

## How to use

Since we don't have an implementation for the frontend yet, you can't use our product yet.

## How to contribute

*Explain what a new developer should know in order to develop the tool, including how to build, run and test it in a development environment.*

*Defer technical details to the technical documentation below, which should include information and decisions on architectural, design and technical aspects of the tool.*

## Contributions
* [Team 5](https://github.com/orgs/FEUP-MEIC-DS-2024-25/teams/1meic07t5)
   * [Máximo Pereira](https://github.com/maxbper) (PO)
   * [Eduardo Oliveira](https://github.com/edu-2107)
   * [Ema Martins](https://github.com/ema-12-martins) (SM)
   * [Sofia Moura](https://github.com/sofiamoura)
