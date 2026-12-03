# What the phases of a typical material can hide

## For almost every interaction on a fixed finite stencil, every coexistence of translation-invariant phases that the stencil's observables can see carries a latent heat, at a temperature computable from the interaction; spatially varying materials can coexist on far more complicated sets of temperatures

Seth Douglas and Nidhal Mghirbi. Preprint, version 1.0.1, December 2026. [Archive DOI](https://doi.org/10.5281/zenodo.24781638) (all versions); version 1.0.1: [10.5281/zenodo.24793197](https://doi.org/10.5281/zenodo.24793197); version 1.0.0: [10.5281/zenodo.24781639](https://doi.org/10.5281/zenodo.24781639).

## Abstract

Can a typical material have an uncomputable phase diagram? Known undecidable phase behaviour in lattice models comes from engineered interactions, and where our examples make the phase undecidable, heat cannot see it: the coexisting phases have equal energy. We show why, and that this is rare where the interaction's own observables see the phase. For every translation-invariant interaction, a coexistence temperature of invariant Gibbs measures not computable from the interaction carries no latent heat, and latent heats are countable. Coexistence without latent heat that one coupling can see occurs only on a null set of values of that coupling, of Hausdorff dimension at most 1/2: horizontal tangents of Clausius–Clapeyron curves. Fix a stencil, a finite window of sites, and vary every entry of the energy table. For almost every table, at every temperature, invariant Gibbs measures with equal energy agree on every observable of the stencil, and one algorithm computes from the table the curve of these observables against temperature and, for each size, a finite list of temperatures containing every larger jump; each latent heat is computable from the table by an algorithm that depends on it. For almost every attractive binary table, uniqueness among all Gibbs measures fails exactly at latent heats. What can remain is coexistence that no observable of the stencil sees, on open sets of tables of a stencil that does not generate the lattice, by breaking a symmetry every such table has. Spatially varying materials escape: their coexistence sets in a temperature band are exactly the effective F_σ sets, one material coexists exactly at the Martin-Löf random temperatures, and one stationary disorder law of full support makes the phase question at rational temperatures almost surely undecidable even with a halting oracle, while Baire-typical materials have one Gibbs measure at every temperature.

## Results

- **Theorem A (coexistence invisible to heat is exceptional in every coupling).** For any two absolutely summable interactions Φ_0 and W, the couplings λ at which, at some temperature, two translation-invariant (TI) Gibbs measures of Φ_0 + λW have equal energy density and different densities of W form a countable union of compact Lebesgue-null sets, of Hausdorff dimension at most 1/2. In a smooth phase diagram these are the points where a coexistence curve has a horizontal tangent, by the Clausius–Clapeyron equation; the theorem is the corresponding Sard theorem, with no smoothness assumed. For computable Φ_0 and W the compact sets are uniformly Π^0_1, so every Kurtz random and every weakly 1-generic coupling lies outside them.
- **Theorem B (the stencil shield).** Fix a finite stencil Λ and a finite alphabet, and let every entry of the energy table vary. Outside a Lebesgue-null set of tables, contained in a countable union of closed nowhere dense sets, at every temperature the Λ-marginals of the TI Gibbs measures form a point or a segment on which the energy is injective, a segment exactly at the latent heats; so TI Gibbs measures that differ on some observable of the stencil have different energy densities. For these tables one algorithm computes from the table the curve of the stencil's expectations against temperature, with its vertical segments at the latent heats, and, for every rational δ > 0, a finite list of temperatures that contains every jump of size at least δ. For every interaction, each temperature that carries a latent heat is computable from the interaction, by an algorithm that depends on that temperature, so a coexistence temperature that is not computable from the interaction is invisible to heat. The equal-spectrum tables of our earlier undecidable phase alternative have no latent heat at any temperature and lie in this null, meagre exceptional set (Section 4).
- **Theorem C (attractive binary tables: all Gibbs measures).** For almost every strictly submodular (attractive) table of binary spins, and for a comeagre set of them, the Gibbs measure is unique, among all Gibbs measures, at every temperature except those that carry a latent heat; these temperatures are countable, each is computable from the table, and none is rational.
- **Theorem 5.1 (generic phase rule along the temperature axis).** Let K be a finite group of symmetries (alphabet permutations combined with lattice automorphisms; K may be trivial), and consider the K-invariant interactions of a separable Banach space of interactions, long- or short-range. Outside a countable union of closed, nowhere dense, Haar-null sets, at every temperature the ergodic TI Gibbs measures form one K-orbit, or two K-orbits with different energy densities, the latter exactly at the latent heats: off the latent heats, coexistence of TI phases is spontaneous breaking of the symmetry that the class imposes, which is Landau's principle as a genericity theorem. With a tail of unbounded range outside a Haar-null set, almost every table of a stencil has this property (Corollary 5.2).
- **Theorem D (hidden coexistence on open sets).** TI Gibbs measures that agree on every observable of the stencil can still differ, on open sets of tables. (i) On Z^2, for the stencil {0, 2e_1, 2e_2}, whose differences generate only 2Z^2, an open set of tables has, at all low temperatures, three distinct TI Gibbs measures with the same stencil marginal. (ii) In the 26-dimensional class of interactions of binary spins on Z^2 made of a one-site table and pair tables on six bonds, every table commutes with the reflection x ↦ −x, and an open set has, at all low temperatures, two distinct TI Gibbs measures, exchanged by the reflection, that give every pair of spins the same law. In both, the hidden coexistence is spontaneous breaking of a symmetry that the class imposes. Whether hidden coexistence is null for a stencil whose differences generate Z^d is open (Question 1).
- **Theorems E and F (spatially varying materials).** For every effective F_σ set S of inverse temperatures in [1, 2] there is a computable material on Z^3 whose table varies from site to site, with rational energies, that has more than one Gibbs measure exactly at the inverse temperatures in S; with Proposition 7.1, these are exactly the coexistence sets in [1, 2] of such materials. In particular one computable material has more than one Gibbs measure exactly at the Martin-Löf random inverse temperatures in [1, 2]: at almost every one, and at no computable one. On the space of all site-dependent tables on a fixed stencil of Z^3 with entries in a fixed interval, an effectively comeagre set has a unique Gibbs measure at every temperature, while under a computable, translation-invariant, ergodic law whose support is the whole space, almost every sample has more than one Gibbs measure at inverse temperature 1000^n exactly when n lies in a fixed Σ^0_2-complete set: measure and category disagree.
- **The proofs.** The homogeneous results rest on one inequality that the variational principle gives between TI Gibbs measures at two temperatures and two couplings (Lemma 3.1), and on a covering lemma of Sard type (Lemma 3.2); Fubini over the entries of the table gives the stencil shield, and a resolvent of the convex pressure parametrizes the graph computably. Theorem C imports the FKG inequalities, Theorem D Pirogov–Sinai theory (in dimension at least two, with a common blocking) and the Onsager–Yang solution with its infinite-volume identification by Benettin, Gallavotti, Jona-Lasinio and Stella, and Theorems E and F planar random-cluster theory, each stated with its sources where it is used.

## Archive contents

- `paper/` contains the manuscript PDF (`main.pdf`), the LaTeX sources (`main.tex` and the section files it includes), the plain-text abstract (`abstract.txt`), the build script `build.py` and build instructions (`README.txt`).
- The root contains citation metadata, licensing information and `SHA256SUMS`, the SHA-256 digest of every distributed file except the checksum list itself. Verify it from the archive root with `sha256sum -c SHA256SUMS`.

## Build the paper

From `paper/`, with Python 3.8 or later and an existing pdfLaTeX installation:

```sh
python build.py
```

The script runs pdfLaTeX three times in a new temporary directory, stops on any LaTeX warning, undefined reference, or overfull or underfull box, and copies the result to `main.pdf`. Without Python, run three pdfLaTeX passes from `paper/`:

```sh
pdflatex -no-shell-escape -interaction=nonstopmode -halt-on-error main.tex
pdflatex -no-shell-escape -interaction=nonstopmode -halt-on-error main.tex
pdflatex -no-shell-escape -interaction=nonstopmode -halt-on-error main.tex
```

MiKTeX users may add `-disable-installer`. No bibliography program, external images or shell escape is required; the figure is drawn with TikZ. [Build instructions](paper/README.txt)

## Changes in version 1.0.1

- Corrections and clarifications only. The statements of all theorems, propositions, lemmas, corollaries and definitions and of Question 1 are unchanged, and so is the numbering.
- Section 6 now states the Pirogov–Sinai input in full: dimension at least two, a common periodic blocking of the ground configurations, and perturbations taken from a class on which all ground configurations keep the same energy density, with control uniform over that class. The proof of Theorem D uses blocks of side 2 in part (i) and of side 6 in part (ii), and part (i) now also cites the identification of Yang's formula with the infinite-volume spontaneous magnetization by Benettin, Gallavotti, Jona-Lasinio and Stella.
- The subtitle, the abstract, the introduction and the discussion now keep apart where coexistence occurs, how large a latent heat is, and deciding uniqueness at a given real temperature, and they say that the results concern translation-invariant Gibbs measures.
- Coexistence without latent heat is described as a horizontal tangent of a Clausius–Clapeyron curve, which includes extrema, stationary inflections and flat branches, rather than as a turning point.
- The paragraph on the equal-spectrum tables in Section 6 now speaks of admissible directions within each permutation chart of that class, which is generally not a linear space.
- The discussion credits the effective pressure and equilibrium-graph results of Gayral, Sablik and Taati, and relates Theorem D(ii) to homometry.

## Note on AI assistance

The language models Claude Opus 5.5, Claude Fable 5.2, GPT-6.2 Sol and GPT-6.2 Astra assisted with this work; the authors take responsibility for every claim (see "How this work was done" in the paper).

## Citation and license

Douglas, Seth, and Nidhal Mghirbi (2026). *What the phases of a typical material can hide: for almost every interaction on a fixed finite stencil, every coexistence of translation-invariant phases that the stencil's observables can see carries a latent heat, at a temperature computable from the interaction; spatially varying materials can coexist on far more complicated sets of temperatures*. Version 1.0.1. Zenodo. https://doi.org/10.5281/zenodo.24793197. [Citation metadata](CITATION.cff)

Paper and documentation are licensed under CC BY 4.0; the build script under MIT or Apache-2.0, at your option. [Licensing details](RIGHTS.md)
