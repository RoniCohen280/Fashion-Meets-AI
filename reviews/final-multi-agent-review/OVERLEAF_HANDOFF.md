# Overleaf package and verification

Use the exact release source at `19c2e0f05aa7c2269f24f49c494743913c277247`. The prepared archive has 46 files, with `main.tex`, fonts, images, the compiled chart asset and source directories at the expected paths. It passed a ZIP integrity test and its extracted files were checked against the pinned source tree. This package has its own checksum, separate from the historical archive in [BUILD_VERIFICATION.md](../../BUILD_VERIFICATION.md).

From the repository root:

```sh
package_dir=$(mktemp -d)
git archive --format=zip --output="$package_dir/Assignment-02-Overleaf-19c2e0f.zip" 19c2e0f05aa7c2269f24f49c494743913c277247:latex-v5
unzip -t "$package_dir/Assignment-02-Overleaf-19c2e0f.zip"
shasum -a 256 "$package_dir/Assignment-02-Overleaf-19c2e0f.zip"
```

Prepared ZIP SHA-256: `25e7dbba9fc892bb696ca3ec55066e32977b5b56020dfc81616683aa009c7dfe`. For a ZIP created with a different Git implementation, also check extracted contents against the pinned tree.

1. Upload the ZIP through **New Project → Upload Project**. Select **XeLaTeX** and `main.tex` in **Settings → Compiler**. Record the TeX Live version. The prebuilt chart lets this compile without Python or shell escape.
2. Recompile from scratch, inspect the final log, and download the hosted PDF under a separate name. Retain the build date, source commit, compiler settings and log.
3. From the repository root, compare the hosted download against the published baseline. Keep the bundled release PDF in place.

```sh
python -m pip install -r scripts/requirements.txt
python scripts/check_assignment_pdf.py Fashion-Meets-AI-Assignment-02.pdf \
  --source latex-v5 --compare /path/to/downloaded-overleaf.pdf
```

Record the checker output and both checksums. If comparison fails, record the page and the difference before making any source changes. Hosted Overleaf execution remains **UNVERIFIED**. See the [local build evidence](release-evidence/README.md) for the completed build.

[Overleaf ZIP upload](https://docs.overleaf.com/managing-projects-and-files/uploading-a-project) · [Compiler settings](https://docs.overleaf.com/getting-started/recompiling-your-project/selecting-a-tex-live-version-and-latex-compiler)
