# ShifaCare AI Clinic Booking Assistant

**Team:** <team name + members>  |  **Live:** <link>  |  **Video:** <link>

Patient chats in plain language (English / Roman Urdu) -> AI extracts the intent -> backend checks the real schedule
-> patient confirms -> booking saved -> reception sees the change.

## Stack
Node.js + Express 5, PostgreSQL (Supabase / Neon / Render), vanilla JS frontend, OpenRouter (OpenAI-compatible) for intent parsing.

## Key design rule
The AI only returns a JSON *intent* (doctor, date, time). All availability checks, working-hour rules, double-booking
prevention and saving are done by backend code + a `UNIQUE(doctor, start) WHERE status='BOOKED'` partial index.
Nothing is written until the patient presses **Confirm** (or says "yes"). The logged-in user always comes from the session.

## Features
- Chat with memory, live progress messages (streamed), confirmation card, tappable alternative slots
- Reschedule / book / cancel / availability / my appointments, Roman Urdu support
- Emergency detection (1122), privacy refusal, no medical advice
- My appointments panel with quick actions; Reception table with filters, change history, cancel, live auto-refresh
- **Reset demo data** button; fixed clinic date via `CLINIC_TODAY`

## Setup
```
npm install
cp .env.example .env     # fill in values
npm start                # http://localhost:3000
```
Tables are created and seeded automatically on first start.

## Environment variables
`DATABASE_URL, SESSION_SECRET, CLINIC_TODAY, AI_API_KEY, AI_BASE_URL, AI_MODEL, AI_MODEL_2 (optional), PORT`

## Demo logins (password `Demo123!`)
reception@ / bilal@ / usama@ / rabia@ / hira@ `shifacare.example`

## Deploy (Render)
New Web Service -> connect repo -> Build `npm install` -> Start `npm start` -> add the env vars above.

## Known limitations
Free AI models are rate limited; intent parsing depends on the model. Doctor logins are not implemented.
