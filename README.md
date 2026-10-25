# BugAI --- Intelligent Bug Diagnosis Platform

BugAI is a web-based platform that helps developers triage bug reports,
inspect error logs, retrieve potentially related historical defects,
estimate root causes, detect possible duplicates, and generate
remediation suggestions through a coordinated multi-agent workflow.

-   **Live demo:** https://bug-diagnosis-demo.onrender.com
-   **Demo repository:**
    https://github.com/Samratroy2/Bug-Diagnosis-Demo

## Features

-   Bug submission and defect workflow
-   Severity, priority, and component triage
-   Log and stack-trace analysis
-   Historical defect retrieval
-   Root-cause hypotheses with confidence and evidence
-   Duplicate-candidate ranking
-   Remediation recommendations
-   Dashboard and knowledge-base views
-   Five-agent orchestration

## Agent workflow

1.  **Triage Agent** --- estimates severity, priority, and component.
2.  **Log Analysis Agent** --- identifies exception types, error
    messages, and likely failure locations.
3.  **Root Cause Agent** --- forms a hypothesis using the submitted
    issue and available evidence.
4.  **Duplicate Detection Agent** --- evaluates candidate historical
    defects.
5.  **Remediation Agent** --- suggests debugging steps and potential
    fixes.

Agent outputs are decision support, not proof. Validate recommendations
against source code, logs, and runtime behavior before applying changes.

## Architecture

The application uses a Python Flask backend and a browser-based
frontend. The full retrieval pipeline can use FAISS and Sentence
Transformers embeddings. The hosted lightweight demo runs in a
resource-constrained mode and uses lexical keyword matching over a small
bundled sample dataset instead of loading the full vector index.

  Layer                 Technology / role
  --------------------- ----------------------------------------------
  Frontend              HTML, CSS, JavaScript
  Backend API           Python, Flask
  Full retrieval mode   FAISS vector index and Sentence Transformers
  Lightweight demo      Lexical ranking over sample defect records
  Hosting               Render with Gunicorn

## Demo limitations

The public Render deployment demonstrates the workflow; it is not
equivalent to the full research-scale environment.

-   `BUGAI_DEMO_MODE=1` enables the lightweight mode.
-   The demo uses approximately 100 sample defect records in the current
    configuration.
-   FAISS and the embedding model are not loaded in demo mode.
-   Demo scores are **lexical relevance scores**, not semantic
    similarity probabilities or confirmed duplicate confidence.
-   Historical records can be unrelated. Low-relevance results should
    not be treated as supporting evidence.
-   Root-cause confidence and remediation are hypotheses that require
    human validation.
-   The free hosting instance may take time to wake after inactivity.

## Requirements

For local development:

-   Python version supported by the packages in `requirements.txt`
-   Git
-   `pip`
-   Optional for full retrieval: the matching FAISS index, metadata, and
    embedding dependencies

## Run locally

From the repository root, create and activate a virtual environment.

**Windows PowerShell**

``` powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python backend/app.py
```

**macOS / Linux**

``` bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python backend/app.py
```

Use the local address and port printed by the application. The demo has
previously been tested at `http://127.0.0.1:5000`.

## Run in lightweight demo mode

**Windows PowerShell**

``` powershell
$env:BUGAI_DEMO_MODE = "1"
python backend/app.py
```

**macOS / Linux**

``` bash
BUGAI_DEMO_MODE=1 python backend/app.py
```

This mode avoids loading the full FAISS index and embedding model.
Retrieval behavior and accuracy therefore differ from the full pipeline.

## API endpoints

The following endpoints are available in the current demo configuration.
Check `backend/app.py` for the exact request schema and any
authentication requirements.

  -------------------------------------------------------------------------------
  Method                  Endpoint                        Purpose
  ----------------------- ------------------------------- -----------------------
  GET                     `/`                             Main application page

  GET                     `/api/health`                   Runtime health and
                                                          retrieval-mode
                                                          information

  GET                     `/api/knowledge-base/stats`     Knowledge-base counts
                                                          and status

  GET                     `/api/knowledge-base/records`   Browse available
                                                          knowledge-base records

  POST                    `/api/analyze`                  Run the bug-analysis
                                                          workflow
  -------------------------------------------------------------------------------

