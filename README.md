# Stratify

`Stratify` is a compact LaTeX repository for a Formal Languages and Automata Theory semester paper on transformer expressivity and the Chomsky hierarchy.

The repository keeps the source tree small and readable:

- `flat_paper.tex`: main paper draft
- `flat_refs.bib`: bibliography
- `icml2026.sty`, `icml2026.bst`, `algorithm*.sty`, `fancyhdr.sty`, `forloop.sty`: local style dependencies needed for compilation

## Build

Compile with:

```bash
latexmk -pdf flat_paper.tex
```

The current draft is essay-first: it develops the historical framing, theoretical argument, and experimental plan before adding actual benchmark results.
