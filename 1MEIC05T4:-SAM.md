# SAM

Sam is your personal AI assistant for code generation that empowers yourself. The goal of SAM is to support developers in building better coding practices by providing structured, AI-generated guidance for implementing GitHub issues, helping users engage in the coding process while avoiding reliance on automated code completion. SAM promotes responsible AI use and skill development, making it an educational tool embedded directly within the VSCode environment.

## Vision

SAM is a VSCode extension that connects to the user’s GitHub account, retrieves user stories and issues, and presents them in a convenient sidebar. Users can select an issue to receive AI-generated, natural-language guidance that outlines structured steps for implementing the solution. **SAM’s primary focus** is on enhancing learning and promoting responsible AI use by guiding users through the development process without doing all the work for them, while also promoting good software engineering practices.

SAM's **main audience** are students and developers looking to grow their skills responsibly by engaging with AI as a supportive assistant, not a shortcut. The tool provides actionable guidance that encourages the adoption of **good software engineering practices** while reinforcing core skills. SAM is positioned as an educational tool that prioritizes mastery over quick wins, helping users build a sustainable foundation of development knowledge.

**The key advantages** of using SAM fosters skill-building by guiding users in practical steps aligned with sound development practices. The AI is an **assistant, not an automator**, encouraging active learning and accountability. By integrating seamlessly with GitHub and VSCode, SAM fits naturally into developers’ existing workflows and provides an intuitive and educational AI experience.

Ultimately, SAM’s goal is to enhance coding skills through structured AI guidance, balancing productivity with learning, and supporting developers as they grow in their coding journey.

## Research

To refine SAM’s approach, we examined two well-established tools: **GitHub Copilot** and **ChatGPT**, both popular for their AI-assisted coding capabilities yet limited in fostering active learning and engagement. 

**GitHub Copilot** stands out for its in-line code completion, providing quick solutions to coding tasks. However, many users report that they end up accepting suggestions automatically, pressing "Tab" repeatedly without fully engaging in the problem-solving process. Because Copilot directly inserts code, it can act as a “spoiler,” revealing answers that limit its utility for those looking to genuinely learn.

**ChatGPT**, on the other hand, provides rich, detailed guidance in natural language, making it an effective assistant for learning. However, the experience is hindered by the need to switch between ChatGPT’s interface and the coding environment, often requiring users to copy and paste content across windows, which can be disruptive to the coding flow. 

**SAM** bridges these gaps by combining the strengths of both tools: it integrates seamlessly within the editor, eliminating workflow interruptions, and offers thoughtful, step-by-step guidance in response to selected issues. Rather than providing direct code completions, SAM’s structured assistance keeps users engaged in the coding process, empowering them to learn and build confidently while making responsible use of AI.

## Domain Analysis

Include high-level class diagram with key domain concepts. Complement this diagram with other high-level diagrams has appropriate (activity, sequence, etc.).

![Class Diagram](https://github.com/user-attachments/assets/5f0cf839-e88e-4a6e-ad34-183730d4a3b1)

![Sequence Diagram](https://github.com/user-attachments/assets/2c0fdc33-b5e7-453f-a663-070090a5be8a)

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

To contribute to SAM, you’ll need to set up both the front-end (VSCode extension) and back-end (Go server) locally. You can follow these steps to get everything running in a development environment.

#### Prerequisites

1. **Install Node.js and npm** - Required to build and run the front-end.
2. **Install Go** - Required to build and run the back-end.
3. **Docker** - To containerize and test the back-end, if desired.

#### Front-end (VSCode Extension)

```bash
cd frontend
npm install
```

After this you need to open the entire project folder in **VSCode**. Inside VSCode, press **F5** (or go to **Run and Debug > Start Debugging**) to start the front-end as an extension in a new VSCode window. This will open a separate instance of VSCode where SAM’s extension will be active, allowing you to interact with it as a user would.

#### Back-end (Go Server)
```bash
cd backend
go mod tidy
go run cmd/server/main.go
```

#### Dockerizing the Back-end

In the `backend` directory, use Docker to build the back-end service:
```bash
docker build -t sam-backend .
```

To start the back-end server in a Docker container:
```bash
docker run -p 8080:8080 sam-backend
```

The API documentation for the back-end, coding conventions and general guidelines will be added soon.

## Security concerns

At this stage, we have not identified any security vulnerabilities, as the project is still in its early development phase. Nevertheless, we remain vigilant and will document any such issues here should they come up in the future.

## Quality assurance

In this prototyping phase we still do not have meaningful tests nor test metrics to show, but these will be added soon.

## How to use

So what is SAM and how to use this AI companion? SAM is designed to provide AI-assisted guidance directly within VSCode, helping you with issue tracking and development tasks in your GitHub projects.

#### Getting Started

1. **Install the Extension**:
   - First, ensure you have SAM installed in your VSCode. You can find the extension in the VSCode Marketplace by searching for "SAM" and clicking **Install**.

2. **Sign In with GitHub**:
   - After installing, sign in with your GitHub account. SAM requires access to your repositories to fetch and display issues.
   - Once you are signed in, SAM will automatically connect to your GitHub account and retrieve information from your open folder’s GitHub repository.

3. **Open a Git Repository**:
   - Make sure the project folder you have open in VSCode is a Git repository with a linked GitHub remote. This lets SAM access the issues associated with your project.

#### Using SAM

1. **Fetching Issues**:
   - SAM will connect to your GitHub remote and automatically fetch the list of issues associated with your repository.
   - The issues will appear in a sidebar in VSCode, allowing you to browse through them quickly.

2. **Selecting and Requesting Help on an Issue**:
   - Click on any issue in the sidebar to open it. You’ll see details of the issue and an option to **Ask for Help**.
   - When you request help, SAM will generate a guided response with suggested steps to tackle the issue.

3. **Interactive Chat for Additional Questions**:
   - If you need further clarification or have additional questions, a chat interface will open within VSCode.
   - SAM is designed to answer follow-up questions, provide more details, and help you understand the issue in depth while avoiding giving you the solution immediately, encouraging you to learn and implement solutions yourself.

## How to contribute

We’re grateful for your interest in joining the development of SAM! This page has already provided you with an overview of the main aspects of our project. To get started, please connect with our Scrum Master, who will guide you through the process and help identify the areas where your skills can make the most impact, as there are several ways you can contribute. These may include enhancing existing options and expanding our capabilities to support additional programming languages.

## Contributions

Link to the factsheets of each team and of each team-member. For example:

 * [Team 4](https://github.com/orgs/FEUP-MEIC-DS-2024-25/teams/1meic05t4)
   * [Marco Vilas Boas](https://github.com/marco-vb) (PO)
   * [Miguel Garrido](https://github.com/sirkotal)
   * [João Coutinho](https://github.com/joaoprcoutinho)
   * [Duarte Gonçalves](https://github.com/duartegonc) (SM)
   * [Inês Almeida](https://github.com/inesalm)