# Tuning

Notes on the methodology for further tuning the clustering parameters beyond
the CWR baseline model (σ_{v,0}=0.18, σ_{v,1}=0.30, σ_col=0.0, α_v=0.0).
Current fiducial: as baseline but with α_v = 0.02 (see Stage 1).


## Motivation — KP comparison

Comparison of our mock statistics table (sent to Shun Saito et al., Nov 9)
with the KP HOD-fit results confirms that the faint-end clustering deficit is
real and shows up consistently across multiple diagnostics.

**Note:** the initial table sent to the KP used the al0.00 model and the
FSF column (LOGMSTAR) instead of the CIGALE column (LOGM) for stellar mass
cuts — both subsequently fixed. The updated table (al0.02, correct LOGM cuts)
was sent Nov 17 2026; bias values changed noticeably for low-mass bins.

**Linear bias:** Our mock bias tracks the BGS HOD-fit values well at
z > 0.1 where the clustering agrees with the data. At low redshift
(z = 0.027–0.068) our bias is systematically low, consistent with the
clustering underprediction seen in Figs 9 and 16 for the faintest
luminosity-threshold samples. The bias and clustering plots are telling
the same story.

**Satellite fraction:** Good agreement across all stellar mass and redshift
bins — reassuring that the mock HOD structure is physically reasonable even
where the clustering amplitude is off.

**Median host halo mass:** Our median Mvir_all values are ~0.2 dex lower
than Andres Salcedo's HOD-fit masses. An h-units explanation has been ruled
out: both are in h⁻¹M☉ and use the same Mvir definition. The likely cause is
comparing an HOD characteristic-mass parameter with a direct median of
Mvir_all; awaiting clarification from Andres. Relative trends with stellar
mass and redshift are consistent. Still state h⁻¹M☉ units explicitly in any
future table.

**Conclusion:** The faint-end (low redshift, low stellar mass) clustering
deficit is confirmed by an independent diagnostic. This motivates the α_v
tuning described below, which aims to boost the clustering amplitude of the
faintest samples without disrupting the well-fit brighter ones.

## Consolidation

The 6thOct/ data tree is 453 GB — too large to copy. Since new model runs
write to new subdirectories named by their parameters and seed, nothing in
the existing tree will be overwritten. The CWR model data is safe at:

```
/global/cfs/cdirs/desi/users/smcole/DirectSHAM/6thOct/
N_neigh_lum50/seed000_sig_lgv0.18_0.30_fc0.00_al0.00/
lightcone_sig_lgv0.18_0.30_fc0.00_al0.00
```

As an extra precaution these directories have been made read-only:
```bash
chmod -R a-w .../seed000_sig_lgv0.18_0.30_fc0.00_al0.00/
chmod -R a-w .../lightcone_sig_lgv0.18_0.30_fc0.00_al0.00/
```

The code state is tagged at the point of CWR submission:
```bash
git tag -a cwr-draft-nov2026 -m "Model as submitted for CWR, November 2026"
```

## Second seed

All current results use obs_seed=0 (observer at the box centre). With a
single realisation there is a risk of over-tuning to cosmic variance features
specific to that observer position.

A second realisation of the default model uses a non-zero obs_seed, which
places the observer at a random position in the box.

**Done** (obs_seed=123, CWR model, `6thOct/.../seed123_sig_lgv0.18_0.30_fc0.00_al0.00/`):
the three bright bins (Mr < −21.5, −20.5, −19.5) are virtually identical to
seed000. The two faint bins (Mr < −18.5, −17.5) differ substantially on large
scales but agree well at s < 8 Mpc/h, so the small-scale deficit in the faint
bins is real. Differences at s > 10–20 Mpc/h are treated as cosmic variance;
the Mr < −17.5 large-scale ξ₀ upturn in seed000 is absent in seed123.

Recipe for a further seed on the current fiducial:

