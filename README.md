# Simultaneous Hall rays for weighted lattice sums

**Published research report** · 22 December 2026 · 12 pages · v1.0.1

**Robin Gounder** (Vaionex Corporation) and **Samuel Schmidt** (Vaionex Corporation and Cornell University)

Correspondence may be sent to [robin@vaionex.com](mailto:robin@vaionex.com).

[Read the PDF](Simultaneous-Hall.pdf) · [LaTeX source](Simultaneous-Hall.tex) · [BibTeX](Simultaneous-Hall.bib) · [Source archive](https://github.com/Kohze/simultaneous-hall-rays/releases/download/v1.0.1/Simultaneous-Hall-source.zip) · [Immutable release](https://github.com/Kohze/simultaneous-hall-rays/releases/tag/v1.0.1) · [Zenodo](https://zenodo.org/records/25505259)

## Result and scope

At each sufficiently large fixed Lagrange value, a finite family of Gaussian-weighted lattice sums has a joint spectrum governed by coordinatewise maxima of a periodic curve and its translates. Pairwise nonproportional weights give interior, with exact realization of compact subsets and dimension bounds for the corresponding slope sets.

The result concerns large Lagrange values and compact subsets of the limiting interior. It leaves the first possible starting point of the ray and the boundary classification open.

## Reproduction

Compile `Simultaneous-Hall.tex` in this directory with pdfLaTeX three times. The source is self-contained and uses the standard article class. The references are included in the file.

This is an analytic paper. There is no separate numerical certificate or Lean project. The references and the scope section specify the inputs and the unresolved boundary questions.

## Environment

A TeX distribution with pdfLaTeX, Latin Modern, the AMS packages, mathtools, geometry, hyperref, microtype, booktabs and TikZ suffices for the paper.

## Publication and verification

The authors published this report on 22 December 2026. This edition updates the publication details, citations and archival links. The mathematical results are unchanged from the [previous GitHub edition](https://github.com/Kohze/simultaneous-hall-rays/releases/tag/v1.0.0).

Compile Simultaneous-Hall.tex three times with pdfLaTeX. The archive includes the PDF, source, citation files and supporting material. See [CITATION.cff](CITATION.cff) for the preferred citation.

The repository and the release each have their own SHA256SUMS file. The source archive includes a manifest for its contents. To verify the GitHub release attestation, run

```sh
gh release verify v1.0.1 --repo Kohze/simultaneous-hall-rays
```

## Disclosure

OpenAI tools assisted with mathematical development, computation and manuscript preparation. The report describes this assistance. Independent mathematical review and assessment of priority remain pending.
