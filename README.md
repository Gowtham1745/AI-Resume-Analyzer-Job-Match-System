# Resume Analyzer & Job Match System

A full-stack resume analysis prototype built with React, TypeScript, and FastAPI. Upload a PDF or Word resume to extract selected details, review rule-based section scores and keyword suggestions, and compare detected skills against a small sample job dataset.

> **Project status:** Prototype. The current analysis engine uses predefined rules and keyword lists; it does not call an AI model or an external job-search service. Job listings are sample data, and some resume extraction and matching logic still needs improvement. Scores should be treated as guidance for experimentation, not as a real ATS prediction.

## Features

- Upload PDF, DOC, and DOCX resumes (10 MB limit enforced by the API).
- Extract selected contact details, skills, education, projects, certifications, and summary text.
- Calculate section-based resume scores and an overall score using fixed rules.
- Identify keywords from predefined technical, soft-skill, and domain lists.
- Compare extracted skills with a built-in sample job list and show matched/missing skills.
- View analysis and job-match results through a responsive React interface.
- FastAPI health endpoint and API routes for analysis retrieval.

## How it works

1. The React frontend sends the uploaded file to the FastAPI backend.
2. The backend extracts text from the document using PyPDF2 or python-docx.
3. Rule-based functions identify selected resume fields and calculate section scores.
4. A keyword list is checked against the extracted resume text.
5. The job matcher compares extracted skills with sample job requirements.
6. The frontend displays the returned analysis and matching information.

The current implementation is intentionally a baseline. Resume experience extraction is not implemented yet, and job matching needs further validation. The score is a custom completeness heuristic—not a verified ATS score.

## Tech stack

**Frontend**
- React 19 and TypeScript
- Vite
- Tailwind CSS
- React Router
- Axios
- Lucide React, Framer Motion, and React Dropzone

**Backend**
- Python 3.11+
- FastAPI and Uvicorn
- PyPDF2 and python-docx
- Pydantic

## Project structure

```text
AI-Resume-Analyzer-Job-Match-System/
├── backend/
│   ├── main.py             # FastAPI application and API routes
│   ├── resume_parser.py    # PDF/DOCX text extraction and field parsing
│   ├── analyzer.py         # Rule-based scoring and keyword analysis
│   ├── job_matcher.py      # Matching against sample job data
│   ├── requirements.txt
│   └── Dockerfile
├── frontend/
│   ├── Dockerfile
│   └── nginx.conf
├── src/
│   ├── components/
│   ├── hooks/
│   ├── lib/                # API client, types, and utilities
│   ├── pages/
│   ├── App.tsx
│   └── main.tsx
├── .env.example
├── docker-compose.yml
├── render.yaml
├── package.json
└── README.md
```

## Run locally

You need Node.js (the Render configuration uses Node 22) and Python 3.11 or later.

### 1. Start the backend

From the repository root:

**Windows PowerShell**
```powershell
py -3.11 -m venv backend\venv
.\backend\venv\Scripts\Activate.ps1
pip install -r backend\requirements.txt
uvicorn backend.main:app --reload --host 127.0.0.1 --port 8000
```

**macOS / Linux**
```bash
python3.11 -m venv backend/venv
source backend/venv/bin/activate
pip install -r backend/requirements.txt
uvicorn backend.main:app --reload --host 127.0.0.1 --port 8000
```

The API is available at `http://localhost:8000`. Interactive API documentation is at `http://localhost:8000/docs`.

### 2. Start the frontend

Open a second terminal in the repository root:

```bash
npm install
npm run dev
```

Vite starts the frontend at `http://localhost:5173`. The frontend API base URL is read from `VITE_API_URL`; for local development, set it to `http://localhost:8000/api` in a root `.env` file if needed.

## API endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | API status and version |
| GET | `/health` | Health check |
| POST | `/api/analyze` | Upload and analyze a resume |
| GET | `/api/analysis/{analysis_id}` | Retrieve an analysis |
| GET | `/api/analysis/{analysis_id}/jobs` | Retrieve job matches |

For `POST /api/analyze`, send a multipart form field named `resume`. Accepted file types are PDF, DOC, and DOCX.

## Configuration

Copy `.env.example` to `.env` and configure values as required:

| Variable | Purpose |
|---|---|
| `VITE_API_URL` | Frontend API base URL, e.g. `http://localhost:8000/api` |
| `ALLOWED_ORIGINS` | Comma-separated frontend origins allowed by backend CORS |
| `OPENAI_API_KEY` | Reserved configuration; the current analyzer does not use it |
| `DATABASE_URL` | Reserved for a future persistent database; current analyses are held in memory |
| `SECRET_KEY` | Reserved for future authentication/security features |

Do not commit real API keys, passwords, or secret values.

## Current limitations

- Resume analysis is rule-based; no LLM or OpenAI API call is implemented.
- The overall score is a custom heuristic and does not reproduce any specific ATS vendor.
- Work-experience extraction is currently incomplete.
- Job data is a small hard-coded sample list, not live vacancies.
- Job matching is a prototype and needs fixes and test coverage before its scores can be relied on.
- Analysis records are stored in process memory and are lost when the backend restarts.
- Database, authentication, Redis, and production-grade privacy features are not implemented.
- The configured Docker Compose setup should be reviewed before use; the frontend build files currently live at the repository root rather than inside the `frontend/` directory.

## Deployment

A Render blueprint is provided in `render.yaml` for a static frontend and a Python API service. Review the environment variables and service URLs in that file before deploying. The backend must allow the deployed frontend origin through `ALLOWED_ORIGINS`.

Deployment configuration is included in the repository, but a successful production deployment is not implied.

## Contributing

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-change`.
3. Make and test your changes.
4. Commit and push your branch.
5. Open a pull request with a clear description.

## License

This project is licensed under the MIT License. See the repository for the license file.

---

Built as a learning project for exploring resume parsing, rule-based analysis, and job matching.
