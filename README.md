# Flow AI — Content OS for Creators & Brands

An end-to-end AI content operating system. One-time brand onboarding leads to automated ideas, scenarios, reels, carousels, stories, weekly calendar planning, and pipeline management.

Built by **[Flowsee Studio](https://flowsee.ir)**.

## Features

- **Brand onboarding:** capture your brand voice, audiences and goals once, then reuse them across every generation.
- **Automated content generation:** ideas, scenarios, reels, carousels and stories produced from a single pipeline.
- **Weekly calendar planning:** scheduled publishing plans generated around your brand content pillars.
- **Pipeline management:** track content from idea to published post in one workspace.

## Tech Stack

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS 4, Lucide icons, Motion
- **Backend:** Node.js / Express server (`server.ts`) with a centralized Gemini AI service
- **AI:** Google Gemini (`@google/genai`) with API-key rotation, rate limiting and response caching
- **Data:** Firebase / Firestore

## Local Development

Prerequisites: Node.js and npm.

```bash
npm install
cp .env.example .env   # then set GEMINI_API_KEY (see Environment Variables)
npm run dev
```

| Script | Description |
| --- | --- |
| `npm run dev` | Start the development server (`tsx server.ts`) |
| `npm run build` | Build the frontend for production |
| `npm run preview` | Preview the production build locally |
| `npm start` | Run the production server |
| `npm run lint` | Type-check with `tsc --noEmit` |

## Environment Variables

| Variable | Required | Description |
| --- | --- | --- |
| `GEMINI_API_KEY` | Yes | Gemini API key (single-key fallback). In AI Studio this is injected automatically from user secrets. |
| `GEMINI_API_KEYS` | No | Comma-separated list of Gemini API keys, rotated by the centralized AI service to distribute usage and avoid `429` rate-limit errors. |
| `APP_URL` | No | URL where the app is hosted, used for self-referential links, OAuth callbacks and API endpoints. Injected automatically in AI Studio. |
| `AI_RATE_LIMIT_MAX` | No | Max requests per rate-limit window per client (default: `30`). |
| `AI_RATE_LIMIT_WINDOW_MS` | No | Rate-limit window in milliseconds (default: `60000`). |
| `AI_CACHE_TTL_MS` | No | AI response cache TTL in milliseconds (default: `3600000`). |

## Project Structure

```text
src/                    React application (entry: src/App.tsx)
server.ts               Express server and centralized AI API service
server/                 Server-side modules
index.html              Vite entry page
vite.config.ts          Vite configuration
firestore.rules         Firestore security rules
.env.example            Environment variable template — copy to .env
```
