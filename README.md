# Simultaneous Hall rays for weighted lattice sums

**Robin Gounder** (Vaionex Corporation) and **Samuel Schmidt** (Vaionex Corporation and Cornell University)

Correspondence may be sent to [robin@vaionex.com](mailto:robin@vaionex.com).

Research preprint · 21 December 2026 · 12 pages

[Read the PDF](https://github.com/Kohze/simultaneous-hall-rays/releases/download/v1.0.0/Simultaneous-Hall.pdf) · [LaTeX source](Simultaneous-Hall.tex) · [BibTeX](Simultaneous-Hall.bib) · [Source package](https://github.com/Kohze/simultaneous-hall-rays/releases/download/v1.0.0/Simultaneous-Hall-source.zip) · [Release](https://github.com/Kohze/simultaneous-hall-rays/releases/tag/v1.0.0)

## Result and scope

At each sufficiently large fixed Lagrange value, a finite family of Gaussian-weighted lattice sums has a joint spectrum governed by coordinatewise maxima of a periodic curve and its translates. Pairwise nonproportional weights give interior, with exact realization of compact subsets and dimension bounds for the corresponding slope sets.

The result concerns large Lagrange values and compact subsets of the limiting interior. It leaves the first possible starting point of the ray and the boundary classification open.

## Reproduction

Compile `Simultaneous-Hall.tex` in this directory with pdfLaTeX three times. The source is self-contained and uses the standard article class. The references are included in the file.

This is an analytic paper. There is no separate numerical certificate or Lean project. The references and the scope section specify the inputs and the unresolved boundary questions.

## Environment

A TeX distribution with pdfLaTeX, Latin Modern, the AMS packages, mathtools, geometry, hyperref, microtype, booktabs and TikZ suffices for the paper.

## Files and history

This edition is also part of the [21 December collection](https://github.com/Kohze/mathematics-manuscripts-2026-12-20/releases/tag/transport-papers-2026-12-21). The collection and this paper release use identical PDFs and LaTeX sources.

The [repository manifest](SHA256SUMS) covers tracked files other than itself. The manifest on the release page covers the individual downloads. The source package has a separate manifest, and includes the paper as it appears in the collection. Run the following to verify the GitHub release attestation.

```sh
gh release verify v1.0.0 --repo Kohze/simultaneous-hall-rays
```

## Disclosure

OpenAI tools assisted with mathematical development, computation and manuscript preparation. Each manuscript describes the role of this assistance. These are research preprints. Independent mathematical review and assessment of priority remain outstanding.
