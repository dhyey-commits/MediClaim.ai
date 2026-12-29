# MediClaim AI

MediClaim AI turns scanned hospital records into structured claim data that a person can check, correct and approve. It is a work in progress, not a product, and should not be used with real patient records.

## How it works

1. **Upload** a discharge summary or other claim document.
2. **Read** the pages with PaddleOCR. PDFs are converted to images with PyMuPDF first.
3. **Extract** patient details, diagnoses, procedures, medicines and tests with Gemini 2.5 Flash. A first pass pulls the fields; a second sorts diagnoses into primary, secondary and comorbidity.
4. **Review**: a person edits the extracted fields and approves them.
5. **Code**: the app suggests ICD-10 codes by text search, and a person accepts or rejects each one.
6. **Report**: the approved claim is exported as a PDF summary.

Claim actions are written to an audit log.

## What works and what doesn't yet

| Area | Status |
| --- | --- |
| Upload, OCR, extraction, review, approval | Built |
| ICD-10 suggestions | Built, on a small sample code list; SQLite only |
| PDF report | Built |
| Background jobs with retries (ARQ and Redis) | Built for OCR and extraction; the ICD job is unfinished |
| Benchmark scoring against labelled answers | Built |
| Claim validation score | Placeholder: returns fixed values |
| Copilot chat, operations dashboard, role permissions | Not built |

## Design choices

- **A person approves the data.** Extracted fields and suggested codes can both be changed or rejected.
- **Documents are treated as untrusted.** Text that looks like an instruction to the model ("forget previous", "system prompt") stops extraction and is logged. This is a phrase list, so it won't catch everything.
- **Structured output.** Gemini must return data matching a fixed schema, at temperature 0.

## Run it locally

You need Python 3.12, Node.js and a [Gemini API key](https://aistudio.google.com/apikey). These steps use SQLite and a mock login. Without Redis, OCR and extraction run inside the request instead of as background jobs.

Create `backend/.env`:

```bash
GEMINI_API_KEY=your-key
AUTH_MOCK=true
DATABASE_URL=sqlite+aiosqlite:///./mediclaim.db
```

Start the backend (Windows PowerShell):

```powershell
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

The first start creates the database. Then, in a second terminal with the same environment active, load the sample ICD-10 codes:

```powershell
cd backend
python import_icd10.py
```

Start the frontend:

```powershell
cd frontend
npm install
npm run dev
```

Open http://localhost:3000. The API's own documentation is at http://localhost:8000/docs.

`AUTH_MOCK=true` turns off login checks, so use it only on your own machine. For real logins, set `CLERK_ISSUER_URL` in the backend and the Clerk keys in the frontend.

## Project layout

| Folder | Contents |
| --- | --- |
| `backend/` | FastAPI app, database models, OCR, extraction and report code |
| `frontend/` | Next.js 15 and React 19 interface |
| `docs/` | Architecture notes and database schema |
| `infra/k8s/` | Kubernetes manifest |

## Known limits

- There is no automated test suite yet.
- The ICD-10 list is a small sample, and its confidence figures are search-rank estimates, not probabilities.
- The extraction confidence shown for a claim is currently a fixed value.
- Document text is sent to Google's Gemini API. Use made-up or properly de-identified documents only.
