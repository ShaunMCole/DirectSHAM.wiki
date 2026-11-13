# Figures

Script-to-figure mapping for Cole et al. (2026). All plotting scripts are in
`pipeline/`. Clustering inputs are `.npy` files loadable with
`TwoPointCorrelationFunction.load()` from pycorr.

## Figure inventory

| Fig. | Script | Description |
|------|--------|-------------|
| 1 | — | Schematic of volume-limited samples for abundance matching: bluest/reddest/global magnitude limits vs redshift |
| 2 | — | Sky coverage of North and South mock catalogues |
| 3 | — | Redshift distributions: BGS data, randoms, mock (North upper, South lower) |
| 4 | `plot_nz_mstar.py` | Comoving number density n(z) for Mr threshold samples: data, randoms, mock |
| 5 | — | Redshift cone plots: BGS data and Uchuu mock (180° < RA < 275°, 30° < Dec < 35°) |
| 6 | — | Absolute magnitude distributions in redshift shells: data, randoms, mock |
| 7 | — | Colour distributions in redshift shells: data, randoms, mock |
| 8 | `compare_clustering_vpeak_scatter.py` | ξ₀ and ξ₂ for five constant-σ_v models vs data, five luminosity bins |
| 9 | `S5PanelClustering2.py` | ξ₀ and ξ₂ for tuned luminosity-dependent scatter model (σ_{v,0}=0.18, σ_{v,1}=0.30) |
| 10 | `compare_clustering_colour.py` | Red/blue ξ₀ and ξ₂: data and mock, five luminosity bins |
| 11 | `plot_linear_bias.py` | Linear bias b vs Mr threshold: full, red, blue samples (data circles, mock squares) |
| 12 | `inspect_stellar_masses.py` | CIGALE vs FSF stellar mass comparison: 2D histogram, median, 5th–95th percentile |
| 13 | `plot_nz_mstar.py` | n(z) for Mr and M* threshold samples: CIGALE and FSF curves |
| 14 | `compare_clustering_mstar.py` | ξ₀ and ξ₂ for CIGALE (red) and FSF (green) stellar mass threshold samples |
| 15 | `plot_sfq_clustering.py` | ξ₀ for star-forming and quenched subsamples, four stellar mass bins (CIGALE sSFR) |
| 16 | `measure_lightcone_clustering.py` | Lightcone mock ξ₀ and ξ₂ vs data, five luminosity bins |
| 17 | `plot_lss_clustering.py` | LSS sample ξ₀ and ξ₂: data (black/grey), lightcone mock (red), cut-sky mock (blue) |

Figures 1, 2, 3, 5, 6, 7 are produced by inspection/diagnostic scripts or
notebooks and do not have a dedicated standalone plotting script in
`pipeline/`.

## Notes on individual figures

### Fig. 8 — constant scatter comparison
Run `compare_clustering_vpeak_scatter.py` with `--sigma_v 0.04 0.08 0.15 0.20`
to reproduce the four coloured curves. Data points use PIP weights; mock
curves use unit weights. Key result: no single constant σ_v fits both bright
and faint samples simultaneously.

### Fig. 9 — tuned model
`S5PanelClustering2.py` reads clustering output from the best-fit model
directory `seed000_sig_lgv0.18_0.30_fc0.00_al0.00`. Reproduces data well for
the three brightest bins; residual deficit remains at Mr < −18.5 and −17.5.

### Fig. 10 — colour-dependent clustering
`compare_clustering_colour.py` applies the red/blue colour split
(⁰·¹(g−r) ≷ 0.21 − 0.03 Mr) to both data and mock. σ_col = 0 throughout;
the assembly bias signal from f_col,proxy alone reproduces red/blue
difference well for brighter samples. Blue clustering underpredicted at
fainter luminosities — motivation for exploring non-zero σ_col.

### Fig. 11 — linear bias
Bias estimated by fitting the Kaiser monopole model
ξ₀(s) = b² (1 + ²⁄₃β + ¹⁄₅β²) D²(z_eff) ξ_lin(s, z=0)
over 10 < s < 40 h⁻¹ Mpc, where β = f/b and f ≈ Ωm(z_eff)^0.6.
Error bars on data are formal uncertainties from diagonal jackknife covariance
and underestimate the true uncertainty.

### Fig. 14 — stellar mass clustering
CIGALE solid curves, FSF dotted curves. The two VACs require different M*
thresholds to match the same number density (offset ~0.35 dex). Agreement
between CIGALE and FSF is good at log M* ≲ 10.1; mock overestimates
clustering at log M* ≳ 10.6, mirroring the bright-end luminosity discrepancy.

### Fig. 16 — lightcone clustering
Uses output from `lightcone_sig_lgv0.18_0.30_fc0.00_al0.00/clustering/`.
Lightcone and cut-sky results virtually identical for Mr < −19.5; lightcone
marginally higher amplitude at Mr < −18.5 and −17.5, in slightly better
agreement with data.

### Fig. 17 — LSS large-scale clustering
Output under `lightcone_.../clustering/lss/`. Mock monopole tracks data well
from 1–60 Mpc/h including the BAO peak around 100 Mpc/h; both diverge above
~80 Mpc/h where data error bars become large. Cut-sky and lightcone mocks
are compared on the same axes using the `--cutsky` flag.

## Clustering output file locations

| Sample type | Data | Mock (cut-sky) | Mock (lightcone) |
|-------------|------|----------------|-----------------|
| Luminosity threshold | `6thOct/clustering/data/` | `model_dir/clustering/` | `lightcone_dir/clustering/` |
| Stellar mass / SF/Q | `6thOct/clustering/data/` | `model_dir/clustering/` | — |
| LSS large-scale | `lightcone_dir/clustering/lss/data/` | `model_dir/clustering/lss/mock_cutsky/` | `lightcone_dir/clustering/lss/mock/` |
| CIGALE KP bins w(r_p) | `6thOct/clustering/data/Mcig*/rppi/` | `model_dir/clustering/Mcig*/rppi/` | — |
| CIGALE KP bins w(r_p) | `6thOct/clustering/data/Mcig*/rppi/` | `model_dir/clustering/Mcig*/rppi/` | — |

Clustering results are saved as `.npy` files and can be reloaded with:
```python
from pycorr import TwoPointCorrelationFunction
result = TwoPointCorrelationFunction.load('allcounts_BGS_BRIGHT_GCcomb_....npy')
```