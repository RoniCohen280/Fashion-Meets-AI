# Fashion Meets AI

## Start here

- Read [PRD.md](PRD.md), using its updated submission section when it supersedes the initial chapter and case plan. Read [REQUIREMENTS_COMPLIANCE.md](REQUIREMENTS_COMPLIANCE.md) for the project checklist. Treat unavailable lecturer instructions, feedback, and grading weights as unverified.
- Use `latex-v5/main.tex` as the build entry point, `latex-v5/pages/` for folios, `content/V5_SOURCES.md` for source provenance, and `scripts/check_assignment_pdf.py` for release checks.
- Use `Fashion-Meets-AI-Assignment-02.pdf` at commit `19c2e0f` as the frozen published baseline. Build and render in scratch space. Preserve the published PDF, historical prompts, existing work, and user changes. Get approval before applying editorial proposals to release source or changing GitHub state.

## Assign and record work

- The coordinator records the actual task prompt, owner, input revision, expected deliverable, return, decision, and follow-up. Record interruptions as interruptions. Save verbatim records where available and label summaries as summaries.
- Content checks claim-level evidence and drafts Hebrew in `content/` or under `reviews/` for review. Give citations, units, metrics and limitations. Distinguish peer-reviewed work, institutional estimates, commercial descriptions, and illustrative scenarios.
- Technical owns LaTeX integration, asset provenance, chart regeneration and release checks. Use the actual paths above when historical role configurations refer to earlier layouts.
- Review works from a fixed source commit and a reviewable PDF. Independently check RTL, folios, source-to-PDF parity, links, and image credits. Report evidence with page or path and use PASS, PARTIAL, FAIL, or UNVERIFIED.
- Keep historical production records in `prompts/`, `DEVELOPMENT_LOG.md` and `AI_AGENT_EVIDENCE.md`. Keep new evaluation records under `reviews/final-multi-agent-review/`. Agent configuration and a proposed diagram establish intended roles. Report actual execution only when evidence supports it.

## Verify an authorized release

- Archive the scoped source tree with `main.tex` at its root. Compile twice with XeLaTeX in an isolated directory, using `-recorder -no-shell-escape -interaction=nonstopmode -halt-on-error -file-line-error`. Review second-pass diagnostics.
- Run the checker against the published candidate with `--source latex-v5` and, when a fresh rebuild exists, `--compare` pointing to it. Record visual, text and link parity separately from byte hashes. For hosted builds, preserve exact source revision, settings, log and comparison output. See the [final QA report](FINAL_QA_REPORT.md).
