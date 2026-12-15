# Pipeline

## Computing environment

All work runs on NERSC Perlmutter. Login nodes are sufficient for most steps;
compute nodes are required for `make_checkpoint.py`, `make_checkpoint_snap.py`
and all clustering scripts. **Always request 400 GB** — 128 GB causes OOM
failures on large random files (50M rows); 400 GB is sufficient and easier
to schedule than 512 GB.

**Always run scripts from `~/DirectSHAM/pipeline/`** — a `data/` symlink there points to the K-correction files. Running from the parent directory will fail with a `FileNotFoundError` on the K-correction data.

```bash
# Set up the DESI software environment
source /global/common/software/desi/users/adematti/cosmodesi_environment.sh main
export PYTHONPATH=:$SCRATCH/LSS/py:$HOME/DirectSHAM/pipeline:$PYTHONPATH

# Allocate an interactive compute node (max 4 hr on interactive QOS)
salloc --nodes=1 --qos=interactive --constraint=cpu --account=desi \
       --mem=400GB --time=04:00:00
```

Git workflow:
```bash
cd ~/DirectSHAM
git add pipeline/
git commit -m "message"
git push
```
Patches prepared elsewhere (`git diff > file.patch`) are applied with
`git apply --check file.patch && git apply file.patch` from the repo root.

Useful bash functions (add to `~/.bashrc`):
```bash
# List column names in a FITS file
columns() { python -c "import fitsio; h=fitsio.read_header('$1',ext=1); [print(c['ttype']) for c in h.records() if 'ttype' in c]"; }

# Show metadata key-value pairs in a FITS file
fitsmeta() { python -c "
from astropy.io import fits
with fits.open('$1') as h:
    for ext in [0,1]:
        hdr = h[ext].header
        if len(hdr) <= 4: continue
        print(f'--- HDU {ext} ---')
        for k,v in hdr.items():
            if k not in ('','COMMENT','HISTORY'): print(f'  {k:<20s} {v}')
"; }
```

## Data locations

| Item | Path |
|------|------|
| BGS DR2 data | `$DATA_DIR/16thNov/BGS_BRIGHT_16thNov.fits` |
| BGS augmented (with M*) | `$DATA_DIR/16thNov/BGS_BRIGHT_16thNov_augmented.fits` |
| K-corrections, CWR (Iron FSF) | `$DATA_DIR/kcorr_data/` (= `pipeline/data`; read-only) |
| K-corrections, Loa model-only | `$DATA_DIR/kcorr_loa_model/` (with the training table `fsf_loa_v2.0_main_bright_model.fits`) |
| BGS-BRIGHT + BGS-FAINT, Loa K, Om0=0.315 | `$DATA_DIR/LOA_14thDec/BGS_{BRIGHT,FAINT}_14thDec.fits` |
| BGS-FAINT, CWR K, Om0=0.313 (superseded) | `$DATA_DIR/FAINT_7thDec/` |
| Fibre-flux fraction table | `$DATA_DIR/fibre/fibre_fraction_dr9.fits` |
| Loa FastSpecFit catalogues | `/global/cfs/cdirs/desi/vac/dr2/fastspecfit/loa/v2.0/catalogs/fastspec-loa-main-bright-nside1-hp??.fits` |
| Fordata randoms | `$DATA_DIR/16thNov/rancat_fordata_{N,S,NGC,SGC}.fits` |
| Formock randoms | `$DATA_DIR/16thNov/rancat_formock_{N,S,NGC,SGC}.fits` |
| Mock catalogues (default) | `$DATA_DIR/16thNov/N_neigh_lum50/seed000_sig_lgv0.24_0.42_fc0.00_al0.03_hm_ahm/mock_{N,S,NGC,SGC}.fits` |
| Lightcone catalogues | `$DATA_DIR/16thNov/lightcone_sig_lgv0.24_0.42_fc0.00_al0.03_hm_ahm/mock_lightcone_{N,S,NGC,SGC}.fits` (built Dec 3 2026; CWR version under `6thOct/lightcone_sig_lgv0.18_0.30_fc0.00_al0.00/`) |
| Lightcone checkpoints | `$DATA_DIR/16thNov/lightcone_sig_lgv0.24_0.42_fc0.00_al0.03_hm_ahm/subhalos_{N,S}_snap{39,40,41,43,45,47,50}.fits` |
| Data clustering | `$DATA_DIR/16thNov/clustering/data/` |
| Mock clustering (cut-sky) | `$DATA_DIR/16thNov/N_neigh_lum50/.../clustering/` |
| Mock clustering (lightcone) | `$DATA_DIR/16thNov/lightcone_.../clustering/` |
| LSS clustering output | `...clustering/lss/{data,mock,mock_cutsky}/smu/` |
| CIGALE VAC (v2.0) | `/global/cfs/cdirs/desi/science/gqp/y3gqp/v2.0/st_mass_MS_cigale/BGS_BRIGHT-loa-LSSv2.1-cigale-v1.0.fits` |
| FSF VAC | `/global/cfs/cdirs/desicollab/science/gqp/y3gqp/v1.0/parent/BGS_ANY-y3gqp-parent-fsf-v1.0.fits` |
| Parent catalogues (PIP weights) | `/global/cfs/cdirs/desi/survey/catalogs/DA2/LSS/loa-v1/LSScats/v2.1/` |
| Uchuu halo catalogues | `/global/cfs/cdirs/desi/mocks/cai/Uchuu-SHAM/Uchuu-halo-catalogs/halodir_{index:03d}/` |

