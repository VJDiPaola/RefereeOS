# RefereeOS

**First place, Scientific Track · AG2 Hackathon · May 2026**

I built a Python and React tool that helps scientific reviewers check a paper’s results. It connects claims to evidence, reruns a calculation when the supporting files are available, and gives the reviewer a short list of questions for the authors.

[Read the sample review](examples/sample_reviewer_packet.md#reproducibility-receipt) · [See the case study](https://teamvince.com/refereeos) · [Run locally](#setup)

## One claim, two numbers

The sample paper reports a **macro F1 score of 0.91**. Rerunning the supplied calculation gives **0.77**. The reviewer can see the command, the output and the exact claim to question. Did the authors use a different data split or preprocessing step?

You can reproduce the second number with Python alone, from the repository root.

```bash
python backend/fixtures/reproduce_metric.py backend/fixtures/results_suspicious.csv
# macro_f1=0.77
```

These are synthetic examples. The reviewer investigates the discrepancy and a human editor makes the publication decision.

## Screenshots

| Review workspace | Reviewer packet |
| --- | --- |
| ![RefereeOS dashboard review workspace](docs/assets/screenshots/refereeos-dashboard-01.png) | ![RefereeOS reviewer packet and evidence board](docs/assets/screenshots/refereeos-dashboard-02.png) |

## How it works

A FastAPI backend connects six review stages to the [React workspace](frontend/src/components/EvidenceBoard.tsx). They share a single [evidence board](examples/sample_evidence_board.json), so a reviewer can follow a concern back to the claim that triggered it.

- **Read the manuscript.** The [orchestrator](backend/agents/orchestrator.py) extracts claims, checks methods and related work, and flags text that tries to steer the review.
- **Check a result.** The [Daytona runner](backend/repro/daytona_runner.py) isolates uploaded code. If an upload lacks the necessary files, the workflow records `not_run`. It never substitutes the sample data.
- **Prepare the review.** A deterministic process assembles the [reviewer packet](examples/sample_reviewer_packet.md). Optional AG2 and Gemini synthesis adds an area-chair assessment. [Tests](tests/test_orchestrator.py) cover mismatches, missing files and fallback behavior.

## Architecture

```mermaid
flowchart LR
    U["Reviewer or editor"] --> A["Upload manuscript or choose fixture"]
    A --> B["FastAPI analysis endpoint"]
    B --> C["Parser and prompt-injection scanner"]
    C --> D[("Shared evidence board JSON")]

    subgraph WORKFLOW["Review workflow"]
        E["Intake extracts paper profile and claims"]
        F["Methods/statistics flags design risks"]
        G["Integrity records prompt-injection findings"]
        H["Novelty attaches related-work risks"]
        I["Reproducibility prepares executable probe"]
        L["Area chair packet synthesis"]
    end

    D --> E --> D
    D --> F --> D
    D --> G --> D
    D --> H --> D
    D --> I

    I --> J["Daytona sandbox"]
    J --> K["Run uploaded or fixture metric script"]
    K --> O["OpenAI GPT-5.5 interprets receipt"]
    O --> D
    D --> N["Optional AG2 + Gemini synthesis"]
    N --> L
    D --> L --> M["Reviewer packet and dashboard"]
```

## Setup

Use Python 3.13 and Node.js 22.12 or newer for the full app. The commands below use PowerShell.

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -U pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
npm ci --prefix frontend
```

For the built-in examples, you can start without provider credentials. For sandbox execution or model assistance, copy [`.env.example`](.env.example) to `.env.local`. Configure only the services you intend to use.

```txt
DAYTONA_API_KEY=...
OPENAI_API_KEY=...
OPENAI_MODEL=gpt-5.5
REFEREEOS_PASS_OPENAI_KEY_TO_DAYTONA=false
REFEREEOS_ENABLE_AG2_LLM=false
GEMINI_MODEL=gemini-3.1-pro-preview
GEMINI_API_KEY=...
```

Keep `REFEREEOS_PASS_OPENAI_KEY_TO_DAYTONA=false` to leave the local OpenAI key out of the sandbox.
Set `REFEREEOS_ENABLE_AG2_LLM=true` to opt into AG2 and Gemini. The evidence board identifies which synthesis path ran.

## Run locally

Start the API in the first terminal.

```powershell
.\.venv\Scripts\python.exe -m uvicorn backend.app:app --reload --host 127.0.0.1 --port 8000
```

Alternatively, use the root launcher.

```powershell
.\.venv\Scripts\python.exe main.py
```

Start the frontend in a second terminal.

```powershell
npm --prefix frontend run dev
```

Open [the review workspace](http://127.0.0.1:5173).

The optional preflight checks the configured Daytona and OpenAI services.

```powershell
.\.venv\Scripts\python.exe scripts\preflight_demo.py
```

## Demo flow

Run **Suspicious/adversarial paper** and inspect the flagged instructions, claim links and reproduction record. Then run **Clean computational paper** as a control.

| Built-in example | Reported | Recalculated | Review status |
| --- | ---: | ---: | --- |
| Suspicious | 0.91 | 0.77 | Possible integrity issue |
| Clean | 0.87 | 0.87 | Ready for human review |

Check the provider field in the receipt. Built-in examples can use a labeled local fallback when Daytona is unavailable. With the relevant credentials enabled, the workflow can also show a sandbox run and an OpenAI interpretation.

## Check an uploaded paper

To check your own result, upload the following files and value.

- a manuscript: `.pdf`, `.md`, or `.txt`
- an artifact CSV
- a Python metric script
- the reported metric value

The script runs inside Daytona and should print a metric in one of these formats.

```txt
macro_f1=0.87
metric=0.87
observed_result=0.87
```

For custom uploaded scripts, RefereeOS does not run a local fallback. If Daytona fails, the receipt is marked inconclusive instead of executing arbitrary uploaded code locally.

## LaTeX input

The API accepts LaTeX sources for prototype stress testing.

- `arxiv_id`: fetches `https://arxiv.org/e-print/{id}` and converts the source package.
- `latex_archive`: accepts `.tex`, `.zip`, `.tar`, `.tar.gz`, `.tgz`, or `.tex.gz` uploads.
- `latex_force_compile=true`: skips fast conversion and tries the Daytona compile fallback.

LaTeX runs without an uploaded CSV/script artifact get a `not_run` reproducibility receipt instead of borrowing fixture artifacts. To evaluate a list of papers, run the batch script.

```powershell
.\.venv\Scripts\python.exe scripts\latex_viability_eval.py --ids-file ids.txt --output outputs\latex_viability.json
```

## API

- `POST /api/analyze`
- `GET /api/runs/{run_id}`
- `GET /api/runs/{run_id}/packet`
- `GET /api/runs/{run_id}/evidence-board`
- `GET /api/fixtures`
- `GET /api/health`

## Validation

Install test dependencies.

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
```

Run the frontend checks.

```powershell
npm run lint
npm run build
```

Run the backend tests.

```powershell
.\.venv\Scripts\python.exe -m pytest
```

## Examples

The [sample board](examples/sample_evidence_board.json) shows the underlying records. The [reviewer packet](examples/sample_reviewer_packet.md) shows the same run in a form an editor can read. Git ignores generated output under `outputs/`.

## Known limitations

This public prototype checks one calculation at a time. PDF extraction can miss section boundaries, and the related-work stage uses prepared examples. The results do not establish novelty, misconduct or publication readiness.

## Research contact

Researchers interested in peer review infrastructure, reproducibility triage, or adversarial manuscript screening are welcome to [open a GitHub Issue](https://github.com/VJDiPaola/RefereeOS/issues).

## Credits

- AG2 for multi-agent orchestration
- Daytona for sandbox execution
- OpenAI GPT-5.5 for optional interpretation of the rerun
- FastAPI and Uvicorn for the Python API
- PyMuPDF for PDF text extraction
- Vite, React and Lucide for the dashboard
