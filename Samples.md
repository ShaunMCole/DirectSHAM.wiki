# Samples

## Luminosity threshold samples

Absolute magnitudes use colour-dependent K-corrections and a global
e-correction from Moore et al. (2026), which removes the mean evolution of
the luminosity function. A lower redshift limit z = 0.02 avoids the regime
where the Uchuu completeness limit (V_peak > 70 km/s) becomes relevant.

**Note:** halo mass and f_sat columns below are to be filled in from
`compute_bias.py` run on the Dec 2 2026 default model
(`seed000_sig_lgv0.24_0.42_fc0.00_al0.03_hm_ahm`).

| Mr cut | zmin | zmax | Median z | Median log Mvir (h⁻¹M☉) | f_sat |
|--------|------|------|----------|--------------------------|-------|
| −22.0  | 0.02 | 0.50 | 0.384 | — | — |
| −21.5  | 0.02 | 0.42 | 0.328 | — | — |
| −21.0  | 0.02 | 0.34 | 0.265 | — | — |
| −20.5  | 0.02 | 0.28 | 0.220 | — | — |
| −20.0  | 0.02 | 0.23 | 0.182 | — | — |
| −19.5  | 0.02 | 0.19 | 0.150 | — | — |
| −19.0  | 0.02 | 0.15 | 0.119 | — | — |
| −18.5  | 0.02 | 0.12 | 0.093 | — | — |
| −18.0  | 0.02 | 0.10 | 0.079 | — | — |
| −17.5  | 0.02 | 0.08 | 0.064 | — | — |

Halo mass and satellite fraction are from the mock catalogues.

## Colour split

Applied within each luminosity-threshold sample:

Red: ⁰·¹(g−r) ≥ 0.21 − 0.03 × Mr
Blue: ⁰·¹(g−r) < 0.21 − 0.03 × Mr

This tilted boundary separates the red sequence from the blue cloud across
the full luminosity range of the BGS.

## Stellar mass samples

Stellar masses from two VACs matched via TARGETID:

**CIGALE** (`BGS_BRIGHT-loa-LSSv2.1-cigale-v1.0.fits`, v2.0, M. Siudek)
- Chabrier IMF, BC03 SPS models, WMAP7 cosmology (h = 0.704)
- Quality cuts: LOGM > 6, CHI2 < 2; ~3% require donor matching
- Columns: `LOGM`, `LOGSFR`, `cigflag`

**FSF** (FastSpecFit, `BGS_ANY-y3gqp-parent-fsf-v1.0.fits`)
- Chabrier IMF, FSPS SPS models, Planck18 cosmology (h = 0.6766)
- h-correction applied: LOGMSTAR += 2×log₁₀(1/0.6766) ≈ +0.343 dex
- ~0.8% require donor matching
- Columns: `LOGMSTAR`, `SFR`, `fsfflag`

Systematic offset: CIGALE masses are ~0.35 dex higher than FSF after
h-correction, driven by different SPS models and dust treatment.

Provenance flags: 1 = direct TARGETID match, 2 = first-pass KD-tree donor
(Δz=0.02, ΔMr=0.1, Δ(g−r)=0.1), 3 = second-pass nearest-redshift donor,
−1 = unresolved.

### Thresholds matched to luminosity samples

| Mr cut | CIGALE log M* | FSF log M* | zmax |
|--------|---------------|------------|------|
| −21.5  | > 11.10       | > 11.45    | 0.42 |
| −20.5  | > 10.60       | > 10.95    | 0.34 |
| −19.5  | > 10.10       | > 10.45    | 0.27 |
| −18.5  | >  9.50       | >  9.85    | 0.21 |
| −17.5  | >  8.90       | >  9.25    | 0.17 |

### Star-forming / quenched split

Use CIGALE sSFR only — FSF has a floor near log(sSFR) = −11 for quiescent
galaxies and cannot cleanly separate the populations.

Quenched: log₁₀(sSFR / yr⁻¹) < −11 (CIGALE: LOGSFR − LOGM)
Star-forming: log₁₀(sSFR / yr⁻¹) ≥ −11

This threshold recovers ~99% of passive galaxies identified in the SDSS
MPA-JHU catalogue.

### SF/Q vs red/blue correspondence

The correspondence between sSFR and colour classifications varies strongly
with stellar mass:

| log M* cut | Passive fraction | SF purity (blue) | Passive purity (red) |
|------------|-----------------|------------------|----------------------|
| > 11.10    | 98.5% | 17%  | 99.4% |
| > 10.60    | 89%   | 51%  | 96.4% |
| > 10.10    | 73%   | 69%  | 93.1% |
| >  9.50    | 57%   | 79%  | 90.9% |
| >  8.90    | 49%   | 84%  | 90.5% |

Meaningful SF/Q vs red/blue comparison is only possible at log M* < 10.1,
where the star-forming fraction is large enough to give the blue selection
reasonable purity.

## LSS large-scale sample

Defined by Ashley Ross for BAO-scale clustering validation:

Mr_LSS − 5 log h < −20.7, 0.1 ≤ z ≤ 0.3

No K-correction or e-correction is applied. The distance modulus uses the
DESI tabulated cosmology (`LSS.tabulated_cosmo.TabulatedDESI`), which returns
distances in Mpc/h and is equivalent to the Uchuu cosmology (Om0 = 0.3089).

Clustering is measured out to 150 Mpc/h using custom log-spaced bin edges
(100 bins from 0.01 to 150 Mpc/h). Both lightcone mock and cut-sky mock
results are available.
