# DirectSHAM

Pipeline for constructing mock DESI BGS catalogues from the Uchuu simulation using direct subhalo abundance matching (SHAM), and measuring their two-point clustering statistics.

The method is described in **Cole et al. (2026, MNRAS submitted)**.

## Contents

| Page | Description |
|------|-------------|
| [[Pipeline]] | Scripts, workflows, data locations, computing environment |
| [[Parameters]] | Scatter parametrisation, model parameters, current best-fit values |
| [[Samples]] | Luminosity, colour, stellar mass and LSS sample definitions |
| [[Figures]] | Script-to-figure mapping for the paper |
| [[BGS-FAINT]] | Extending the method to BGS-FAINT: method, selection, Loa model-only K-corrections, status |
| [[Tuning]] | Plans for tuning the model to improve the clustering |
| [[Mock-Catalogues]] | Released v1 mock catalogues (cut-sky and lightcone): files, columns, header keys |

## Quick start

```bash
# On NERSC Perlmutter — set up environment
source /global/common/software/desi/users/adematti/cosmodesi_environment.sh main
export PYTHONPATH=:$SCRATCH/LSS/py:$HOME/DirectSHAM/pipeline:$PYTHONPATH

# Interactive compute node (request 400 GB — sufficient and easier to schedule than 512 GB)
salloc --nodes=1 --qos=interactive --constraint=cpu --account=desi \
       --mem=400GB --time=04:00:00
```

Data lives under:

```
/global/cfs/cdirs/desi/users/smcole/DirectSHAM/16thNov/
```

Current default model (Dec 2 2026; σ_v = 0.24, 0.42, α_v = 0.03, σ_col = 0,
`Halfmass_Scale` as the assembly-history proxy for both α_v and colour):

```
N_neigh_lum50/seed000_sig_lgv0.24_0.42_fc0.00_al0.03_hm_ahm/
```

New users: start with the *Getting started* section of the repository README.

## Status

- Cut-sky mocks: complete — 16thNov catalogue (z ≤ 0.60); default model
  adopted Dec 2 2026 (see [[Tuning]], Stage 3); second observer seed
  (obs_seed=123) of this default built Dec 3 — no sign of over-tuning
- Colour model: settled — `Halfmass_Scale` (age matching), σ_col = 0. Very good
  for −20.5 ≲ M_r ≲ −18.5; residuals at −21.5 (red–blue gap too small) and the
  faint end (red ξ₂ too weak on 2–6 Mpc/h)
- Lightcone mocks: built for the current default Dec 3 2026 (7 snapshots,
  z = 0.00–0.60, midpoint shell boundaries)
- Clustering validation: complete for the CWR model (luminosity, colour, stellar
  mass, LSS samples); being regenerated for the current default
- Paper: submitted for DESI Collaboration Wide Review (CWR), November 2026
- Paper figures and tables: all regenerated for the Dec 2 default (Dec 7);
  Table 2 bias now from the mock real-space ξ(r); see [[Figures]]
- BGS-FAINT (branch `bgs-faint`, from Dec 7 2026): input pipeline ported into
  the repo with regression tests, Loa model-only colours/K-corrections,
  Om0 = 0.315; CWR code frozen at tag `cwr-dec2026`. See [[BGS-FAINT]]
