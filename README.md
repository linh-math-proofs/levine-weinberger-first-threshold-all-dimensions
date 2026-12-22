# The First Levine–Weinberger Threshold μ_{d+1} < λ_1 on Every Bounded Open Set in ℝ^d

**Author:** Linh V. H. Le (ORCID: [0009-0009-4743-5806](https://orcid.org/0009-0009-4743-5806))  
**Zenodo Archive (Concept DOI):** [https://doi.org/10.5281/zenodo.25546256](https://doi.org/10.5281/zenodo.25546256)  
**Read:** [Overview](OVERVIEW.pdf) · [Research Note](RESEARCH_NOTE.pdf)

## Quick Idea (Overview)

[![Research Overview](OVERVIEW.png)](OVERVIEW.pdf)

**Download:** [Overview PDF](https://github.com/linh-math-proofs/levine-weinberger-first-threshold-all-dimensions/raw/main/OVERVIEW.pdf) · [Research Note PDF](https://github.com/linh-math-proofs/levine-weinberger-first-threshold-all-dimensions/raw/main/RESEARCH_NOTE.pdf) · [Preview PDFs on Zenodo](https://doi.org/10.5281/zenodo.25546256)

Levine and Weinberger proved in 1986 that the Neumann eigenvalues μ_j and Dirichlet eigenvalues λ_k of the Laplacian on a bounded convex domain in ℝ^d satisfy μ_{k+d} ≤ λ_k, and the same inequality is conjectured for all bounded domains. We prove the first case k = 1 in every dimension, with a uniform gap: for every d ≥ 2 and every nonempty bounded open set Ω ⊂ ℝ^d we have μ_{d+1}(Ω) ≤ c_d λ_1(Ω), where c_2 = 14/15, c_d ≤ 199/200 for all d ≥ 3, and lim sup_{d→∞} c_d ≤ 4/e². No convexity, connectivity, or boundary regularity is assumed. Previously the case k = 1 was known for planar Lipschitz domains and for d ≥ 12. Affine test functions settle every set that is not thin in some direction; for a thin set, a symmetrization argument forces excess volume over the Faber–Krahn ball, and a Hilbert–Schmidt count of plane waves along the hyperplane orthogonal to the thin direction converts this excess into more than d Neumann levels below λ_1.

## Repository layout

| path | what |
|---|---|
| [`OVERVIEW.pdf`](OVERVIEW.pdf) / [`OVERVIEW.tex`](OVERVIEW.tex) | Short standalone Overview of the result, obstruction, and proof mechanism |
| [`RESEARCH_NOTE.pdf`](RESEARCH_NOTE.pdf) / [`RESEARCH_NOTE.tex`](RESEARCH_NOTE.tex) | Complete self-contained Research Note (PDF and LaTeX source) |
| [`CITATION.cff`](CITATION.cff), [`LICENSE`](LICENSE) | Citation metadata and Apache-2.0 license |

## Notes

- **AI assistance.** The proof search, computational verification, and exposition were developed with extensive assistance from AI language models. AI systems are not authors; the author takes full responsibility for the released work.

## License

This repository is licensed under the Apache License, Version 2.0 (SPDX: `Apache-2.0`); see [`LICENSE`](LICENSE).

## Citation

Citation metadata is also provided in [`CITATION.cff`](CITATION.cff):

```bibtex
@misc{le_2026_levine_weinberger_first_threshold_all_dimensions,
  author       = {Linh V. H. Le},
  title        = {The First Levine–Weinberger Threshold μ_d+1 < λ_1 on Every Bounded Open Set in ℝ^d},
  year         = {2026},
  doi          = {10.5281/zenodo.25546256},
  url          = {https://doi.org/10.5281/zenodo.25546256}
}
```
