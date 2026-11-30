# Assignment 02 final technical QA

Reviewed GitHub main at `19c2e0f05aa7c2269f24f49c494743913c277247`. The checks used the published PDF and committed source at that revision. Chart regeneration, PDF renders and ZIP extraction ran in temporary directories.

## Verified in this review

| Area | Result |
| --- | --- |
| Published PDF | The repository checker passed with PyMuPDF 1.26.7. The PDF has 20 portrait A4 pages, correct numbered folios, Hebrew text in Heebo, both authors on the cover and in metadata, eight contents links targeting folios 3, 4, 5, 8, 11, 16, 19 and 20, and images on the six expected folios. SHA-256 matches the build record at `bdaee6edfaf525e84e590b1f2d132aa43c9e3245c937d300a5e48c34fad312c2`. |
| LaTeX source and ZIP | Created the ZIP with Git's archive command, passed the ZIP integrity test, and extracted it into a fresh directory. The extracted tree matched the checked-out `latex-v5/` tree, with `main.tex` at the archive root. Confirmed that all 37 project-local LaTeX file references resolve in the extracted tree. |
| Python graph | Matplotlib 3.10.8 regenerated the chart PNG byte for byte. The regenerated chart PDF had identical extracted text and pixel output at 72 and 220 dpi, but its file checksum differed. The bundled chart PDF remains in place. |
| Forecast data and formula | The CSV's four proportions match the style-based 26-week MAE column in [GeoStyle Table 2](https://geostyle.cs.cornell.edu/static/pdf/geostyle.pdf). Multiplying by 100 yields 1.01, 1.45, 0.90 and 0.77 percentage points, matching the chart, folio 10 and README. MAE divides the sum of absolute errors by the observation count. The example averages `abs(10 − 12)` and `abs(10 − 9)` to give 1.5 percentage points. Inspected the rendered formula and chart on folio 10. |
| Comparison table | Compared the LaTeX component with rendered folio 17. It has four right-to-left columns and three decision rows (ordering, changes and surplus). Each row includes a conventional approach, a model-assisted approach and a metric. The table is legible and the flow diagram includes the return arrow. |
| Bibliography | The PDF checker matched all 35 distinct bibliography and image-credit URI annotations on folio 20 to the LaTeX source. The rendered page shows 13 numbered references, a direct-link row and image credits. Checked that reference 12 displays the page range 257–273. |
| README links | All 19 repository-relative Markdown and HTML link and image references resolve (17 distinct targets). The two new links to official Overleaf documentation resolved. |

To repeat the published PDF checks from the repository root:

```sh
python -m pip install -r scripts/requirements.txt
python scripts/check_assignment_pdf.py Fashion-Meets-AI-Assignment-02.pdf --source latex-v5
```

## Open verification items

- **Fresh local XeLaTeX build.** This QA environment had no runnable XeLaTeX executable. The prior [build record](BUILD_VERIFICATION.md) documents a two-pass local build and comparison of the released PDF. This review did not repeat that compilation.
- **Hosted Overleaf build.** No hosted build was performed. The ZIP was tested locally. The [README](README.md#reproduce-the-project) describes uploading it and comparing the resulting PDF with the published release.
- **External bibliography access.** The annotation test verified the link targets. Live availability of every publisher URL, any access restrictions and the factual claims in the cited materials were outside this check.
- **Course submission and requirements.** GitHub publication is verified. Submission to the course and any instructions distributed outside the repository remain unverified.
