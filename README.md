# Unconditional O(1/d) qudit depolarizing quantum capacity thresholds and bosonic limits of phase-covariant Pauli channels

The preprint bounds the gap between the quantum capacity threshold of a depolarizing channel and one half. For a system with $d$ levels, that gap scales as $1/d$. The proof uses symmetric encodings across many channel uses and a limit to a bosonic channel.

[Read the paper](qudit-pauli-capacity.pdf) · [Download the first edition](https://github.com/eprnn/qudit-pauli-capacity/releases/tag/v1.0.0) · [Zenodo](https://doi.org/10.5281/zenodo.25125540) · [alphaXiv v1](https://www.alphaxiv.org/abs/2612.qudit-pauli-capacityv1) · [Research page](https://ernopirinen.com/research/qudit-pauli-capacity/)

Erno Pirinen · [ORCID](https://orcid.org/0009-0006-7538-4661) · 11 December 2026 · v1.0.0 · Preprint, not peer reviewed

## What the bounds say

The noise parameter $q$ is the probability of replacing the input with the maximally mixed state. The threshold $q_{\rm th}(d)$ marks the boundary of positive quantum capacity.

* Theorem 1 gives $q_{\rm th}(d)>1/2-3/d$ for every integer $d\ge 2$. At low dimensions the right side can be negative. Proposition 1 gives a strict improvement over the rank-two threshold of Ganesan for every integer $d\ge 3$. Its finite certificate covers dimensions 3 through 319. The analytic comparison starts at 320.
* Theorem 2 gives an eventual upper bound of 1.29241 on the scaled gap $d(1/2-q_{\rm th}(d))$. The argument gives no practical block length for an arbitrary dimension. The exact asymptotic constant remains open.
* Two derivations give the bosonic limit under an energy constraint. The constraint matters for the channel distance. Separate results cover phase-covariant Pauli channels.
* Corollary 1 relies on Theorem 2 of [Mele et al.](https://arxiv.org/abs/2607.27449v2). The main threshold bounds above do not depend on that input.

## Reproducing the results

Download the four assets from the release into one directory and run `sha256sum -c SHA256SUMS`. The two archives serve different purposes.

* [Editable source](paper-source.zip) contains the text, figures, plotting scripts, locked build inputs and instructions for rebuilding the PDF. Start with its README.
* [Numerical companion](numerical-companion.tar.gz) contains the witnesses, certificates, replay code and algebra checks. Extract it into an empty directory. Begin with `companion/README.md`, then use `companion/d14-certificates/README.md` for this edition. The plotting files under `d14-certificates/paper-figures/` are superseded. Use the source ZIP for the final figures.

For the remainder bound in Theorem 1 use the conservative value 55.703. The separate tighter value 55.702081 credited in the disclosure is absent from the archived certificate. In Figure 2(c), the dashed guide at 1.5 represents the displaced-pair comparison. The Gaussian bar at 2 is a separate comparison.

## AI use and verification

Erno Pirinen directed the programme, set verification standards and takes responsibility for the manuscript. AI systems produced the derivations, computations, checks and text. No human verified the proofs or computations. The AI Use Disclosure on pages 20–21 and `CONTRIBUTIONS.md` inside the source archive describe each model’s work and the limits of the independent checks.

Lean checks twelve algebraic statements. The formal coverage map in `companion/algebra/COVERAGE.md` lists their hypotheses and the differences from the printed results. No numbered theorem in the paper has been formalized in full.
