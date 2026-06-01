# Urdu Voice Chatbot

An Urdu voice chatbot backend built with FastAPI, Groq, and Piper TTS.

## What it does

The API accepts Urdu audio, transcribes it with Groq Whisper Turbo, sends the text to Groq Llama for a response, and returns the reply as WAV audio with Piper.

## Environment variables

Set these in your local environment or Hugging Face Spaces secrets:

- `GROQ_API_KEY`
- `LANGSMITH_API_KEY` and `LANGSMITH_ENDPOINT` if you want LangSmith tracing

## Run locally

```bash
pip install -r requirements.txt
uvicorn main:app --reload
```

The API will be available at `http://localhost:8000` and the interactive docs at `http://localhost:8000/docs`.

## Deploy on Hugging Face Spaces

This repository uses the Docker SDK. The container installs the Python dependencies from `requirements.txt`, including the `groq` package used by the `/transcribe` endpoint.

Make sure `GROQ_API_KEY` is configured in the Space secrets before launching the backend.

## API endpoints

- `POST /transcribe?session_id=...` with multipart audio upload
- `POST /generate?session_id=...`
- `POST /tts?session_id=...`
- `DELETE /clear_session?session_id=...`
- `GET /health`
