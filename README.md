<div align="center">
  <p><strong>ASSIGNMENT 02 · HEBREW FASHION EDITORIAL</strong></p>
  <h1>Fashion Meets AI</h1>
  <p dir="rtl" lang="he"><strong>איך הטכנולוגיה משנה את עולם האופנה</strong></p>
  <p><span dir="rtl" lang="he">אסתר גדליה ורוני כהן</span></p>
  <a href="Fashion-Meets-AI-Assignment-02.pdf"><img src="docs/assignment-02/cover.png" width="370" alt="Final cover with an ivory and black editorial portrait and an oversized Bodoni Moda masthead"></a>
  <p><a href="Fashion-Meets-AI-Assignment-02.pdf"><strong>Read the complete magazine (PDF)</strong></a> · <a href="docs/assignment-02/contact-sheet.png">Browse all 20 pages</a></p>
</div>

## The issue

Fashion brings together decisions about how a garment should fit, what a buyer should order, and what a campaign should show. This 20-page magazine asks where AI can improve those decisions and what it takes to check the results. It pairs reporting on real workflows with an explicit distinction between documented outcomes, editorial examples, and possibilities for the future.

The design takes its cues from luxury fashion editorials. An ivory, ink, and warm-gray palette keeps the imagery in focus. Bodoni Moda sets the English display, and Heebo gives the Hebrew copy a clear hierarchy across the right-to-left folios.

| Feature | Folios | What it follows |
| --- | --- | --- |
| **01 · Design and development** | 5–7 | How a sketch becomes a sample, what digital fit tools can show, and where a Genpire tech pack fits in the development process. |
| **02 · Trend forecasting** | 8–10 | How WGSN and Heuritech read fashion signals, how a buyer weighs those signals, and what a 26-week forecasting benchmark measures. |
| **03 · Campaigns and virtual models** | 11–15 | From an on-set crew to generated stills, digital twins, and a recurring virtual character. Cases include H&M, Renuar, H&O, and Maya Lor. |
| **04 · The future of fashion** | 16–18 | Virtual try-on, production planning, returns and surplus, and the professional skills needed to evaluate an automated recommendation. |

![Contact sheet of all twenty final magazine pages](docs/assignment-02/contact-sheet.png)

## The evidence on the page

### Forecast error · Folio 10

The issue uses mean absolute error (MAE) to describe the average distance between a forecast and what was observed. Here, $y_t$ is the observed style prevalence, $\hat y_t$ is the forecast, and $n$ is the number of observations.

$$
\mathrm{MAE} = \frac{1}{n}\sum_{t=1}^{n}\left|y_t-\hat y_t\right|
$$

The worked example compares forecasts of 12% and 9% with observations of 10% in both weeks. The errors are 2 and 1 percentage points, giving an MAE of **1.5 percentage points**. The chart uses separate, published data from **GeoStyle, Table 2**. Its four benchmarks are 1.01 for historical mean, 1.45 for last observation, 0.90 for autoregression, and 0.77 for GeoStyle, all in percentage points. [Source register](content/V5_SOURCES.md) · [Chart data](latex-v5/figures/v4-chart/geostyle_mae.csv)

![Chart cropped from final folio 10 showing four 26-week forecasting errors](docs/assignment-02/readme-forecast-chart.png)

### Planning trade-offs · Folio 17

The comparison table sets conventional planning beside model-assisted planning and gives each decision a measure to check. For example, an order recommendation can be evaluated against both stockouts and stock left over. The diagram below the table shows how those outcomes feed back into the next planning decision. [Table source](latex-v5/components/production-table.tex) · [Diagram source](latex-v5/components/workflow.tex)

![Table and right-to-left feedback diagram cropped from final folio 17](docs/assignment-02/readme-planning.png)

## How the agents worked

```mermaid
flowchart LR
    B["Project brief"] --> M["Coordinator"]
    M --> C["Content · Hebrew editing and sources"]
    M --> D["Design · Visual audit"]
    M --> T["Technical · XeLaTeX and reproduction"]
    C --> T
    D --> T
    T --> P["Integrated PDF proof"]
    P --> R["Review · Independent audit"]
    R -->|"Findings"| M
    M -->|"Corrections"| T
    R -->|"After recheck"| F["Verified release"]
```

