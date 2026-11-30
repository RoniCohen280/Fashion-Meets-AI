# Fashion Meets AI · Assignment 02

## Build and verify locally

Follow the [local build and chart regeneration instructions](../README.md#reproduce-the-project). The entry point is `main.tex`. Run XeLaTeX twice from the source directory to resolve folio and citation destinations. The source uses the bundled chart, fonts and images and can compile without Python or shell escape. Python regenerates the chart and verifies the resulting PDF.

## Optional hosted build

Upload a ZIP of this directory’s contents with `main.tex` at its root, select XeLaTeX, and compare the downloaded PDF with the local release using the same checker. Hosted compilation of this candidate has not been verified.

## Source map

- `pages/` contains the cover, metadata and 19 numbered folio files.
- `style/` defines Heebo body and headings, Bodoni Moda English display, Hebrew RTL, editorial color and page composition.
- `components/` contains the original vector stages, comparison table and right-to-left feedback diagram.
- `figures/v4-chart/` contains the empirical chart, dataset and regeneration code.
- `assets/` contains the six credited fashion-related images.
- See the [image and build register](BUILD_REPORT.md) for asset permissions and the edition’s verification record.

