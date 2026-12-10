# SIGNORA — AI-Powered Indian Sign Language Communication Platform

**Tagline:** *Every Sign Connects Us.*  
**Powered by:** SignBridge AI

SIGNORA is an accessible, full-stack communication platform designed to bridge everyday interactions between deaf, hard-of-hearing, and hearing individuals using Indian Sign Language (ISL), speech transcription, text-to-speech, and structured ISL learning.

---

## Key Features

- **Live ISL Sign-to-Text Translator**: Explicit webcam consent, browser-side MediaPipe 21-point hand landmark extraction, WebSocket/REST streaming to a PyTorch BiGRU sequence classifier, confidence thresholding (`"Sign not confidently recognized."` below threshold), and transparent unavailable-model reporting when no dataset has been trained yet.
- **Speech-to-Text**: Microphone recording with explicit permission handling and configurable Whisper (`faster-whisper` / `openai-whisper` / remote HTTP) transcription for English and Indian languages.
- **Text-to-Speech**: Browser `SpeechSynthesis` with voice selection, rate slider, play/pause/resume/stop controls, and unsupported-browser detection.
- **Two-Way Shared Conversation**: Dual-participant shared-screen interface combining quick phrases, TTS, speech transcription, and consent-gated history saving.
- **Learn Indian Sign Language**: Searchable ISL vocabulary directory, categories, bookmarks, learning progress tracking, and verified video slots.
- **Emergency Communication**: High-visibility urgent medical and safety cards with one-tap TTS and fullscreen card display (explicitly marked as a communication aid, not a replacement for certified interpreters or emergency services).
- **Feedback & Accessibility**: User feedback forms, dark/light theme, high-contrast borders, large text, reduced motion, and one-click history deletion.

---

## Architecture & Repository Layout

```text
signora/
  frontend/       # React 18, TypeScript, Vite, Tailwind CSS, shadcn-style UI, MediaPipe
  backend/        # FastAPI, Pydantic v2, SQLAlchemy 2.0, Alembic, 13-table PostgreSQL schema
  ai-engine/      # PyTorch BiGRU+Attention classifier, landmark normalization, signer-split trainer
  docs/           # Architecture, dataset policy, and ideathon demonstration guide
  docker-compose.yml
  .env.example
```

### Selected Dependency Versions
- **Frontend**: React `18.3.1`, TypeScript `5.7.2`, Vite `5.4.11`, Tailwind CSS `3.4.17`, React Router `6.28.1`, TanStack Query `5.62.7`, Lucide React `0.468.0`, `@mediapipe/tasks-vision` `0.10.18`, Vitest `2.1.8`
- **Backend**: FastAPI `0.115.6`, SQLAlchemy `2.0.36`, Alembic `1.14.0`, psycopg `3.2.3`, Pydantic `2.10.4`, argon2-cffi `23.1.0`, PyJWT `2.10.1`
- **AI Engine**: PyTorch `2.5.1`, NumPy `2.1.3`, scikit-learn `1.6.0`, MediaPipe `0.10.18`

---

## Prerequisites (Windows)

1. **Node.js 20+** and `npm`
2. **Python 3.11 or 3.12** (recommended for PyTorch & MediaPipe wheels; avoid Python 3.14 for MediaPipe/PyTorch)
3. **PostgreSQL 15+** (installed and running on `localhost:5432`)
4. *(Optional)* **Docker Desktop** for containerized startup

---

## Setup & Installation (Windows PowerShell)

### 1. Environment Variables
From `signora/`:
```powershell
Copy-Item .env.example .env
```
Edit `.env` to set a strong `SECRET_KEY` and your PostgreSQL credentials (`DATABASE_URL`).

### 2. PostgreSQL Database Creation
Open `psql` (for example `"C:\Program Files\PostgreSQL\19\bin\psql.exe" -U postgres`) and run:
```sql
CREATE USER signora_user WITH PASSWORD 'CHANGE_ME_DB_PASSWORD';
CREATE DATABASE signora_db OWNER signora_user;
GRANT ALL PRIVILEGES ON DATABASE signora_db TO signora_user;
```
Make sure the PostgreSQL Windows service is running (`Start-Service postgresql*` in an elevated PowerShell).

### 3. Backend Setup & Database Migrations
From `signora/backend/`:
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
# Optional: pip install -r ..\ai-engine\requirements.txt
# Optional for local speech transcription: pip install faster-whisper==1.1.0
alembic upgrade head
uvicorn app.main:app --reload --port 8000
```
API docs are available at `http://localhost:8000/docs`.

### 4. Frontend Setup & Startup
From `signora/frontend/`:
```powershell
npm.cmd install
npm.cmd run dev
```
Open `http://localhost:5173`.

### 5. AI Model Training (When Dataset is Available)
Prepare extracted MediaPipe hand landmark `.npy` files and a manifest JSON matching `ai-engine/data/dataset_manifest.example.json` (with distinct `signer_id` values), then run from `signora/ai-engine/`:
```powershell
python -m training.train --manifest data\your_manifest.json --out-dir models\checkpoints --version v0.1.0
```
Set `SIGNORA_MODEL_PATH` and `SIGNORA_MODEL_METADATA_PATH` in `.env` and restart the backend.

---

## Automated Tests

- **Frontend tests (Vitest + Testing Library)** from `signora/frontend/`:
  ```powershell
  npm.cmd test
  ```
- **Backend API & DB tests** from `signora/backend/`:
  ```powershell
  pytest app\tests
  ```
- **AI Engine pipeline tests** from `signora/ai-engine/`:
  ```powershell
  pytest tests
  ```

---

## Docker Compose Deployment
From `signora/`:
```powershell
Copy-Item .env.example .env
docker compose up --build
```

---

## API Overview
- **Auth**: `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/logout`, `GET /api/auth/me`
- **Vocabulary**: `GET /api/categories`, `GET /api/signs`, `GET /api/signs/{id}`, `POST /api/signs/{id}/bookmark`
- **Recognition**: `GET /api/recognition/status`, `POST /api/recognition/predict`, `WS /api/recognition/live`, `GET /api/recognition/logs`, `PATCH /api/recognition/logs/{id}/correct`
- **Speech**: `GET /api/speech/config`, `POST /api/speech/transcribe`
- **Conversations**: `POST /api/conversations`, `GET /api/conversations`, `GET /api/conversations/{id}`, `POST /api/conversations/{id}/messages`, `DELETE /api/conversations/{id}`
- **Learning**: `GET /api/learning/modules`, `GET /api/learning/progress`, `POST /api/learning/progress`
- **Feedback & Profile**: `GET /api/feedback`, `POST /api/feedback`, `GET /api/profile`, `PATCH /api/profile`, `DELETE /api/profile/history`

---

## Troubleshooting
- **PowerShell `npm.ps1 cannot be loaded`**: Run `npm.cmd` instead of `npm`.
- **PostgreSQL `localhost:5432 - no response`**: Start the PostgreSQL Windows service (`services.msc` -> `postgresql-*` -> Start).
- **Speech-to-Text returns 503**: Install `faster-whisper` in the backend venv or configure `WHISPER_API_URL` in `.env`.
- **Sign Recognition shows `Model Not Loaded`**: Expected until an authorized ISL dataset is trained via `ai-engine/training/train.py`.
