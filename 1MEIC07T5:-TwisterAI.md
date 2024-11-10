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

![TwisterAI UML class](https://github.com/user-attachments/assets/ab7dd6d0-a720-4469-aec7-7e73d2c6a8d2)

### Sequence Diagram

![TwisterAI Sequence diagram](https://github.com/user-attachments/assets/14e1f96a-7593-4098-8c2f-49e9565e1ba8)

## Architecture and design

*Describe the architecture and design of the tool. Use component/deployment diagrams. If needed, resort to package diagrams to organize them into more manageable parts.*

*Be clear about what is the current architecture/design and what is the one you envision in the future, in case they are different. 
Identify main risks and justify the most important choices to show the soundness of the architecture and design that you have implemented or plan to implement.*

## Technologies

Since the client didn't impose any restrictions, we explored existing mutation testing tools for Python and JavaScript, choosing the most well-known and widely used ones so we could have as much information and community support as possible.

To run the mutation tests in Python, we made use of MutPy and Mutmut, since they seemed like the most used tools for this language.

We used NodeJs as our environment in JavaScript and Stryker was the tool chosen to run mutation testing.

To ensure a good understanding of our product, we designed mockups using Figma, since this is a complete and easy to use tool that also allows us to make prototypes to navigate between different pages.

*Explain the prototype or base implementation that you have implemented in Sprint 0, and how that has informed the rest of the development.*

##  Development guide
*Explain what a new developer to the project should know in order to develop the system, including who to build, run and test it in a development environment.*

*Document any APIs, formats and protocols needed for development (but don't forget that public APIs should also be accessible from the "How to use" above).*

*Describe coding conventions and other guidelines adopted by the team(s).*

## Security concerns
Some people may be working on confidential code, so it's important to make sure the code submitted to our tool isn't accessible by anyone else.

## Quality assurance
*Describe which tools are used for quality assurance and link to relevant resources. Namely, provide access to reports for coverage and mutation analysis, static analysis, and other tools that may be used for QA.*

## How to use

*Explain how to use your tool from an user standpoint. This can include short videos, screenshots, or API documentation, depending on what makes sense for your particular software and target users. If needed, link to external resources or additional markdown files with further details (please add them to this wiki).*

## How to contribute

*Explain what a new developer should know in order to develop the tool, including how to build, run and test it in a development environment.*

*Defer technical details to the technical documentation below, which should include information and decisions on architectural, design and technical aspects of the tool.*

## Contributions
* [Team 5](https://github.com/orgs/FEUP-MEIC-DS-2024-25/teams/1meic07t5)
   * [Máximo Pereira](https://github.com/maxbper) (PO)
   * [Eduardo Oliveira](https://github.com/edu-2107)
   * [Ema Martins](https://github.com/ema-12-martins) (SM)
   * [Sofia Moura](https://github.com/sofiamoura)
