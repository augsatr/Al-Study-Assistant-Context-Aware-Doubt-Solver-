# AI Study Assistant — Context-Aware Doubt Solver

Upload your notes or PDFs, ask questions, and get answers grounded in your own material — built on a **Retrieval-Augmented Generation (RAG)** architecture.

## What This Shows

- **RAG Pipeline** — Document chunking → TF-IDF vector indexing → cosine similarity retrieval → context-grounded answer generation
- **Product Thinking** — Clean UX flow: upload → index → ask → answer with source attribution
- **Optional AI Enhancement** — Local mode returns top excerpts; set `OPENAI_API_KEY` for GPT-powered answers with proper citations
- **Suite Integration** — Third product in the AI tools suite, matching the dark theme and code conventions of the Resume Analyzer and Code Review Assistant

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Backend | Python 3.12+, Flask |
| Retrieval | scikit-learn (TF-IDF + cosine similarity) |
| Parsing | PyMuPDF |
| AI (optional) | OpenAI Chat Completions API |
| Frontend | Vanilla JS, CSS3 (dark theme) |

## Quick Start

```bash
pip install -r requirements.txt
python app.py
```

Open http://localhost:5002 in your browser.

### Optional: AI-Powered Answers

Set `OPENAI_API_KEY` to enable GPT-3.5/4 answers grounded in your material:

```bash
export OPENAI_API_KEY=sk-...
# or on Windows:
# set OPENAI_API_KEY=sk-...
```

Without the API key, the app returns the most relevant excerpts from your documents.

## Usage

1. **Upload** — Drop or select a PDF or TXT file
2. **Ask** — Type any question about your study material
3. **Review** — Read the answer with source attribution; expand "retrieved context" to see what passages were used

## Project Structure

```
├── app.py               # Flask routes and API endpoints
├── rag_engine.py        # RAG pipeline (chunking, TF-IDF indexing, retrieval)
├── requirements.txt
├── static/
│   └── style.css        # Dark theme UI
├── templates/
│   └── index.html       # Upload + chat interface
└── uploads/             # Uploaded files (gitignored)
```

## RAG Architecture

```
PDF/TXT → Text Extraction → Chunking (500-char, 80-char overlap)
         ↓
    TF-IDF Vectorizer ←──── Corpus of chunks
         ↓
  Query → Vectorize → Cosine Similarity → Top-K chunks
         ↓
  Context Assembly → Answer Generation (local excerpts or GPT)
```

## Suite

This is the third product in the AI tools suite:

1. **AI Resume Analyzer & ATS Optimizer** — Resume parsing, keyword matching, ATS scoring
2. **AI Code Review Assistant** — GitHub PR analysis with severity-graded feedback
3. **AI Study Assistant** — RAG-based Q&A over uploaded study material

## License

MIT License — see [LICENSE](LICENSE).
