# Pipeline

## Computing environment

All work runs on NERSC Perlmutter. Login nodes are sufficient for most steps;
compute nodes are required for `make_checkpoint.py`, `make_checkpoint_snap.py`
and all clustering scripts. **Always request 512 GB** — 128 GB causes OOM
failures on large random files (50M rows).

**Always run scripts from `~/DirectSHAM/pipeline/`** — a `data/` symlink there points to the K-correction files. Running from the parent directory will fail with a `FileNotFoundError` on the K-correction data.

All work runs on NERSC Perlmutter.

```bash
# Set up the DESI software environment
source /global/common/software/desi/users/adematti/cosmodesi_environment.sh main
export PYTHONPATH=:$SCRATCH/LSS/py:$HOME/ShaunColeDESI:$PYTHONPATH

# Allocate an interactive compute node (max 4 hr on interactive QOS)
salloc --nodes=1 --qos=interactive --constraint=cpu --account=desi \
       --mem=512GB --time=04:00:00
```

Git workflow:
```bash
cd ~/DirectSHAM
git add pipeline/
git commit -m "message"
git push
```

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
| BGS DR2 data | `$DATA_DIR/6thOct/BGS_BRIGHT_6thOct.fits` |
| BGS augmented (with M*) | `$DATA_DIR/6thOct/BGS_BRIGHT_6thOct_augmented.fits` |
| Fordata randoms | `$DATA_DIR/6thOct/rancat_fordata_{N,S,NGC,SGC}.fits` |
| Formock randoms | `$DATA_DIR/6thOct/rancat_formock_{N,S,NGC,SGC}.fits` |
| Mock catalogues | `$DATA_DIR/6thOct/N_neigh_lum50/seed000_sig_lgv0.18_0.30_fc0.00_al0.00/mock_{N,S,NGC,SGC}.fits` |
| Lightcone catalogues | `$DATA_DIR/6thOct/lightcone_sig_lgv0.18_0.30_fc0.00_al0.00/mock_lightcone_{N,S,NGC,SGC}.fits` |
| Lightcone checkpoints | `$DATA_DIR/6thOct/lightcone_sig_lgv0.18_0.30_fc0.00_al0.00/subhalos_{N,S}_snap{40,41,43,45,47,50}.fits` |
| Clustering output (cut-sky) | `$DATA_DIR/6thOct/.../clustering/` |
| Clustering output (lightcone) | `$DATA_DIR/6thOct/lightcone_.../clustering/` |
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

### Mock construction (cut-sky)

| Script | Node | Description |
|--------|------|-------------|
| `make_random.py` | login | Constructs the fordata random catalogue using the Cole (2011) clone method with ±Δz=0.03 window and Metropolis–Hastings boundary correction |
| `make_checkpoint.py` | compute | Reads Uchuu subhaloes in parallel, computes cosmological and redshift-space redshifts, applies Vpeak scatter, masks to survey footprint, writes checkpoint |
| `make_mock.py` | login | Runs shell-by-shell SHAM to match subhaloes to random catalogue galaxies; optionally applies two-parameter colour matching via assembly history |
| `split_ngcsgc.py` | login | Splits mock, data and random catalogues into NGC/SGC by galactic latitude; updates FSKY metadata correctly for each cap |
| `inspect_mocks.py` | login | Diagnostic plots comparing mock and data distributions (sky, redshift, photometric, halo properties) |

### Lightcone mock construction

Onion-shell lightcone from six Uchuu snapshots. Observer always at box centre
(obs_seed=0). Shell boundaries applied to real-space redshift Z (not Zobs).

| Shell | z range | Snapshot | z_snap |
|-------|---------|----------|--------|
| 0 | 0.00–0.05 | 50 | 0.00 |
| 1 | 0.05–0.10 | 47 | 0.09 |
| 2 | 0.10–0.25 | 45 | 0.19 |
| 3 | 0.25–0.40 | 43 | 0.30 |
| 4 | 0.40–0.45 | 41 | 0.43 |
| 5 | 0.45–0.50 | 40 | 0.49 |

| Script | Node | Description |
|--------|------|-------------|
| `make_checkpoint_snap.py` | compute | As `make_checkpoint.py` but takes `--snapshot`; writes to lightcone model directory. Run once per snapshot (~30–60 min each) |
| `make_mock_snap.py` | login | As `make_mock.py` but reads from lightcone checkpoint; writes full-redshift-range shell mock per snapshot |
| `make_lightcone.py` | login | Reads all six shell mocks, applies real-space redshift cuts, vstacks, splits into NGC/SGC, writes final lightcone catalogues |
| `slurm_lightcone_checkpoint.sh` | SLURM | Job array (tasks 0–5) running `make_checkpoint_snap.py` for all six snapshots in parallel |
| `slurm_lightcone_mock.sh` | SLURM | Job array (tasks 0–11) running `make_mock_snap.py` for all six snapshots × two regions |

