# MatchLedger architecture

The application coordinates specialized workers through LangGraph. A vision model reads documents; validated matching and deterministic reconciliation produce an explainable result for a person to review. The final verified configuration uses `gpt-4.1-mini`, `extract-v5`, and deterministic matching/review.

```mermaid
flowchart TD
    A[Upload PO invoice and receipts] --> B[Archive originals and create case revision]
    B --> C[AI extraction and field validation]
    C --> D{Extraction acceptable}
    D -- Yes --> E[Exact and cleaned description matching]
    D -- No --> H[Human attention or eligible extraction retry]
    E --> F{All lines matched}
    F -- No --> H
    F -- Yes --> G[Deterministic reconciliation]
    G --> I[Deterministic boundary review]
    I --> J{Unresolved findings}
    J -- No --> K[Ready for human review]
    J -- Yes --> H
    H --> L[Supported source change or scan verification]
    L --> B
```

The diagram summarizes the user workflow rather than literal LangGraph node names. Scan verification creates a revision from verified fields and reruns downstream checks without another model call. Incomplete extraction retries re-read the archived files. An unresolved match cannot be approved manually in the current GUI.

## Components and decisions

| Component | Input and responsibility | Implementation |
|---|---|---|
| Dashboard and API | Accept files, present findings, collect confirmed staff actions | `src/web/` |
| Extraction | Read page images/text, return typed fields, flag missing or unsupported evidence | `src/extraction/`, `src/extraction_adapter.py` |
| Matching | Link invoice/receipt lines to PO candidates; reject explicit identity conflicts and uncertainty | `src/matching.py`, optional `src/llm_matcher.py` |
| Reconciliation | Compare agreed price, invoiced quantity and delivered quantity; retain calculation references | `procurement_recon/`, `src/reconciliation_adapter.py` |
| Orchestration and review | Validate same-case/same-revision handoffs, route failures and audit coverage | `src/graph.py`, `src/contracts.py`, `src/integrated_workers.py` |
| Persistence and human review | Archive original bytes, validate revisions, preserve history and scan confirmations | `src/document_cases.py`, `src/case_store.py`, `src/scan_review.py` |

## What uses AI

The verified live workflow calls a vision-capable model for extraction. Python controls the allowed schema, evidence checks, arithmetic, workflow routing and permissions. The optional Anthropic semantic matcher is an additional AI capability, not part of the December 3 verified configuration. Sample mode substitutes predefined extracted records and makes no extraction-model calls. The review worker is deterministic, not a separate LLM judge.

## State and source provenance

Each saved case has an identifier and revision. Every source addition/replacement archives file bytes under their content hash. Replacements retire an active document without deleting its original. Optimistic version checks reject stale updates. SQLite stores case-level state/history; this implementation is not node-level LangGraph checkpointing. Documents are re-extracted on source-document changes, so a later model call can expose a new extraction problem even for an unchanged source.

Incomplete-extraction retries retain the failed revision and rerun checks. They cannot clear scan-verification notices or reconciliation findings by approval. Human scan verification records the staff member, reason and confirmation. Persistent data is local to the checkout or Docker named volume and is excluded from Git.

## Current boundaries

One active PO, one active invoice and up to three receipts; one operator/run at a time. The GUI provides no PO replacement, uncertain-match approval, payment execution or production authentication. Registered suppliers and compatible units are required; unsupported cases pause. Explicit SKU and numeric product-identity conflicts veto matches. Accepted fuzzy matches can reach reconciliation without separate manual approval, but are still subject to these checks and final human review.

See [final verification](FINAL_VERIFICATION.md) for measured behavior and [Docker setup](DOCKER_QUICKSTART.md) for reproducibility.
