# Exploring Computational Networks-on-Chip for LLM Inference on FPGAs

MICS 5760 project report by Ruichi Han and Xiaotian Jiang. Compile
[`main.tex`](main.tex) with **pdfLaTeX** using the two-column IEEEtran conference class.

## Editing

| Part | Source | Figures |
| --- | --- | --- |
| Design 1 · Ruichi Han | [sections/ruichi.tex](sections/ruichi.tex) | [figures/ruichi/](figures/ruichi/) |
| Design 2 · Xiaotian Jiang | [sections/xiaotian.tex](sections/xiaotian.tex) | [figures/xiaotian/](figures/xiaotian/) |
| Shared text | [Abstract](sections/abstract.tex), [introduction](sections/introduction.tex), [motivation](sections/motivation.tex), [discussion and conclusion](sections/conclusion.tex) | [figures/shared/](figures/shared/) |

Use figure paths relative to the repository root. The two engine diagrams
have editable SVG sources alongside the PDFs used by LaTeX. Update both
files when changing either diagram. Use `\linewidth` inside a `figure` or
`figure*` to fit one or both columns.

Add sources to [references.bib](references.bib) and cite them with
`\cite{key}`. The shared diagrams have editable draw.io files alongside
their cropped PDF exports.

## Local build

Run from the report repository root with TeX Live and latexmk installed.

```sh
latexmk -pdf -interaction=nonstopmode -halt-on-error -outdir=build main.tex
```

The PDF is written to `build/main.pdf`. Git ignores the original draft archive
and local build products. The figure PDFs are versioned.

## GitHub and Overleaf

1. Push this repository's `main` branch to an empty GitHub repository. Its root should contain `main.tex`.
2. Link the project owner's GitHub account in Overleaf. Choose **New Project → Import from GitHub** and select the repository. This creates a new linked project.
3. Check that the main document is `main.tex` and the compiler is **pdfLaTeX**. Recompile.
4. Use **Integrations → GitHub** in Overleaf to pull updates before editing and push changes when done. Pull the latest changes locally before starting a new editing session.

GitHub synchronization requires Overleaf premium access, including access through a participating institution. [Overleaf's GitHub synchronization guide](https://docs.overleaf.com/integrations-and-add-ons/git-integration-and-github-synchronization/github-synchronization)
