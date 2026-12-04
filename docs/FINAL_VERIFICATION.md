# Final verification — December 3, 2026

These checks were performed on the local `Dhruv-integration` working tree based on commit `080bafe`, including the uncommitted fixes described below. They do not certify an unchanged remote branch or a production deployment.

## Automated checks

- Local Python 3.14: **400 passed**. Seventeen third-party LangSmith deprecation warnings remain.
- Fresh Docker test image, Python 3.12 on Linux ARM64: **400 passed**.
- Docker runtime image built and started successfully on Apple Silicon.
- Intel/Windows and another person's clean-machine setup have not been verified here.

## Live Docker workflow

Actual synthetic PDFs were uploaded through the web application's HTTP API, using OpenAI `gpt-4.1-mini`, prompt `extract-v5`, and deterministic matching/review. This is live extraction, not sample-mode fixture extraction. These are API-level workflow checks, not a new visual browser review.

| Case / step | Billed | Supported | Unsupported | Outcome |
|---|---:|---:|---:|---|
| Clean case 101 | $512.50 | $512.50 | $0.00 | Ready for human review |
| Case 102, original documents | $340.00 | $255.00 | $85.00 | Needs correction |
| Add receipt for remaining 10 paper units | $340.00 | $306.00 | $34.00 | Needs correction |
| Replace invoice with corrected unit price | $306.00 | $306.00 | $0.00 | Ready for human review |

Fresh final-prompt case IDs: `v5-live-clean-dec03` and `v5-live-resolution-dec03`. They are stored in the separate Docker test volume `matchledger-live-final-dec03`. Restart preserved the complete final case and all three revisions. All five original/additional/replacement PDF endpoints returned valid PDFs, including the retired invoice. A stale retry request returned HTTP 400 and left the case unchanged.

The original Compose application retains its own saved-case volume. Upgrading its code does not automatically reprocess old cases.

## Failures discovered and changes made

1. Prompt v3 sometimes copied an uppercase product description into `sku`. The true PO SKU then conflicted, correctly preventing matching. Prompt v4 clarified separately identifiable SKU fields. The strict SKU conflict guard was not weakened.
2. During a v4 document-change run, the model omitted the PO's own header reference. A retry reproduced this failure. Prompt v5 explicitly distinguishes the document's own header number from a referenced PO number. A subsequent retry recovered the case; the original failures remain in its revision history. A separate fresh v5 workflow then passed all three steps without a retry.
3. Incomplete extraction previously had no retry action. A limited retry now permits `missing_value`, `po_link_unresolved`, and `extraction_failed` issues at the extraction-only stage. It preserves the failed state, increments the revision, records a retry event, checks archived file fingerprints and reruns every stage. It does not override scan review, uncertain matching or reconciliation findings. Five additional regression cases cover recovery/history, stale requests and prohibited review bypasses.

## Extraction evaluation

One pass per prompt and document format, 26 documents per pass. Model: `gpt-4.1-mini`; supplier list and declared document types were supplied. The same existing synthetic dataset was used during iteration; **these are development-set results, not an independent held-out benchmark**. Model responses can vary on repeat runs. There was no model comparison.

| Prompt / format | Field accuracy | Extraction failure rate | Documents flagged for review | Silent-error documents reported |
|---|---:|---:|---:|---:|
| v4 / text-layer PDFs | 99.45% | 0% | 19.23% | 0 |
| v4 / image-only scans | 95.34% | 0% | 100% | 0 |
| v5 / text-layer PDFs | 99.73% | 0% | 19.23% | 0 |
| v5 / image-only scans | 95.89% | 0% | 100% | 0 |

**Field accuracy is not document accuracy or end-to-end success rate.** Scan errors remain, including description and unit-price errors. Zero silent-error documents for scans reflects the mandatory `evidence_unverified` review gate; it does not mean the extracted fields were all correct. Staff must compare every scan field with the source before confirming. This session evaluated scan extraction and existing automated verification tests; it did not perform a fresh manual scan review in the browser.

Machine-readable summaries, per-field errors, full synthetic evaluation records and live workflow outcomes are in [evaluation/2026-12-03](evaluation/2026-12-03/). The v4 and v5 directories preserve their respective runs. Historical v3 results must retain their original labels in the report.

Reproduce the final text-PDF evaluation from the repository root with a configured private `.env`:

```bash
MATCHLEDGER_PROVIDER=openai MATCHLEDGER_MODEL=gpt-4.1-mini MATCHLEDGER_PROMPT=extract-v5 \
python -m src.extraction.evaluate --cases eval/extraction_cases --files eval/rendered \
  --suppliers eval/rendered/suppliers.json --layouts eval/rendered/layouts.csv --declare-type --repeat 1
```

For image-only scans, replace `--files eval/rendered` with `--files eval/rendered-scan`. These commands call the provider and incur usage charges. Saved evaluation evidence can be inspected without an API key.

## Remaining submission work

- Team-review the updated README, report draft and AI-use disclosure against the submitted code and individual contributions.
- Include the required AI-use disclosure, individual reflections, and narrated demo.
- Complete the team's final visual dashboard check and, if possible, another-machine Docker check.
- Commit and push the reviewed integration changes, then merge the intended final branch into main. These checks alone do not perform that publication.

“Ready for human review” is not approval for payment. This prototype does not execute payments.
