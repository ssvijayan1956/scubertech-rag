# Scubertech Market Intelligence Assistant

**A publicly hosted Retrieval-Augmented Generation (RAG) chatbot for financial-document research.**

**Live application:** https://scubertech-rag.streamlit.app  
**Source repository:** https://github.com/ssvijayan1956/scubertech-rag

## What it does

The assistant retrieves passages from a small collection of research documents, then uses Gemini to answer questions with numbered source references. It is built for educational research, not live market monitoring or investment recommendations.

### Demonstrated features
- Permanent starter knowledge base: research policy, research glossary, and TCS Q2 FY27 results PDF.
- Upload public PDF, TXT, or Markdown files for session-specific questions.
- Text extraction with PDF page metadata; overlapping text chunks.
- `gemini-embedding-001` for document and query embeddings.
- In-memory cosine similarity ranking, selecting up to five relevant passages.
- `gemini-3.5-flash-lite` to generate source-grounded answers.
- Streamlit web chat, hosted on Streamlit Community Cloud.

## Architecture

1. Read files from `data/` and optional user uploads.
2. Extract text, attach filename/page metadata, and create overlapping chunks.
3. Generate document embeddings using Gemini.
4. Embed the user's question and calculate cosine similarity against indexed passages.
5. Supply the top-ranked passages to the generator with instructions to avoid unsupported claims.
6. Return the answer with numbered citations and a retrieved-source list.

This is a **lightweight in-memory vector retrieval implementation**. It **does not use ChromaDB** or another persistent vector database.

## Example questions

- What was TCS's operating margin and net profit in Q2 FY27?
- What were TCS's major business highlights in the quarter?
- What is Scubertech's research workflow?
- Which risks are mentioned in the supplied report?

## Knowledge base

| Document | Role |
|---|---|
| `data/research_policy.md` | Research workflow and evidence guidance |
| `data/terms.md` | Financial research glossary |
| `data/TCS_Q2_FY27.pdf` | TCS results for quarter ended September 30, 2026 |

Official source for TCS PDF (company-owned material): https://www.tcs.com/content/dam/tcs/investor-relations/financial-statements/2026-27/q2/IFRS/Press%20Release%20-%20USD.pdf

## Run locally

Requires a compatible Python installation and a Gemini API key. The application was developed locally with Python 3.11.9.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
$env:GEMINI_API_KEY = Read-Host "Enter your Gemini API key"
python -m streamlit run app.py
```

If PowerShell prohibits activation scripts, you can run `.\.venv\Scripts\python.exe -m pip install -r requirements.txt` and `.\.venv\Scripts\python.exe -m streamlit run app.py` directly. Do not commit your key.

## Deployment

The `main` branch is deployed through Streamlit Community Cloud with entry point `app.py`. Set `GEMINI_API_KEY` in **Streamlit app settings → Secrets**, never in GitHub. Changes committed to the connected repository are picked up by Community Cloud.

## Scope and limitations

- The system is **not** connected to live NSE/BSE data or trading APIs.
- Retrieved passages are ranked by semantic similarity; a citation list does not automatically prove each claim is correct. Verify financial statements in the original disclosures.
- Files are limited in code to 8 MB per upload / indexed PDF, at most 120 PDF pages per file, and at most 350 text passages overall. The Streamlit upload widget may display a larger platform limit; the application applies its own smaller limit.
- Text-only extraction: scanned/image-only documents need OCR outside this app.
- Embeddings are recomputed when a session's knowledge base initializes. This increases API calls and latency; the index is not persistent across sessions.
- Uploaded files and questions are sent to the configured Gemini API; use non-sensitive, appropriately licensed documents only.
- Public visitors can incur Gemini quota/charges under the app owner's account. Monitor usage and apply suitable safeguards.
- This is an educational demonstrator, not professional investment advice.

## Technology

Python · Streamlit · Google GenAI SDK · PyPDF · Gemini Embeddings · Cosine Similarity · GitHub · Streamlit Community Cloud

## Supporting documents

- [Project documentation](PROJECT_DOCUMENTATION.md)
- [Testing checklist](TESTING_CHECKLIST.md)
