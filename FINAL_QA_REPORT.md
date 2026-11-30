# Assignment 02 final technical QA

The candidate is based on merged GitHub main `922bfd15bf3f89c732a0ece3c29742a4dfc77362`. The [candidate PDF](Fashion-Meets-AI-Assignment-02.pdf) has SHA-256 `c07d7f54758d3b7802c87b9d0356c2bb96ae75c9b3005bc6d4454c2ee433f697`. The [original release](https://github.com/RoniCohen280/Fashion-Meets-AI/blob/19c2e0f/Fashion-Meets-AI-Assignment-02.pdf) remains in Git history.

| Check | Result |
| --- | --- |
| Local compilation | **PASS.** Two XeLaTeX passes in TeX Live 2026, with shell escape disabled. A clean source copy with a regenerated chart also built in two passes. Neither second-pass log contained warnings, errors, missing-glyph or box diagnostics. The README recipe also passed end to end in a fresh Python 3.14 virtual environment. |
| Rebuild comparison | **PASS.** The PyMuPDF 1.26.7 checker matched all 20 page rasters at 72 dpi, extracted text and link destinations between the candidate and the fresh rebuild with the regenerated chart. Their PDF byte hashes differ. |
| Geometry, typography and navigation | **PASS.** Exactly 20 portrait A4 pages, correct folios, Hebrew in Heebo, both authors on the cover and in metadata, six expected image folios and eight contents links. All twenty rendered pages were inspected. |
| Scope of visual changes | **PASS.** Only folios 3, 19 and 20 changed at 72 dpi against Roni’s baseline. Shared style, fonts and image assets are unchanged. The abstract and conclusion previews and contact sheet were regenerated. The other three standard previews matched byte for byte. |
| Chart, formula and table | **PASS.** Matplotlib 3.10.8 regenerated the chart PNG byte for byte. The regenerated chart PDF has a different checksum and produced the same folio 10 raster. The measured MAEs, worked example, table and feedback diagram remain intact. |
| Bibliography | **PASS** for wiring. All 34 distinct link targets in the candidate match the LaTeX. All 13 bibliography entries and image credits remain present. **PARTIAL** for external access. See the [source-by-source recheck](reviews/FINAL_LOCAL_RELEASE.md#bibliography-recheck). |

[Local build recipe](README.md#reproduce-the-project) · [Release decisions and inspection record](reviews/FINAL_LOCAL_RELEASE.md) · [Earlier multi-agent build evidence](reviews/final-multi-agent-review/release-evidence/README.md)

Hosted Overleaf compilation and official course requirements or receipt remain **UNVERIFIED**. Overleaf is optional for local reproduction. The candidate awaits approval before publication.
