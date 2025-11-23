# Olly

## Local AI assistant — Early development

Status: Phase 1 — Foundation (in progress)

### Overview
Olly is a local-first AI assistant that runs on your machine using Next.js, Docker, MongoDB, and Ollama’s Gemma3:2B model. The goal is a fast, private, and fully local assistant for personal use.

### Roadmap
- Phase 1 — Foundation (current)
  - Initialize Next.js app and basic routes
  - Add Docker + Docker Compose for reproducible local development
  - Integrate MongoDB for persistent chat storage
  - Connect Ollama Gemma3:2B for local model inference
  - Build a minimal chat UI
  - Add initial README and project structure docs
- Phase 2 — Core features
  - Persist chat history in MongoDB
  - Improve UI and UX
  - Add input validation and robust error handling
  - Expose configurable model parameters
- Phase 3 — Polish & demo
  - Add screenshots / short demo GIFs
  - Expand README (installation, features, architecture)
  - Streamline Docker onboarding for easy local runs

### Tech stack
- Frontend: Next.js + React  
- Backend: Next.js API routes (Node.js)  
- Database: MongoDB  
- Model: Ollama Gemma3:2B (local inference)  
- DevOps: Docker, Docker Compose

### Quick start
This project is in early development; features might be incomplete.

```bash
git clone https://github.com/siyabuilds/olly.git
cd olly
docker-compose up --build
# open http://localhost in your browser
```

### Contributing
Contributions, suggestions, and issues are welcome. Please keep changes focused and well-documented.
