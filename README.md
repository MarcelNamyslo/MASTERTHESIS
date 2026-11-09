# LaTeX Thesis Template

A structured thesis project using LaTeX, `biblatex`, and Biber.

## Requirements

Install a LaTeX distribution with `pdflatex` and `biber` available on PATH:

- Windows: MiKTeX or TeX Live
- VS Code: LaTeX Workshop extension is recommended for editing and PDF preview, but is not included automatically.

## Build

From this folder, run:

The VS Code task **Build thesis PDF** uses `pdflatex`, `biber`, and two additional `pdflatex` passes, so it does not require Perl or `latexmk`:

```text
pdflatex -interaction=nonstopmode -halt-on-error -output-directory=build main.tex
biber --input-directory build --output-directory build main
pdflatex -interaction=nonstopmode -halt-on-error -output-directory=build main.tex
pdflatex -interaction=nonstopmode -halt-on-error -output-directory=build main.tex
```

To clean generated files:

Use the **Clean thesis build** task in VS Code.

The VS Code task **Build thesis PDF** runs the same build command.

## Customize

1. Replace the title-page placeholders in `main.tex`.
2. Replace the abstract and acknowledgments.
3. Write each chapter in `chapters/`.
4. Add sources to `references.bib` and cite them with `\textcite{key}` or `\parencite{key}`.
5. Add figures under `figures/` and supplementary material under `appendices/`.
6. Update formatting to match your institution's thesis regulations.

The supplied citation and table entries are examples only and should be replaced or removed.
