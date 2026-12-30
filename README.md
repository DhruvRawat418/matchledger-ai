# MatchLedger AI

[![Tests](https://github.com/DhruvRawat418/matchledger-ai/actions/workflows/tests.yml/badge.svg)](https://github.com/DhruvRawat418/matchledger-ai/actions/workflows/tests.yml)

MatchLedger helps accounts payable teams answer a simple question before paying an invoice. **How much of the bill can we verify against the purchase order and delivery receipts?**

A vision model reads the documents in live mode. Python checks line items and calculates the amounts. Reviewers can trace a discrepancy back to its source and see how a new receipt or corrected invoice changes the result. The final decision stays with a person.

[Watch the three-minute demo](https://github.com/user-attachments/assets/367b477f-5f64-4d13-ad52-38c4a82be71f) · [Run locally](#quickstart) · [Architecture](#architecture) · [Evaluation](#evaluation) · [Team contributions](#team-contributions)

## From an $85 discrepancy to a corrected invoice

In the bundled case PO-3002, the supplier billed 40 units of paper at $5.95 each. The order specified $5.10 and the first receipt covered only 30 units.

| Evidence on file | Invoice total | Supported | Unsupported |
|---|---:|---:|---:|
| Original invoice and first receipt | $340 | $255 | **$85** |
| Second receipt confirms the last 10 units | $340 | $306 | **$34** |
| Corrected invoice uses the agreed price | $306 | $306 | **$0** |

The second receipt accounts for **$51** at the agreed price. That leaves **$34** in excess charges across all 40 units. Replacing the invoice resolves the price difference. The reviewer can still open the original invoice and inspect all three revisions.

![Corrected case with $306 billed, $0 unsupported, and the original invoice marked Replaced](docs/figures/resolved.png)

<details>
<summary>See the upload screen and an example of a blocked calculation</summary>

![Upload screen with separate fields for a purchase order, invoice and delivery receipts](docs/figures/upload.png)

In the earlier recorded demo, one item could not be matched. The dashboard withheld totals and showed a dash for the unknown amount. The table above follows the [December 3 verification run](docs/FINAL_VERIFICATION.md). All screenshots are from the earlier recording.

![Review gate showing an unmatched line and withholding totals](docs/figures/discrepancy.png)

</details>

## Quickstart

```bash
git clone https://github.com/DhruvRawat418/matchledger-ai.git
cd matchledger-ai
```

### 1. Run the bundled demo with Docker

Install and open Docker Desktop. From the repository root, run the following commands.

```bash
docker compose up --build -d --wait
```

Open [http://127.0.0.1:8002](http://127.0.0.1:8002).

A fresh checkout starts in **sample mode** without an API key. It recognizes only the bundled sample PDFs and uses their predefined extracted records. Matching, reconciliation, review gates, and persistence run normally. **Sample mode does not demonstrate AI extraction.** If you already have a `.env`, its settings may select live mode instead. Check the sidebar.

### 2. Try the two evaluation scenarios

Use a new case name each time. The dashboard supplies the sample files. No manual file-path configuration is required.

| Scenario | Steps | Expected result |
|---|---|---|
| Clean case | New case → Clean case → Use these files → Run checks | $512.50 billed and supported. $0 unsupported. Checks passed |
| Discrepancy, initial | New case → Price mismatch and missing delivery → Use these files → Run checks | $340 billed. $255 supported. $85 unsupported |
| Discrepancy, delivery resolved | Add receipt → choose the offered sample receipt → enter staff name/reason and confirm | $340 billed. $306 supported. $34 unsupported |
| Discrepancy, price resolved | Replace invoice → choose the offered corrected invoice → enter staff name/reason and confirm | $306 billed and supported. $0 unsupported. Checks passed |

The original invoice remains accessible as **Replaced**. Refresh or restart the container to inspect the saved revision history. Full instructions, including scan verification, are in [Dashboard checks](docs/DASHBOARD_CHECKLIST.md).

### 3. Optional live extraction

If `.env` does not exist, copy `.env.example` to `.env`. If it already exists, edit it without overwriting your keys. Use these settings.

```dotenv
MATCHLEDGER_UI_MODE=live
MATCHLEDGER_PROVIDER=openai
MATCHLEDGER_MODEL=gpt-4.1-mini
MATCHLEDGER_PROMPT=extract-v5
OPENAI_API_KEY=your-own-key
```

Leave `MATCHLEDGER_MATCH_MODEL` empty for the verified deterministic-matching configuration. Recreate the container to apply the settings.

```bash
docker compose up --build -d --force-recreate --wait
```

Confirm the sidebar says **Live extraction**, then create fresh cases using the same sample PDFs. The model reads the uploaded documents. Expected fixture values are not supplied to it. Live calls require internet access and consume the configured provider's credits. Keep `.env` private. It is excluded from Git and the image build.

The extraction adapters also support Anthropic and Gemini, but the December 3 results below apply only to `gpt-4.1-mini` with `extract-v5`. Optional semantic matching uses a separately configured Anthropic model and was not enabled in these final live checks.

### Docker operations

```bash
docker compose ps
docker compose restart web
docker compose down
```

The named `cases` volume retains uploaded documents and saved cases. Do not use `docker compose down -v` unless you intend to delete that data. Local Python and Docker keep separate databases. See [Docker quickstart](docs/DOCKER_QUICKSTART.md) for configuration and troubleshooting.

## Architecture

![Workflow from input documents through extraction, matching, reconciliation and human review](docs/figures/architecture.png)

1. **Extract and validate.** In live mode, a vision model reads each document. Python validates the structured fields, source evidence and document references. Scans require field-by-field verification.
2. **Match lines.** The matcher uses identifiers and normalized descriptions. Conflicting identities or unresolved candidates stop the calculation.
3. **Reconcile.** Decimal arithmetic compares invoiced quantities and prices with the order and receipts. A separate consistency check verifies the result before it reaches the reviewer.
4. **Record corrections.** A source change starts a new revision and reruns the workflow. SQLite stores case history and the file archive retains the source documents.

[LangGraph workflow](src/graph.py) · [Data contracts](src/contracts.py) · [System design](docs/ARCHITECTURE.md) · [Saved cases](docs/SAVED_CASES.md)

## Evaluation

The team tested the local integration on December 3, 2026. The [verification report](docs/FINAL_VERIFICATION.md) records the exact configuration, failed attempts and prompt changes.

| Input format | Synthetic documents | Field accuracy |
|---|---:|---:|
| PDFs with a text layer | 26 | 99.73% |
| Image-only scans | 26 | 95.89% |

These figures come from one pass per format on the development set. They do not establish accuracy on unseen suppliers. **Every scan required human verification**, so the absence of silent errors in that run reflects the review policy.

The live workflow checks reproduced the clean case and the three revisions above. After a Docker restart, the case history and all five source PDFs were still accessible.

## Scope and limitations

Each case supports one active PO, one active invoice and one to three receipts. Upload PDF, PNG or JPEG files up to 20 MB each. Suppliers must resolve through the directory in `demo/upload_manifest.json`. Unknown suppliers or incompatible/missing fields may require review. The GUI supports receipt addition and invoice replacement, but not PO replacement or manual approval of uncertain matches. It does not provide production authentication, multi-user coordination, unit conversion, ERP integration, or payment execution.

Scanned documents must be compared field by field with the original. For a missing/failed text extraction, **Run again** is available only for eligible extraction failures. It preserves the failed revision and reruns checks. It does not waive review findings. This is a local, single-operator prototype using synthetic evaluation data.

## Run without Docker

Python **3.12 is recommended** to match the container. From the repository root, run the following commands.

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

You can also run the suite in Docker.

```bash
docker build --target test -t matchledger-ai:test .
docker run --rm matchledger-ai:test
```

Automated tests use scripted model replies and deterministic fixtures. Passing them is not a live-model accuracy measurement. Live evaluation commands and results are in [Final verification](docs/FINAL_VERIFICATION.md).

## Team contributions

This academic team project combined several independently developed components.

- **Dhruv Rawat** built the [shared contracts](https://github.com/DhruvRawat418/matchledger-ai/commit/d4b0e39709dc01f02bdaf441e267b123f5846e22) and [LangGraph workflow](https://github.com/DhruvRawat418/matchledger-ai/commit/66e5e1afb70efe4ca1ac074a02ec8f0fb0bfd0a0), [integrated the team’s components and review gates](https://github.com/DhruvRawat418/matchledger-ai/commit/f531cb03f6545494b28181b12cc763c5a7ec0d6f), and connected [saved corrections](https://github.com/DhruvRawat418/matchledger-ai/commit/0a6eb64a578c9dff3bb7ec608d51e3f3e2ae0fdb) and [scan review to the dashboard](https://github.com/DhruvRawat418/matchledger-ai/commit/080bafe16d8189f1d741b52efa575e73cd85809b).
- **Abdullah Almamoon** developed document extraction, **Jijuan (jxu286)** worked on line matching, **Matthew Suruadji** built the reconciliation engine, and **maiaschlesiger** built the [initial web app](https://github.com/DhruvRawat418/matchledger-ai/commit/2dd47877cf9c0df79f4a68b317710502c3577ab4).

[Integration history](docs/INTEGRATION.md) · [AI-use disclosure](docs/AI_USE_DISCLOSURE.md) · [Course submission checklist](docs/SUBMISSION_CHECKLIST.md)
