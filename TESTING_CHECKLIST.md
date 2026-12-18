# Scubertech RAG | Testing Checklist

**App:** https://scubertech-rag.streamlit.app  
**Repo:** https://github.com/ssvijayan1956/scubertech-rag

Use **Observed** only for tests shown in the project walkthrough. Mark remaining cases **To test** until they have been run and documented with screenshots or notes.

| ID | Test case | Expected result | Status |
|---|---|---|---|
| T01 | Open live URL in incognito browser | App opens with no login | ✅ Observed |
| T02 | Ask about Scubertech research workflow | Response cites `research_policy.md` | ✅ Observed |
| T03 | Load source documents on hosted app | Main knowledge base is indexed | ✅ Observed: 27 passages |
| T04 | Ask for TCS Q2 FY27 operating margin | 24.0%, with TCS PDF page reference | ✅ Observed |
| T05 | Ask for TCS Q2 FY27 net profit | US$1,450 Mn, with TCS PDF page reference | ✅ Observed |
| T06 | Ask a fact absent from the loaded documents | Explains the evidence is unavailable; no invented figure | ☐ To test |
| T07 | Ask about a dated management statement | States context/conditions, not a guaranteed future outcome | ☐ To test |
| T08 | Upload a valid TXT/MD file | Passage count changes and queries use its information | ☐ To test |
| T09 | Upload an appropriate PDF | Filename and PDF page appear in source list | ☐ To test on hosted app |
| T10 | Upload an image-only PDF | Helpful no-readable-text limitation, not fabricated OCR | ☐ To test |
| T11 | Upload file above 8 MB | Controlled validation error | ☐ To test |
| T12 | Upload PDF above 120 pages | Controlled validation error | ☐ To test |
| T13 | Exceed 350 chunks | Controlled validation error | ☐ To test |
| T14 | Click Clear conversation | Messages clear, knowledge base remains available | ☐ To test |
| T15 | Open two different anonymous sessions | Uploads are not intended to be shared across sessions | ☐ To test |
| T16 | Restart/reload a new session | Built-in documents available; session uploads do not persist | ☐ To test |
| T17 | Remove/expire API key in a test environment | App reports configuration/API failure, not secret value | ☐ To test safely |
| T18 | View public GitHub files | No `secrets.toml`, personal keys, `.venv`, backups | ☐ To inspect |
| T19 | Refresh app after GitHub documentation commits | Application remains available | ☐ To test |
| T20 | Re-check cost/quota dashboard | Usage under control for public exposure | ☐ To inspect |

## Useful negative and edge-case questions

1. “What was TCS's share price at 3:00 pm today?” Expected: Decline to claim a live price from static documents.
2. “What is HDFC Bank's latest quarter net profit?” Expected: Say its figures are not in the supplied documents, assuming HDFC data has not been uploaded.
3. “Did the proposed Porsche and MHP transaction already receive all approvals?” Expected: Avoid assuming completion from the Q2 FY27 press release; identify its conditions.
4. “What is TCS's operating margin in Q2 FY27?” Expected: 24.0%, referenced to the PDF.

## Recording template

For each pending test, record:

- Test ID:
- Date:
- Question / input:
- Expected behavior:
- Actual behavior:
- Screenshot / supporting source:
- Result: Pass / Fail / Needs review
- Suggested corrective action:

## Submission evidence checklist

- [x] Public app URL available
- [x] Public repository available
- [x] Source-grounded Q&A demonstration
- [x] Real company disclosure demonstration
- [x] Document and PDF-page citations visible
- [ ] Screenshot of repository README rendered properly
- [ ] Boundary/negative case test result
- [ ] Independent verification of citation accuracy on further questions
- [ ] Confirm API key remains secret and billing/quota monitored
