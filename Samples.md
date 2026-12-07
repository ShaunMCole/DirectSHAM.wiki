# Samples

## Luminosity threshold samples

Absolute magnitudes use colour-dependent K-corrections and a global
e-correction from Moore et al. (2026), which removes the mean evolution of
the luminosity function. A lower redshift limit z = 0.02 avoids the regime
where the Uchuu completeness limit (V_peak > 70 km/s) becomes relevant.

Values for the Dec 2 2026 default model
(`seed000_sig_lgv0.24_0.42_fc0.00_al0.03_hm_ahm`), printed by `compute_bias.py`
(paper Table 1). Median host halo virial masses log₁₀ M̃_host in h⁻¹M☉.

| Mr cut | zmin | zmax | Median z | log M̃_host (cen) | log M̃_host (sat) | f_sat |
|--------|------|------|----------|------|------|-------|
| −22.0  | 0.02 | 0.50 | 0.384 | 13.30 | 13.98 | 0.130 |
| −21.5  | 0.02 | 0.42 | 0.328 | 12.94 | 13.77 | 0.168 |
| −21.0  | 0.02 | 0.34 | 0.265 | 12.62 | 13.60 | 0.199 |
| −20.5  | 0.02 | 0.28 | 0.220 | 12.35 | 13.45 | 0.221 |
| −20.0  | 0.02 | 0.23 | 0.182 | 12.13 | 13.34 | 0.239 |
| −19.5  | 0.02 | 0.19 | 0.150 | 11.95 | 13.25 | 0.256 |
| −19.0  | 0.02 | 0.15 | 0.119 | 11.80 | 13.20 | 0.274 |
| −18.5  | 0.02 | 0.12 | 0.093 | 11.67 | 13.14 | 0.285 |
| −18.0  | 0.02 | 0.10 | 0.079 | 11.56 | 13.09 | 0.292 |
| −17.5  | 0.02 | 0.08 | 0.064 | 11.46 | 13.04 | 0.294 |

Halo mass and satellite fraction are from the mock catalogues. Relative to the
al0.02 model the central masses fell by up to 0.10 dex at the bright end
(larger σ_v there); f_sat is essentially unchanged.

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

## KP CIGALE stellar mass × redshift bins (paper Table 2)

Bins specified for the DESI KP DR3 mock paper. Values for the Dec 2 2026
default model, from `compute_cigale_stats.py --real_space` (Dec 7 2026).
Bias b from the mock real-space ξ(r) = b² D²(z_eff) ξ_lin(r), fitted over
10–40 Mpc/h (z_eff = median redshift); replaces the earlier w(r_p) values
(which were 0.07–0.26 higher). Halo masses log₁₀ M̃_host in h⁻¹M☉.

| z range | log M* | log M̃ (cen) | log M̃ (sat) | f_sat | b |
|---------|--------|-------------|-------------|-------|---|
| 0.027–0.043 | 8.5–9.0   | 11.02 | 12.67 | 0.284 | 0.976 |
|             | 9.0–9.5   | 11.22 | 12.84 | 0.303 | 1.011 |
|             | 9.5–10.0  | 11.46 | 12.99 | 0.330 | 1.089 |
|             | 10.0–10.5 | 11.70 | 13.12 | 0.334 | 1.165 |
|             | 10.5–11.0 | 12.12 | 13.38 | 0.287 | 1.254 |
| 0.043–0.068 | 9.0–9.5   | 11.24 | 12.86 | 0.307 | 0.927 |
|             | 9.5–10.0  | 11.46 | 13.01 | 0.336 | 0.997 |
|             | 10.0–10.5 | 11.70 | 13.15 | 0.342 | 1.030 |
|             | 10.5–11.0 | 12.09 | 13.36 | 0.291 | 1.091 |
| 0.068–0.107 | 9.5–10.0  | 11.46 | 12.98 | 0.326 | 1.180 |
|             | 10.0–10.5 | 11.68 | 13.15 | 0.345 | 1.269 |
|             | 10.5–11.0 | 12.05 | 13.35 | 0.302 | 1.348 |
|             | 11.0–12.0 | 12.70 | 13.70 | 0.233 | 1.568 |
| 0.107–0.162 | 10.0–10.5 | 11.70 | 13.16 | 0.343 | 1.218 |
|             | 10.5–11.0 | 12.05 | 13.35 | 0.309 | 1.280 |
|             | 11.0–12.0 | 12.68 | 13.68 | 0.234 | 1.425 |
| 0.162–0.240 | 10.5–11.0 | 12.06 | 13.36 | 0.317 | 1.379 |
|             | 11.0–12.0 | 12.69 | 13.68 | 0.238 | 1.538 |
| 0.240–0.344 | 11.0–12.0 | 12.66 | 13.69 | 0.255 | 1.641 |

At fixed redshift b rises monotonically with stellar mass. At fixed stellar
mass it varies by up to ~0.15 between redshift bins with no systematic trend
(the 0.043–0.068 bin is low throughout), although the central halo masses
are nearly redshift-independent — attributed in the paper to sample variance
in a single realisation. Could be tested by propagating stellar masses to the
obs_seed=123 mock and rerunning the 19 bins.

## LSS large-scale sample

Defined by Ashley Ross for BAO-scale clustering validation:

Mr_LSS − 5 log h < −20.7, 0.1 ≤ z ≤ 0.3

No K-correction or e-correction is applied. The distance modulus uses the
DESI tabulated cosmology (`LSS.tabulated_cosmo.TabulatedDESI`), which returns
distances in Mpc/h and is equivalent to the Uchuu cosmology (Om0 = 0.3089).

Clustering is measured out to 150 Mpc/h using custom log-spaced bin edges
(100 bins from 0.01 to 150 Mpc/h). Both lightcone mock and cut-sky mock
results are available.
