<p align="center">
  <img src="public/favicon.svg" width="120" alt="Course Radar">
</p>

# CourseRadar

### Plan your SJSU degree in one place

**CourseRadar** is a full-stack academic planning application for San José State University students. It combines degree-progress tracking, multi-semester planning, course and prerequisite exploration, section scheduling, and AI-assisted academic planning in one workspace.

**Live application:** https://cmpe131.vercel.app

> **Team Project / Portfolio Mirror**
>
> CourseRadar was developed collaboratively for **CMPE 131 – Software Engineering** at San José State University.
>
> This repository is a portfolio mirror maintained on my GitHub profile. The original Git history and authorship have been preserved so each team member's contributions remain accurately attributed.
>
> **Original repository:** https://github.com/mthinhngn/cmpe131

## My Contributions

My work focused on **interactive planning workflows, application state, information-heavy UI, and final system integration**:

- **Implemented and refined Current Major and What-If Major workflows**, allowing students to preview another degree path without overwriting their saved academic plan. This required coordinating temporary and persistent program state across Account, Overview, Roadmap, course actions, and the assistant interface.

- **Expanded the Overview dashboard and its underlying planning logic**, including correcting degree-progress calculations and adding a current-semester schedule summary with supporting data utilities and automated tests.

- **Improved course exploration as an interactive planning tool** by adding completion-status filtering and more direct navigation between prerequisites and related course details.

- **Performed a cross-application interface and interaction consistency pass** across Course Search, Roadmap, Planner, Account, Overview, feedback, and shared application surfaces, including responsive behavior and reusable styling.

- **Integrated final runtime and major-only planning changes across the application stack**, resolving inconsistencies between the React frontend, NestJS API, AI service, program-requirement logic, and data-import/runtime configuration as the product moved from earlier multi-program experiments to its final major-focused scope.

I also contributed to final project requirements and testing work, including high-level requirements, functional requirements, and manual test-case documentation.

## What CourseRadar Does

CourseRadar helps students:

- Track degree progress and completed coursework
- Explore supported SJSU majors and preview alternative degree paths
- Search courses and inspect prerequisites and requirement information
- Plan courses across future academic terms
- Browse recorded course sections and build a weekly schedule
- Visualize prerequisite relationships and degree requirements
- Import unofficial transcript information
- Save academic-planning workspaces across sessions
- Ask an AI assistant questions about courses and requirements
- Perform supported planning actions through the assistant

## Core Features

| Feature | Description |
| --- | --- |
| **Overview** | Degree progress and current academic-plan information at a glance |
| **What-If Major** | Preview another supported major without replacing the student's saved major |
| **Course Explorer** | Search courses and inspect recorded details, prerequisites, and planning status |
| **Schedule** | Browse recorded sections and build a weekly course calendar |
| **Planner** | Organize courses across academic terms |
| **Roadmap** | Explore prerequisite relationships and degree-requirement choices |
| **AI Assistant** | Ask academic-planning questions and perform supported course-plan actions |
| **Saved Workspace** | Preserve authenticated planning data across sessions |

> CourseRadar is a planning aid rather than an official degree audit. Course requirements, availability, and enrollment information should be verified against official SJSU sources.

## Tech Stack

- **Frontend:** React 19, TypeScript, Vite, React Router, React Flow, React Markdown
- **Backend:** NestJS, Prisma, Express, Google Sign-In
- **Database:** PostgreSQL 17, pgvector
- **AI Assistant:** Python, FastAPI, Uvicorn, LangGraph, LangChain, LlamaIndex
- **AI Services:** OpenAI, Groq, Tavily, Langfuse
- **Development / Infrastructure:** Git, GitHub, Docker Compose, Vercel

## Project Structure

- `src/` — React frontend and planning interfaces
- `api/` — NestJS API and Prisma schemas
- `agent_service/` — Python AI assistant
- `scripts/` — SJSU data import and supporting scripts
- `public/` — Static assets and landing-page animation
- `docker-compose.yml` — Local database and service configuration

## Running Locally

Use Node.js 24+, Python 3.11+, and Docker Compose.

### 1. Clone the canonical team repository

`git clone https://github.com/mthinhngn/cmpe131.git`

`cd cmpe131`

### 2. Install dependencies

`npm ci`

`npm --prefix api ci`

Create a Python virtual environment and install the Python dependencies using the requirement files in `agent_service/` and `scripts/`.

### 3. Configure the environment

Copy:

- `.env.example` to `.env`
- `api/.env.example` to `api/.env`

Then provide the appropriate environment values for the services you want to run.

### 4. Start the databases

`docker compose up -d --wait postgres users-postgres`

### 5. Prepare the API and included SJSU data

From the `api` directory:

`npm run clients:generate`

`npx prisma migrate deploy`

`npm run users:migrate`

`npm run prisma:seed`

Then return to the repository root and run the requirements import script.

### 6. Start CourseRadar

`npm run dev:all`

Open:

`http://localhost:5175`

The included seed data is sufficient to run and test CourseRadar. Some AI functionality requires the appropriate API configuration.

## Technical Documentation

The repository also includes the team's technical documentation:

- [PRODUCT.md](PRODUCT.md) — current product behavior and boundaries
- [DESIGN.md](DESIGN.md) — interface and visual-design guidance
- [IMPLEMENTATION.md](IMPLEMENTATION.md) — implementation and maintenance notes

## Attribution

CourseRadar was created collaboratively by **Huey Nguyen, Thinh Nguyen, Tony Nguyen, and Mykaela Pecson**.

This mirror exists to make my contributions accessible from my GitHub portfolio while preserving the project's original commit authorship and development history.

For the canonical team repository, see **[mthinhngn/cmpe131](https://github.com/mthinhngn/cmpe131)**.
