# Seren — AI-Powered Emotional Wellness Companion

Seren is a full-stack Next.js (App Router + TypeScript) emotional wellness companion designed to help people feel heard, emotionally supported, and calmer through empathetic AI conversations, voice comfort, trusted-person audio messages, guided breathing, relaxing audio, gentle mini-games, optional mood tracking, and private journaling.

> **Important Scope Notice:** Seren is an emotional wellness companion, not a licensed therapist, medical tool, or emergency crisis service.

---

## Features Implemented

- **Public Landing Page (`/`)** with brand identity, interactive AI conversation preview, feature overview, privacy & safety boundaries, plus `/privacy`, `/terms`, and `/safety`.
- **Supabase Authentication (`/auth/sign-up`, `/auth/sign-in`, `/auth/forgot-password`, `/auth/reset-password`, `/auth/callback`)** using `HttpOnly` session cookies, automatic token refresh middleware, password validation, visibility toggles, remember-session toggle, and route protection for `/dashboard/*`.
- **Personalized Dashboard (`/dashboard`)** with warm greeting, optional quick mood check-in, daily affirmation card, personalized activity suggestions, quick-access wellness tools, and recent activity.
- **AI Emotional Support Chat (`/dashboard/chat`)** backed by server-side `/api/chat` with selectable support modes (*Just listen*, *Emotional reassurance*, *Practical ideas*, *Calming activity*), conversation history, rename/delete controls, crisis-signal detection, and honest configuration alerts when no LLM key is set.
- **Voice Comfort (`/dashboard/voice`)** with browser `SpeechRecognition` voice input (when supported), text-input fallback, and `speechSynthesis` spoken playback controls (Play, Pause, Replay, Stop, plus voice disable toggle).
- **Trusted-Person Voice Comfort (`/dashboard/trusted-voices`)** supporting in-browser recording or audio upload with explicit consent for both private storage and authorized AI voice cloning (`ElevenLabs`), turn-by-turn speech conversation using Seren's AI backend + cloned-voice synthesis, audio waveform/playback controls, and profile replacement, revocation, or deletion.
- **Guided Breathing & Grounding (`/dashboard/breathing`)** with visual breathing animation, 4 breathing rhythms, adjustable duration, Pause/Resume/Stop controls, step-by-step sensory grounding, and optional ambient pad.
- **Relaxing Audio Library (`/dashboard/audio`)** & **Chat Music Recommendations (`/dashboard/chat`)**: 14 curated royalty-free `.wav` tracks in `public/music/` across 7 emotional categories (plus synthesized Web Audio ambient soundscapes). Seren infers mood naturally during chat, gently offers music with consent, avoids repeating tracks in a session, and supports Play/Pause, Skip, Replay, and graceful error fallback. To use downloaded Pixabay MP3 tracks instead, place the licensed `.mp3` files into `public/music/` and update `audioUrl` / `sourcePageUrl` / `license` in `src/lib/music/catalog.ts`.
- **Four Interactive Mini-Games (`/dashboard/games`)**: *Bubble Pop*, *Color & Match*, *Memory Match*, and *Focus Garden*.
- **Mood Check-In & History (`/dashboard/mood`)** with optional intensity rating, notes, interactive SVG trend chart, and per-entry deletion.
- **Private Journal (`/dashboard/journal`)** with search, edit, delete, and strict separation from AI chat.
- **Daily Affirmations (`/dashboard/affirmations`)** with categories and persistent favorites.
- **Profile & Settings (`/dashboard/settings`)** with display name, optional country setting for crisis resources, voice/chat preferences, sign out, and safe account deletion.

---

## Tech Stack

- **Framework:** Next.js 16 (App Router, TypeScript)
- **Styling & Icons:** Tailwind CSS v4 + Lucide-style SVG icon library (`src/components/icons/lucide.tsx`)
- **Backend & Database:** Next.js Route Handlers + Supabase Auth, PostgreSQL (RLS), and Private Storage
- **AI Integration:** Server-side Google Gemini or OpenAI-compatible API (`src/lib/ai.ts`)

---

## Local Setup

### 1. Install dependencies (if not already installed)

```bash
npm install
```

### 2. Configure Environment Variables

Copy `.env.example` to `.env.local` and fill in your credentials:

```bash
cp .env.example .env.local
```

Variables in `.env.example`:

- `NEXT_PUBLIC_SITE_URL` — App base URL (e.g. `http://localhost:3000`)
- `NEXT_PUBLIC_SUPABASE_URL` — Your Supabase project URL
- `NEXT_PUBLIC_SUPABASE_ANON_KEY` — Your Supabase anonymous/publishable key
- `SUPABASE_SERVICE_ROLE_KEY` — Server-only key required to delete the underlying Supabase Auth user during account deletion
- `AI_PROVIDER` — `"gemini"` or `"openai"` (sets your primary provider; if both keys are configured and the primary provider fails or runs out of credits, Seren tries the secondary provider once)
- `GEMINI_API_KEY` / `GEMINI_MODEL` — Google Gemini API key and model (default `gemini-2.5-flash`)
- `OPENAI_API_KEY` / `OPENAI_MODEL` / `OPENAI_BASE_URL` — OpenAI or compatible API credentials
- `ELEVENLABS_API_KEY` / `ELEVENLABS_TTS_MODEL` — Server-only ElevenLabs key for Trusted Voice cloning and synthesis (requires an ElevenLabs plan with Instant Voice Cloning enabled)

> **Note on API Credits & Quotas:** If a provider returns `429` due to exhausted credits/quota, switching model names on the same account will not resolve billing exhaustion. Either add credits/enable billing on that provider, or set `AI_PROVIDER` to your other configured provider (`gemini` or `openai`). Never commit `.env.local` or expose `SUPABASE_SERVICE_ROLE_KEY`, `GEMINI_API_KEY`, `OPENAI_API_KEY`, or `ELEVENLABS_API_KEY` to client code.

### 3. Run Supabase Database & Storage Migration

In your Supabase project's **SQL Editor**, paste and run both migrations in order:

1. `supabase/migrations/001_initial_schema.sql`
2. `supabase/migrations/002_trusted_voice_cloning.sql`

This creates:
- Tables: `profiles`, `user_preferences`, `conversations`, `messages`, `mood_entries`, `journal_entries`, `saved_affirmations`, `trusted_voice_recordings`
- Automatic `handle_new_user()` trigger on `auth.users`
- Row Level Security (RLS) policies scoping every row to `auth.uid()`
- Private storage bucket `trusted-voices` with folder-level RLS (`<user_id>/<filename>`)

In **Supabase Auth -> URL Configuration**, add your callback URL to **Redirect URLs**:
- `http://localhost:3000/auth/callback`

### 4. Run Locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

---

## Verification Commands

```bash
# TypeScript check
npx tsc --noEmit

# ESLint check
npm run lint

# Automated unit tests (Node built-in test runner)
node --test tests/seren.test.ts

# Production build
npm run build
```