where `$DATA_DIR = /global/cfs/cdirs/desi/users/smcole/DirectSHAM/`.

## Scripts

### Configuration

| File | Description |
|------|-------------|
| `config.py` | Central configuration: data paths, default parameters, cosmology, lightcone shell definitions |
| `pipeline_utils.py` | Shared utilities: `setup_logging()`, `make_paths()`, `make_lightcone_paths()`, `write_fits_meta()` |
| `MockCode.py` | Core SHAM engine: shell-by-shell matching, FracZpeak computation, two-parameter colour matching |

### Input catalogues and K-corrections (branch `bgs-faint`)

The analysis modules (`catalogue_analysis.py`, `kcorrections.py`,
`redshift_weights.py`, `rootfinders.py`, `cosmology.py`) are in `pipeline/`.
K-correction files are read from and written to `kcorrections.KCORR_DIR`
(default `./data` = CWR `kcorr_data`); scripts select another set with
`--kcorr_dir`.

| Script | Node | Description |
|--------|------|-------------|
| `make_fsf_training.py` | compute | Loa FSF training table: model-only 0.1(g−r), fixed-band K for g r z W1 |
| `make_kcorr.py` | compute | Look-up tables and K polynomials into a chosen directory (`--source iron` reproduces `kcorr_data` with `--cosmology_om0 0.313`; `--source loa` → `kcorr_loa_model`) |
| `augment_bgs.py` | compute | Augmented BGS-BRIGHT catalogue (port of `Augment_BGS_cat.ipynb`), incl. zfmax |
| `make_faint_catalogue.py` | compute | BGS-FAINT catalogue (`--kcorr_dir`, `--vacshape`) |
| `compare_catalogues.py` | any | Column-by-column regression comparison of two FITS catalogues |
| `compare_augmented.py` | login | Per-galaxy comparison of two augmented catalogues (colour, M_r, zmax, zfmax, red peak vs z) |
| `faint_selection.py`, `faint_zmap.py` | — | FAINT selection; z_faint ↔ z_bright at fixed M^SHAM |
| `check_bgs_cuts.py`, `inspect_faint.py`, `compare_faint_bright.py` | login | FAINT cut verification, inspection, FAINT vs BRIGHT donor colour comparison |
| `plot_donor_schematic.py` | login | Explanatory figure: donor shell for a FAINT slice, one colour and two extreme colours (real K polynomials) |
| `make_fibre_table.py` | login (shifter) | Fibre-flux fraction table, DR9 legacypipe definition; run in `legacysurvey/legacypipe:DR9.6.7` |
| `fibre_flux.py` | — | `FibreFraction` (interpolation in the table), `rescale_radius`, `add_vac_shapes` |
| `check_fibre_flux.py` | login | Predicted vs catalogue FIBERFLUX_R |
| `clone_photometry.py` | — | g, r, z, W1, fibre magnitude, fibre colour and FAINT selection for galaxies moved to a new redshift (with tests) |

