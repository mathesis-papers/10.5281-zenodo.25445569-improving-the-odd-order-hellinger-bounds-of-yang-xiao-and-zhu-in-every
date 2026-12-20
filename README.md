# Improving the odd-order Hellinger bounds of Yang, Xiao and Zhu in every dimension

**Authors:** Haobo Ma, Wenlin Zhang

We answer the optimality question of Yang, Xiao and Zhu (arXiv:2611.17288v1, Sec. V.A, p. 12, after Eq. (65)) in the negative for every d ≥ 2 and k > 2 by adding an angular term to their polynomial and retaining a quartic term in the Hellinger distance. For pure states measured by any exact projective design of strength at least 2k − 1, the coefficient of infidelity increases by more than 1/72. For qubits it increases from 1/3 to 23/60. In every dimension, strength four already improves the sharp third-order guarantee.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.25445570](https://doi.org/10.5281/zenodo.25445570)
- Concept DOI: [https://doi.org/10.5281/zenodo.25445569](https://doi.org/10.5281/zenodo.25445569)
- License: CC-BY-4.0
- Version: 1
- Mathesis record: [yang-xiao-zhu-2026-qubit-hellinger](https://mathesis-omega-research.apps.chrono-ai.fun/papers/yang-xiao-zhu-2026-qubit-hellinger?version=1)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Improving the odd-order Hellinger bounds of Yang, Xiao and Zhu in every dimension. Mathesis, version 1. https://doi.org/10.5281/zenodo.25445570

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/ee4601fbbbdee9b9942514460e812a4bc5b6a07b/D5/S3/QuantumBounds/Designs/YangQubitHellinger/QubitHellinger.lean) | No public receipt |
| Proposition (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/ee4601fbbbdee9b9942514460e812a4bc5b6a07b/D5/S3/QuantumBounds/Designs/YangQubitHellinger/QubitHellinger.lean) | No public receipt |
| Corollary (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/ee4601fbbbdee9b9942514460e812a4bc5b6a07b/D5/S3/QuantumBounds/Designs/YangQubitHellinger/QubitHellinger.lean) | No public receipt |
| Corollary (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/ee4601fbbbdee9b9942514460e812a4bc5b6a07b/D5/S3/QuantumBounds/Designs/YangQubitHellinger/QubitHellinger.lean) | No public receipt |
| Corollary (s5) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/ee4601fbbbdee9b9942514460e812a4bc5b6a07b/D5/S3/QuantumBounds/Designs/YangQubitHellinger/QubitHellinger.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
