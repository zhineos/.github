# Zhineos

Physics calculations, both numerical and analytical, revisited and collected in one place.

I created this organization to bring together the physics work I have taken
up again from my earlier research: cosmology (from my undergraduate studies,
before I started my master's in 2006), condensed matter (from 2010), and
particle physics (from 2016). For now it is a single place to keep these
projects as I return to them, clean them up, and extend them.

## What you'll find here

- Numerical calculations and simulations: the code behind each result,
  with instructions for running it.
- Analytical calculations: full derivations, typeset in LaTeX next to the
  code that checks them numerically.
- Machine-checked proofs: Lean 4 formalizations of the exact results, with
  axiom audits, so each theorem can be checked independently.
- Manuscripts and preprints: the write-ups that come out of this work.

Each project has its own repository, and its README explains what the
project contains and how to reproduce its results.

## Projects

### Cosmology

Coming soon: Bianchi metrics and anisotropic cosmological models, starting
with Bianchi I, from my undergraduate work.

### Condensed matter

| Repository | Description |
|---|---|
| [hubbard-spectral-moments](https://github.com/zhineos/hubbard-spectral-moments) | Spectral moments of the strongly repulsive Hubbard model on finite graphs: connectivity, exchange and virtual doublons. Paper ([arXiv:2611.19929](https://arxiv.org/abs/2611.19929)), code, checks and a Lean 4 formalization of 51 theorems; software DOI [10.5281/zenodo.24244236](https://doi.org/10.5281/zenodo.24244236). Builds on D. Souza and F. Claro, [arXiv:1005.1857](https://arxiv.org/abs/1005.1857) (2010). |
| [hubbard-graph-theorems](https://github.com/zhineos/hubbard-graph-theorems) | Two exact results that build on the spectral moments: weighted triangle identities, where the projected third moment and the virtual-doublon cross trace both depend on the hopping only through Tr h³, and excess-doublon spectral selection, where at half filling the excess-one group receives a fraction O(U⁻⁴) of the onsite-pair weight. Two manuscripts, Lean 4 proofs (83 audited declarations), exact checks and evidence archives; DOI [10.5281/zenodo.24723203](https://doi.org/10.5281/zenodo.24723203). |
| [interaction-controlled-pair-dynamics](https://github.com/zhineos/interaction-controlled-pair-dynamics) | Certified two-electron dynamics on a four-molecule Hubbard network. Reversing one hopping orbit at fixed magnitudes and repulsion reorders a prepared pair's directional excursion; with the same initial state in both arms, the excursion contrast is certified negative at the molecular repulsion and positive at U = 0, so the interaction alone reverses the ordering, with a crossover in between. Manuscript, registered protocols, interval-arithmetic certificates with exact-rational reductions, Lean 4 proofs (67 audited declarations) and 9 GB of numerical archives; DOI [10.5281/zenodo.24863708](https://doi.org/10.5281/zenodo.24863708). |
| [physics-reference-library](https://github.com/zhineos/physics-reference-library) | Curated bibliography for this work: BibTeX, a catalog with DOI and arXiv links, and an index of the Lean theorems linked to their source lines. |

Further results will be added as their papers are released.

### Particle physics

Coming soon: the work from 2016.

---

Website: [zhineos.org](https://zhineos.org)
