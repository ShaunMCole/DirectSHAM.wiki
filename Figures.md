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
| 8 | `S5PanelClustering1.py` | ξ₀ and ξ₂ for four constant-σ_v models vs data, five luminosity bins |
| 9 | `S5PanelClustering2.py` | ξ₀ and ξ₂ for the tuned model (defaults from config.py; CWR draft used σ_{v,0}=0.18, σ_{v,1}=0.30, α_v=0.02) |
| 10 | `compute_hod.py` | Mean halo occupation distribution ⟨N⟩ vs Mhost for each Mr threshold sample |
| 11 | `S5PanelColourClustering2.py` | Red/blue ξ₀ and ξ₂: data and mock, five luminosity bins (Mr<-21.5 to -17.5) |
| 12 | `compute_bias.py` | Linear bias b vs Mr threshold for full, red and blue samples (data circles, mock squares) |
| 13 | `inspect_stellar_masses.py` | CIGALE vs FSF stellar mass comparison: 2D histogram, median, 5th–95th percentile |
| 14 | `plot_nz_mstar.py` | n(z) for Mr and M* threshold samples: CIGALE and FSF curves |
| 15 | `compare_clustering_mstar.py` | ξ₀ and ξ₂ for CIGALE (red) and FSF (green) stellar mass threshold samples |
| 16 | `compare_clustering_sfq.py` | ξ₀ and ξ₂ for star-forming and quenched subsamples, four stellar mass bins (CIGALE sSFR) |
| 17 | `S5PanelClustering2.py` (lightcone mode) | Lightcone mock ξ₀ and ξ₂ vs data, five luminosity bins |
| 18 | `plot_lss_clustering.py --cutsky` | LSS sample ξ₀ and ξ₂: data (black/grey), lightcone mock (blue), cut-sky mock (red) |

### Regeneration status for the Dec 2 2026 default (`seed000_sig_lgv0.24_0.42_fc0.00_al0.03_hm_ahm`)

All model-dependent figures and tables need regenerating; the one-point
figures (3, 4, 6, 7) do not depend on the SHAM parameters.

| Fig./Table | Status |
|------|--------|
| 9 | Done Dec 3 — `S5PanelClustering2.py --seed2 123` (seed000 red, seed123 blue) |
| 10 | Done Dec 3 — `compute_hod.py` |
| 11 | Done Dec 2 — `S5PanelColourClustering2.py` |
| 12 | Done Dec 3 — `compute_bias.py` (open squares for the mock) |
| 15 | Done Dec 7 — `compare_clustering_mstar.py` |
| 16 | Done Dec 7 — `compare_clustering_sfq.py` |
| 17 | Done Dec 7 — `S5PanelClustering2.py --lightcone` |
| 18 | Done Dec 7 — `plot_lss_clustering.py --cutsky` |
| Table 1 | Done Dec 3 — printed by `compute_bias.py` |
| Table 2 | Done Dec 7 — `measure_wp_cigale_bins.py --mode mock --real_space`, then `compute_cigale_stats.py --real_space` (values in [[Samples]]) |

Figures 1, 2, 3, 5, 6, 7 are produced by inspection/diagnostic scripts or
notebooks and do not have a dedicated standalone plotting script in
`pipeline/`.

## Notes on individual figures

### Fig. 8 — constant scatter comparison
`S5PanelClustering1.py` reads clustering output for four constant σ_v values.
Data points use PIP weights; mock curves use unit weights. Key result: no
single constant σ_v fits both bright and faint samples simultaneously.

### Fig. 9 — tuned model
`S5PanelClustering2.py` reads the default model from `config.py` (currently
`seed000_sig_lgv0.24_0.42_fc0.00_al0.03_hm_ahm`). The paper figure uses
`--seed2 123` to overlay a second realisation (random observer position and
box rotation). Data legend in the top panel, mock legend in the second.
Reproduces data well across all five luminosity bins; the two seeds differ
only for −18.5 and −17.5 at s ≳ 20 Mpc/h (cosmic variance).
Output: `S5PanelClustering2_al0.03_seed123_hm_ahm.{pdf,jpg}`.

### Fig. 10 — HOD
`compute_hod.py` reads mock catalogues directly (no clustering .npy files needed)
and computes mean ⟨N⟩ for centrals and satellites in Mhost bins.

### Fig. 11 — colour-dependent clustering
`S5PanelColourClustering2.py` applies the red/blue colour split
(⁰·¹(g−r) ≷ 0.21 − 0.03 Mr) to both data and mock. Model directory from
`config.py` defaults (optional σ_col argument). `compare_clustering_colour.py` is a more
flexible CLI-driven version for diagnostic use.

