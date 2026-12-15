# Parameters

Page detailing all parameters

## Cosmology

Analysis cosmology (all distances in Mpc/h), defined once in `config.py`:
```python
FlatLambdaCDM(H0=100, Om0=0.315, Tcmb0=2.725)
```
Om0 = 0.315 on branch `bgs-faint` (Dec 2026): the DESI fiducial cosmology to
< 2×10⁻⁴ mag in distance modulus at z < 0.6, and FastSpecFit's to < 6×10⁻⁵ mag.
The CWR version (tag `cwr-dec2026`) used Om0 = 0.313.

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
| assembly proxy | `DEFAULT_ASSEMBLY_PROXY` in `config.py`; `--proxy`, env `DIRECTSHAM_PROXY` | `Halfmass_Scale` | Column ranked for both the α_v term and colour (was `Mpeak_Scale` to Dec 2); one term only: `--alpha_proxy` / `--colour_proxy` |
| α_v | `--alpha` | 0.03 | Correlates Vpeak scatter with assembly history rank (luminosity-dependent suppression); was 0.02 to Dec 2 |
| obs_seed | `--obs_seed` | 0 | Observer position seed (0 = box centre) |
| min_Vpeak | — | 70 km/s | Minimum subhalo Vpeak; sets minimum redshift of mock |
| N_neigh_vpeak | — | 1000 | Neighbours for FracZpeak estimate |
| N_neigh_lum | — | 50 | Neighbours for colour matching |
| nzbins | — | 200 | Number of redshift shells for SHAM |
| Δz | — | 0.03 | Redshift window for random catalogue cloning |

Model directory naming convention:

```
N_neigh_lum{N_neigh_lum}/seed{obs_seed:03d}_sig_lgv{ref:.2f}_{slope:.2f}_fc{f_colour:.2f}_al{alpha:.2f}{proxy suffix}/
```

Proxy suffix = colour tag + α_v tag: (Mpeak, Mpeak) → none;
colour `Halfmass_Scale` → `_hm`; colour `Starve_Scale` → `_st`;
α_v `Halfmass_Scale` → `_ahm`. All defaults, including in the shell drivers,
are read from `config.py`.

Current default model directory:
```
N_neigh_lum50/seed000_sig_lgv0.24_0.42_fc0.00_al0.03_hm_ahm/
```

Previous defaults: `..._al0.02/` (Nov 27–Dec 2, `Mpeak_Scale`);
CWR draft: `6thOct/.../seed000_sig_lgv0.18_0.30_fc0.00_al0.00/`.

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
- **pre-scatter** (Vpeak order before scatter) from the α_v proxy, feeding
  only the α_v term; no σ_col noise.
- **post-scatter** (final Vpeak order) from the colour proxy, with σ_col
  noise; stored in the checkpoint and used only for colour.

Both proxies default to `Halfmass_Scale` (`DEFAULT_ASSEMBLY_PROXY` in
`config.py`, since Dec 2 2026).

Proxy columns (Consistent Trees definitions):

| Column | Meaning |
|--------|---------|
| `Mpeak_Scale` | scale factor at which Mpeak was reached — ≈ infall time for satellites; equals the snapshot scale factor for still-growing centrals |
| `Halfmass_Scale` | scale factor at which the main progenitor first reached 0.5 Mpeak — formation time. **Default** |
| `Starve_Scale` | derived, min(`Halfmass_Scale`, `Mpeak_Scale`) — cf. Hearin & Watson z_starve without the characteristic-mass term; tested, no better than `Halfmass_Scale` |

The paper text describes the half-mass scale, but until Dec 2 2026 the default
used `Mpeak_Scale` for both terms (a column mix-up). Checkpoint diagnostics (default model,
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

**Current value:** σ_col = 0.0. With `Halfmass_Scale` the mock red–blue
clustering difference is already right (−20.5 to −18.5) or slightly too small
(−21.5); σ_col > 0 can only reduce it, so it is not used.

### α_v — luminosity-dependent assembly-history scatter

α_v introduces a correlation between the Vpeak scatter and assembly history,
with an amplitude that decreases toward brighter (higher σ_v) samples:

ε = α_v · σ_min / max(σ_v, σ_min) · x_col,proxy + σ_v · η,   η ~ N(0,1)
x_col,proxy = √3 · (1 − 2 f_col,proxy)   (zero mean, unit variance)
σ_min = 0.035   (hardwired; median σ_v of the Mr < −17.5 sample)

α_v is the maximum boost in log₁₀(Vpeak), attained at the faint end where
σ_v ≤ σ_min. At the bright end (large σ_v) the boost is suppressed by the
factor σ_min/σ_v. Early-forming haloes (small f_col,proxy) receive a
positive boost and are preferentially matched to brighter galaxies.

With `Mpeak_Scale` (default to Dec 2) the boost went mainly to satellites,
i.e. satellites were made brighter than centrals at fixed Vpeak, which is not
physically sensible; this raised the one-halo term. With `Halfmass_Scale` it
goes to early-forming haloes, centrals and satellites alike, and acts more on
the two-halo term, so a slightly larger α_v (0.03) is needed.

Effective boost by sample (α_v=0.02, σ_min=0.035; scale by 1.5 for the
current α_v = 0.03). Median σ_v for the
previous default (0.18, 0.30); values for the current default (0.24, 0.42)
are approximate, mapped through the old relation:

| Mr cut | median σ_v (old) | boost (old) | median σ_v (new, approx.) | boost (new, approx.) |
|--------|------|-------|-------|-------|
| −21.5  | 0.230 | 0.003 | 0.25 | 0.003 |
| −20.5  | 0.139 | 0.005 | 0.18 | 0.004 |
| −19.5  | 0.088 | 0.008 | 0.11 | 0.006 |
| −18.5  | 0.057 | 0.012 | 0.068 | 0.010 |
| −17.5  | 0.035 | 0.020 | 0.037 | 0.019 |

**Current value:** α_v = 0.03 with `Halfmass_Scale` (Dec 2 2026),
σ_min = 0.035 (hardwired in MockCode.py).
**History:** α_v = 0.02 with `Mpeak_Scale` (Nov 14) matched Mr < −18.5 and
−17.5 well at s = 1–10 Mpc/h. Switching the proxy to `Halfmass_Scale` at
α_v = 0.02 lowered the two faintest bins by a percent or two; α_v = 0.03
recovers −18.5 and −19.5 at 3–20 Mpc/h, with −17.5 changed mainly at
s ≳ 10 Mpc/h. Bright bins unaffected.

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
have **not yet been recomputed** for the current default.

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
