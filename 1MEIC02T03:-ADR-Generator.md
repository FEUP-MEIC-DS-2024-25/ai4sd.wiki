ADR Generator aims to assist software development teams in generating ADRs (Architectural Decision Records) for repositories with already identified architectural patterns.

More details about the product should be found here below, including the product vision, market research and domain analysis.

## Vision

The ADR Generator extension for Visual Studio Code transforms how teams approach architectural documentation. Leveraging a Large Language Model (LLM), it streamlines the process of creating Architectural Decision Records (ADRs) for repositories with pre-recognized architectural patterns. This eliminates much of the manual effort traditionally required and ensures accurate, consistent documentation directly within the developer's workflow.

Our goal is to help software teams effortlessly document architectural decisions with accuracy and relevance. The ADR Generator automatically produces ADRs that reflect the context and reasoning behind design choices, promoting greater clarity, collaboration, and traceability across intricate projects. With context-aware insights from the LLM, architectural decisions are captured in a manner that highlights project-specific nuances, producing detailed, impactful records.

This extension is crafted to integrate seamlessly with the VSCode interface, providing teams with tools to review, adjust, and personalize ADRs through flexible templates and contextual suggestions. As projects grow and adapt, the ADR Generator ensures that crucial architectural knowledge stays relevant, actionable, and in sync with project objectives, supporting informed decision-making and preserving architectural coherence.

By incorporating LLM-driven functionality into the development environment, the ADR Generator strengthens software resilience, fosters shared architectural understanding, and drives innovation with efficient, intelligent documentation processes.

## Research

Survey of similar projects and analysis of their pros and cons when compared to the product to be developed. 


## Domain Analysis

