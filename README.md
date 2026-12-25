# Finite-distance effects and scalar suppression in massive gravity

Figure code for the paper by Chris Choi, Tina Kahniashvili, and Barnabas Poczos.

[Zenodo archive](https://doi.org/10.5281/zenodo.21542567)

Run `reproduce_all_figures.ipynb` from this directory:

```bash
python -m pip install -r requirements.txt notebook
jupyter notebook reproduce_all_figures.ipynb
```

Run all cells in order. Figures are saved as PDFs in `figs/`. To assemble
Figure 2 with its TikZ diagrams, run `pdflatex -output-directory=figs figure2.tex`
from this directory after generating the three catalog-pair PDFs. This step
requires LaTeX with the `standalone` and `tikz` packages.

| Figure | Output in `figs/` |
|---|---|
| 1 | `tensor_gr_distance_coherence_paper.pdf` |
| 2 | `figure2.pdf` and the three `catalog_pair_*_angular_white.pdf` panels |
| 3 | `massive_limit_angular_shapes.pdf` |
| 4 | `cross_correlation_vg_log_L500_L2000_xi30.pdf` |
| 5 | `massive_limit_marginalized_violins_pooled_pta.pdf` |
| 6 | `autocorrelation_finite_distance_one_minus_v_scan.pdf` |
| 7 | `massless_limit_angular_shapes.pdf` |
| 8 | `effective_orf_scalar_suppression_massless_panels.pdf` |
| 9 | `scalar_suppression_convergence_rms.pdf` |

Figure 1 uses `data/tensor_gr_distance_coherence_paper_pair_markers.csv`.
Figure 2 uses `data/catalog_pairs.csv`, with distances in kpc and separations
in degrees, and the TikZ artwork uses `figs/pulsar_white_bg.png`.
Figure 5 uses `data/pooled_pta_distances.csv` with the 101 adopted distances,
uncertainties, and sky positions. The table records the source and adopted
distance model for each pulsar. The 32,768 distance realizations use seed 2317.
The fit uses the individual pair ORFs, and the angular bins are used for the
violins.
