# 10x-cards

[![Project Status](https://img.shields.io/badge/status-in%20development-blue)]

## Table of Contents
1. [Project Description](#project-description)
2. [Tech Stack](#tech-stack)
3. [Getting Started](#getting-started)
4. [Available Scripts](#available-scripts)
5. [Project Scope](#project-scope)
6. [Project Status](#project-status)
7. [License](#license)

## Project Description
10x-cards is a web application designed for rapid creation and management of educational flashcards. It allows users to generate AI-powered flashcard candidates from pasted text (1,000–10,000 characters) or create cards manually via a form, maintaining consistent validation and seamless integration with a spaced repetition algorithm.

## Tech Stack
- **Frontend:** Astro 5, React 19, TypeScript 5, Tailwind CSS 4, Shadcn/ui
- **Backend:** Supabase (PostgreSQL, Auth)
- **AI Integration:** OpenRouter.ai service for AI model orchestration
- **CI/CD & Hosting:** GitHub Actions, DigitalOcean (Docker)
- **Node.js Version:** 22.14.0 (via .nvmrc)

## Getting Started

### Prerequisites
- Node.js >= 22.14.0
- npm (or yarn)
- A Supabase project (URL & anon/public key)
- An OpenRouter.ai API key

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/10x-cards.git
   cd 10x-cards
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Configure environment variables:
   ```bash
   # Copy and edit as needed
   cp .env.example .env
   # Set the following values in .env:
   SUPABASE_URL=<your-supabase-url>
   SUPABASE_ANON_KEY=<your-supabase-anon-key>
   OPENROUTER_API_KEY=<your-openrouter-api-key>
   ```

### Running Locally
Start the development server:
```bash
npm run dev
```
Open your browser at `http://localhost:3000` to view the app.

## Available Scripts
In the project directory, you can run:

| Script         | Description                          |
| -------------- | ------------------------------------ |
| `npm run dev`  | Start Astro development server       |
| `npm run build`| Build for production                |
| `npm run preview`| Preview production build           |
| `npm run lint` | Run ESLint                          |
| `npm run lint:fix` | Run ESLint with auto-fix         |
| `npm run format` | Format code with Prettier          |
| `npm run astro` | Helper for Astro CLI               |

## Project Scope

### In Scope (MVP)
- AI-powered flashcard generation (pasted text input)
- Manual flashcard creation, editing, deletion
- Consistent validation of front/back lengths (≤200/500 chars)
- Review interface for AI candidates (accept, edit, reject)
- Storage of accepted cards in database
- User registration & authentication (email/password)
- Integration with existing spaced repetition algorithm
- Logging of generation, acceptance, rejection events

### Out of Scope
- Custom advanced spaced repetition algorithm
- Import from PDF, DOCX, etc.
- Sharing or collaboration on card sets
- Third-party educational platform integrations
- Mobile applications
- Filtering or pagination of card lists

## Project Status
This project is currently in active development targeting the MVP feature set. Contributions, feedback, and issue reports are welcome!

## License
This project is licensed under the **MIT License**. See [LICENSE](LICENSE) for details.
