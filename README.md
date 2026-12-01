# Agentic DevOps Automation Platform

A standalone repository maintained by **Nishant Goswami**, containing a customized copy of the Agentic DevOps Automation Platform source. The original project is by [Harsh Shankhwar](https://github.com/harshshankhwar/Agentic-DevOps-Automation-Platform); attribution and applicable license terms are preserved.

## Overview
The project provides a FastAPI backend, API routes, an AI-assisted DevOps agent/service layer, a code-analysis service, GitHub integration service, and a browser dashboard built with HTML, CSS, and JavaScript. The backend can serve the dashboard at `/dashboard` and exposes API routes.

## Technology Stack
- Python
- FastAPI and Uvicorn
- HTML, CSS, JavaScript
- Docker
- GitHub Actions CI
- OpenRouter API configuration (environment variable)

## Project Structure
```text
.github/workflows/ci.yml
backend/
  app/
    agents/
    api/
    core/
    services/
    static/      # dashboard HTML, JS, CSS
    main.py
  requirements.txt
Dockerfile
main.py
tests/
.gitignore
```

## Setup
1. Clone the repository:
   ```bash
   git clone https://github.com/nishantgoswami2021-ops/Agentic-DevOps-Platform-Nishant.git
   cd Agentic-DevOps-Platform-Nishant
   ```
2. Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   ```
   Windows: `.venv\\Scripts\\activate`  
   macOS/Linux: `source .venv/bin/activate`
3. Install requirements:
   ```bash
   pip install -r backend/requirements.txt
   ```
4. Configure environment: create a root `.env` file and set `OPENROUTER_API_KEY` if AI-powered functionality requires it.
5. Start the backend/dashboard:
   ```bash
   cd backend
   uvicorn app.main:app --reload
   ```
   Visit `http://127.0.0.1:8000/dashboard` for the dashboard or `http://127.0.0.1:8000/docs` for API docs.

## Tests
From the repository root:
```bash
pytest
```

## Docker
Build using the included Dockerfile:
```bash
docker build -t agentic-devops-platform .
```
Review the Dockerfile and environment configuration before running in a deployment environment.

## Maintainer
**Nishant Goswami**  
GitHub: [@nishantgoswami2021-ops](https://github.com/nishantgoswami2021-ops)

## Attribution
Original source: [harshshankhwar/Agentic-DevOps-Automation-Platform](https://github.com/harshshankhwar/Agentic-DevOps-Automation-Platform). This is a standalone customized copy, not a GitHub fork, and does not claim sole original authorship. Please follow the upstream project's license and terms.
