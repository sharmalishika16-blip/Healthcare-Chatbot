# VitalGuard AI - Healthcare & Disease Prevention

A web application for basic health education, symptom guidance, reminders, health records, and X-ray image assistance. Built with React, Vite, Tailwind CSS, and Convex, with an optional local FastAPI service for X-ray analysis.

## Features

- **User Accounts:** Email/password authentication so chats, reminders, and records stay separated per user.
- **Health Disclaimer:** A disclaimer prompt on first visit and a note in the footer across pages.
- **Chat & Modes:** Supports chat sessions with modes like general prevention, symptom guidance, and X-ray assistance, along with quick prompt chips and image uploads.
- **Urgent Symptom Alerts:** Checks for high-risk symptom keywords and displays an urgent care card with map links when needed.
- **Reminders:** Add, mark complete, filter, and delete reminders for medicines, water, and vaccinations.
- **Prevention & Health Records:** General disease prevention tips, nearby hospital map links, doctor visit notes, and personal health record entries with attachments.
- **X-Ray Assistance (Optional):** Connects to a local FastAPI endpoint to analyze uploaded X-ray images and return model scores.

## Tech Stack

- **Frontend:** React, Vite, Tailwind CSS, TypeScript
- **Backend & Storage:** Convex (database, auth, file storage, functions)
- **Optional X-Ray Service:** Python, FastAPI, TorchXRayVision

## Getting Started

1. **Install dependencies:**
   ```bash
   bun install

2. **Start Convex and the dev server:**
   ```bash
   bunx convex dev
    In a second terminal:
   ```bash
   bun run dev

3. **Configure API keys(optional):**
   Set your LLM keys in convex if using live model responses:
   ```bash
   bunx convex env set OPENAI_API_KEY your_key_here

4. **Run the X-ray service(optional):**
     ```bash
   python -m venv .venv
   # Windows: .venv\Scripts\activate
   # Linux/macOS: source .venv/bin/activate
   pip install -r xray_api/requirements.txt
   bun run xray:api   
  
    Then Set the service URL in Convex:
    ```bash
    bunx convex env set XRAY_API_URL [http://127.0.0.1:8001](http://127.0.0.1:8001)

   
  Disclaimer
  This project is for educational and informational purposes only. It does not provide a medical        diagnosis, prescribe medication, or replace a qualified doctor or emergency medical services.     
  Any X-ray output comes from a research model and must be reviewed by a healthcare professional.

