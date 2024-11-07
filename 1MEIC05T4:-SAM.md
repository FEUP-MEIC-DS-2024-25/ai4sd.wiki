# SAM

Sam is your personal AI assistant for code generation that empowers yourself. The goal of SAM is to support developers in building better coding practices by providing structured, AI-generated guidance for implementing GitHub issues, helping users engage in the coding process while avoiding reliance on automated code completion. SAM promotes responsible AI use and skill development, making it an educational tool embedded directly within the VSCode environment.

## Vision

SAM is a VSCode extension that connects to the user’s GitHub account, retrieves user stories and issues, and presents them in a convenient sidebar. Users can select an issue to receive AI-generated, natural-language guidance that outlines structured steps for implementing the solution. **SAM’s primary focus** is on enhancing learning and promoting responsible AI use by guiding users through the development process without doing all the work for them, while also promoting good software engineering practices.

**Audience and Vision:** SAM is designed for students and developers looking to grow their skills responsibly by engaging with AI as a supportive assistant, not a shortcut. The tool provides actionable guidance that encourages the adoption of **good software engineering practices** while reinforcing core skills. SAM is positioned as an educational tool that prioritizes mastery over quick wins, helping users build a sustainable foundation of development knowledge.

**Key Benefits:** SAM fosters skill-building by guiding users in practical steps aligned with sound development practices. The AI is an **assistant, not an automator**, encouraging active learning and accountability. By integrating seamlessly with GitHub and VSCode, SAM fits naturally into developers’ existing workflows and provides an intuitive and educational AI experience.

Ultimately, SAM’s goal is to enhance coding skills through structured AI guidance, balancing productivity with learning, and supporting developers as they grow in their coding journey.

## Research

To refine SAM’s approach, we examined two well-established tools: **GitHub Copilot** and **ChatGPT**, both popular for their AI-assisted coding capabilities yet limited in fostering active learning and engagement. GitHub Copilot stands out for its in-line code completion, providing quick solutions to coding tasks. However, many users report that they end up accepting suggestions automatically, pressing "Tab" repeatedly without fully engaging in the problem-solving process. Because Copilot directly inserts code, it can act as a “spoiler,” revealing answers that limit its utility for those looking to genuinely learn.

**ChatGPT**, on the other hand, provides rich, detailed guidance in natural language, making it an effective assistant for learning. However, the experience is hindered by the need to switch between ChatGPT’s interface and the coding environment, often requiring users to copy and paste content across windows, which can be disruptive to the coding flow. 

**SAM** bridges these gaps by combining the strengths of both tools: it integrates seamlessly within the editor, eliminating workflow interruptions, and offers thoughtful, step-by-step guidance in response to selected issues. Rather than providing direct code completions, SAM’s structured assistance keeps users engaged in the coding process, empowering them to learn and build confidently while making responsible use of AI.

## Domain Analysis

Include high-level class diagram with key domain concepts. Complement this diagram with other high-level diagrams has appropriate (activity, sequence, etc.).

## Architecture and design

SAM is built with a client-server architecture, consisting of a **front-end VSCode extension** and a **back-end Go server**. The **front-end** uses **React with TypeScript**, providing an interactive interface within VSCode where users can view GitHub issues and access AI-generated guidance. This UI is responsive and integrated directly into the editor, ensuring smooth user interactions.

The **back-end** Go server manages API communications:
1. It interacts with the **GitHub API** to fetch user stories and issues, keeping the displayed information current.
2. It connects to the **Gemini API** for AI-generated, step-by-step guidance aligned with software engineering practices.

For portability, the back-end runs inside a **Docker container**, making it easy to deploy across different environments. This architecture supports a modular design where the front-end provides an intuitive experience and the back-end efficiently handles data processing, enabling SAM to deliver contextual AI guidance within the editor.

Describe the architecture and design of the tool. Use component/deployment diagrams. If needed, resort to package diagrams to organize them into more manageable parts. 

Be clear about what is the current architecture/design and what is the one you envision in the future, in case they are different. 
Identify main risks and justify the most important choices to show the soundness of the architecture and design that you have implemented or plan to implement.

## Technologies

**Technologies**

SAM uses several key technologies, with a mix of client-imposed and team-driven choices. The **client-restricted technology** is **Docker**, as the back-end service must be portable and easily integrable with other services via REST APIs. This ensures that SAM’s back-end can be reliably deployed and scaled across different environments. 

For the **front-end**, we chose **React with TypeScript** for its excellent developer experience and flexibility in creating a responsive, maintainable UI within VSCode. This combination allows for fast development and easy integration with VSCode's extension architecture. 

For the **back-end**, we selected **Go** due to its simplicity, high performance, and strong support for concurrency, making it an ideal choice for handling API requests. Additionally, **Go** integrates well with the **Gemini API** through the [Go Google Genai Package](https://pkg.go.dev/github.com/google/generative-ai-go/genai), allowing us to seamlessly provide AI-generated guidance.

In **Sprint 0**, we implemented a prototype that focused on setting up both a simple front-end to test that we can actually create interactive interfaces in VSCode and a simple Go back-end to test that we can in fact fetch the issue list from a GitHub repository and provide it to the Gemini agent, together with the code for context, and verify that it solves the problem in natural language. In the future we need to integrate all the services together and solve the problems that may arise from that.

##  Development guide
Explain what a new developer to the project should know in order to develop the system, including who to build, run and test it in a development environment. 

Document any APIs, formats and protocols needed for development (but don't forget that public APIs should also be accessible from the "How to use" above).

Describe coding conventions and other guidelines adopted by the team(s).

## Security concerns

At this stage, we have not identified any security vulnerabilities, as the project is still in its early development phase. Nevertheless, we remain vigilant and will document any such issues here should they come up in the future.

## Quality assurance
Describe which tools are used for quality assurance and link to relevant resources. Namely, provide access to reports for coverage and mutation analysis, static analysis, and other tools that may be used for QA.

## How to use

Explain how to use your tool from an user standpoint. This can include short videos, screenshots, or API documentation, depending on what makes sense for your particular software and target users. If needed, link to external resources or additional markdown files with further details (please add them to this wiki).

## How to contribute

We’re grateful for your interest in joining the development of SAM! This page has already provided you with an overview of the main aspects of our project. To get started, please connect with our Scrum Master, who will guide you through the process and help identify the areas where your skills can make the most impact, as there are several ways you can contribute. These may include enhancing existing options and expanding our capabilities to support additional programming languages.

## Contributions

Link to the factsheets of each team and of each team-member. For example:

 * [Team 4](factsheets/team1.md)
   * [Marco Vilas Boas](factsheets/john_doe.md) (PO)
   * [Miguel Garrido](factsheets/jane_doe.md)
   * [João Coutinho](factsheets/richard_doe.md)
   * [Duarte Gonçalves](factsheets/richard_doe.md) (SM)
   * [Inês Almeida](factsheets/jane_doe.md)