![class_diagram](https://github.com/user-attachments/assets/f972d496-2ca9-4481-bd32-e50806ceb3cb)


## Architecture and design

![diagram-architecture-design](https://github.com/user-attachments/assets/c77c895e-541a-4d2a-8356-41238b1a17d0)


## Technologies

We chose Python as the main language for the backend, mostly due to its simplicity, flexibility and compatibility with most APIs. Gemini was chosen as our LLM to provide ADR Generator's AI capabilities. We will use the Visual Studio Code (VSCode) extension to serve as UI, allowing developers to access and adjust ADR records without leaving VSCode.

In Sprint 0, we developed a basic prototype of the extension for VSCode, capable of sending prompts to LLM (Gemini) through a Python integration.  This initial implementation was essential to validate the integration with Gemini, confirming that the LLM API meets the needs for generating ADRs.

## Development Guide

### Building, Running, and Testing the System

#### Prerequisites
- **Python 3.8+**: Ensure Python is installed for running the backend script.
- **Gemini API Access**: You’ll need access credentials for the Gemini API, which should be stored securely.
- **VSCode**: Required to test the extension integration.
- **Git**: For version control and repository management.

#### Setup
1. **Clone the Repository**: Clone the project from GitHub and navigate to the project directory.
2. **Environment Setup**:
   - Set up a virtual environment:
     ```bash
     python3 -m venv env
     source env/bin/activate  # For Windows, use 'env\Scripts\activate'
     ```
   - Install dependencies:
     ```bash
     pip install -r requirements.txt
     ```
3. **Configure API Key**: Store the Gemini API key in a secure location, such as an environment variable:
   ```bash
   export GEMINI_API_KEY="your_api_key_here"  
   ```
### Running the Script

1. **Activate the virtual environment:**

   ```bash
   source env/bin/activate
   ```
2. **Run the script**
   ```bash
   python script.py
   ```
3. **When prompted, provide the GitHub URL and architectural patterns to generate an ADR.**

### APIs, Formats, and Protocols

### Gemini API

- **Endpoint**: The Gemini API endpoint processes text-based requests to generate content. It is accessed using the `google.generativeai` package.
  
- **Configuration**: The `generation_config` dictionary in the script customizes model behavior, including:
  - `temperature`: Controls the randomness of the output (0.0 to 1.0).
  - `top_p`: Controls the nucleus sampling (0.0 to 1.0).
  - `top_k`: Limits the number of highest probability tokens considered for each step.
  - `max_output_tokens`: Specifies the maximum number of tokens to generate in the output.
  - `response_mime_type`: Specifies the desired output format, set to `text/plain` in the script.

- **Safety Settings**: The `safety_settings` list defines thresholds for different harmful content categories to ensure safe output from the API. Categories include:
  - `HARM_CATEGORY_HARASSMENT`
  - `HARM_CATEGORY_HATE_SPEECH`
  - `HARM_CATEGORY_SEXUALLY_EXPLICIT`
  - `HARM_CATEGORY_DANGEROUS_CONTENT`
  
  These safety settings help prevent the generation of harmful content.

- **Model**: The script uses the `gemini-1.5-pro` model from the Gemini API, which is configured with the `generation_config` and `safety_settings`.

- **Request Format**: The prompt, including the GitHub URL and architectural patterns, is dynamically generated and sent to the API. The template instructs the model to generate an ADR in markdown format.

- **Response Format**: The API responds with the generated ADR in markdown format, which is then saved to a file named `ADR.md` in the project directory.

---

### Coding Conventions and Guidelines

### Code Structure

- **Modularity**: The script is divided into distinct sections:
  - **Configuration**: The setup of the `generation_config`, `safety_settings`, and API model.
  - **Input Handling**: Code that prompts the user for input (GitHub URL and architectural patterns).
  - **API Request**: The creation of the prompt and sending it to the Gemini API.
  - **File Handling**: Saving the ADR to a file (`ADR.md`).
  
- **Error Handling**: The script uses a `try-except` block around the API call to catch and log errors. This ensures the script doesn't crash unexpectedly and can provide useful error messages to the user.
  
- **Documentation**: Each function or section of the code should have docstrings to describe its purpose and behavior. For example, if functions were to be added in the future, each would have a docstring following PEP 257 guidelines.

### Naming Conventions

- **Variables and Functions**: Use **snake_case** for variables and functions. Example: `generation_config`, `safety_settings`.
- **Classes**: Currently, no classes are defined, but if added, use **PascalCase** for class names.
- **Constants**: No constants are defined in this script, but if added, use **UPPERCASE**.

### Code Review and Version Control

- **Version Control**: Use Git for version control. Ensure that changes are committed regularly and that branches are used for new features or bug fixes.
- **Code Reviews**: Code should be reviewed before merging into the main branch to ensure quality and consistency.

### Commit Message Guidelines

- **Clear and Descriptive**: Commit messages should be descriptive of the changes made. Example commit messages:
  - `feat: Add ADR generation functionality`
  - `fix: Handle API response errors more gracefully`
  
- **Imperative Mood**: Commit messages should use the imperative mood, e.g., "Add", "Fix", "Update".

### Security Considerations

- **API Credentials**: The API key is configured directly in the script via `genai.configure(api_key="YOUR_API_KEY")`. It's recommended to store API keys securely, such as in environment variables, to avoid exposing sensitive data in version control.
  
- **Rate Limiting**: The script does not currently handle rate limiting, but this could be added to prevent exceeding the API’s rate limit, especially for bulk operations.
  
- **Input Validation**: The script requests user input for the GitHub URL and architectural patterns. It's essential to validate these inputs to ensure they are properly formatted and prevent malicious input or errors from the API.


## Security concerns
Identify potential security vulnerabilities classes and explain what the team has done to mitigate them.

## Quality assurance
Describe which tools are used for quality assurance and link to relevant resources. Namely, provide access to reports for coverage and mutation analysis, static analysis, and other tools that may be used for QA.

## How to use

We start with the extension on the left-hand side as in the image
![extension-closed](https://github.com/user-attachments/assets/e67c1b1d-51a2-4816-8ded-a436d053bccf)

When we click on it, the extension opens and looks like this 
![extension-opened](https://github.com/user-attachments/assets/01c52f7a-44c8-4276-989b-9810db3f3352)

Enter the url and the architectural patterns as in the following image. The result is what ADR shows on the right.
![extension-result](https://github.com/user-attachments/assets/938f2aaf-0631-4e93-8526-b1b803ebd823)

## How to contribute

Explain what a new developer should know in order to develop the tool, including how to build, run and test it in a development environment. 

Defer technical details to the technical documentation below, which should include information and decisions on architectural, design and technical aspects of the tool.

## Contributions

Link to the factsheets of each team and of each team-member.

 * [Team 3]()
   * [José Caríbe](https://github.com/ZLCaribe) (PO)
   * [Francisco Sousa](https://github.com/Xicofrancio) (SM)
   * [Ana Carolina Brandão](https://github.com/CarolBrandak)
   * [Elton Tamele](https://github.com/tamelee)
   * [Antonio Augusto](https://github.com/AAugustoBS)
