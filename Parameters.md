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
| σ_{v,0} | `--sig_lgv_ref` | 0.18 | log₁₀(Vpeak) scatter amplitude at pivot |
| σ_{v,1} | `--sig_lgv_slope` | 0.30 | Gradient of scatter with log₁₀(Vpeak) |
| log₁₀(V_piv) | `--lgv_pivot` | 2.6 | Pivot point (km/s, log scale) |
| σ_col | `--f_colour` | 0.0 | Scatter in log(Mpeak_Scale) before FracZpeak; dilutes colour–assembly bias |
| α_v | `--alpha` | 0.02 | Correlates Vpeak scatter with assembly history rank (luminosity-dependent suppression) |
| obs_seed | `--obs_seed` | 0 | Observer position seed (0 = box centre) |
| min_Vpeak | — | 70 km/s | Minimum subhalo Vpeak; sets minimum redshift of mock |
| N_neigh_vpeak | — | 1000 | Neighbours for FracZpeak estimate |
| N_neigh_lum | — | 50 | Neighbours for colour matching |
| nzbins | — | 200 | Number of redshift shells for SHAM |
| Δz | — | 0.03 | Redshift window for random catalogue cloning |

Model directory naming convention:

```
N_neigh_lum{N_neigh_lum}/seed{obs_seed:03d}_sig_lgv{ref:.2f}_{slope:.2f}_fc{f_colour:.2f}_al{alpha:.2f}/
```

Current best-fit model directory:
```
N_neigh_lum50/seed000_sig_lgv0.18_0.30_fc0.00_al0.02/
```

## Scatter parametrisation

Vpeak scatter is luminosity-dependent. Each subhalo is assigned a scattered
velocity:

log₁₀ Ṽ_peak = log₁₀ V_peak + ε

where the scatter amplitude varies linearly with log₁₀ V_peak:

σ_v = σ_{v,0} + σ_{v,1} × (log₁₀ V_peak − log₁₀ V_piv)

**Current best-fit values:** σ_{v,0} = 0.18, σ_{v,1} = 0.30, log₁₀(V_piv) = 2.6.

Physical motivation: brighter, more massive galaxies require more scatter to
bring their clustering amplitude down from the monotonic SHAM prediction to
the observed level. A single constant scatter cannot simultaneously fit bright
and faint samples.

## Two-parameter extension

### σ_col — assembly bias strength

FracZpeak (f_col,proxy) measures the relative assembly history of each subhalo
among its N_neigh_vpeak nearest neighbours in Vpeak rank: values near 1 mean
the subhalo assembled later than most neighbours.

Gaussian noise of width σ_col is added to log₁₀(Mpeak_Scale) before
f_col,proxy is computed, producing a perturbed rank f̃_col,proxy. As σ_col
increases, the correlation between f̃_col,proxy and true assembly history is
diluted, reducing the strength of the colour–assembly bias connection.

**Current value:** σ_col = 0.0 (assembly history used at full strength).
**Effect of increasing:** reduces clustering difference between red and blue
galaxies; would bring blue clustering into better agreement with data at
faint luminosities.

### α_v — luminosity-dependent assembly-history scatter

α_v introduces a correlation between the Vpeak scatter and assembly history,
with an amplitude that decreases toward brighter (higher σ_v) samples:

ε = α_v · σ_min / max(σ_v, σ_min) · x_col,proxy + σ_v · η,   η ~ N(0,1)
x_col,proxy = √3 · (1 − 2 f_col,proxy)   (zero mean, unit variance)
σ_min = 0.035   (hardwired; median σ_v of the Mr < −17.5 sample)

α_v is the maximum boost in log₁₀(Vpeak), attained at the faint end where
σ_v ≤ σ_min. At the bright end (large σ_v) the boost is suppressed by the
factor σ_min/σ_v. Early-forming haloes (small f_col,proxy, large Mpeak_Scale)
receive a positive boost and are preferentially matched to brighter galaxies.

Effective boost by sample (α_v=0.02, σ_min=0.035):

| Mr cut | median σ_v | effective boost |
|--------|-----------|----------------|
| −21.5  | 0.230     | 0.003          |
| −20.5  | 0.139     | 0.005          |
| −19.5  | 0.088     | 0.008          |
| −18.5  | 0.057     | 0.012          |
| −17.5  | 0.035     | 0.020          |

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
