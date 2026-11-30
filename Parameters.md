# Parameters

Page detailing all parameters

## Cosmology

Analysis cosmology (all distances in Mpc/h):
```python
FlatLambdaCDM(H0=100, Om0=0.313, Tcmb0=2.725)
```

Uchuu simulation cosmology (used only in `make_checkpoint.py` for subhalo
redshift mapping):
```python
FlatLambdaCDM(H0=100, Om0=0.3089)   # Planck 2015
```

## Model parameter reference

| Parameter | Argument | Default | Description |
|-----------|----------|---------|-------------|
| σ_{v,0} | `--sig_lgv_ref` | 0.24 | log₁₀(Vpeak) scatter amplitude at pivot (was 0.18 to Nov 27) |
| σ_{v,1} | `--sig_lgv_slope` | 0.42 | Gradient of scatter with log₁₀(Vpeak) (was 0.30 to Nov 27) |
| log₁₀(V_piv) | `--lgv_pivot` | 2.6 | Pivot point (km/s, log scale) |
| σ_col | `--f_colour` | 0.0 | Scatter in log₁₀(colour proxy) before the post-scatter FracZpeak; dilutes colour–assembly bias; colours only |
| colour proxy | env `DIRECTSHAM_COLOUR_PROXY` | `Mpeak_Scale` | Column ranked for colour assignment; `Halfmass_Scale` adds dir suffix `_hm` |
| α_v | `--alpha` | 0.02 | Correlates Vpeak scatter with assembly history rank (luminosity-dependent suppression) |
| obs_seed | `--obs_seed` | 0 | Observer position seed (0 = box centre) |
| min_Vpeak | — | 70 km/s | Minimum subhalo Vpeak; sets minimum redshift of mock |
| N_neigh_vpeak | — | 1000 | Neighbours for FracZpeak estimate |
| N_neigh_lum | — | 50 | Neighbours for colour matching |
| nzbins | — | 200 | Number of redshift shells for SHAM |
| Δz | — | 0.03 | Redshift window for random catalogue cloning |

Model directory naming convention:

```
N_neigh_lum{N_neigh_lum}/seed{obs_seed:03d}_sig_lgv{ref:.2f}_{slope:.2f}_fc{f_colour:.2f}_al{alpha:.2f}[_hm]/
```

Current default model directory:
```
N_neigh_lum50/seed000_sig_lgv0.24_0.42_fc0.00_al0.02/
```

## Scatter parametrisation

Vpeak scatter is luminosity-dependent. Each subhalo is assigned a scattered
velocity:

log₁₀ Ṽ_peak = log₁₀ V_peak + ε

where the scatter amplitude varies linearly with log₁₀ V_peak:

σ_v = σ_{v,0} + σ_{v,1} × (log₁₀ V_peak − log₁₀ V_piv)

**Current default values:** σ_{v,0} = 0.24, σ_{v,1} = 0.42, log₁₀(V_piv) = 2.6
(adopted Nov 27 2026; previously 0.18, 0.30). σ_v is clipped at zero.

Physical motivation: brighter, more massive galaxies require more scatter to
bring their clustering amplitude down from the monotonic SHAM prediction to
the observed level. A single constant scatter cannot simultaneously fit bright
and faint samples.

## Two-parameter extension

### Assembly-history proxy and FracZpeak

FracZpeak (f_col,proxy) is the fraction of a subhalo's N_neigh_vpeak = 1000
nearest neighbours in Vpeak rank that have a smaller value of the proxy: a
local rank in [0, 1], small = early, large = late. In `make_mock.py` the
galaxy chosen within each N_neigh_lum = 50 luminosity neighbourhood sits at
colour percentile (1 − f), so small FracZpeak → red.

FracZpeak is computed twice in `make_checkpoint.py`:
- **pre-scatter** (Vpeak order before scatter) from `ALPHA_PROXY`
  (`Mpeak_Scale`, fixed), feeding only the α_v term; no σ_col noise.
- **post-scatter** (final Vpeak order) from the colour proxy, with σ_col
  noise; stored in the checkpoint and used only for colour.

Proxy columns (Consistent Trees definitions):

| Column | Meaning |
|--------|---------|
| `Mpeak_Scale` | scale factor at which Mpeak was reached — ≈ infall time for satellites; equals the snapshot scale factor for still-growing centrals |
| `Halfmass_Scale` | scale factor at which the main progenitor first reached 0.5 Mpeak — formation time |

The paper text describes the half-mass scale, but until Nov 30 2026 the code
used `Mpeak_Scale` for both terms. Checkpoint diagnostics (default model,
North, `check_mpeak_scale.py`): 48–68% of centrals in each Vpeak bin sit at
the snapshot scale factor (a = 0.837) and are tied; satellites have median
log₁₀ a ≈ −0.19 to −0.27 with spread ≈ 0.1 dex; mean FracZpeak is 0.59 for
centrals and 0.25 for satellites. With `Mpeak_Scale` the colour assignment is
therefore largely a satellite flag (satellites → reddest). See [[Tuning]].

