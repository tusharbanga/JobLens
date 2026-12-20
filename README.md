<div align="center">

# JobLens

**Check a job posting for warning signs and see how your résumé matches the role.**

[![Open JobLens](https://img.shields.io/badge/Open_live_demo-0F766E?style=for-the-badge&logo=vercel&logoColor=white)](https://fake-job.vercel.app/)

[Try an example](#try-an-example) · [Architecture](#architecture) · [Run locally](#run-locally) · [Tests](#tests)

</div>

![JobLens Chrome extension showing a 95% Likely Genuine assessment and role details alongside a Google Cloud job listing on LinkedIn](./public/1.png)

JobLens brings two questions into the same browser panel. **What does this job actually require?** And **which of those skills appear in my résumé?** Highlight a listing with the Chrome extension or paste it into the web app. JobLens extracts the role details, explains potential scam signals, and shows the skills behind your match score.

## Try an example

Open the [web demo](https://fake-job.vercel.app/), choose **Enter job text**, and paste this sample listing.

> We’re hiring a remote backend engineering intern to build Python APIs with FastAPI and maintain PostgreSQL databases. The internship lasts three months. Applicants should be comfortable writing tests and reviewing pull requests.

Select **Analyze job**. The hosted analysis flow requires Google sign-in and an available credit. To explore matching without an account, use the [offline example](#run-the-matcher-offline).

| Panel | What to look for |
| --- | --- |
| Job details | Title, company, location, work mode, duration, salary, and required skills. Check how the panel handles the missing salary in the example. |
| Posting assessment | A positive, negative, or uncertain classification with reasons drawn from the listing. Use these as prompts for further research. |
| Résumé match | Upload a PDF, DOCX, or TXT résumé. Expand **View matched / missing skills** to see which terms contributed to the percentage. |

## What a 67% match means

Say the extracted skill list contains three terms and the résumé says *“Built services with Python and PostgreSQL.”*

| Required skill | Found in the résumé |
| --- | --- |
| Python | ✓ Yes |
| FastAPI | ✗ Missing |
| PostgreSQL | ✓ Yes |

Two of three unique skills appear in the résumé, so JobLens displays **67%**. The score measures keyword coverage. It cannot tell whether someone is qualified, how experienced they are, or how likely they are to get hired.

### Run the matcher offline

From a local clone, run this in the repository root with Python 3.11. The matcher uses only the Python standard library.

```bash
cd backend
python3 - <<'PY'
from app.services.matching import match_resume

result = match_resume(
    job_text="Backend engineering intern",
    resume_text="Built services with Python and PostgreSQL.",
    job_skills=["Python", "FastAPI", "PostgreSQL"],
)
print(result["score"], result["matched_keywords"], result["missing_keywords"])
PY
```

Expected output

```text
67 ['Python', 'PostgreSQL'] ['FastAPI']
```

## Architecture

```mermaid
flowchart TD
    A[Chrome selection] --> C[React panel]
    B[Pasted job text] --> C
    C -->|Job text and optional résumé ID| D[FastAPI]
    D -->|Check credits and résumé ownership| E[(MongoDB)]
    D -->|Job text| F[Groq]
    F -->|Details, assessment and skills| G[Analysis service]
    E -->|Résumé text when supplied| H[Python matcher]
    G -->|Extracted skills and job text| H
    H -->|Coverage and skill lists| G
    G -->|Analysis result| D
    D -->|Deduct credit and save history| E
    D -->|Result| C
```

### Engineering decisions

**Separate extraction from scoring.** Groq identifies the skills relevant to a particular job. Python computes the match, so the same inputs produce the same score. A networking role can include BGP or OSPF even when those terms are absent from the fallback vocabulary.

**Handle incomplete results.** If extraction returns an empty skill list, the matcher scans the posting for known terms. If it finds none, it returns zero with empty lists. If the analysis request itself fails, the React panel shows an uncertain result and an error message.

**Keep skill labels readable.** The matcher normalizes case, punctuation, and spacing, then removes duplicates. It can match `NODE JS` to `Node.js` while retaining the original label and distinguishing `C++` from `C#`.

**Protect the last credit.** The authenticated route checks the balance before analysis. After analysis, it uses a conditional MongoDB decrement that requires at least one remaining credit. If another request has already spent it, the route returns HTTP 402 and skips saving that result.

### Explore the code

| Layer | Key files |
| --- | --- |
| Chrome extension · Manifest V3 | [Manifest](extension/manifest.json) · [Content script](extension/content.js) · [Popup](extension/popup.js) |
| React · Vite | [Panel and result states](JobLensPanel.jsx) · [API client](frontend/jobLensApi.js) |
| Python · FastAPI | [Application](backend/app/main.py) · [Analysis routes](backend/app/routes/analysis.py) |
| Analysis pipeline | [Groq extraction](backend/app/services/groq_service.py) · [Aggregation](backend/app/services/aggregator.py) · [Matching](backend/app/services/matching.py) |
| Accounts and billing | [Google OAuth and JWT](backend/app/routes/auth.py) · [Razorpay](backend/app/routes/payments.py) |
| Résumés | [Upload routes](backend/app/routes/resumes.py) · [Text extraction](backend/app/services/resume_service.py) |

## Run locally


Use Python 3.11, Node.js 22.12+ with npm, and a running MongoDB instance. The commands below use macOS or Linux.

### 1. Clone and install

```bash
git clone https://github.com/tusharbanga/JobLens.git
cd JobLens
npm ci
cd backend
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
cp .env.example .env
```

### 2. Configure the backend

Edit `backend/.env`. Keep credentials out of source control and client-side code.

| Variable | Purpose |
| --- | --- |
| `MONGODB_URI`, `MONGODB_DATABASE` | Local defaults are `mongodb://localhost:27017` and `joblens`. MongoDB must be reachable at startup. |
| `JWT_SECRET` | Set a private random value for sessions and tokens. |
| `GROQ_API_KEY` | Enables AI analysis. Without a key, the service returns an uncertain result with a configuration message. |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Required for Google sign-in. |
| `GOOGLE_REDIRECT_URI` | Register the same callback in Google OAuth, for example `http://127.0.0.1:8000/auth/google/callback`. |
| `FRONTEND_REDIRECT_URI` | Set to `http://127.0.0.1:5173` for the local Vite app. |
| `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, `RAZORPAY_WEBHOOK_SECRET` | Use test credentials when working on credit purchases. |

### 3. Start the API

From the activated backend environment, run

```bash
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

Check the [health endpoint](http://127.0.0.1:8000/health) or explore the [interactive API docs](http://127.0.0.1:8000/docs).

### 4. Start the web panel

In a second terminal at the repository root, run

```bash
VITE_API_BASE_URL=http://127.0.0.1:8000 npm run dev
```

Open [the local panel](http://127.0.0.1:5173). The API client defaults to the hosted backend if you omit the environment variable. The signed-in analysis flow requires a credit balance.

### 5. Load the Chrome extension

1. Open `chrome://extensions` and enable **Developer mode**.
2. Choose **Load unpacked** and select the repository’s `extension/` directory.
3. Open a job listing, highlight the description, and open JobLens.

**Local development note** — The unpacked extension points to hosted services by default. The Vite environment variable only changes the web client. For a fully local extension, review the URLs in [the manifest](extension/manifest.json), [popup](extension/popup.js), [background worker](extension/background.js), and [content script](extension/content.js). Update the relevant host permissions and frame policy, then reload the extension.

## Tests

From `backend/` with the virtual environment active, run

```bash
python -m pip install pytest
python -m pytest -q tests/test_matching.py
```

- [Matching tests](backend/tests/test_matching.py) cover full, partial, and zero matches, specialized skills, duplicate terms, punctuation, and empty skill lists.
- **Known issue** — The full suite stops during collection because [the extraction tests](backend/tests/test_skill_extraction.py) import `extract_missing_job_fields` and `normalize_skills`, which the current Groq service does not export.

To build the web client, run `npm run build` from the repository root.

## Data handling and deployment

The backend sends job text to Groq for analysis. The Python matcher compares extracted skills with résumé text on the backend. Use sample documents when testing hosted services.

Before deploying your own instance, remove or restrict the unauthenticated `/analysis/dev-analyze` route, limit CORS to trusted origins, and configure secure session cookies for HTTPS.

---

Built by [Tushar Banga](https://github.com/tusharbanga)
