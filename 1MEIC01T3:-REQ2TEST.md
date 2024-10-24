The goal of the product is to generate Acceptance tests from the project requirements.

## Vision

Enjoying the power of AI, Req2Test envisions a world where converting software requirements to acceptance tests is efficient and accessible for all development teams.
Our product aims to simplify the acceptance test generation, making it intuitive and helpful for technical or non-technical users to meet the non-functional and functional requirements of the clients. 

## Research

Survey of similar projects and analysis of their pros and cons when compared to the product to be developed. 

## Domain Analysis

![req2test_class_diagram](https://github.com/user-attachments/assets/83823ea2-67b0-460e-9420-86f25841f938)

## Activity Diagram

![Activity Diagram](https://github.com/user-attachments/assets/faef14f0-1e3e-4d5c-89e0-3f068a4edb9a)

## Sequence Diagram

![req2test_sequence_diagram](https://github.com/user-attachments/assets/55a55061-7802-407c-8933-5415066aeda7)

## Architecture and design

![req2test_architecture](https://github.com/user-attachments/assets/be3b51b2-18d8-4a5f-968a-e98087415782)

## Technologies

The main technologies used in this project are [Next.js](https://nextjs.org/) for the frontend and [Python](https://www.python.org/) for interacting with the Gemini API. Next.js was chosen primarily because the development team had prior experience with it, making implementation more efficient. Additionally, it provided a seamless way to connect with the Python backend. Python was used to interact with the Gemini API as it offered the most straightforward integration for our needs. Initially, we planned to use Google Cloud, but due to constraints, we opted for the Gemini API for our prototype.

##  Development guide

We started using Docker for portability and consistency because it will help us build, share, and run containerized applications. [Docker Official Website](https://www.docker.com/).

### Step 1: Generate a Gemini API Key 

Go to the following website to generate a Gemini API key: 
[Gemini API Key Generator](https://aistudio.google.com/app/apikey?hl=pt-br)

This API key is required to access and use the Gemini AI.

### Step 2: Update the .env file 

- Rename .env-example to .env 
- Inside the .env file, replace the MACRO GOOGLE_API_KEY with the API key generated in the previous step. 

#### Step 3: Create Docker Containers

Now that the API key is set up, you're ready to work with Docker and create the necessary containers: one for frontend and another one API.

```bash 
docker-compose up --build
```
In the first terminal run the following commands: 
```bash
docker run -it -p 8000:8000 --name api-container t01_g3-api
make api
```
In the second terminal run the following commands: 
```bash 
docker -run -it -p 3000:3000 --name frontend-container t01_g3-frontend
make build
```

As soon as the containers are running, you can access the Req2Test by visiting the following URL in your browser: 
[Req2Test](http://localhost:3000)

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

 * [Team 3](factsheets/team3.md)
   * [Rita Carneiro](factsheets/rita_carneiro.md) (PO)
   * [José Isidro](factsheets/jose_isidro.md) (SM)
   * [Luis Relvas](factsheets/luis_relvas.md)
   * [Rodrigo Rodrigues](factsheets/rodrigo_rodrigues.md)
   * [Tomás Pires](factsheets/tomas_pires.md)
