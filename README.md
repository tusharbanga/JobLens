JobLens

**Review a job posting and see which skills your résumé covers, without leaving the listing.**

JobLens is a Chrome extension with a React panel and a FastAPI backend. Highlight a job description to extract the role details, review possible scam indicators, and compare the required skills with your résumé.

[Web demo](https://fake-job.vercel.app/) · [How matching works](#how-matching-works) · [Local setup](#local-setup) · [Tests](#tests)

## What you see

- **Job details** — Review the company, role, location, work mode, experience requirements, and salary. Missing details appear as `Not listed`.
- **Posting assessment** — Read the reasons behind a positive, negative, or uncertain classification. The assessment uses the supplied text and cannot verify an employer’s identity.
- **Résumé match** — Upload a PDF, DOCX, or TXT résumé. Expand **View matched / missing skills** to see which terms contributed to the score.

## How matching works

Suppose a backend role asks for Python, FastAPI, and PostgreSQL. Your résumé mentions Python and PostgreSQL. JobLens shows **67% coverage** and lists FastAPI as missing.

Try the example from the repository root with Python 3.11. No server, database, or API key is required.

```bash
cd backend
python - <<'PY'
import json
from app.services.matching import match_resume

result = match_resume(
    "Backend Engineer",
    "Built services with Python and PostgreSQL.",
    ["Python", "FastAPI", "PostgreSQL"],
)
print(json.dumps(result, indent=2))
PY
```

```json
{
  "score": 67,
  "matched_keywords": ["Python", "PostgreSQL"],
  "matched_count": 2,
  "missing_keywords": ["FastAPI"]
}
```

The [matcher](backend/app/services/matching.py) uses the skills extracted from each posting. This lets it handle specialized terms such as BGP and OSPF without adding them to a fixed vocabulary.

1. Normalize case, spacing, and punctuation while preserving distinctions such as C++ and C#.
2. Remove repeated skills and retain the original labels for display.
3. Look for each normalized skill in the résumé text. Divide the number of matches by the number of unique skills and round to the nearest percent.

If the extracted skill list is empty, the matcher scans the posting for a smaller set of known terms. If it finds none, the score is zero. A zero score can therefore mean limited input data. The percentage measures text coverage, not hiring probability.

## Architecture

```mermaid
flowchart LR
    A[Selected job text] --> B[Chrome extension]
    B --> C[React panel]
    C --> D[FastAPI]
    D --> E[Groq analysis]
    E -->|Job details and skills| F[Analysis service]
    D -->|Optional résumé text| F
    F --> G[Skill matcher]
    G --> F
    F --> D
    D -->|Results| C
    D <--> H[(MongoDB)]
```

The [analysis route](backend/app/routes/analysis.py) checks authentication, résumé ownership, and available credits. After analysis succeeds, a conditional MongoDB update deducts one credit only if the balance is still positive. If that update fails, the route skips saving the result.

| Component | Implementation |
| --- | --- |
| Browser integration | [Chrome Manifest V3](extension/manifest.json) and [content script](extension/content.js) |
| Interface | [React panel](JobLensPanel.jsx), Vite, Lucide, and [API client](frontend/jobLensApi.js) |
| Analysis | [Groq extraction](backend/app/services/groq_service.py) and [result aggregation](backend/app/services/aggregator.py) |
| Résumé processing | [Text extraction](backend/app/services/resume_service.py) with pypdf and python-docx |
| Accounts and payments | [Google OAuth and JWT](backend/app/routes/auth.py), [Razorpay](backend/app/routes/payments.py), and MongoDB |

## Local setup

Use Python 3.11, a recent Node.js LTS release with npm, and a running MongoDB instance. The commands below use macOS or Linux.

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
python -m pytest -q tests
```

- [Matching tests](backend/tests/test_matching.py) cover full, partial, and zero matches, specialized skills, duplicate terms, punctuation, and empty skill lists.
- [Extraction tests](backend/tests/test_skill_extraction.py) cover skill normalization and recovery of missing job details.

To build the web client, run `npm run build` from the repository root.

## Data handling and deployment

The backend sends job text to Groq for analysis. The Python matcher compares extracted skills with résumé text on the backend. Use sample documents when testing hosted services.

Before deploying your own instance, remove or restrict the unauthenticated `/analysis/dev-analyze` route, limit CORS to trusted origins, and configure secure session cookies for HTTPS.

---

Built by [Tushar Banga](https://github.com/tusharbanga)
