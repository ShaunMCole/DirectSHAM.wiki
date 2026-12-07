# Tuning

Notes on the methodology for further tuning the clustering parameters beyond
the CWR baseline model (σ_{v,0}=0.18, σ_{v,1}=0.30, σ_col=0.0, α_v=0.0).
Current default (Dec 2 2026): σ_{v,0}=0.24, σ_{v,1}=0.42, α_v=0.03, σ_col=0,
`Halfmass_Scale` for both α_v and colour (see Stages 2 and 3).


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

**Done for the current default** (obs_seed=123, Nov 27 2026,
`16thNov/.../seed123_sig_lgv0.24_0.42_fc0.00_al0.02/`): the two seeds track
each other closely below ~10 Mpc/h in every bin — no evidence of over-fitting.
Mr < −18.5 is slightly low at robust scales but within 1σ (seed123 a little
lower than seed000); not grounds to change the default.

Recipe for a further seed on the current default:

```bash
cd ~/DirectSHAM/pipeline
bash run_pipeline.sh --obs_seed 123 --stage checkpoint   # compute node
bash run_pipeline.sh --obs_seed 123 --stage mock         # login node
bash run_pipeline.sh --obs_seed 123 --stage clustering   # compute node
python S5PanelClustering2.py --seed2 123
```

Comparing ξ₀(s) and ξ₂(s) between seed000 and seed123 at fixed model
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

**Status:** α_v = 0.02 adopted Nov 14 2026 (with the `Mpeak_Scale` proxy).
Raised to α_v = 0.03 on Dec 2 2026 when the proxy changed to `Halfmass_Scale`
(Stage 3).

### Stage 2 — re-tune σ_v to restore overall amplitude

**Done (Nov 27 2026).** With σ_v = (0.18, 0.30), Mr < −21.5 ξ₀ was ~5% above
the data near its peak (10–20 Mpc/h), i.e. ~2.5% too much bias, while the
other bins fitted well. The relation was steepened while holding σ_v ≈ 0.035
fixed at log₁₀ Vpeak ≈ 2.12 (the faintest sample, = σ_min), so the faint
bins and the α_v boost are unchanged:

| σ_{v,0}, σ_{v,1} | σ_v at Vpeak 130 / 200 / 316 / 500 km/s | Mr < −21.5 ξ₀ peak (data ≈ 95) |
|-----|-----|-----|
| 0.18, 0.30 | 0.035 / 0.09 / 0.15 / 0.21 | ≈ 101 |
| 0.21, 0.36 | 0.036 / 0.10 / 0.17 / 0.25 | ≈ 98 |
| 0.24, 0.42 | 0.037 / 0.11 / 0.20 / 0.28 | ≈ 95 (adopted) |

Mr < −20.5 also improved slightly at 30–50 Mpc/h; fainter bins unchanged.
The small-scale (1–5 Mpc/h) excess in the Mr < −21.5 ξ₂ moved in the right
direction but only slightly. Plotting a σ_v comparison:
`python S5PanelClustering2.py --ref 0.24 --slope 0.42 --ref2 0.18 --slope2 0.30`.

The original note on this stage follows. The current linear form may not be
sufficient:

σ_v = σ_{v,0} + σ_{v,1} × (log₁₀ V_peak − log₁₀ V_piv)

If a linear dependence cannot simultaneously fit all luminosity bins after
α_v adjustment, consider extending to a quadratic or broken-linear form.
The goal is for the linear bias b(Mr) to match the data across the full
magnitude range (Fig. 12 in the paper).

**Key principle:** colour-blind tuning (stages 1 and 2) should be completed
before touching σ_col. The overall and colour-blind clustering should be
unaffected by σ_col since that parameter only redistributes galaxies within
luminosity neighbourhoods without changing the total counts.

### Stage 3 — colour-dependent clustering (settled Dec 2 2026)

**Status on the current default (Nov 27 2026, σ_col = 0, `Mpeak_Scale`):**
red/blue ξ₀ for Mr < −21.5 and −17.5 are about as good as they could be;
the intermediate bins (−20.5, −19.5, slightly −18.5) show too large a
red–blue difference. In all but the faintest bin the red ξ₂ is too strong
and the blue too weak at 1–5 Mpc/h, where positive s²ξ₂ is dominated by
fingers-of-God — i.e. red galaxies are too often satellites of massive
haloes and blue ones too rarely.

