# MatchLedger AI Technical Project Report

ENMGT 5405 AI • Team 7 • December 3 2026

Dhruv Rawat, Abdullah Almamoon, Matthew Suruadji, Jijuan Xu, Maia Schlesiger

## 1 Problem and project outcome

MatchLedger is a local procurement and invoice reconciliation assistant for an accounts-payable reviewer. It compares one purchase order, one active invoice, and delivery receipts to identify billing that is not supported by the agreed price or recorded deliveries. The prototype combines AI document extraction with deterministic matching, arithmetic, review gates, and a persistent web dashboard. Its output is a case ready for human review or a case that needs attention. It does not authorize or execute payments.

The practical problem is that documents describing the same transaction often use different layouts and product descriptions. A purchase order may contain a supplier SKU while an invoice contains an abbreviated description. Deliveries can arrive in parts, and a supplier can issue a replacement invoice. A reviewer must establish product identity, determine which sources are current, and distinguish an extraction error from a genuine commercial discrepancy. A dashboard that only summarizes text would not establish these relationships or protect against stale results.

AI is appropriate for reading variable document layouts and transcribing fields from page images. Rules are appropriate for validating the resulting structure, checking explicit identity conflicts, calculating amounts, and deciding whether evidence is sufficient to proceed. We therefore use a vision-capable language model for extraction, with typed handoffs and deterministic controls around it. Optional semantic matching is implemented, but the final verified configuration uses deterministic matching. The review stage is also deterministic; it is not a separate language-model judge.

The final verification produced a clean result of $512.50 fully supported. A discrepancy scenario began with $85 unsupported, fell to $34 after a missing delivery was documented, and reached $0 after a corrected invoice was supplied. All 400 automated tests passed locally and in Docker. These outcomes demonstrate the supported prototype workflow; they do not establish accuracy across arbitrary suppliers or production documents.

Our scope is intentionally bounded: one active PO, one active invoice, and one to three receipts per case. Evaluation data is synthetic. The application runs for one operator at a time and has no production authentication or ERP integration. Unknown suppliers, missing fields, uncertain matches, and unsupported evidence may pause processing. This boundary makes the system demonstrable and auditable without treating an uncertain model output as financial authority.

<!-- page -->
## 2 Architecture and AI design

The application uses LangGraph to coordinate extraction, matching, reconciliation, and review. Workers exchange validated contracts carrying case and revision identifiers. The graph validates each handoff and stops the current run when a blocking condition appears. A new source-document revision reruns the workflow; the application does not allow an earlier clean result to stand in for a later incomplete run.

![Workflow and human review boundaries](../figures/architecture.png)

The extraction worker receives rendered page images and, where present, a PDF text layer as a reading aid. It returns structured document fields and line-level source references. Python normalizes values, validates types, checks evidence, and resolves the printed PO reference against the uploaded PO. The model cannot supply workflow identifiers or directly approve a case.

Matching first uses exact identifiers and descriptions, then agreed cleaning and similarity rules. Explicit SKU conflicts and conflicting numeric product attributes veto candidates. Ambiguity remains visible. A separately configurable Anthropic matcher can reason over bounded candidates, but was not enabled in the December 3 live checks. Validated non-exact matches can reach reconciliation without a separate manual approval step, so the identity guards and final review boundary remain important.

Reconciliation uses the accepted PO-line identities to compare quantities and prices. An adapter preserves the original source descriptions, evidence, and matching method while translating data into the calculation engine. The final review worker checks workflow boundaries and result consistency. The system is therefore a semi-autonomous, orchestrated workflow with human oversight, rather than a collection of unrestricted conversational agents.

LangGraph runs as a Python library; Studio and LangSmith are not required. FastAPI serves the dashboard and API. SQLite stores saved cases and revisions. This persistence is implemented at the application level, not as node-level LangGraph checkpointing. The architecture deliberately keeps model interpretation separate from arithmetic, state transitions, and the decision to seek human attention.

<!-- page -->
## 3 Implementation and human oversight

The web application accepts PDF, PNG, and JPEG uploads, with a 20 MB per-file limit. A case contains one purchase order, one active invoice, and up to three receipts. Uploaded bytes are archived under a content hash. Replacing an invoice changes which document is active, but retains the old file and prior case state. The dashboard exposes the sources, findings, amounts, and revision history so a reviewer can inspect the basis of a result.

