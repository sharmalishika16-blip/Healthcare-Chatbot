# VitalGuard AI - Healthcare & Disease Prevention

A full-stack health education web app. React + Vite + Tailwind CSS v4 front
end, Convex backend (database, auth, file storage, actions). The X-ray feature
uses a local FastAPI service adapted from the `xray-ai` research prototype.

## Features

- Email/password accounts (Convex Auth). Chats, reminders and records are
  private to each user.
- First-visit medical disclaimer modal ("I Understand & Continue") and a full
  disclaimer in the footer of every page.
- AI Health Chatbot (`convex/chat.ts`):
  - Real-time messages, sessions and modes (`general_prevention`,
    `symptom_check`, `xray_assist`).
  - Quick-prompt chips, image upload to Convex File Storage.
  - Calls an LLM with a strict health-education system prompt. It never gives a
    final diagnosis and never prescribes medicine.
  - Red-flag detector (`convex/lib/safety.ts`) plus the LLM emergency flag set
    `isEmergencyFlag` and show a red urgent-care card with a hospital link.
  - In `xray_assist` mode, the uploaded image URL is sent to `XRAY_API_URL`
    and the findings are added to the reply.
- Reminders (medicine, water, vaccination) with add, done toggle, filter and
  delete.
- Disease Prevention Tips, Nearby Hospitals & Doctor Consultation (map links
  and visit preparation), Digital Health Records (notes + file attachments).

## Setup

Requirements: Bun, and Python 3.10+ only for the optional X-ray service.

1. Install packages:

   ```bash
   bun install
   ```

2. Create the Convex deployment (asks you to sign in in the browser):

   ```bash
   bunx convex dev
   ```

   This writes `VITE_CONVEX_URL` to `.env.local` and generates
   `convex/_generated`. Keep this command running while you develop. In a second
   terminal, start the app:

   ```bash
   bun run dev
   ```

   Open the printed URL (http://127.0.0.1:5173).

3. Set an AI key (optional). Without a key, the chatbot gives short pre-written
   general health education replies and says that no AI provider is set.

   ```bash
   bunx convex env set OPENAI_API_KEY sk-...
   # or
   bunx convex env set OPENROUTER_API_KEY sk-or-...
   ```

   Optional: `bunx convex env set OPENAI_MODEL gpt-4o-mini` (default) or
   `bunx convex env set OPENROUTER_MODEL openai/gpt-4o-mini`. For OpenAI
   compatible servers you can also set `OPENAI_BASE_URL`. For OpenRouter you
   can set `APP_URL` as the referer.

4. X-ray service (optional, for `xray_assist` mode):

   ```bash
   python -m venv .venv
   # Windows: .venv\Scripts\activate
   source .venv/bin/activate
   pip install -r xray_api/requirements.txt
   bun run xray:api
   ```

   The service listens on http://127.0.0.1:8001. The first analysis downloads
   the DenseNet121 weights (about 30 MB) and needs torch. Then tell Convex
   where the service is:

   ```bash
   bunx convex env set XRAY_API_URL http://127.0.0.1:8001
   ```

   Optional API key for the service: set `XRAY_API_KEY` in the shell before
   `bun run xray:api`, and set the same value on Convex with
   `bunx convex env set XRAY_API_KEY ...`.

   Service endpoints: `GET /health`, `POST /analyze` with JSON
   `{"image_url": "https://..."}` or multipart form data with a `file` field.
   Accepted images: PNG or JPG, up to 10 MB, minimum side 128 px, near
   grayscale. The response contains 18 finding scores with bands, the 4
   highlighted targets (Pneumonia, Cardiomegaly, Effusion, Pneumothorax), and
   the disclaimer.

5. Checks:

   ```bash
   bun run typecheck
   bun run build
   ```

## Safety and limits

- Educational use only. The chatbot never gives a definitive diagnosis and
  never prescribes drugs or doses. It always points users to a qualified
  doctor.
- Red-flag symptoms (chest pain, severe breathing difficulty, stroke signs,
  heavy bleeding, fainting, seizure, severe allergic reaction, overdose,
  self-harm, fever in a young infant, bleeding in pregnancy and others) always
  set `isEmergencyFlag`.
- X-ray scores come from a research prototype (TorchXRayVision DenseNet121
  `densenet121-res224-all`). They are model outputs, not calibrated
  probabilities, and not a medical device. A doctor must review every image.
- If `XRAY_API_URL` is not set, X-ray mode tells the user that the service is
  not configured.
- Reminders appear inside the app only. They do not send push notifications.
- "Nearby hospitals" opens map search links in a new tab. The app does not
  book appointments or call emergency services.
