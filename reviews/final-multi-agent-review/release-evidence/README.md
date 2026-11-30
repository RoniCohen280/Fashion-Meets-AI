# Local build evidence

The technical specialist exported `19c2e0f05aa7c2269f24f49c494743913c277247:latex-v5` and built it with isolated TeX Live 2026 plus `bidi`, `zref`, and TeX Gyre. Both passes ran from the extracted root with the following options.

```sh
xelatex -recorder -no-shell-escape -interaction=nonstopmode -halt-on-error -file-line-error main.tex
xelatex -recorder -no-shell-escape -interaction=nonstopmode -halt-on-error -file-line-error main.tex
```

[Pass 1 excerpt](pass1.log.txt) · [Pass 2 excerpt](pass2.log.txt) · [Repeated PDF checker output](pdf-check.txt) · [Technical specialist report](../specialists/technical.md)

The public excerpts retain the engine version, first-pass rerun diagnostics, and page count. Full console output was kept outside the repository. The second-pass diagnostic result comes from checking the full log. The first pass requested a rerun. The second pass completed without warnings, missing glyphs, overfull or underfull boxes, or errors. During integration the repository checker was rerun against the existing specialist rebuild using PyMuPDF 1.26.7.

| File | SHA-256 |
| --- | --- |
| Frozen published PDF | `bdaee6edfaf525e84e590b1f2d132aa43c9e3245c937d300a5e48c34fad312c2` |
| Specialist’s rebuilt PDF | `a599d1ae4e9de82bae89c1bca8d1e92b4871182118a5871792c85b61a4c0d9f7` |

**PASS** for all 20 page rasters at 72 dpi, extracted text and link destinations. The specialist additionally compared ordered annotations, checked link rectangles within 0.05 pt, and found 54 named destinations in each PDF. The file bytes differ. This record covers a local build. Hosted Overleaf compilation remains **UNVERIFIED**.