Additional frontend routes include `/login`,
`/Dashboard/dashboard.html`, `/Bug-Submission/bug-submission.html`,
`/Knowledge-Base/knowledge-base.html`,
`/Semantic-Similarity/similarity.html`, `/Workflow/workflow.html`, and
`/Architecture/architecture.html`.

### Check service health

``` bash
curl https://bug-diagnosis-demo.onrender.com/api/health
```

PowerShell:

``` powershell
Invoke-RestMethod "https://bug-diagnosis-demo.onrender.com/api/health" |
    ConvertTo-Json -Depth 8
```

In demo mode, it is expected that FAISS and the full index are
unavailable or disabled. The reported record count refers to the sample
dataset, not the full research dataset.

## Example analysis request

This is an illustrative JSON request. If the API returns a validation
error, check the exact fields expected by the current `backend/app.py`.

``` bash
curl -X POST "http://127.0.0.1:5000/api/analyze" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Profile lookup raises KeyError",
    "description": "The profile endpoint fails when the email field is missing.",
    "logs": "KeyError: email; get_profile() -> app.py:142"
  }'
```

A successful analysis may include triage findings, log-analysis results,
root-cause hypotheses, historical candidates, remediation suggestions,
and orchestration status.

## Project structure

A simplified high-level layout:

``` text
Bug-Diagnosis-Demo/
├── backend/
│   └── app.py
├── data/
│   └── defects.csv
├── requirements.txt
├── .gitignore
└── README.md
```

The full local project may contain additional frontend directories,
scripts, tests, metadata, and index files. Large research datasets and
generated indexes are not required for the lightweight hosted demo.

## Configuration

  -----------------------------------------------------------------------
  Setting                             Purpose
  ----------------------------------- -----------------------------------
  `BUGAI_DEMO_MODE`                   Set to `1`, `true`, or `yes` to
                                      enable lightweight demo mode

  `PORT`                              Port supplied by the hosting
                                      platform
  -----------------------------------------------------------------------

### Render deployment

Typical Render settings for the demo:

**Build command**

``` bash
pip install -r requirements.txt
```

**Start command**

``` bash
gunicorn --workers 1 --threads 2 --timeout 120 --bind 0.0.0.0:$PORT backend.app:app
```

Set this Render environment variable:

``` text
BUGAI_DEMO_MODE=1
```

Use the demo repository for changes intended for the public deployment.
Keep the original full project and its Git history separate.

## Troubleshooting

### The service is slow on its first request

A free hosted instance may be sleeping. Wait for it to wake, then retry
`/api/health`.

### FAISS is unavailable

This is expected in lightweight demo mode. Check `BUGAI_DEMO_MODE` if
you intended to run the demo.

### Retrieval returns unrelated historical defects

The demo dataset is small and retrieval is lexical. Treat low scores as
weak candidates, not evidence. Use relevance filtering and avoid
labeling low-relevance records as evidence-supported recommendations.

### The API returns an error

-   Check Render Events and Logs.
-   Verify the build and start commands.
-   Check the JSON request schema in `backend/app.py`.
-   Confirm the sample dataset is included in the deployed repository.
-   Test `/api/health` before `/api/analyze`.

### Python import or dependency errors

Activate the correct virtual environment and reinstall dependencies:

``` bash
python -m pip install -r requirements.txt
python -m py_compile backend/app.py
```

## Security and responsible use

-   Never commit API keys, passwords, private tokens, or production
    credentials.
-   Do not submit confidential source code or sensitive logs to a public
    demo unless authorized.
-   Validate recommendations before changing production code.
-   Keep debug mode disabled in production.
-   Configure authentication, authorization, rate limiting, input
    validation, and data retention before exposing the service to real
    users.
-   Use a separate demo dataset and repository for public
    demonstrations.

## Future improvements

-   Add relevance thresholds and a clear "no sufficiently relevant
    evidence found" outcome.
-   Distinguish nearest candidates from confirmed duplicate/related
    classifications.
-   Ensure remediation labels accurately distinguish historical evidence
    from agent reasoning.
-   Add automated tests for duplicate, related, unrelated, and
    insufficient-evidence cases.
-   Expand dataset quality checks and end-to-end frontend testing.
-   Track latency, errors, retrieval quality, and agent outcomes.

## License

Add the license and attribution terms that apply to this project and its
datasets. Do not assume that imported defect datasets or third-party
components share the application's license.
