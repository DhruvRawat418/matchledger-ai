# MatchLedger AI

MatchLedger helps an accounts-payable reviewer compare a purchase order, an invoice, and delivery receipts. It extracts document fields with a vision-capable AI model, matches product lines, calculates supported and unsupported billing, and records source-document corrections in a persistent dashboard.

**Checks passed means ready for human review, not approval to pay.** The application does not execute payments.

## Start here

The assembled project is on **`Dhruv-integration`**. Until the team merges the final version, clone this branch:

```bash
git clone --branch Dhruv-integration https://github.com/DhruvRawat418/matchledger-ai.git
cd matchledger-ai
```

For an existing clone, save your local work before switching branches. The report remains a team-review draft; see the [submission checklist](docs/SUBMISSION_CHECKLIST.md) for outstanding submission items.

### 1. Run the bundled demo with Docker

Install and open Docker Desktop. From the repository root:

```bash
docker compose up --build -d --wait
```

Open [http://127.0.0.1:8002](http://127.0.0.1:8002).

A fresh checkout starts in **sample mode** without an API key. It recognizes only the bundled sample PDFs and uses their predefined extracted records. Matching, reconciliation, review gates, and persistence run normally. **Sample mode does not demonstrate AI extraction.** If you already have a `.env`, its settings may select live mode instead; check the sidebar.

### 2. Try the two evaluation scenarios

Use a new case name each time. The dashboard supplies the sample files; no manual file-path configuration is required.

| Scenario | Steps | Expected result |
|---|---|---|
| Clean case | New case → Clean case → Use these files → Run checks | $512.50 billed and supported; $0 unsupported; checks passed |
| Discrepancy, initial | New case → Price mismatch and missing delivery → Use these files → Run checks | $340 billed; $255 supported; $85 unsupported |
| Discrepancy, delivery resolved | Add receipt → choose the offered sample receipt → enter staff name/reason and confirm | $340 billed; $306 supported; $34 unsupported |
| Discrepancy, price resolved | Replace invoice → choose the offered corrected invoice → enter staff name/reason and confirm | $306 billed and supported; $0 unsupported; checks passed |

The original invoice remains accessible as **Replaced**. Refresh or restart the container to inspect the saved revision history. Full instructions, including scan verification, are in [Dashboard checks](docs/DASHBOARD_CHECKLIST.md).

### 3. Enable actual AI extraction

If `.env` does not exist, copy `.env.example` to `.env`. If it already exists, edit it without overwriting your keys. Set:

```dotenv
MATCHLEDGER_UI_MODE=live
MATCHLEDGER_PROVIDER=openai
MATCHLEDGER_MODEL=gpt-4.1-mini
MATCHLEDGER_PROMPT=extract-v5
OPENAI_API_KEY=your-own-key
```

Leave `MATCHLEDGER_MATCH_MODEL` empty for the verified deterministic-matching configuration. Then run:

```bash
docker compose up --build -d --force-recreate --wait
```

Confirm the sidebar says **Live extraction**, then create fresh cases using the same sample PDFs. The model reads the uploaded documents; expected fixture values are not supplied to it. Live calls require internet access and consume the configured provider's credits. Keep `.env` private; it is excluded from Git and the image build.

The extraction adapters also support Anthropic and Gemini, but the December 3 results below apply only to `gpt-4.1-mini` with `extract-v5`. Optional semantic matching uses a separately configured Anthropic model and was not enabled in these final live checks.

### Docker operations

```bash
docker compose ps
docker compose restart web
docker compose down
```

The named `cases` volume retains uploaded documents and saved cases. Do not use `docker compose down -v` unless you intend to delete that data. Local Python and Docker keep separate databases. See [Docker quickstart](docs/DOCKER_QUICKSTART.md) for configuration and troubleshooting.

## How it works

1. **Extract:** a vision model transcribes PDFs/images into a structured schema; Python validates fields, source evidence, and document references.
2. **Match:** exact and cleaned-description matching identifies purchase-order lines. Explicit identity conflicts and unresolved candidates pause the workflow. Optional semantic matching is separate.
3. **Reconcile:** deterministic calculations compare quantities and agreed prices, using the accepted line identities and retaining source references.
4. **Review:** a deterministic boundary audit checks the result. This stage is not an LLM adversarial reviewer.
5. **Human oversight:** staff inspect findings, add a genuine receipt, replace an invoice, or verify scanned fields. Revisions and source documents are retained.

LangGraph coordinates the stages in Python; neither LangGraph Studio nor a LangSmith account is required. SQLite persists case revisions at the application level, not via node-level LangGraph checkpoints. See [Architecture](docs/ARCHITECTURE.md) and [Data contracts](docs/DATA_CONTRACTS.md).

## Verified results and limitations

December 3 verification of the local integration changes:

- **400 automated tests passed** locally and in a fresh Linux Docker test image.
- Live clean and three-step discrepancy workflows produced the amounts above.
- Docker restart preserved history and all original/replacement source PDFs.
- One extraction evaluation pass over 26 synthetic documents per format yielded **99.73% field accuracy for text-layer PDFs** and **95.89% for image-only scans**.
- **All scans required human verification.** Zero silent-error documents in that scan run reflects this review gate, not perfect extraction.

These are development-set measurements, not an independent held-out benchmark or a guarantee for new documents. [Final verification](docs/FINAL_VERIFICATION.md) records failures, prompt changes, methodology, raw evidence, and remaining checks.

Current scope: one active PO, one active invoice, and one to three receipts per case; files up to 20 MB; supported PDF/PNG/JPEG inputs; suppliers must resolve through the configured directory in `demo/upload_manifest.json`. Unknown suppliers or incompatible/missing fields may require review. The GUI supports receipt addition and invoice replacement, but not PO replacement or manual approval of uncertain matches. It does not provide production authentication, multi-user coordination, unit conversion, ERP integration, or payment execution.

Scanned documents must be compared field by field with the original. For a missing/failed text extraction, **Run again** is available only for eligible extraction failures; it preserves the failed revision and reruns checks. It does not waive review findings. This is a local, single-operator prototype using synthetic evaluation data.

## Run without Docker

Python **3.12 is recommended** to match the container. From the repository root:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-dev.txt
python -m uvicorn src.web.app:app --host 127.0.0.1 --port 8000
```

On Windows PowerShell, use `py -3.12 -m venv .venv` and activate with `.venv\Scripts\Activate.ps1`. Open [http://127.0.0.1:8000](http://127.0.0.1:8000). Configure `.env` as above for live extraction, or set `MATCHLEDGER_UI_MODE=sample` for bundled samples. Windows execution has not been verified by the December 3 checks.

## Tests and evidence

```bash
python -m pytest -q
```

Or, without a local Python environment:

```bash
docker build --target test -t matchledger-ai:test .
docker run --rm matchledger-ai:test
```

Automated tests use scripted model replies and deterministic fixtures; passing them is not a live-model accuracy measurement. Live evaluation commands and results are in [Final verification](docs/FINAL_VERIFICATION.md).

## Report and submission materials

Review the [eight-page report draft](docs/submission/MatchLedger_Report_Draft.pdf) or its [editable Word version](docs/submission/MatchLedger_Report_Draft.docx), plus the [AI-use disclosure](docs/AI_USE_DISCLOSURE.md). The team must confirm contributions and individual AI-tool details before submission. Each student still needs their own reflection; the [guide](docs/submission/INDIVIDUAL_REFLECTION_GUIDE.md) is not a completed personal statement.

## Project guide

| Location | Purpose |
|---|---|
| `src/graph.py`, `src/contracts.py` | Workflow routing and validated handoffs |
| `src/extraction/` | Model adapters, versioned prompts, extraction checks and evaluation |
| `src/matching.py`, `src/llm_matcher.py` | Deterministic and optional semantic matching |
| `procurement_recon/`, `src/reconciliation_adapter.py` | Reconciliation engine and integration adapter |
| `src/document_cases.py`, `src/case_store.py`, `src/scan_review.py` | Persistent revisions, document changes and scan review |
| `src/web/` | Dashboard, API and source-document access |
| `eval/`, `demo/` | Synthetic records, rendered documents and demo commands |
| `tests/` | Automated regression checks |
| `docs/evaluation/2026-12-03/` | Recorded synthetic evaluation evidence |

For submission packaging and outstanding team-authored materials, use [Submission checklist](docs/SUBMISSION_CHECKLIST.md). Do not include API keys, runtime databases, real business documents, or virtual environments in the submission.
