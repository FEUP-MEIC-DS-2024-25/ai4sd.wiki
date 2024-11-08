Our product leverages AI to provide intelligent refactoring suggestions. By integrating the LiveRef plugin, it enhances the process with a pre-visualization of the proposed code changes, along with detailed comparisons to the existing code, including metrics like time and space complexity.

<div align="center">
	<img src="https://github.com/user-attachments/assets/f5b470ee-8018-4d7f-b070-8e1826ead1b7">
</div>

## Vision

Ever felt like your code could use a tune-up but aren’t sure where to start? **reFactorX** is here to lend a guiding hand, running right within VS Code to sniff out code smells and suggest smarter refactorings. No more endless guessing or trial and error—just clear, informed decisions that make your code better.

**reFactorX** doesn’t just show you what could change; it walks you through the *why*. With every suggestion, you’ll see the impact on key metrics like time and space complexity, so you can know not just *how* the code improves, but also *why it matters*.

### Our goals are clear and impactful:
- **Elevate code quality** to meet today’s best practices and standards.
- **Reduce the need for future refactoring** by getting it right the first time.

It’s like having a refactoring mentor built right into your editor.

## Research

### LiveRef (IntelliJ Plugin)
- Uses metaheuristics to analyze code and highlight potential areas for refactoring.
- Provides color-coded indicators within the code to mark areas needing improvement.
- Offers refactoring suggestions but does not include previews or code complexity metrics.

### Sourcery (IntelliJ & VS Code)
- AI-powered tool that continuously reviews code and suggests refactorings in real-time.
- Focuses on enhancing readability, reducing duplication, and simplifying complex logic.
- Provides side-by-side previews and explanations for suggested changes, but emphasizes readability over performance metrics.

### Metabob (VS Code)
- Uses **AI with Graph Neural Networks (GNNs)** to detect complex logical issues and vulnerabilities in code.
- Supports **Python, JavaScript, TypeScript, C, C++, and Java**.
- Provides **explanations** and **actionable recommendations** for detected issues.

### Code Inspector (IntelliJ & VS Code)
- Analyzes code for maintainability and code smells using metaheuristic algorithms.
- Highlights issues like duplication and cyclomatic complexity, offering improvement options to reduce code bloat.
- Focused on maintainability, with limited preview capabilities but a strong emphasis on reducing complexity.

## Domain Analysis

Include high-level class diagram with key domain concepts. Complement this diagram with other high-level diagrams has appropriate (activity, sequence, etc.).

![image](https://github.com/user-attachments/assets/727b7653-b1a0-4593-ad4e-76a7cfa79f0c)


![image](https://github.com/user-attachments/assets/8c78a693-1757-4eae-8e45-fca06a86a2af)


## Architecture and design

![image](https://github.com/user-attachments/assets/aff4ebbe-bb7d-44e3-a453-6dedbb483e63)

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

Link to the factsheets of each team and of each team-member. For example:

 * [Team 4](https://github.com/FEUP-MEIC-DS-2024-25/T08_G04)
   * [João Coelho](https://github.com/Jcoelho13) (PO)
   * [Vasco Oliveira](https://github.com/up202108881) (SM)
   * [João Mota](https://github.com/Joao-Mota)
   * [Pedro Oliveira](https://github.com/PedroOliveira021)
   * [Ricardo Vieira](https://github.com/sxneca44)
   * [David Castro]()