**Snap45 shortcut:** the cut-sky checkpoint for snapshot 45 can be symlinked
into the lightcone directory rather than rerunning:
```bash
LC=data/6thOct/lightcone_sig_lgv0.18_0.30_fc0.00_al0.00
CS=data/6thOct/N_neigh_lum50/seed000_sig_lgv0.18_0.30_fc0.00_al0.00
mkdir -p $LC
ln -s $PWD/$CS/subhalos_N_70.0_N_neigh_vpeak1000.fits $LC/subhalos_N_snap45.fits
ln -s $PWD/$CS/subhalos_S_70.0_N_neigh_vpeak1000.fits $LC/subhalos_S_snap45.fits
```
Then cancel SLURM array task 2 before submitting the checkpoint job array.

### Stellar mass and SFR augmentation

| Script | Node | Description |
|--------|------|-------------|
| `add_stellar_masses.py` | login | Matches CIGALE and FSF VACs to a catalogue via TARGETID; fills unmatched objects with donor-based stellar masses; writes `*_augmented.fits` |
| `vacmatching.py` | — | Library of donor-matching functions used by `add_stellar_masses.py` |
| `propagate_stellar_masses.py` | login | Propagates M*, SFR and flags from master augmented BGS catalogue to mocks, randoms and NGC/SGC subsets via TARGETID join |
| `inspect_stellar_masses.py` | login | Diagnostic plots for stellar mass augmentation: CIGALE vs FSF M*, Mr vs M*, colour vs sSFR. **Paper: Fig. 12** |
| `plot_nz_mstar.py` | login | Comoving number density n(z) for Mr and M* threshold samples; used to choose M* cuts matched to Mr samples. **Paper: Fig. 13** |
| `confusion_matrix_sfq.py` | login | Confusion matrix between SF/Q (CIGALE sSFR) and red/blue (colour) classifications in stellar mass bins |
| `plot_mstar_ssfr.py` | login | M* vs sSFR hexbin plots with SF/Q cut overlaid |
| `plot_cigale_chi2.py` | login | CHI2 distribution diagnostic for CIGALE incompleteness |

### Clustering measurement

| Script | Node | Description |
|--------|------|-------------|
| `measure_clustering.py` | compute | Data clustering: magnitude/colour/redshift cuts, PIP inverse-bitwise weights, njack=60 |
| `measure_mock_clustering.py` | compute | Mock clustering: unit weights, Zobs positions, njack=0 |
| `measure_mock_clustering_colour.py` | compute | Red/blue colour-split mock clustering |
| `measure_clustering_mstar.py` | compute | Data and mock clustering for Mr/CIGALE/FSF stellar mass threshold samples; `--sfq {sf,passive}` applies log(sSFR)=-11 cut |
| `run_sfq_clustering.sh` | compute | Drives all 20 SF/passive clustering runs (5 samples × 2 splits × data+mock) |
| `measure_lss_clustering.py` | compute | LSS large-scale sample clustering (Mr_LSS - 5log h < -20.7, 0.1 < z < 0.3; custom bins to 150 Mpc/h). `--cutsky` for cut-sky mock |
| `measure_lightcone_clustering.py` | compute | Clustering for the lightcone mock |
| `measure_wp_cigale_bins.py` | compute | w(r_p) for all 19 KP CIGALE stellar mass × redshift bins; loops over KP Table I bins, reuses catalogues from multipole run, passes custom .npz edges to xirunpc.py for per-bin π_max (20 or 40 Mpc/h); r_p: 25 log bins 0.1–50 Mpc/h |
| `plot_cigale_bin_clustering.py` | — | s²ξ₀(s): data (points+jackknife errors) vs mock (lines) for all 19 KP CIGALE stellar mass × redshift bin cells; 3×2 panel layout, one panel per redshift bin |
| `plot_cigale_bin_wp.py` | — | w(r_p): data (points+jackknife errors) vs mock (lines) for all 19 KP CIGALE cells; 3×2 layout; per-bin π_max from KP Table I; log-log axes |
| `measure_wp_cigale_bins.py` | compute | w(r_p) for all 19 KP CIGALE stellar mass × redshift bins; loops over KP Table I bins, reuses catalogues from multipole run; custom .npz edges for per-bin π_max (20 or 40 Mpc/h); r_p: 25 log bins 0.1–50 Mpc/h; skips bins whose GCcomb .npy already exists |

### Visualisation (paper figures)