See [[BGS-FAINT]].

### Mock construction (cut-sky)

| Script | Node | Description |
|--------|------|-------------|
| `make_random.py` | login | Constructs the fordata random catalogue using the Cole (2011) clone method with ±Δz=0.03 window and Metropolis–Hastings boundary correction |
| `make_checkpoint.py` | compute | Reads Uchuu subhaloes in parallel, computes cosmological and redshift-space redshifts, applies Vpeak scatter, masks to survey footprint, writes checkpoint. Distance-dependent Vpeak threshold trims subhalos that cannot be matched at any redshift: original cubic polynomial below 1300 Mpc/h; piecewise quadratic extension above (steeper, continuous in value and slope at join). FracZpeak is computed twice: once on the pre-scatter Vpeak ordering from the α_v proxy without σ_col noise (used in the alpha scatter term) and once on the post-scatter ordering from the colour proxy with σ_col noise (stored in the checkpoint for colour matching in make_mock). Both proxies default to `Halfmass_Scale` (`DEFAULT_ASSEMBLY_PROXY` in config.py; override with `DIRECTSHAM_PROXY` / `_ALPHA_PROXY` / `_COLOUR_PROXY`). Colours are independent of alpha, and luminosity clustering is independent of σ_col and the colour proxy. Scatter deviates are seeded (`default_rng((seed_fcolour, obs_seed))`), so checkpoints are reproducible. Header records `ALPPROXY`, `COLPROXY`. |
| `make_mock.py` | login | Runs shell-by-shell SHAM to match subhaloes to random catalogue galaxies; optionally applies two-parameter colour matching via assembly history |
| `split_ngcsgc.py` | login | Splits mock, data and random catalogues into NGC/SGC by galactic latitude; updates FSKY metadata correctly for each cap |
| `inspect_mocks.py` | login | Diagnostic plots comparing mock and data distributions (sky, redshift, photometric, halo properties) |

### Lightcone mock construction

Onion-shell lightcone from seven Uchuu snapshots. Observer always at box centre
(obs_seed=0). Shell boundaries applied to real-space redshift Z (not Zobs).
Boundaries lie midway between neighbouring snapshot redshifts (Dec 3 2026),
giving a maximum |z − z_snap| of 0.065; the CWR lightcone used Elena's
boundaries 0/0.05/0.10/0.25/0.40/0.45/0.50 with snapshots 50–40 (max 0.11).

| Shell | z range | Snapshot | z_snap |
|-------|---------|----------|--------|
| 0 | 0.000–0.045 | 50 | 0.00 |
| 1 | 0.045–0.140 | 47 | 0.09 |
| 2 | 0.140–0.245 | 45 | 0.19 |
| 3 | 0.245–0.365 | 43 | 0.30 |
| 4 | 0.365–0.460 | 41 | 0.43 |
| 5 | 0.460–0.525 | 40 | 0.49 |
| 6 | 0.525–0.600 | 39 | 0.56 |

| Script | Node | Description |
|--------|------|-------------|
| `make_checkpoint_snap.py` | compute | As `make_checkpoint.py` but takes `--snapshot`; writes to lightcone model directory. Run once per snapshot (~30 min each). The subhalo count grows with redshift: snapshot 40 (2.37e9 subhaloes) was OOM-killed at `--mem=400GB`, so use `--mem=0` (whole node) for snapshots 40 and 39 |
| `make_mock_snap.py` | login | As `make_mock.py` but reads from lightcone checkpoint; writes full-redshift-range shell mock per snapshot |
| `make_lightcone.py` | login | Reads the seven shell mocks, applies real-space redshift cuts, vstacks, splits into NGC/SGC, writes final lightcone catalogues |
| `run_lightcone.sh` | per stage | Driver: `--stage checkpoint` (compute; resumable; `--snaps "..."` to split across nodes), `--stage mock`, `--stage assemble`. Model from config.py |