Shared Pydantic contracts validate fields at component boundaries. Workers must return results for the same case and revision. Matching must provide a decision for every invoice and receipt line, and reconciliation references must point to existing lines. Provider and validation failures produce a blocked or attention state rather than a fabricated clean result. Monetary computation is deterministic and uses decimal arithmetic rather than model-generated totals.

Human correction is source-based. If ten units really arrived later, the reviewer adds the corresponding delivery receipt. If an invoice has the wrong agreed price, the reviewer supplies its replacement. A staff name, reason, confirmation, and expected revision accompany document changes. Stale requests and repeated file uploads are rejected. These controls distinguish a supported correction from merely editing a number until a warning disappears.

Scans require additional oversight. When a page lacks a text layer, the application cannot independently verify the quoted evidence against PDF text. It therefore pauses the workflow with an evidence-unverified notice. Staff compare every extracted field with the archived image, correct transcription errors, and record confirmation. This creates a new revision and reruns downstream checks without another model call. Other unresolved warnings remain blocking.

The final implementation also offers a narrowly scoped retry for incomplete extraction. Eligible missing-value, unresolved-PO-link, or extraction-failure states at the extraction-only stage can be reread. The failed state is preserved, a new revision is created, and all checks run again. This action cannot approve an uncertain match, waive a scan-verification notice, or clear a genuine quantity or price discrepancy.

Two operating modes are explicit. Sample mode recognizes bundled PDFs and substitutes predefined extracted records; it tests the surrounding application without calling a model. Live mode calls the configured extraction provider. The final live configuration is OpenAI gpt-4.1-mini with prompt extract-v5. Optional provider adapters are capabilities of the code, not evidence that all provider configurations were validated equally.

<!-- page -->
## 4 Demonstration and reconciliation evidence

We verified the core workflow by uploading actual synthetic PDFs through the Docker application's HTTP API. The clean case contained 50 USB-C cables at $4.25 and 25 mice at $12.00. The amounts are $212.50 and $300.00 respectively, for a total of $512.50. The purchase order, invoice, and receipt agreed, so the case reached ready-for-human-review status with no unsupported amount.

The discrepancy case contained 12 smoothie-mix units at $8.50 and 40 paper units with an agreed price of $5.10. The initial invoice instead charged $5.95 for each paper unit, while the first receipt recorded only 30 paper units. The smoothie portion was fully supported at $102.00. Paper was initially billed at $238.00 but supported only to $153.00, producing $85.00 unsupported across the case.

| Stage | Billed | Supported | Unsupported |
| --- | --- | --- | --- |
| Original invoice and first receipt | $340.00 | $255.00 | $85.00 |
| Additional receipt for 10 paper units | $340.00 | $306.00 | $34.00 |
| Corrected paper price of $5.10 | $306.00 | $306.00 | $0.00 |

The additional receipt resolved the delivery shortfall: 40 paper units were now supported at the agreed $5.10, giving $204.00 for paper plus $102.00 for smoothie mix. The invoice still billed $340.00, leaving $34.00 unsupported. The corrected invoice reduced paper billing to $204.00 and total billing to $306.00. The old invoice remained archived as a replaced source.

The fresh final-prompt discrepancy case completed these stages in revisions 1, 2, and 3 without a retry. We restarted the Docker container and verified that the complete case representation, revision history, and all five source PDFs remained available. A stale retry request returned HTTP 400 without changing the case. These checks establish persistence and revision protection for the tested sequence, rather than proving all possible concurrent-use behavior.

Earlier testing also exposed a different outcome: an extraction ambiguity stopped matching, and a later extraction missed the PO number. Those failures are retained in the evaluation evidence and discussed in the next sections. The successful fresh run must not be used to erase the earlier failures or imply that a model call is deterministic.

<!-- page -->
## 5 Evaluation methodology and results

The automated suite covers contracts, parsing, matching, reconciliation, workflow routing, persisted revisions, source replacement, scan review, and API behavior. Scripted model replies isolate deterministic safeguards from provider variability. The final local run passed 400 tests on Python 3.14; a fresh Linux ARM64 Docker image passed the same 400 tests on Python 3.12. The local run emitted 17 third-party deprecation warnings. Passing these tests does not measure live-model extraction accuracy.

We separately evaluated gpt-4.1-mini on 26 synthetic documents rendered as text-layer PDFs and as image-only scans. The evaluator received declared document types and a supplier directory. Each prompt and format combination was run once. It scored fields under its declared normalization rules and recorded failures, review flags, latency, token usage, and individual field errors. The same existing cases informed iteration, so these are development-set results, not an independent held-out benchmark. There was no final model-comparison experiment.

