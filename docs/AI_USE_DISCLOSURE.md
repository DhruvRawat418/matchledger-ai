# AI use disclosure

MatchLedger uses AI both in the application and during development. These uses have different purposes and are evaluated separately.

## AI in the application

In live mode, a vision-capable language model transcribes uploaded procurement documents into structured fields. The final December 3 verification used OpenAI `gpt-4.1-mini` with prompt `extract-v5`. Python validates the extracted data and source references; deterministic code performs the verified matching, reconciliation calculations, and boundary review. The model does not approve invoices or execute payments. An optional Anthropic semantic matcher is implemented but was not enabled in the final live checks. Sample mode uses predefined extracted records and makes no extraction-model calls.

Page images and any available text layer are sent to the configured provider in live mode. Evaluation uses synthetic documents. Provider credentials are supplied privately at runtime and are excluded from the repository and Docker image build context.

## AI assistance during development

OpenAI Codex assisted Dhruv with shared contracts and orchestration, integration of teammates' components, diagnosis of errors, regression tests, dashboard and scan-review integration, Docker setup and verification, and drafting documentation and presentation material. In the final verification and documentation work, it inspected the implementation, ran automated and live tests, proposed versioned prompt changes, implemented a limited extraction retry, and drafted the README, report and this disclosure.

We did not treat generated code or prose as sufficient evidence that the system worked. Checks included deterministic tests, source-document comparisons, recorded live outcomes, persisted-case checks, and evaluation of the configured model and prompt. Testing exposed a description incorrectly treated as an SKU and a missing PO header reference; the report records these failures and the subsequent changes. Historical results retain their original model and prompt labels.

## Responsibility and individual disclosures

The team is responsible for the submitted implementation, interpretation of results, and final report. Each member should include their own AI tools, tasks, validation, unsuccessful suggestions, and lessons learned in their individual reflection. This document records the development assistance established during integration; it is not a claim that no other teammate used additional tools. Before submission, the team should confirm and add those individual details rather than attributing unverified tool use to anyone.
