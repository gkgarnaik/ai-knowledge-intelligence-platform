# Enterprise AI Knowledge Intelligence & Research Platform

An AI-powered knowledge management and research platform that transforms documents into searchable information and generates contextual answers using Retrieval-Augmented Generation (RAG) and large language models.

## Key Features

- Multi-format document ingestion
- PDF, DOCX, TXT, Markdown, CSV, and JSON support
- Document chunking and indexing
- Gemini vector embeddings
- Keyword and vector similarity retrieval
- Retrieval-Augmented Generation (RAG)
- Contextual question answering
- Source citations and document references
- Retrieval evaluation using Hit@5 and reciprocal rank
- Research history and document management
- Role-based access control

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React.js, Vite, CSS |
| Backend | Python, FastAPI |
| AI Integration | Google Gemini API |
| Retrieval | RAG, Vector Embeddings, Cosine Similarity |
| Document Processing | PyPDF, Python XML Processing |
| Database | SQLite, PostgreSQL |
| Containerization | Docker, Docker Compose |
| CI | GitHub Actions |

## System Architecture

```mermaid
flowchart TD
    A[Document Upload] --> B[Text Extraction]
    B --> C[Document Chunking]
    C --> D[Embedding and Indexing]
    D --> E[(Document Storage)]
    F[User Query] --> G[Hybrid Retrieval]
    E --> G
    G --> H[Relevant Document Chunks]
    H --> I[Gemini LLM]
    I --> J[Contextual Answer and Sources]
```

## Project Structure

```text
.
├── app.py
├── frontend/
│   └── src/
├── tests/
├── .github/workflows/
├── .env.example
├── requirements.txt
├── Dockerfile
├── compose.yaml
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.12+
- Node.js 22+
- npm
- Docker (optional)

### Installation

Create a virtual environment:

```bash
python -m venv .venv
```

Activate the virtual environment.

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Linux or macOS:

```bash
source .venv/bin/activate
```

Install backend dependencies:

```bash
pip install -r requirements.txt
```

Build the frontend:

```bash
cd frontend
npm ci
npm run build
cd ..
```

Start the application:

```bash
uvicorn app:app --host 127.0.0.1 --port 8082
```

Access the application at `http://localhost:8082`.

## Environment Configuration

Create a `.env` file using `.env.example` as a template.

```env
GEMINI_API_KEY=your_api_key
GEMINI_MODEL=gemini-2.5-flash
EMBEDDING_MODEL=gemini-embedding-001
```

Without a Gemini API key, the platform supports keyword-based and hashed-vector retrieval with extractive demonstration responses.

## Local Demo Accounts

| Role | Username | Password |
|---|---|---|
| Administrator | admin | demo-admin-2026 |
| Viewer | viewer | demo-viewer-2026 |

These credentials are intended for local testing only.

## API Documentation

- Swagger UI: `http://localhost:8082/docs`
- Health endpoint: `http://localhost:8082/api/health`

## Docker Deployment

Configure the environment variables in `.env` and run:

```bash
docker compose up --build
```

Docker Compose enables PostgreSQL-backed persistence.

## Testing

```bash
python tests/smoke.py
python tests/test_provider.py
```

Tests cover document ingestion, retrieval ranking, source references, authentication, authorization, persistence, and mocked Gemini API requests.

## Project Scope

Vector embeddings are stored with document data and similarity retrieval is performed in Python. Dedicated vector indexing, OCR, distributed document processing, and enterprise access isolation are outside the current implementation.

Local functionality tests have passed. Live Gemini requests and PostgreSQL deployment require separate verification.