### σ_col — assembly bias strength

Gaussian noise of width σ_col is added to log₁₀(colour proxy) before the
post-scatter f_col,proxy is computed. As σ_col increases, the correlation
between colour and assembly history is diluted, reducing the red–blue
clustering difference. It affects colours only: the Vpeak scatter and the
luminosity clustering are unchanged (since Nov 30 2026).

With `Mpeak_Scale`, noise added to the tied centrals only reshuffles them, so
σ_col effectively controls satellite–central mixing; values ≲ 0.05 dex are
small compared with the 0.2–0.27 dex satellite–central offset.

**Current value:** σ_col = 0.0.

### α_v — luminosity-dependent assembly-history scatter

α_v introduces a correlation between the Vpeak scatter and assembly history,
with an amplitude that decreases toward brighter (higher σ_v) samples:

ε = α_v · σ_min / max(σ_v, σ_min) · x_col,proxy + σ_v · η,   η ~ N(0,1)
x_col,proxy = √3 · (1 − 2 f_col,proxy)   (zero mean, unit variance)
σ_min = 0.035   (hardwired; median σ_v of the Mr < −17.5 sample)

α_v is the maximum boost in log₁₀(Vpeak), attained at the faint end where
σ_v ≤ σ_min. At the bright end (large σ_v) the boost is suppressed by the
factor σ_min/σ_v. Haloes with early Mpeak_Scale (small f_col,proxy; for
satellites, early infall) receive a positive boost and are preferentially
matched to brighter galaxies. The α_v proxy is always `Mpeak_Scale`, so the
boost acts mainly on satellites.

Effective boost by sample (α_v=0.02, σ_min=0.035). Median σ_v for the
previous default (0.18, 0.30); values for the current default (0.24, 0.42)
are approximate, mapped through the old relation:

| Mr cut | median σ_v (old) | boost (old) | median σ_v (new, approx.) | boost (new, approx.) |
|--------|------|-------|-------|-------|
| −21.5  | 0.230 | 0.003 | 0.25 | 0.003 |
| −20.5  | 0.139 | 0.005 | 0.18 | 0.004 |
| −19.5  | 0.088 | 0.008 | 0.11 | 0.006 |
| −18.5  | 0.057 | 0.012 | 0.068 | 0.010 |
| −17.5  | 0.035 | 0.020 | 0.037 | 0.019 |

**Current value:** α_v = 0.02, σ_min = 0.035 (hardwired in MockCode.py).
**Result:** Mr < −21.5 and −20.5 essentially unchanged; Mr < −18.5 and −17.5
well matched to data at s = 1–10 Mpc/h. Tuning complete (Nov 14 2026).

### Interaction between α_v and σ_col

The two parameters are not independent:
- α_v boosts clustering amplitude of all samples (via early-forming haloes
  being matched to brighter galaxies)
- σ_col reduces the red–blue clustering difference (by diluting assembly bias)

A plausible tuning strategy:
1. Increase α_v to fix the faint luminosity clustering deficit
2. Adjust σ_col if the red–blue clustering difference is then over- or
   under-predicted

## χ²/dof summary (CWR model: 6thOct, α_v = 0.00)

Jackknife diagonal covariance, s = 5–50 Mpc/h. These values are for the model
submitted for CWR (`6thOct/.../seed000_sig_lgv0.18_0.30_fc0.00_al0.00/`) and
have **not yet been recomputed** for the current 16thNov/al0.02 fiducial.

### Luminosity threshold samples

| Mr cut | χ²/dof |
|--------|--------|
| −22.0  | 2.3 |
| −21.5  | 14.0 |
| −21.0  | 10.6 |
| −20.5  | 12.5 |
| −20.0  | 9.1 |
| −19.5  | 8.2 |
| −19.0  | 6.0 |
| −18.5  | 5.4 |
| −18.0  | 4.1 |
| −17.5  | 3.6 |

### Colour-split samples

| Mr cut | Red χ²/dof | Blue χ²/dof |
|--------|-----------|------------|
| −22.0  | 4.7  | 17.7  |
| −21.5  | 18.5 | 27.8  |
| −21.0  | 56.3 | 28.1  |
| −20.5  | 68.7 | 57.1  |
| −20.0  | 31.2 | 92.2  |
| −19.5  | 12.8 | 120.2 |
| −19.0  | 1.3  | 75.9  |
| −18.5  | 0.9  | 26.8  |
| −18.0  | 1.7  | 14.8  |
| −17.5  | 3.5  | 4.3   |

Key finding: mock systematically underclusters blue/star-forming galaxies at
all luminosities. Red galaxies are well fit at the faint end. The discrepancy
motivated the non-zero α_v now adopted and the planned σ_col tuning.
