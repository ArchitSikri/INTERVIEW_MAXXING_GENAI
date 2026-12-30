# Interview Maxxing

Interview Maxxing is an AI-powered interview preparation app. Candidates provide a job description and their background to generate a tailored interview strategy.

## Features

- User registration, login, and session handling
- AI-generated interview reports with a match score, technical and behavioral questions, skill gaps, and a preparation plan
- Saved reports that users can revisit
- Tailored resume PDF generation

## Tech stack

- **Client:** React, Vite, React Router, Tailwind CSS
- **Server:** Node.js, Express, MongoDB/Mongoose
- **AI:** Google Gemini API

## Project structure

```text
client/   React/Vite frontend
server/   Express API and AI integration
```

## Prerequisites

- Node.js 20.19+ (or 22.12+) and npm
- A MongoDB database
- A Google Gemini API key

## Run locally

### 1. Configure and start the server

```powershell
cd server
npm install
```

Create `server/.env` with your own values:

```dotenv
PORT=9000
MONGO_URL=mongodb://127.0.0.1:27017/GEN_AI_PROJECT
JWT_SECRET=replace-with-a-long-random-secret
GOOGLE_GENAI_API_KEY=your-gemini-api-key
```

Start the API:

```powershell
node server.js
```

The server listens on port `9000` by default.

### 2. Start the frontend

In a second terminal:

```powershell
cd client
npm install
npm run dev
```

Open the local URL printed by Vite.

> The frontend currently uses the deployed API at `https://interview-maxxing.onrender.com`. To use a locally running API instead, change the API base URL in `client/src/features/auth/services/auth.api.js` and `client/src/features/ai/services/interview.api.js` to `http://localhost:9000`.

## Available client commands

Run these from `client/`:

```powershell
npm run dev      # Start the Vite development server
npm run build    # Create a production build in client/dist
npm run preview  # Preview the production build
npm run lint     # Run ESLint
```

## API routes

All routes except registration and login require an authenticated session.

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/api/auth/register` | Register an account |
| `POST` | `/api/auth/login` | Log in |
| `GET` | `/api/auth/logout` | Log out |
| `GET` | `/api/auth/get-me` | Get the current user |
| `POST` | `/api/interview/` | Generate an interview report |
| `GET` | `/api/interview/` | List the current user's reports |
| `GET` | `/api/interview/report/:interviewId` | Get a report |
| `POST` | `/api/interview/resume/pdf/:interviewReportId` | Generate a tailored resume PDF |

## Secrets

Keep `.env` files and API keys private. Do not commit database credentials, JWT secrets, or Gemini API keys. Configure production secrets in the hosting provider's environment settings.
