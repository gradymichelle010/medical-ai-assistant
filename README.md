# MediTour Global AI Medical Assistant

A multilingual informational assistant for questions about symptoms, treatments, providers, hospitals, and laboratory tests. It uses FastAPI, a React/Vite frontend, MongoDB for medical records and conversation history, a local Qdrant vector store, Groq for chat responses, Faster Whisper for speech recognition, and Edge TTS for spoken responses.

This application does not provide a diagnosis and does not replace professional medical advice, diagnosis, or treatment. For an emergency, contact local emergency services.

## Requirements

- Python 3.10 or newer
- Node.js and npm
- A reachable MongoDB database containing the collections described below
- A Groq API key
- Internet access on first startup to download the embedding and speech models and to use Groq and Edge TTS

The first backend startup may take time while `BAAI/bge-m3` and Faster Whisper's `small` model are downloaded. The Qdrant database is stored locally in `backend/qdrant_db/`.

## Configuration

Create `backend/.env` with:

```dotenv
GROQ_API_KEY=your_groq_api_key
MONGODB_URI=mongodb://localhost:27017
MONGODB_DATABASE=test
```

`MONGODB_DATABASE` defaults to `test`. The backend reads medical records from `treatments`, `doctors`, `hospitals`, `laboratories`, `specialities`, and `tests`; it stores chat history in `conversations`. Set `MONGODB_URI` to the connection string for the database that contains these collections.

## Run locally

Open two terminals.

In terminal one:

```bash
cd backend
python -m venv .venv
```

Activate the environment (`.venv\\Scripts\\activate` on Windows, or `source .venv/bin/activate` on macOS/Linux), then run:

```bash
pip install -r requirements.txt
uvicorn app.main:app --reload
```

In terminal two:

```bash
cd frontend
npm install
npm run dev
```

The frontend runs at `http://localhost:5173` and the API at `http://127.0.0.1:8000`. The frontend currently calls that API address directly, and the backend allows browser requests from `http://localhost:5173`.

## Data ingestion

`backend/ingest.py` populates the local Qdrant collection from the MongoDB medical collections. Run it from `backend/` after configuring MongoDB:

```bash
python ingest.py
```

The API does not ingest MongoDB records automatically. Run ingestion again after changing source records; existing vector data is not refreshed automatically.

## Project layout

```text
backend/
  app/                 FastAPI routes, RAG, LLM, database, and voice services
  audio/               Generated speech files served by the API
  qdrant_db/           Local vector database
  ingest.py            Imports MongoDB records into Qdrant
  requirements.txt
frontend/
  src/App.jsx          React chat interface
```
