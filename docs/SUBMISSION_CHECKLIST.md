# MatchLedger submission checklist

This checklist follows the instructor's Final Project rubric, not the earlier SilverFile tax assignment. The report is the primary place to make claims; code and recorded results should support them. All students must submit their individual component. The rubric recommends a 6–10-page report and 300–500 words per individual reflection.

## Available in the local integration working tree

- [x] Application code, synthetic inputs, automated tests and Docker configuration.
- [x] Grader-oriented [README](../README.md), [Docker guide](DOCKER_QUICKSTART.md), and [dashboard scenarios](DASHBOARD_CHECKLIST.md).
- [x] [Architecture](ARCHITECTURE.md) with actual AI and deterministic boundaries.
- [x] [Verification record](FINAL_VERIFICATION.md) and raw December 3 evaluation evidence.
- [x] Eight-page report draft: [PDF](submission/MatchLedger_Report_Draft.pdf), [editable Word](submission/MatchLedger_Report_Draft.docx), and [Markdown](submission/REPORT.md). Rendered and visually checked; team review is still required.
- [x] [AI-use disclosure](AI_USE_DISCLOSURE.md), including confirmed integration assistance and the need for individual details.
- [x] [Individual reflection guide](submission/INDIVIDUAL_REFLECTION_GUIDE.md).

These checkmarks mean the material exists locally, not that it has been uploaded or accepted by the instructor.

## Team actions before submission

- [ ] Review the report, confirm the contribution table and AI-use disclosure, and remove any unsupported claims from other submitted materials.
- [ ] Confirm each of the five students has prepared their own individual statement/reflection and submits it as instructed.
- [ ] Supply the final presentation and narrated demonstration, or verified accessible links. Local silent clips do not substitute for an explained demonstration.
- [ ] Complete the final visual dashboard check, recording the mode and case IDs. Another-machine Docker verification remains unconfirmed.
- [ ] Commit and push the reviewed integration changes; verify the remote contains the intended files.
- [ ] Merge the reviewed final integration branch into main, preserving contribution history. Update README branch instructions after the merge.
- [ ] Verify every submission link from the grader's access perspective, then submit the requested materials through the course portal.

## Rubric to evidence map

| Rubric category | Points | Evidence and remaining decision |
| --- | ---: | --- |
| Problem and AI justification | 15 | Report section 1: users, business task, AI versus deterministic controls |
| Design and technical reasoning | 20 | Report sections 2–3 and architecture diagram |
| Implementation and integration | 35 | Working dashboard, live extraction, contracts, reconciliation and persisted revisions |
| Evaluation and iteration | 25 | Report sections 4–6; 400 tests; live scenarios; v4/v5 records; development-set limitations |
| Responsible AI | 15 | Report section 7; privacy, evidence gates, uncertainty and bounded scope |
| Documentation and reproducibility | 10 | README, Docker guide, dependencies, versioned prompts and disclosure |
| Presentation and demonstration | 20 | Team presentation plus explained live/recorded demonstration; final assets/links need confirmation |
| Individual contribution and reflection | 10 | Separate personal submission from each member; guide is not a completed reflection |

## Claims to keep accurate

- Sample mode does not call the extraction model. Identify the mode in the demo.
- The final verified live model/prompt is `gpt-4.1-mini` / `extract-v5`. Do not relabel old Haiku, Sonnet or v3 measurements as final-model results.
- Review is a deterministic boundary audit; optional semantic matching was not enabled in the final live checks.
- Field accuracy is not document accuracy. The scan gate flags every scan for verification, so zero silent errors does not imply correct transcription.
- The final evaluation reuses development cases. Do not claim a held-out benchmark, model comparison, user study or cost savings that were not measured.
- Ready for human review is not payment approval. No payments are sent.
- The verified container platform is Linux ARM64 on Apple Silicon; cross-platform execution has not been independently demonstrated here.

## Recommended submission package

Include the team-reviewed report PDF, repository URL and final commit, setup instructions, presentation/demo link, and AI-use disclosure. Keep keys, `.env`, runtime databases, private uploads, virtual environments, and temporary render files out of Git. Each student separately submits their own reflection as instructed. Confirm exact portal attachment requirements rather than assuming the recommended package is the portal's required layout.
