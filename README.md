# Inflow

**Never miss what's buried in your inbox.**

Inflow is a Chrome extension and agent for Gmail. It finds the deadlines, events and to-dos hiding in your email, drafts the Google Calendar event or Google Task, and waits for your yes before anything goes anywhere.

<p align="center">
  <img width="900" alt="image" src="https://github.com/user-attachments/assets/eba39415-7a9b-451e-b6c6-6b30348e9ee1" />
</p>

## What it does

- **Scan the email you're reading.** Open an email, tap scan, and Inflow pulls out every actionable date in it: a registration deadline *and* the event it gates, a payment due date, an interview slot.
- **Watch your inbox for you.** A background agent checks Gmail every few minutes and queues anything actionable under **Needs review**. Nothing is created without your approval.
- **Review fast.** Swipe right to add to Calendar, left to skip, or tap Task to make it a reminder. You can edit the title, date and time first.
- **Approve from your phone.** Link Telegram and suggestions arrive as messages with Calendar / Task / Reject buttons.
- **Keep a history.** Everything you add shows up under Recents, Calendar and Tasks, synced from the server.

It ignores the noise on purpose: receipts, security alerts, newsletters and social notifications don't become tasks.

## Screenshots

### 1. Getting started

<img width="900" alt="Getting started" src="https://github.com/user-attachments/assets/7aabfd99-7c75-4916-93e7-24a22343cfef" />

### 2. Reviewing a suggestion

<img width="900" alt="Reviewing a suggestion" src="https://github.com/user-attachments/assets/53f9d54e-fa7a-4b28-b93d-f32ebe0ae4b4" />

<img width="900" alt="Reviewing multiple suggestions" src="https://github.com/user-attachments/assets/cb671769-0639-48ad-95c5-3f668ffd38db" />

### 3. Scanning an Email

<img width="900" alt="file-89af2985d3f90134983471bacf5b38c2" src="https://github.com/user-attachments/assets/ce3f648e-fd7b-439b-8856-806b4d452059" />


## How it works

```mermaid
flowchart LR
    Ext["Chrome side panel<br/>(React, WXT)"] -- REST --> API["Express API"]
    API --> PG[("Postgres")]
    API --> Q[("Redis · BullMQ")]
    Q --> Agent["LangGraph agent"]
    Agent --> LLM["LLM"]
    Agent --> Google["Gmail · Calendar · Tasks"]
    Agent --> TG["Telegram bot"]
```

1. A repeating job lists new Gmail messages for each connected user and queues one job per email.
2. A worker runs a LangGraph agent: read the email, extract actionable items with an LLM, and drop anything already tracked.
3. Each new item is saved as a pending suggestion and you're notified. The agent then **pauses**, with its state checkpointed in Postgres.
4. When you approve in the extension or on Telegram, the agent resumes and creates the Calendar event or Task.

Scanning from the side panel uses the same extraction and the same write path, so manual saves and approved suggestions appear in one history.

## Tech stack

| | |
|---|---|
| **Extension** | React 19, [WXT](https://wxt.dev) (Manifest V3 side panel), Tailwind CSS 4, Radix, Motion |
| **API** | Node.js, Express, TypeScript |
| **Data** | PostgreSQL with Prisma |
| **Agent** | LangChain + LangGraph, Postgres checkpointer |
| **Jobs** | BullMQ on Redis, Bull Board |
| **LLM** | Groq (`gpt-oss-120b`) by default, Gemini supported |
| **Integrations** | Google OAuth, Gmail, Google Calendar, Google Tasks, Telegram (Telegraf) |

## Getting started

You'll need Node.js, PostgreSQL, Docker (for Redis), a Google Cloud OAuth client with the Calendar, Tasks and Gmail read-only scopes, and a Groq or Gemini API key. A Telegram bot token is optional.

### API

```bash
cd api
cp .env.example .env
```

Fill in `.env`: `DATABASE_URL`, `GROQ_API_KEY` (or `GEMINI_API_KEY`), `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REDIRECT_URL` (`http://localhost:8000/api/google/callback`), `JWT_SECRET`, and optionally `TELEGRAM_BOT_TOKEN` / `TELEGRAM_BOT_USERNAME`.

```bash
docker compose up -d
```

```bash
npm install
```

```bash
npx prisma db push
```

```bash
npm run dev
```

The API runs on `http://localhost:8000`. The job dashboard is at `/admin/queues`.

### Extension

```bash
cd extension
```

```bash
npm install
```

```bash
npm run dev
```

This opens Chrome with Inflow loaded. To use your own Chrome profile instead, run `npm run build` and load `extension/.output/chrome-mv3` from `chrome://extensions` with **Load unpacked**.

Open Gmail, click the Inflow icon, create an account, and connect Google.

## Project structure

```
api/          Express API, LangGraph agent, BullMQ workers, Telegram bot
  prisma/     database schema
  src/
    agents/   email agent (extraction + approval graphs)
    bull/     queues and workers
extension/    Chrome side panel
  entrypoints/  background worker, Gmail content script, side panel app
  components/   review stack, drawers, cards
```
