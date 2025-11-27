# baby-app (Nova-like Mobile Assistant) - Ready-to-Paste Repo

This repository is a ready-to-use starter for the **Baby** mobile AI assistant.
It contains:
- Flutter frontend (chat UI + voice input + splash & icon)
- FastAPI backend (RAG + Ollama-compatible inference calls)
- Qdrant ingestion script
- Dockerfile for backend
- docker-compose for local dev
- GitHub Actions workflows: Android APK build & Backend Docker push

**Important:** You must provide a GPU inference server (Ollama or similar) reachable by the backend via OLLAMA_URL.