The diagram maps the documented handoffs. Two initial assignments were interrupted before producing file revisions and were reassigned. The independent review flagged a production credit it could not corroborate and confirmed that it was replaced with a firsthand account. The bibliography also exposed a mixed-direction PDF issue. Technical restored the missing link annotations and Review checked the corrected release. [Agent activity](AI_AGENT_EVIDENCE.md) · [Prompts](prompts/) · [Development log](DEVELOPMENT_LOG.md) · [Independent audit](reviews/ASSIGNMENT_02_REVIEW.md)

Generative AI supported editorial, layout, and verification work. Four original illustrations were generated with ImageGen and carry disclosures. The two documentary photos retain their attribution and licenses. Source checking and a separate audit were necessary because agent output alone could not establish a factual claim, image permission, or successful build. [Image and license register](latex-v5/BUILD_REPORT.md)

## Reproduce the project

Use a complete local TeX Live installation with XeLaTeX, or MacTeX on macOS. The candidate was verified with TeX Live 2026. A minimal TeX installation also needs the LaTeX packages used in `latex-v5/style/magazine.tex`, including Fontspec, Polyglossia, bidi, zref, Unicode Math, TikZ and Hyperref, plus the TeX Gyre Heros and Latin Modern Math fonts. Heebo and Bodoni Moda are bundled. Python 3.11 or later is needed for chart regeneration, comparison and previews.

Run the following in a POSIX shell from the repository root. This builds in a new temporary directory and leaves the checked-in sources and PDF intact.

```sh
build_dir=$(mktemp -d)
cp -R latex-v5 "$build_dir/source"
python3 -m venv "$build_dir/venv"
python="$build_dir/venv/bin/python"
"$python" -m pip install -r latex-v5/figures/v4-chart/requirements.txt -r scripts/requirements.txt
"$python" "$build_dir/source/figures/v4-chart/geostyle_mae.py"
(
  cd "$build_dir/source" &&
  xelatex -recorder -no-shell-escape -interaction=nonstopmode -halt-on-error -file-line-error main.tex > "$build_dir/pass1.log" &&
  xelatex -recorder -no-shell-escape -interaction=nonstopmode -halt-on-error -file-line-error main.tex > "$build_dir/pass2.log"
)
"$python" scripts/check_assignment_pdf.py Fashion-Meets-AI-Assignment-02.pdf \
  --source latex-v5 --compare "$build_dir/source/main.pdf" --render "$build_dir/previews"
```

The chart script reads the bundled CSV and writes the PDF and PNG beside it. The second XeLaTeX pass resolves references. Check `pass2.log` for warnings, missing glyphs and box diagnostics. The checker compares 20 pages at 72 dpi, extracted text, and link destinations, then writes page previews and a contact sheet. The rebuilt PDF is at `$build_dir/source/main.pdf`. PDF byte hashes can differ across builds even when all page checks pass.

For a XeLaTeX-only build, copy the source and run the two XeLaTeX commands using the bundled chart. An optional hosted workflow is documented separately. [Overleaf handoff for the earlier published baseline](reviews/final-multi-agent-review/OVERLEAF_HANDOFF.md)

## Assignment checks

- [x] **20 A4 pages** with Hebrew RTL, byline, and eight verified contents destinations.
- [x] **Python chart and explained MAE formula** on folio 10.
- [x] **Comparison table and feedback diagram** on folio 17.
- [x] **Six credited images**, AI disclosures, and 34 distinct bibliography and credit URLs matched to the PDF annotations.
- [x] **Reproducible release.** A local rebuild using a freshly generated Python chart matched all 20 candidate pages at 72 dpi, with matching text and link destinations.
- [x] **Documented agent work and review** with actual assignments, outcomes, and corrections.
- [ ] **External confirmation.** Hosted Overleaf compilation and course submission are unverified. The local build is independently reproducible.

[Full compliance matrix](REQUIREMENTS_COMPLIANCE.md) · [Build verification and hashes](BUILD_VERIFICATION.md) · [Final QA report](FINAL_QA_REPORT.md) · [Final multi-agent review](reviews/final-multi-agent-review/README.md)

## Repository guide

```text
Fashion-Meets-AI-Assignment-02.pdf  Published issue
latex-v5/                          Main document, folios, layout, fonts, and images
  figures/v4-chart/                Forecasting data, script, and chart outputs
content/                           Hebrew manuscript and source register
docs/assignment-02/                Screenshots from the published PDF
prompts/                           Numbered prompt records
reviews/                           Independent editorial and technical audit
scripts/                           PDF checks and preview rendering
DEVELOPMENT_LOG.md                 Decisions, handoffs, and release evidence
```