```bash
SEED=1   # or any non-zero value
REF=0.18; SLOPE=0.30; FC=0.00; AL=0.02

# Checkpoint (compute node, ~33 min)
python pipeline/make_checkpoint.py --reg NS --obs_seed $SEED \
    --sig_lgv_ref $REF --sig_lgv_slope $SLOPE --alpha $AL

# Mock
python pipeline/make_mock.py --reg N --obs_seed $SEED \
    --sig_lgv_ref $REF --sig_lgv_slope $SLOPE --alpha $AL
python pipeline/make_mock.py --reg S --obs_seed $SEED \
    --sig_lgv_ref $REF --sig_lgv_slope $SLOPE --alpha $AL

# Split and measure clustering
python pipeline/split_ngcsgc.py --obs_seed $SEED \
    --sig_lgv_ref $REF --sig_lgv_slope $SLOPE
bash pipeline/run_all_clustering.sh --obs_seed $SEED --alpha $AL
```

Output will go into:

```
16thNov/N_neigh_lum50/seed001_sig_lgv0.18_0.30_fc0.00_al0.02/
```

Comparing ξ₀(s) and ξ₂(s) between seed000 and seed001 at fixed model
parameters shows where results are robust and where cosmic variance is
significant. Differences between seeds set a floor on the precision with
which model parameters can be meaningfully tuned.

**Decision rule:** only pursue tuning adjustments whose effect on ξ₀ or ξ₂
is larger than the seed-to-seed difference.

## Colour-blind clustering

Tuning proceeds in two stages, treating luminosity-dependent and
colour-dependent clustering separately.

### Stage 1 — adjust α_v to fix faint luminosity clustering

The faintest two samples (Mr < −18.5, Mr < −17.5) fall below the data even
with σ_v = 0, so the deficit cannot be fixed by reducing scatter further.
The correlated scatter parameter α_v preferentially boosts the Ṽ_peak of
early-forming haloes, increasing the overall clustering amplitude of all
luminosity-selected samples without changing the luminosity distribution.

Procedure: vary α_v with σ_col = 0 and σ_{v,0}, σ_{v,1} held fixed, compare
colour-blind ξ₀(s) for all luminosity-threshold samples, and pick the α_v that
fixes the faint bins without over-shooting the bright ones.

History of the formulation (the original grid 0.0–0.8 applied to the first form):
1. ε = σ_v[α_v x_col + √(1−α_v²) η] — effect ∝ σ_v, so it moved the bright bins
   a lot and the faint bins hardly at all (and x_col had the wrong sign; fixed).
2. ε = α_v x_col + σ_v η — equal boost at all luminosities; α_v = 0.03 already
   too large everywhere.
3. ε = α_v σ_min / max(σ_v, σ_min) x_col + σ_v η with σ_min = 0.035 — adopted
   (see [[Parameters]]).

**Current status:** α_v = 0.02 adopted as best-fit (Nov 14 2026). Faint bins
well matched; bright bins essentially unchanged. Tuning complete pending CWR
feedback.

### Stage 2 — re-tune σ_v to restore overall amplitude

Once a suitable α_v is found, re-tune the scatter parametrisation. The
current linear form may not be sufficient:

σ_v = σ_{v,0} + σ_{v,1} × (log₁₀ V_peak − log₁₀ V_piv)

If a linear dependence cannot simultaneously fit all luminosity bins after
α_v adjustment, consider extending to a quadratic or broken-linear form.
The goal is for the linear bias b(Mr) to match the data across the full
magnitude range (Fig. 12 in the paper).

**Key principle:** colour-blind tuning (stages 1 and 2) should be completed
before touching σ_col. The overall and colour-blind clustering should be
unaffected by σ_col since that parameter only redistributes galaxies within
luminosity neighbourhoods without changing the total counts.

### Stage 3 — tune σ_col for colour-dependent clustering

Once the colour-blind clustering is satisfactory, adjust σ_col to bring the
blue clustering into better agreement with the data. The current model
(σ_col = 0) underpredicts blue clustering at all luminosities. Increasing
σ_col dilutes the assembly bias signal, reducing the red–blue clustering
difference and boosting the blue amplitude.

This stage is deferred until stages 1 and 2 are complete.