| Prompt and format | Field accuracy | Flagged for review | Silent-error documents |
| --- | --- | --- | --- |
| extract-v4 text PDFs | 99.45% | 19.23% | 0 |
| extract-v4 scans | 95.34% | 100% | 0 |
| extract-v5 text PDFs | 99.73% | 19.23% | 0 |
| extract-v5 scans | 95.89% | 100% | 0 |

All four runs scored 26 documents, had no missing input files, and reported no extraction failures. With extract-v5, median document-extraction latency was approximately 4.05 seconds for text PDFs and 4.06 seconds for scans; the corresponding 95th percentiles were 6.27 and 5.88 seconds. These are per-document extraction measurements, not end-to-end case latency. Provider-reported token totals were 123,881 input and 5,298 output for text PDFs, and 82,847 input and 5,292 output for scans. No monetary cost estimate was established.

Field accuracy is not whole-document accuracy. In the final scan run, description accuracy was 74.47% and unit-price accuracy was 95.74%, despite the higher overall aggregate. All scans triggered evidence verification; zero silent-error documents therefore reflects the gate, not perfect transcription. Missing units and other errors remain important failure modes. The evaluation evidence is stored under docs/evaluation/2026-12-03, with summaries, per-field errors, and synthetic run records.

The evidence supports a bounded demonstration and identifies weaknesses. It does not establish production reliability, business savings, usability improvements, or statistical superiority of one prompt from a single run. A future evaluation should freeze prompts before testing an unseen supplier/layout set, repeat live runs, and separately measure matching precision, abstention coverage, discrepancy detection, and human review effort.

<!-- page -->
## 6 Testing driven improvements and scope changes

A live run with extract-v3 copied an uppercase invoice description into the SKU field. The purchase order contained a different, genuine SKU, so the matcher rejected the candidate. This was a safe failure: weakening the SKU conflict rule would have risked combining different products. Instead, extract-v4 clarified that capitals, underscores, hyphens, and digits do not by themselves establish a separately identifiable item code. The matcher and its identity guard remained unchanged.

The revised prompt allowed the discrepancy case to reach reconciliation and expose the expected $85 unsupported amount. Adding the final delivery reduced that amount to $34. During the subsequent invoice-replacement run, however, extraction omitted the PO's own printed reference. A retry reproduced the missing number. This demonstrated that a source change reruns extraction, including unchanged documents, and can introduce a new model error at a later revision.

Extract-v5 explicitly distinguishes a document's own header identifier from a linked PO reference. A subsequent retry recovered the paused case to $306 fully supported, preserving the failed revisions. A separate fresh case then completed the three-step discrepancy sequence without a retry. We retained the v4 and v5 evaluation outputs rather than relabeling earlier measurements as results from the final prompt. The aggregate increases are descriptive observations on reused cases; they are not causal proof or held-out gains.

The recovery problem also motivated a service change. Previously, retry was available for interrupted or blocked runs but not incomplete extraction. The new route permits only a small set of extraction errors, retains the failed state, and increments the revision. Five additional regression cases test successful recovery with genuine discrepancies still present, stale-request rejection, and refusal to bypass scan, instruction-like-text, matching, or reconciliation review. This change improves recoverability without converting a reviewer warning into automatic approval.

The delivered scope differs from parts of the initial proposal. Evidence review is a deterministic boundary audit, not a separate model reviewing proposed matches. The GUI does not offer general manual approval of uncertain matches or PO replacement. The final configuration does not enable the optional semantic matcher. Persistence is application-level case revision storage rather than node-level checkpointing. We did not complete an independent held-out comparison or a quantified usability study.

These choices concentrate the deliverable on the verified upload, inspection, document-resolution, and persistence path. Remaining work should strengthen the evidence and supported scope before adding more autonomy. In particular, reusing validated extraction for unchanged sources could reduce cost and variability, provided cache invalidation and evidence provenance are carefully tested.

<!-- page -->
## 7 Responsible AI and practical limitations

Procurement documents may contain commercially sensitive information. In live mode, page images and available text are sent to the configured external model provider. This prototype uses synthetic evaluation data and keeps API keys in a private runtime environment file excluded from Git and Docker build context. Production use would require an explicit data-processing policy, appropriate access controls, retention rules, and supplier approval where applicable. Local archiving alone does not eliminate external-processing risk.