**Snap45:** `run_lightcone.sh` links the lightcone snapshot-45 checkpoint to
the cut-sky checkpoint of the same model instead of rebuilding it
(`--no_link45` to build it).

### Stellar mass and SFR augmentation

| Script | Node | Description |
|--------|------|-------------|
| `add_stellar_masses.py` | login | Matches CIGALE and FSF VACs to a catalogue via TARGETID; fills unmatched objects with donor-based stellar masses; writes `*_augmented.fits` |
| `vacmatching.py` | — | Library of donor-matching functions used by `add_stellar_masses.py` |
| `propagate_stellar_masses.py` | login | Propagates M*, SFR and flags from master augmented BGS catalogue to mocks, randoms and NGC/SGC subsets via TARGETID join |
| `propagate_stellar_masses.sh` | compute | Drives `propagate_stellar_masses.py` for all 8 files in correct order; 400GB |
| `inspect_stellar_masses.py` | login | Diagnostic plots for stellar mass augmentation: CIGALE vs FSF M*, Mr vs M*, colour vs sSFR. **Paper: Fig. 13** |
| `plot_nz_mstar.py` | login | Comoving number density n(z) for Mr and M* threshold samples. **Paper: Fig. 14** |
| `confusion_matrix_sfq.py` | login | Confusion matrix between SF/Q (CIGALE sSFR) and red/blue (colour) classifications in stellar mass bins |
| `plot_mstar_ssfr.py` | login | M* vs sSFR hexbin plots with SF/Q cut overlaid |
| `plot_cigale_chi2.py` | login | CHI2 distribution diagnostic for CIGALE incompleteness |

### Clustering measurement

**Critical rule:** randoms MUST receive identical selection cuts to data and
mock — ALL cuts: redshift, magnitude, colour, stellar mass, SF/passive.
Randoms are clones of real galaxies carrying all the same columns; applying
different cuts gives wrong dN/dz and biased clustering.

| Script | Node | Description |
|--------|------|-------------|
| `measure_clustering.py` | compute | Data clustering: magnitude/redshift cuts, PIP inverse-bitwise weights, njack=60 |
| `measure_mock_clustering.py` | compute | Mock clustering: unit weights, Zobs positions, njack=0 |
| `measure_mock_clustering_colour.py` | compute | Red/blue colour-split mock clustering; colour cut applied to both mock and randoms |
| `measure_clustering_mstar.py` | compute | Data and mock clustering for Mr/CIGALE/FSF stellar mass threshold samples; `--sfq {sf,passive}` applies log(sSFR)=-11 cut to galaxies AND randoms |
| `measure_wp_cigale_bins.py` | compute | w(r_p) for all 19 KP CIGALE stellar mass × redshift bins; uses LOGM (CIGALE) column; per-bin π_max (20 or 40 Mpc/h). `--mode mock --real_space`: mock real-space ξ(r) instead (selected and positioned on real-space Z, Zobs dropped; randoms cut identically; smu log bins) into `Mcig*_real/` — used for the Table 2 bias |
| `measure_lss_clustering.py` | compute | LSS large-scale sample clustering (Mr_LSS - 5log h < -20.7, 0.1 < z < 0.3). `--cutsky` for cut-sky mock |

### Visualisation (paper figures)

