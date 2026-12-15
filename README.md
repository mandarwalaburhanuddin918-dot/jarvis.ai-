# J.A.R.V.I.S. AI

**Just A Rather Very Intelligent System**  
*Your Personal Intelligence. Beyond Limits.*

A full-stack, production-ready personal AI assistant built with **Next.js (App Router)**, **React**, **TypeScript**, **Tailwind CSS**, **Framer Motion**, **Prisma + PostgreSQL**, **Auth.js v5**, and official server-side integrations for **OpenAI**, **Google Gemini**, **Anthropic Claude**, and **xAI Grok**.

---

## Core Capabilities

- **Futuristic J.A.R.V.I.S. HUD**: Deep obsidian (`#05070D`), navy (`#0B1220`), electric blue (`#168BFF`), and cyan (`#00E5FF`) interface with an animated circular AI core (`idle`, `listening`, `processing`, `speaking`, `error`).
- **Complete Streaming Chat System**: SSE streaming responses, Markdown + GFM + `highlight.js` code blocks with one-click copy, prompt editing with clean history branching, response regeneration, stop generation (`AbortController`), message deletion, conversation pinning, renaming, search, and Markdown/JSON export.
- **Multi-Provider AI Orchestration**: Centralized adapter registry (`src/lib/ai/`) supporting OpenAI, Google Gemini, Anthropic Claude, and xAI Grok with exponential backoff retries, per-user rate limiting, daily token quota tracking, and explicit "Not Configured" status when API keys are omitted.
- **J.A.R.V.I.S. Voice Assistant**: User-activated browser Speech Recognition + Text-to-Speech synthesis, voice selector, rate control, mute/stop controls, optional continuous voice turn mode, and explicit microphone permission handling.
- **Persistent Memory Core**: User-approved preferences, instructions, and context with per-item activation toggle, deletion, clear-all, global toggle, and automatic blocking of raw API keys, passwords, SSNs, and payment cards.
- **Modular AI Tools & Document Intelligence**:
  - **Writing Assistant**: Articles, emails, reports, rewriting, executive briefs with tone selection.
  - **Coding Assistant**: Generate, debug, explain, refactor, and unit test generation across languages.
  - **Document Analysis**: PDF (`unpdf`), Markdown, TXT, JSON, CSV, and source code upload & extraction with summarization, insights, action items, risk review, and Q&A.
- **Projects & Security**: Project-scoped instructions and documents, Auth.js v5 email/password + optional Google OAuth, `bcryptjs` password hashing, and security headers.

---

## Setup & Local Run

1. **Install dependencies** (already installed if built locally):
   ```bash
   npm install
   ```

2. **Configure environment variables**:
   Copy `.env.example` to `.env` and fill in your PostgreSQL database URL, `AUTH_SECRET`, and any AI provider keys you want active:
   ```bash
   cp .env.example .env
   ```

3. **Initialize PostgreSQL schema**:
   ```bash
   npx prisma db push
   ```

4. **Start development or production server**:
   ```bash
   npm run dev
   ```
   Open `http://localhost:3000` and register an account at `/register`.

---

## Deployment (Vercel + Neon / Supabase PostgreSQL)

1. Provision a PostgreSQL database on **Neon** or **Supabase**.
2. Set `DATABASE_URL`, `DIRECT_URL`, `AUTH_SECRET`, `AUTH_URL`, and your desired AI API keys (`OPENAI_API_KEY`, `GEMINI_API_KEY`, `ANTHROPIC_API_KEY`, `XAI_API_KEY`) in Vercel Project Environment Variables.
3. Run `npx prisma migrate deploy` (or `npx prisma db push`) against your production database.
4. Deploy with `npm run build`.
