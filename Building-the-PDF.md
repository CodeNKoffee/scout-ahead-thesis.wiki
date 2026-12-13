# Building the PDF

## With a local TeX install

```bash
git clone https://github.com/CodeNKoffee/scout-ahead-thesis.git
cd scout-ahead-thesis
latexmk -pdf main.tex
```

You need `memoir` and `natbib`. If a package is missing, install it with your TeX distribution's package manager.

## On Overleaf

1. Upload the repository folder as a project.
2. Set `main.tex` as the main document.
3. Recompile.

## After a build

Copy the PDF to `docs/Scout_Ahead_Closing_the_Implementation_Gap.pdf` as well as the repository root, so the site serves the latest version.

## Common problems

| Problem | Fix |
|---|---|
| Citations show as [?] | Run `latexmk` again so BibTeX and the references settle. |
| `unsrtnat.bst` not found | Install the `natbib` package. |
| Links are not blue | Check that `hyperref` loaded with `colorlinks=true` in `thesis-preamble.tex`. |
