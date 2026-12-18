# Scubertech RAG Chatbot | Project Documentation

## 1. Project overview

**Project:** Scubertech Market Intelligence Assistant  
**Use case:** Document-grounded research for Indian financial-market disclosures  
**Public application:** https://scubertech-rag.streamlit.app  
**GitHub:** https://github.com/ssvijayan1956/scubertech-rag

### Problem statement

Financial announcements contain facts and commentary spread across multiple pages. A research user should be able to ask a natural-language question and receive a concise answer tied to specific document passages instead of manually scanning the report.

### Objective

Build a functioning RAG chatbot, demonstrate it with a primary-source company disclosure, and host it under a publicly shareable URL.

## 2. Scope

- Preloaded research glossary and workflow notes, plus the Tata Consultancy Services Q2 FY27 press release.
- Visitor-uploaded PDF/TXT/MD documents for the active browser session.
- Answer generation using passages retrieved from the available documents, including document and PDF-page source references.
- No live-market price feeds, buy/sell signals, portfolio execution, or automated brokerage transactions.

## 3. Technology rationale

| Layer | Choice | Reason |
|---|---|---|
| Web application | Streamlit | Browser-based user interface and cloud deployment |
| Programming | Python | Integration of PDF parsing, API calls and retrieval logic |
| Document extraction | PyPDF | Text-selectable PDF parsing with page numbers |
| Embeddings | `gemini-embedding-001` | Convert documents and questions into semantic vectors |
| Retrieval | Cosine similarity in Python memory | Compact solution suitable for this small demo |
| Answer generator | `gemini-3.5-flash-lite` | Generate responses from retrieved excerpts |
| Hosting | Streamlit Community Cloud | Public URL connected to GitHub |

The initial prototype used ChromaDB, but a native gRPC dependency was blocked by local Windows Application Control. The working deployment uses in-memory cosine similarity instead, and should **not** be described as ChromaDB-backed.

## 4. Processing architecture

### Ingestion
1. Load built-in files in the repository's `data/` directory.
2. Add newly uploaded documents from the active visitor session.
3. Extract PDF text page by page; preserve the document filename and page number.
4. Normalize whitespace and split into overlapping portions (approximately 1,200 characters, 180-character overlap).
5. Request embeddings for passages from Gemini with a document-retrieval task type.

### Question answering
1. Generate an embedding for the user question using the query-retrieval task type.
2. Compute cosine similarity to each stored passage vector.
3. Select the five highest-ranked passages, or fewer if less content is available.
4. Send passage text, source labels and the question to the Gemini generation model.
5. Ask Gemini to answer only from the excerpts, cite source numbers, and admit when evidence is missing.
6. Display the answer and a list of ranked source filename/page labels.

### Storage model

Passages, embedding vectors and message history are held in Streamlit session state, not a durable multi-user vector database. Restarting a session can trigger re-embedding and can require visitor uploads again.

## 5. Source documents and example

The Q2 FY27 TCS press release is dated **October 8, 2026** and covers the quarter ended **September 30, 2026**. Its first page reports:

- Operating margin: **24.0%**
- Net profit: **US$1,450 million**

Official source: https://www.tcs.com/content/dam/tcs/investor-relations/financial-statements/2026-27/q2/IFRS/Press%20Release%20-%20USD.pdf

### Observed demonstration results

- Public app loaded in a private/incognito browser with no account sign-in.
- Starter-document workflow question returned an answer and source citations.
- After adding the TCS PDF to the repository and enabling automatic PDF ingestion, the deployed app reported **27 indexed passages**.
- The question *“What was TCS's operating margin and net profit in Q2 FY27?”* returned **24.0%** and **US$1,450 million**, with `TCS_Q2_FY27.pdf` cited on page 1.

These are observed demonstration results; they are not claims of broad accuracy across unseen questions.

## 6. Security and responsible use

- Store `GEMINI_API_KEY` in Streamlit Secrets, not in the public repository.
- Only use non-sensitive uploaded documents because content and queries go to Gemini.
- Restrict the project to educational use and verify financial statements against original filings.
- Monitor API usage, quotas and potential charges because public visitors can make calls.
- Preserve qualifications in source material, such as regulatory approvals and management forward-looking statements.

## 7. Limitations and future improvements

1. **Reliable evidence:** Improve source passage highlighting, relevance thresholds, citations and negative-response evaluation.
2. **Index efficiency:** Cache or precompute approved knowledge-base embeddings instead of re-embedding each session.
3. **Scale:** Adopt a suitable hosted or persistent vector index only when required.
4. **Document type support:** Add OCR for scanned PDFs and stronger extraction for tables.
5. **Metadata:** Add company, publication date, reporting period and document type filters.
6. **Deployment safeguards:** Add quotas/abuse protection before broader distribution.
7. **Finance context:** Clearly separate source facts, calculations, and management outlook; do not infer live prices from dated filings.

## 8. Outcome

The project meets its initial demonstration goal of a source-grounded RAG chatbot accessible at a public URL. Its scope is intentionally limited to educational document research, with further reliability and operating-cost improvements recommended before expanding it.
