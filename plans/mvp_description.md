# MVP for Web-App Based Research Coach Agent System

## Objective

Develop a Minimum Viable Product (MVP) for a web-based research coach agent system that provides goal-oriented guidance and progress assessment for research projects, with a purpose of providing substantive research experience for students looking to connect with a specific research group. The system will integrate with GitHub for authentication and file access, and utilize a custom tool framework for targeted interactions.

## Roles and needs

### Technical system manager

The technical system manager needs to be able to:

- Configure and manage GitHub integration (e.g., OAuth app / GitHub App configuration, scopes/permissions, redirect URLs, secrets/keys).
- Manage app-side configuration for GitHub connections (e.g., which orgs/repos/projects are linked inside the app), and surface/track when GitHub-side authorization or permissions are missing.
- Set and enforce global usage limits (e.g., session length, session frequency, model/tool availability), and monitor usage for cost management.
- Manage operational safety controls (rate limiting, abuse prevention) and basic operational logging/auditing of repo/file access for troubleshooting and oversight.
- Manage prompt/tool lifecycle concerns (versioning, rollout of updates, and a way to revert changes if an update causes issues).

### Project administrator

The project administrator needs to be able to:

- Define and easily edit system prompts defining agent behavior.
- View summary of activity across the organization (e.g., number of registered PIs, active students, etc.).
- Approve PI registration requests.
- Install/authorize the app’s GitHub integration for the relevant org or repos (GitHub-side authorization).
- Grant the minimum necessary access to specific repos used by the PI and student, and revoke access when projects end or users leave (GitHub-side permissions management).
- Maintain template/shared repos (if used) so PIs can create project repos consistently and the agent can reliably retrieve background/policy content.

### Participating PI

Each participating PI needs to be able to:

- Request to register with the app as a PI using GitHub credentials.
- Create a GitHub repo from a template (e.g., using cookiecutter), and add necessary content (document library relevant to research group, descriptions of research projects, group interaction policies, etc.).
- Approve student registration requests.
- Know about and review recent student activity.
- See detailed summaries of agent-generated session summaries.

### Participating student

Each participating student needs to be able to:

- Request to register with the app as a student using GitHub credentials.
- Choose which PI to work with and which project to work on.
- Use a GitHub repo for the project work that is accessible to the agent.
- Interact with the agent in the web app interface. \[more details]
- Complete repo onboarding successfully (connect GitHub, link/select the correct project repo, and get clear feedback if permissions are missing/misconfigured).
- Understand expectations and consent: that sessions are summarized and stored, that the agent is an adviser (not a coding assistant), and that session length/frequency may be limited.

### Research Coach agent

The Research Coach agent needs to be able to:

- Begin each student session with appropriate summarized context from previous interactions.
- Access information as needed from PI repo to be able to know what problem the student is working on.
- Access files as needed from the student repo to be able to know what the student has written.
- Interact with the student as a research adviser, not as an assistant.
- Assess a student's progress both in understanding and implementation.
- Limit session length and frequency, to encourage student to work independently.
- Be guided by (and optionally reference) the PI-provided policies/background content while interacting with the student.
- Respect access boundaries (only retrieve from approved repos/paths) and request targeted files rather than attempting broad repo processing.

## Some key features

### User Authentication

- Implement GitHub OAuth for user authentication.
- Support distinct roles and access levels (e.g., project administrator, technical system manager, PI, student).

### Session Management

- Maintain a database record of user sessions.
- Generate automated, continuously updating session summaries, and store in database.
- Enforce session length/frequency limits and track usage at an organization level.

### File Access

- Integrate with GitHub repositories for access to PI/background content and student project work.
- Support GitHub-side authorization (org/repo install) and app-side linkage of specific repos to a student+project.
- Develop a targeted file retrieval tool that requests specific files/paths rather than attempting broad repo processing.

### Agent Functionality

- Provide leading questions, progress assessment, and goal-oriented guidance.
- Avoid code generation; focus on ensuring understanding and providing guidance.
- Reference (when helpful) PI-provided policies/background to shape its coaching behavior.

### Tool Framework

- Utilize a custom tool framework for specific operations.
- Implement tools for document retrieval and file access (and keep tool availability configurable by role).
- Provide a simple way to edit/version system prompts used by the agent(s).

### Technical Infrastructure

- Store operational logs sufficient to troubleshoot auth/repo access issues and understand high-level usage (without broad compliance requirements).

### Cost Management

- Manage costs through organization-level budgets and usage limits.
- Maintain a testing environment with dedicated API tokens.