| Script | Paper figure | Description |
|--------|-------------|-------------|
| `S5PanelClustering1.py` | Fig. 8 | ξ₀ and ξ₂ for four constant-σ_v models vs data, five luminosity bins; bright bins from OldDirectSHAM, faint bins from 6thOct/al0.00 |
| `S5PanelClustering2.py` | Fig. 9 | ξ₀ and ξ₂ for the tuned scatter model (defaults from config.py: σ_{v,0}=0.24, σ_{v,1}=0.42, α_v=0.03); `--seed2`, `--alpha2`, `--ref/--ref2`, `--slope/--slope2` to compare two models; `--lightcone` |
| `compute_hod.py` | Fig. 10 | Mean halo occupation distribution ⟨N⟩ vs Mhost for each Mr threshold sample |
| `S5PanelColourClustering2.py` | Fig. 11 | Red/blue ξ₀ and ξ₂ for data and mock across five luminosity bins; model from config defaults, optional σ_col argument, honours the `DIRECTSHAM_*PROXY` variables |
| `compute_bias.py` | Fig. 12 | Linear bias b vs Mr threshold for full, red and blue samples; colour split uses `0.21 - 0.03*Mr` |
| `inspect_stellar_masses.py` | Fig. 13 | CIGALE vs FSF stellar mass comparison |
| `plot_nz_mstar.py` | Fig. 14 | n(z) for Mr and M* threshold samples |
| `compare_clustering_mstar.py` | Fig. 15 | ξ₀ and ξ₂ for CIGALE and FSF stellar mass threshold samples |
| `compare_clustering_sfq.py` | Fig. 16 | ξ₀ and ξ₂ for star-forming and quenched subsamples |
| `S5PanelClustering2.py` (lightcone) | Fig. 17 | Lightcone mock ξ₀ and ξ₂ vs data |
| `plot_lss_clustering.py` | Fig. 18 | LSS sample ξ₀ and ξ₂: data, lightcone mock, cut-sky mock |
| `compare_clustering.py` | — | Single-panel diagnostic: takes explicit .npy file paths; general-purpose |
| `compare_clustering_faint.py` | — | Five-panel diagnostic for faint samples (Mr<-19.5 to -17.5); uses `DATA_DATE_DIR` and `make_paths()` |
| `compare_clustering_colour_faint.py` | — | As above but red/blue colour split |
| `compare_clustering_colour.py` | — | Flexible CLI-driven red/blue clustering comparison for bright samples |
| `plot_cigale_bin_clustering.py` | — | s²ξ₀(s): data vs mock for all 19 KP CIGALE bins; 3×2 panel layout |
| `plot_cigale_bin_wp.py` | — | w(r_p): data vs mock with b²w_lin overlay for all 19 KP CIGALE bins; 3×2 layout |
| `compute_cigale_stats.py` | — | Median halo masses, satellite fractions and bias for all 19 KP CIGALE bins; LaTeX table. Default bias from ξ₀(s) with Kaiser factor; `--real_space` (paper Table 2, adopted Dec 7 2026 following Andres Salcedo's KP method) fits ξ(r) = b² D² ξ_lin(r) to the mock over 10–40 Mpc/h, mock only |
| `compute_cigale_stats_wp.py` | — | Bias from w(r_p) via Abel transform; b² fitted over 2–20 Mpc/h; LaTeX table |
| `compare_lss_selections.py` | — | Diagnostic: compares LSS no-kcorr vs pipeline absolute-magnitude sample definitions |
| `check_halo_completeness.py` | — | Diagnostic: checks parent-satellite self-containment of Uchuu halo files |
| `check_mpeak_scale.py` | — | Diagnostic: central/satellite statistics of log₁₀(Mpeak_Scale) at fixed Vpeak in a checkpoint; calibrates σ_col |

### Orchestration

| Script | Node | Description |
|--------|------|-------------|
| `run_pipeline.sh` | per stage | One model end to end: `--stage checkpoint` (compute), `mock` (N then S + NGC/SGC split; login OK), `clustering` (compute), or `all`. Options `--obs_seed --sig_lgv_ref --sig_lgv_slope --f_colour --alpha --proxy --alpha_proxy --colour_proxy`; defaults read from config.py |
| `run_all_clustering.sh` | compute | Luminosity-threshold clustering for all 5 standard Mr samples; data (auto-skipped if present; `--skip_data`) and mock (`--skip_mock`) |
| `run_mstar_clustering.sh` | compute | Stellar mass threshold clustering for all 5 CIGALE and FSF samples (data + mock); 400GB |
| `run_sfq_clustering.sh` | compute | All 20 SF/passive clustering runs (5 samples × 2 splits × data+mock); 400GB |
| `run_cigale_clustering.sh` | compute | All 38 KP CIGALE bin clustering runs (19 bins × data+mock); 400GB |
| `run_sig_lgv_scan.sh` | compute | **Historical only** — constant-σ_v models for Fig 8; old single-parameter API, not compatible with current pipeline |

## Typical workflow

All scripts, including the shell drivers, take defaults from `config.py`;
the current default model needs no parameter arguments, and changing a default
in `config.py` changes it everywhere.

```bash
cd ~/DirectSHAM/pipeline

# 1. Build the random catalogue (login node, once per data release)
python make_random.py

# 2. Checkpoint (compute node, ~35 min)
salloc --nodes=1 --qos=interactive --constraint=cpu --account=desi --mem=400GB --time=04:00:00
bash run_pipeline.sh --stage checkpoint

# 3. Mock + NGC/SGC split (login node)
bash run_pipeline.sh --stage mock

# 4. Luminosity clustering (compute node)
bash run_pipeline.sh --stage clustering      # or run_all_clustering.sh for data too

# Variants: --obs_seed N --sig_lgv_ref R --sig_lgv_slope S --f_colour F --alpha A
#           --proxy P | --alpha_proxy P | --colour_proxy P   (same options every stage;
#           for python scripts run directly, export DIRECTSHAM_PROXY etc.)
# Previous default model: --proxy Mpeak_Scale --alpha 0.02

# Red/blue clustering (compute node)
for S in "-21.5 0.42" "-20.5 0.28" "-19.5 0.19" "-18.5 0.12" "-17.5 0.08"; do
    read MR ZMAX <<< "$S"
    python measure_mock_clustering_colour.py --mr_cut $MR --zmin 0.02 --zmax $ZMAX
done
```

Remaining steps (from `~/DirectSHAM`):
```bash
cd ~/DirectSHAM

# 6. Add stellar masses (login node, once per data release)
python pipeline/add_stellar_masses.py \
    --cat data/16thNov/BGS_BRIGHT_16thNov.fits \
    --cat_out data/16thNov/BGS_BRIGHT_16thNov_augmented.fits

# 7. Propagate to all files (compute node, 400GB)
bash pipeline/propagate_stellar_masses.sh

# 8. Measure stellar mass and SF/Q clustering (compute node; [data|mock])
bash pipeline/run_mstar_clustering.sh
bash pipeline/run_sfq_clustering.sh
bash pipeline/run_cigale_clustering.sh

# 9. Measure LSS clustering (compute node)
python pipeline/measure_lss_clustering.py                      # lightcone mock + data
python pipeline/measure_lss_clustering.py --cutsky --mock_only # cut-sky mock

# 10. Table 2: mock real-space xi(r), then the table
python pipeline/measure_wp_cigale_bins.py --mode mock --real_space   # compute
python pipeline/compute_cigale_stats.py --real_space                 # login
```

Unattended compute steps can go to the batch queue (a regular-queue node has
its full memory), e.g.
```bash
sbatch -q regular -C cpu -A desi -N 1 -t 04:00:00 -J xi_real -o $SCRATCH/xi_real_%j.log \
  --wrap "source /global/common/software/desi/users/adematti/cosmodesi_environment.sh main; \
export PYTHONPATH=:\$SCRATCH/LSS/py:\$HOME/DirectSHAM/pipeline:\$PYTHONPATH; \
cd \$HOME/DirectSHAM/pipeline && python measure_wp_cigale_bins.py --mode mock --real_space"
```

## Dependencies

- DESI cosmodesi environment (`cosmodesi_environment.sh main`)
- astropy ≥ 7.2, numpy, scipy, matplotlib, fitsio
- pycorr 0.1.5
- LSS pipeline (`$SCRATCH/LSS/`)
