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
| [[BGS-FAINT]] | Plans for extending the method to the BGS-FAINT survey *(not yet written)* |
| [[Tuning]] | Plans for tuning the model to improve the clustering |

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

Current best-fit model:

```
N_neigh_lum50/seed000_sig_lgv0.18_0.30_fc0.00_al0.02/
```

## Status

- Cut-sky mocks: complete — 16thNov catalogue (z ≤ 0.60), fiducial model α_v = 0.02
- Lightcone mocks: complete for the CWR model (6thOct, α_v = 0.00; 6 snapshots,
  z = 0.00–0.50); **rebuild for 16thNov/al0.02 pending**
- Clustering validation: complete for the CWR model (luminosity, colour, stellar
  mass, LSS samples); being regenerated for 16thNov/al0.02
- Paper: submitted for DESI Collaboration Wide Review (CWR), November 2026
- Paper figures on 16thNov/al0.02: Fig. 12 updated; Figs 10, 16, 17, 18 still to
  regenerate (see [[Figures]])
