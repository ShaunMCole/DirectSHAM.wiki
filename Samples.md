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

## LSS large-scale sample

Defined by Ashley Ross for BAO-scale clustering validation:

Mr_LSS − 5 log h < −20.7, 0.1 ≤ z ≤ 0.3

No K-correction or e-correction is applied. The distance modulus uses the
DESI tabulated cosmology (`LSS.tabulated_cosmo.TabulatedDESI`), which returns
distances in Mpc/h and is equivalent to the Uchuu cosmology (Om0 = 0.3089).

Clustering is measured out to 150 Mpc/h using custom log-spaced bin edges
(100 bins from 0.01 to 150 Mpc/h). Both lightcone mock and cut-sky mock
results are available.