| Script | Paper figure | Description |
|--------|-------------|-------------|
| `compare_clustering_vpeak_scatter.py` | Fig. 8 | ξ₀ and ξ₂ for five constant-σ_v models vs data |
| `S5PanelClustering2.py` | Fig. 9 | Tuned luminosity-dependent scatter model (σ_{v,0}=0.18, σ_{v,1}=0.30) |
| `compare_clustering_colour.py` | Fig. 10 | Red/blue ξ₀ and ξ₂ across five luminosity bins |
| `plot_linear_bias.py` | Fig. 11 | Linear bias b vs Mr threshold for full, red and blue samples |
| `inspect_stellar_masses.py` | Fig. 12 | CIGALE vs FSF stellar mass comparison |
| `plot_nz_mstar.py` | Fig. 13 | n(z) for Mr and M* threshold samples |
| `compare_clustering_mstar.py` | Fig. 14 | ξ₀ and ξ₂ for CIGALE and FSF stellar mass threshold samples |
| `plot_sfq_clustering.py` | Fig. 15 | ξ₀ for star-forming and quenched subsamples |
| `measure_lightcone_clustering.py` | Fig. 16 | Lightcone mock clustering |
| `plot_lss_clustering.py` | Fig. 17 | LSS sample ξ₀ and ξ₂: data, lightcone mock, cut-sky mock |
| `plot_cigale_bin_clustering.py` | — | s²ξ₀(s): data (points+jackknife errors) vs mock (lines) for all 19 KP CIGALE stellar mass × redshift bin cells; 3×2 panel layout |
| `plot_cigale_bin_wp.py` | — | w(r_p): data (points+jackknife errors) vs mock (lines) for all 19 KP CIGALE cells; 3×2 layout; per-bin π_max from KP Table I; log-log axes |
| `compute_cigale_stats.py` | — | Bias from ξ₀(s) via Kaiser monopole model, median halo masses and satellite fractions for all 19 KP CIGALE cells; outputs LaTeX table |
| `compute_cigale_stats_wp.py` | — | Bias from w(r_p) via Abel transform of ξ_lin(r); b² = w(r_p)/w_lin(r_p) fitted over 2–20 Mpc/h; same halo properties and LaTeX output as compute_cigale_stats.py |

## Typical workflow

```bash
cd ~/DirectSHAM
REF=0.18; SLOPE=0.30; FC=0.00; AL=0.00; SEED=0

# 1. Build the random catalogue (login node, once per data release)
python pipeline/make_random.py

# 2. Build the subhalo checkpoint (compute node, ~1 hr)
python pipeline/make_checkpoint.py --reg NS --obs_seed $SEED \
    --sig_lgv_ref $REF --sig_lgv_slope $SLOPE

# 3. Run SHAM to produce mock (login node)
python pipeline/make_mock.py --reg N --obs_seed $SEED \
    --sig_lgv_ref $REF --sig_lgv_slope $SLOPE
python pipeline/make_mock.py --reg S --obs_seed $SEED \
    --sig_lgv_ref $REF --sig_lgv_slope $SLOPE

# 4. Split into NGC/SGC
python pipeline/split_ngcsgc.py --sig_lgv_ref $REF --sig_lgv_slope $SLOPE

# 5. Measure luminosity clustering (compute node)
bash pipeline/run_all_clustering.sh

# 6. Add stellar masses (login node, once per data release)
python pipeline/add_stellar_masses.py \
    --cat data/6thOct/BGS_BRIGHT_6thOct.fits \
    --cat_out data/6thOct/BGS_BRIGHT_6thOct_augmented.fits

# 7. Propagate to all files
python pipeline/propagate_stellar_masses.py --master data/6thOct/BGS_BRIGHT_6thOct_augmented.fits \
    --files data/6thOct/BGS_BRIGHT_6thOct_NGC.fits data/6thOct/BGS_BRIGHT_6thOct_SGC.fits \
            data/6thOct/rancat_fordata_NGC.fits data/6thOct/rancat_fordata_SGC.fits \
            data/6thOct/rancat_formock_NGC.fits data/6thOct/rancat_formock_SGC.fits \
            $MODEL/mock_NGC.fits $MODEL/mock_SGC.fits

# 8. Measure stellar mass and SF/Q clustering (compute node)
bash pipeline/run_sfq_clustering.sh

# 9. Measure LSS clustering (compute node)
python pipeline/measure_lss_clustering.py --mode data
python pipeline/measure_lss_clustering.py --mode mock          # lightcone
python pipeline/measure_lss_clustering.py --mode mock --cutsky # cut-sky
```

## Dependencies

- DESI cosmodesi environment (`cosmodesi_environment.sh main`)
- astropy ≥ 7.2, numpy, scipy, matplotlib, fitsio
- pycorr 0.1.5
- LSS pipeline (`$SCRATCH/LSS/`)