**Diagnosis (Nov 30 2026):** the code used `Mpeak_Scale` (scale factor of
peak mass), not the half-mass scale described in the paper. For still-growing
centrals this equals the snapshot scale factor, so ~50–70% of centrals are
tied and their colours are random with respect to assembly; satellites
(early Mpeak ≈ infall) get the lowest FracZpeak and hence the reddest colours
(mean FracZpeak 0.59 centrals, 0.25 satellites). The colour assignment is
therefore largely a satellite flag, consistent with both the over-large
red–blue ξ₀ gap and the ξ₂ pattern. See [[Parameters]] for the numbers.

**Code changes (Nov 30):** σ_col noise now enters only the post-scatter
FracZpeak (colours only); the colour proxy is selectable via
`DIRECTSHAM_COLOUR_PROXY` (`Halfmass_Scale` → dir suffix `_hm`), while the
α_v term stays on `Mpeak_Scale` so luminosity clustering is unchanged.

**Options:**
- A. Keep `Mpeak_Scale` (satellite-quenching-like model) and tune σ_col;
  σ_col ≈ 0.10 dex is comparable with the satellite spread and about half
  the satellite–central offset (≲ 0.05 would barely act).
- B. Switch the colour proxy to `Halfmass_Scale` (age matching, as intended
  and as described in the paper), then decide whether σ_col is needed.

**Results (Nov 30 – Dec 2 2026), all σ_v = (0.24, 0.42), σ_col = 0:**

| Model | dir suffix | Colour clustering |
|-------|-----------|-------------------|
| colour `Mpeak_Scale`, α_v `Mpeak_Scale`, α=0.02 | (none) | −21.5 and −17.5 good; −20.5, −19.5 (and slightly −18.5) red–blue gap too large; red ξ₂ too strong |
| colour `Halfmass_Scale`, α_v `Mpeak_Scale`, α=0.02 | `_hm` | −20.5 to −18.5 much better (gap and red ξ₂ right); −21.5 gap too small; faint red ξ₂ (2–6 Mpc/h) too weak |
| colour `Starve_Scale`, α_v `Mpeak_Scale`, α=0.02 | `_st` | almost identical to `_hm`: for most satellites the half-mass time precedes infall, so the minimum rarely differs |
| both `Halfmass_Scale`, α=0.02 | `_hm_ahm` | colours as `_hm`; faint luminosity bins a percent or two lower; Mr < −21.5 ξ₂ at 1–5 Mpc/h closer to data (~30 vs ~35) |
| both `Halfmass_Scale`, α=0.03 | `_hm_ahm` (al0.03) | colours essentially unchanged (blue −19.5/−18.5 slightly up); −18.5, −19.5 luminosity clustering recovered — **adopted** |

**Decision (Dec 2):** use one proxy, `Halfmass_Scale`, for both terms — it is
what the paper describes, and with `Mpeak_Scale` the α_v boost made
satellites brighter than centrals at fixed Vpeak, which is not physically
sensible. α_v raised to 0.03; σ_col = 0 (red–blue difference is right or too
small, so dilution cannot help). Default directory `seed000_sig_lgv0.24_0.42_fc0.00_al0.03_hm_ahm/`.

**Remaining residuals:** −21.5 red–blue ξ₀ gap too small (mock red ≈ 99 vs
data 107; blue ≈ 80 vs 68); faint (−18.5, −17.5) red ξ₂ too weak at 2–6 Mpc/h.
Both indicate too few red satellites — consistent with no explicit satellite
quenching. Possible future work: a satellite-quenching term, or the
characteristic-mass part of Hearin & Watson's z_starve (needs full growth
histories). Whether the bright ξ₂ behaviour reflects satellite velocities
rather than selection could be separated with red/blue w_p(r_p).

**Done (Dec 3):** second observer seed (obs_seed=123) of the new default —
the seeds agree for the three bright samples and differ only on large scales
for −18.5 and −17.5 (paper Fig. 9). Paper figures regenerated (see [[Figures]]).