| Risk | Implemented response | Remaining limitation |
| --- | --- | --- |
| Incorrect fields or invented identity | Typed contracts, evidence checks, conservative candidate guards | Plausible wrong values can still require human detection |
| Scan transcription errors | Mandatory comparison with source images before proceeding | Review quality depends on the staff member |
| Instructions embedded in uploads | Treat document text as data; restrict model output and flag instruction-like content | No claim of comprehensive adversarial robustness |
| Stale or duplicate evidence | Content hashes, active-document tracking, revision checks and preserved history | Single-operator design is not a production concurrency system |
| Overreliance on a clean status | Ready-for-human-review boundary and visible source documents | UI clarity does not guarantee careful review |

The alignment objective is to help a reviewer understand whether an invoice is supported by its sources. The model is not allowed to resolve a genuine short delivery by inventing received quantity, repair an unsupported price, or approve payment. Source-based changes require explicit confirmation. Scan verification and eligible retries serve different purposes: verification records a person's comparison with the source; retry asks the model to read the same source again without accepting its previous result.

The synthetic dataset covers a limited set of layouts and product-description variants. It does not establish fairness or performance across languages, supplier sizes, document quality, or business sectors. The lower scan description accuracy is a concrete reason to avoid presenting the system as equally reliable for all input forms. Supplier identity must resolve through a configured directory; unknown suppliers are not assigned a trustworthiness score.

Accessibility and usability also remain evaluation limits. The dashboard provides labeled controls, text statuses, source links, and revision history, but this verification did not establish comprehensive assistive-technology conformance or conduct a formal user study. Deployment remains local and single-operator, without production authentication. Real payment decisions, unit conversions, additional tax/fee policies, and ERP writes are outside the demonstrated scope.

The strongest current safeguard is the combination of bounded scope, explicit pauses, preserved evidence, and final human review. Future work should evaluate how reviewers respond to the warnings, rather than assuming that adding a confirmation checkbox eliminates human error.

<!-- page -->
## 8 Reproducibility team work and conclusion

The repository README gives both a no-key sample path and a live extraction path. Docker Compose builds the application on the user's machine and binds the dashboard to localhost port 8002. The named cases volume persists source files and SQLite state. A separate test image runs the automated suite. Python 3.12 is recommended for local parity with the container. Dependencies are declared with version ranges, so builds are reproducible instructions rather than a fully locked environment.

The verified environment was Apple Silicon with Docker running Linux ARM64. Intel/Windows and another person's fresh installation were not established by the December 3 checks. A grader can use sample mode without a key to inspect the workflow, then configure their own provider key to exercise live extraction. Sample-mode success must be labeled as such. The exact model alias, prompt version, input cases, evaluation outputs, and known limitations accompany the results.

| Team member | Component contribution represented in the integrated work |
| --- | --- |
| Dhruv Rawat | Shared contracts, LangGraph orchestration, persistence, integration, scan-review integration, testing and Docker coordination |
| Abdullah Almamoon | Document ingestion, model-provider extraction, schema and evidence validation, extraction evaluation |
| Matthew Suruadji | Deterministic reconciliation, reliability fixes, product findings and calculation tests |
| Jijuan Xu | Matching logic, candidate handling, optional semantic matching and matching tests |
| Maia Schlesiger | Dashboard and web API for uploads, case inspection, receipt addition and invoice replacement |

Component attribution follows the integration history. Each member should separately describe their contributions, challenges, learning, and AI-tool use. The team is responsible for confirming these claims.

AI also supported development. OpenAI Codex assisted with integration, debugging, tests, Docker verification, and documentation. This development assistance is distinct from the runtime model that reads uploaded documents. Generated suggestions required checks against source code, automated tests, and live outcomes; testing found both extraction ambiguities and a recovery gap. The accompanying AI-use disclosure records this distinction, and individual reflections should add each member's own tools and experience.

MatchLedger demonstrates a useful division of responsibility: AI reads variable document content, deterministic code validates and calculates, and people resolve uncertain evidence. The demonstrated workflows and 400 passing tests support the implemented prototype. The scan errors, development-set evaluation, model variability, and limited deployment scope also show why this evidence is insufficient for unattended production use.

### Evidence references

Sources: github.com/DhruvRawat418/matchledger-ai, branch Dhruv-integration; docs/ARCHITECTURE.md; docs/FINAL_VERIFICATION.md; README.md; and the instructor’s ENMGT 5405 Final Project rubric.