### Fig. 12 — linear bias
`compute_bias.py` fits the Kaiser monopole model over 10 < s < 40 h⁻¹ Mpc.
Colour split in `get_median_redshift()` and `get_halo_properties()` now uses
`0.21 - 0.03*ABSMAG_RP1` (previously hardcoded `gmr >= 0.6`; fixed Nov 17 2026).
Mock points are open squares on a thin dashed line, drawn beneath the data.
Also prints the Table 1 LaTeX (median halo masses, f_sat). Regenerated for
the Dec 2 default on Dec 3: full sample matches throughout (small excess at
−17.5 is cosmic variance); red/blue match for M_r ≳ −20.5, red–blue gap
too small at brighter thresholds.

### Fig. 15 — stellar mass clustering
`compare_clustering_mstar.py` reads data from `16thNov/clustering/data/`
(2dp z formatting; was hardwired to 6thOct until Dec 7) and mock from the
model directory (3dp). CIGALE red, FSF green. Saves to
`model_dir/diagnostics/stellar_masses/clustering_mstar_5panel.{pdf,jpg}`.

### Fig. 16 — SF/quenched clustering
`compare_clustering_sfq.py` reads data and mock SF/passive clustering results.
Data directories use 2dp z formatting, mock directories 3dp (fixed Dec 7).
Saves to `model_dir/diagnostics/stellar_masses/clustering_sfq_5panel.{pdf,jpg}`
(four panels; log M* > 11.10 omitted).

### Fig. 17 — lightcone clustering
`S5PanelClustering2.py --lightcone`. Reads lightcone clustering from
`model_dir/clustering/Mr*_z*_lightcone/` (measured with
`measure_mock_clustering.py --lightcone`). Output
`S5PanelClustering2_lightcone_al0.03_hm_ahm.{pdf,jpg}`. Bright three samples
match the cut-sky mock; the two faintest are slightly higher (more evolved
low-z snapshots) and above the data at s ≳ 10 Mpc/h.

### Fig. 18 — LSS large-scale clustering
`plot_lss_clustering.py --cutsky` reads from `lightcone_.../clustering/lss/`
(data and lightcone mock) and `model_dir/clustering/lss/mock_cutsky/`.
Output `plot_lss_clustering_cutsky.{pdf,jpg}` in the working directory.
Lightcone blue, cut-sky red, solid ξ₀, dashed ξ₂. Regenerated Dec 7 for the
Dec 2 default: both mocks track the data closely to s ≈ 30 Mpc/h (ξ₂ to
≈ 100 Mpc/h); at 40–90 Mpc/h the data ξ₀ lies slightly below the mocks
(≲ 2σ). Lightcone and cut-sky nearly identical (lightcone ξ₀ ~2% higher on
large scales).

## Clustering output file locations

| Sample type | Data | Mock (cut-sky) | Mock (lightcone) |
|-------------|------|----------------|-----------------|
| Luminosity threshold | `16thNov/clustering/data/` | `model_dir/clustering/` | `model_dir/clustering/Mr*_lightcone/` |
| Colour split (red/blue) | `16thNov/clustering/data/Mr*_z*_{red,blue}/` | `model_dir/clustering/Mr*_z*_{red,blue}/` | — |
| Stellar mass / SF/Q | `16thNov/clustering/data/` | `model_dir/clustering/` | — |
| LSS large-scale | `lightcone_dir/clustering/lss/data/` | `model_dir/clustering/lss/mock_cutsky/` | `lightcone_dir/clustering/lss/mock/` |
| CIGALE KP bins w(r_p) | `16thNov/clustering/data/Mcig*/rppi/` | `model_dir/clustering/Mcig*/rppi/` | — |
| CIGALE KP bins real-space ξ(r) (Table 2) | — | `model_dir/clustering/Mcig*_real/smu/` | — |

Clustering results are saved as `.npy` files and can be reloaded with:
```python
from pycorr import TwoPointCorrelationFunction
result = TwoPointCorrelationFunction.load('allcounts_BGS_BRIGHT_GCcomb_....npy')
```

## Directory naming conventions

Data and mock luminosity directories use **2dp** z formatting: `Mr-21.5_z0.02-0.42_red`.
Data stellar mass directories use **2dp** (`Mcig11.1_z0.02-0.42`); mock stellar
mass directories, including SF/passive, use **3dp** (`Mcig11.1_z0.020-0.420_sf`).
xirunpc.py drops trailing zeros from the z limits in file names (0.240 → 0.24).
Scripts must use the correct format when constructing paths — a mismatch
causes silent failures (file not found, no data plotted).
