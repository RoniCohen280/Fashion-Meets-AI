# Assignment 02 final technical QA

**Release baseline** `19c2e0f05aa7c2269f24f49c494743913c277247`, published PDF SHA-256 `bdaee6edfaf525e84e590b1f2d132aa43c9e3245c937d300a5e48c34fad312c2`.

| Check | Result |
| --- | --- |
| Published PDF | **PASS.** PyMuPDF 1.26.7 verified 20 portrait A4 pages, folio numbering, both authors on the cover and in metadata, Hebrew text in Heebo, six expected image folios, and eight contents destinations. |
| Clean source and local rebuild | **PASS.** The 46-file archive matches the pinned LaTeX tree, and all 37 checked project-local references resolve. Two local XeLaTeX passes in TeX Live 2026 produced 20 pages. The second pass had no warnings, missing glyphs, box diagnostics, or errors. |
| Rebuilt versus published | **PASS** for rendered content. All 20 rasters at 72 dpi, extracted text, and link destinations match. Link rectangles match within 0.05 pt, and both PDFs have 54 named destinations. The file checksums differ. |
| Chart and formula | **PASS** for data and rendered content. GeoStyle Table 2 gives 1.01, 1.45, 0.90, and 0.77 percentage points for the selected 26-week benchmarks. The separate example gives 1.5 percentage points. Matplotlib 3.10.8 regenerated the PNG byte for byte. The chart PDF matched in extracted text and pixels at 72 and 220 dpi, with a different file checksum. |
| Table and diagram | **PASS.** Folio 17 matches the reviewed source. The RTL table has four columns, three decision rows, and a metric for each row. The diagram shows a feedback loop. |
| Bibliography and documentation | **PASS** for the 35 distinct PDF targets matching the LaTeX declarations and for repository-relative documentation links checked in this review. **PARTIAL** for external access. Thirty embedded destinations returned content, four returned 403, and one timed out. |

[Local build evidence and comparison output](reviews/final-multi-agent-review/release-evidence/README.md) · [Bibliography audit](reviews/final-multi-agent-review/BIBLIOGRAPHY_CHECK.md) · [Overleaf handoff](reviews/final-multi-agent-review/OVERLEAF_HANDOFF.md)

## Open items

- **UNVERIFIED** — hosted Overleaf compilation. The archive is ready and the completed build was local.
- **UNVERIFIED** — full-text access for every bibliography item, official course instructions, and course submission.
