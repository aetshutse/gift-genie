# Gift Genie

Gift Genie is a full-stack web application that generates tailored gift recommendations from a recipient's interests, budget, and location constraints. It pairs a Vite and vanilla JavaScript frontend with an Express backend that proxies requests to an OpenAI-compatible chat completions API (configured for Groq).

**[Demo](./assets/gift-demo.gif)**

<p align="center">
  <img src="./assets/gift-demo.gif" alt="Gift Genie demo" width="640" />
</p>

## Key Features

- **Constraint-aware gift generation:** Accepts free-form prompts with interests, budget, timeline, and location, returning structured Markdown headings, rationale, sourcing guidance, and clarifying follow-up questions.
- **Sanitized Markdown rendering:** Parses model output with `marked` and sanitizes HTML with `DOMPurify` before rendering into the DOM to prevent XSS.
- **Server-side AI proxy:** Keeps `AI_KEY` and provider configuration on the Express server rather than exposing credentials in browser requests.
- **Abuse protection:** Enforces per-IP rate limiting (10 requests per 15-minute window) and non-empty string validation on `POST /api/gift`.

## Architecture & Tech Stack

The browser client (`index.html`, `index.js`, `utils.js`) collects the prompt, manages the lamp loading state, and sends a JSON `POST` request to `/api/gift`. During development, Vite proxies `/api` requests to the Express server on port `3001`; in production, Express serves the compiled `dist/` bundle and handles `/api/gift` from the same origin, keeping API keys and rate limiting behind a single server boundary.

- **Frontend / UI:** Vite 7, vanilla JavaScript (ES modules), custom CSS, `marked`, `DOMPurify`
- **Backend / Core:** Node.js, Express 4, `express-rate-limit`, `openai` JavaScript SDK
- **Database / Storage:** None (stateless single-turn requests; in-memory rate-limit store)
- **Integrations:** OpenAI-compatible Chat Completions API (configured for Groq via `AI_URL`)

## Getting Started

### Prerequisites

- Node.js `>= 20.6.0` (required for the `--env-file=.env` flag used in `package.json`)
- An API key for an OpenAI-compatible provider (such as Groq)

### Local Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/aetshutse/gift-genie.git
   cd gift-genie
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
   *(On Windows PowerShell with restricted script execution, use `npm.cmd` instead of `npm`.)*
3. Configure environment variables:
   ```bash
   cp .env.example .env
   ```
   Update `.env` with your values:
   - `AI_KEY`: API key for your AI provider (required)
   - `AI_URL`: OpenAI-compatible base URL (e.g., `https://api.groq.com/openai/v1`)
   - `AI_MODEL`: Model ID supported by your provider (`.env.example` defaults to `openai/gpt-oss-20b`)
   - `PORT`: Express server port (defaults to `3001` if unset)
4. Run locally:
   ```bash
   npm run dev
   ```
   This starts the Express API on `http://localhost:3001` and the Vite dev server on `http://localhost:5173` (with `/api` proxied to `3001`).

## API / Usage Overview

| Method | Endpoint | Purpose | Limits / Notes |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/gift` | Accepts `{ "userPrompt": "..." }` and returns `{ "giftSuggestions": "..." }` in Markdown | Validates non-empty string (`400` on invalid); rate-limited to 10 requests / 15 min per IP (`429`) |

Example request and response:

```json
// Request: POST /api/gift
{
  "userPrompt": "My friend who loves hiphop music has a birthday in 3 days. R800 budget."
}

// Response: 200 OK
{
  "giftSuggestions": "### Vinyl Record or Turntable Slipmat\n..."
}
```

## Checks & Testing

- `npm run build` — Bundles the frontend into `dist/` with Vite.
- `npm run preview` — Serves the built `dist/` bundle locally for static verification.
- `npm start` — Starts `server.js` directly against the compiled `dist/` directory.
- No automated unit, integration, or lint scripts are currently configured in `package.json`.

## Limitations & Future Improvements

- **Startup environment validation:** `utils.js` defines `checkEnvironment()`, but `server.js` does not invoke it on boot, so missing `AI_KEY`, `AI_URL`, or `AI_MODEL` variables fail at request time with HTTP `500` rather than failing fast at startup.
- **In-memory rate limiting:** `express-rate-limit` uses the default memory store, which resets on server restarts and does not share counters across multiple server instances.
- **Single-turn interaction:** Each request sends only the current `userPrompt`; although the system prompt asks the model to include a `"Questions for you"` section, there is no conversation state to submit follow-up answers.
