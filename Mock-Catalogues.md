# DESI BGS BRIGHT DR2 mock catalogues from Uchuu (direct SHAM)

Two mock catalogues of the DESI DR2 BGS BRIGHT sample, built from the
Uchuu N-body simulation by direct subhalo abundance matching (Cole et al., in prep.; DESI collaboration paper,
[DESI DocDB 10288](https://desi.lbl.gov/DocDB/cgi-bin/private/ShowDocument?docid=10288);
see the paper for the method and validation). Each mock galaxy is a Uchuu subhalo matched to a real BGS
BRIGHT galaxy, whose observed properties it inherits.

| File | Type | Galaxies |
|---|---|---|
| `BGS_BRIGHT_DR2_Uchuu_DirectSHAM_cutsky_v1.fits` | Cut-sky mock from a single Uchuu snapshot (z = 0.19) | 11,974,364 |
| `BGS_BRIGHT_DR2_Uchuu_DirectSHAM_lightcone_v1.fits` | Onion-shell lightcone from seven Uchuu snapshots, 0 < z < 0.6 | 11,970,070 |

Both cover the DESI DR2 BGS BRIGHT footprint (NGC and SGC together; sky
fraction FSKY = 0.3486), with the observer at the centre of the Uchuu box.
The two files have identical columns. The model is the one presented in
the paper: σ_v = 0.24 + 0.42 (log10 V_peak − 2.6), α_v = 0.03, σ_col = 0,
with the half-mass formation epoch as the assembly-history proxy.

All lengths are comoving in h⁻¹ Mpc, masses in h⁻¹ M_sun for haloes and
M_sun for galaxies (see below), and absolute magnitudes are M − 5 log10 h
(AB). Redshifts and distances use FlatΛCDM with H0 = 100, Ωm = 0.313 for the
catalogue (Uchuu's own Ωm = 0.3089 for converting simulation positions to
redshifts). Units are also recorded in the FITS header of every column.

No random catalogues are provided.

On NERSC the files are at
`/global/cfs/cdirs/desi/users/smcole/DirectSHAM/16thNov/N_neigh_lum50/seed000_sig_lgv0.24_0.42_fc0.00_al0.03_hm_ahm/`
(cut-sky) and
`/global/cfs/cdirs/desi/users/smcole/DirectSHAM/16thNov/lightcone_sig_lgv0.24_0.42_fc0.00_al0.03_hm_ahm/`
(lightcone).

## Reading the files

The catalogues are FITS binary tables (extension 1, `EXTNAME = 'MOCK'`).
With astropy:

```python
from astropy.table import Table

t = Table.read("BGS_BRIGHT_DR2_Uchuu_DirectSHAM_cutsky_v1.fits")
print(len(t), t.colnames)

# e.g. galaxies with M_r < -20.5 at 0.02 < z < 0.28 in the NGC
sel = (t["ABSMAG_RP1"] < -20.5) & (t["Zobs"] > 0.02) & (t["Zobs"] < 0.28) & (t["CAP"] == "NGC")
sample = t[sel]
```

The files are about 1 GB each. To read only some columns, `fitsio` is
faster and uses far less memory:

```python
import fitsio
from astropy.table import Table

cols = ["RA", "DEC", "Zobs", "rmag", "gmag", "LOGM", "CAP"]
t = Table(fitsio.read("BGS_BRIGHT_DR2_Uchuu_DirectSHAM_cutsky_v1.fits", columns=cols))
```

## Columns

| Column | Units | Description |
|---|---|---|
| `RA`, `DEC` | deg | Sky position (ICRS) seen from the observer at the box centre |
| `Z` | — | Cosmological (real-space) redshift from the comoving distance, no peculiar velocity |
| `Zobs` | — | Observed (redshift-space) redshift, including the line-of-sight peculiar velocity. **Use this to mimic the data**, e.g. for redshift-space clustering |
| `Vpeak` | km s⁻¹ | V_peak of the subhalo **after the scatter of the SHAM model has been applied** (the quantity that was ranked), not the raw Uchuu value |
| `Mvir_all` | h⁻¹ M_sun | Rockstar virial mass of the subhalo (all particles) |
| `Mhost` | h⁻¹ M_sun | Virial mass of the host (ultimate parent) halo; equal to `Mvir_all` for centrals. NaN for ~1% of satellites whose host is not found |
| `sub_ID` | — | Subhalo ID (made unique for each periodic replica of the simulation box) |
| `pid`, `upid` | — | Rockstar parent and ultimate-parent IDs; `upid == -1` for central (host) haloes, otherwise a satellite |
| `ABSMAG_RP1` | mag − 5 log10 h | r-band absolute magnitude, K-corrected to z = 0.1 with the galaxy's own colour and evolution-corrected to z = 0.1 (Q = 0.78); the M_r used to define the paper's luminosity-threshold samples |
| `ABSMAG_GP1` | mag − 5 log10 h | As `ABSMAG_RP1` for the g band (Q = 0.91) |
| `ABSMAG_R` | mag − 5 log10 h | r-band absolute magnitude with a single colour-independent K-correction (reference ⁰·¹(g−r) = 0.77) and the same evolution correction; the magnitude used inside the SHAM matching |
| `REST_GMR_0P1` | mag | Rest-frame ⁰·¹(g − r) colour. Red/blue split used in the paper: red if `REST_GMR_0P1 >= 0.21 - 0.03 * ABSMAG_RP1` |
| `rmag`, `gmag` | mag | Apparent r and g magnitudes at the mock galaxy's real-space redshift `Z`: the K- and evolution-corrected absolute magnitudes (`ABSMAG_RP1`, `ABSMAG_GP1`) placed at the luminosity distance of `Z`, with the K-corrections of the galaxy's photometric region |
| `TARGETID` | — | DESI TARGETID of the BGS galaxy the mock galaxy was matched to. Use it to attach any other property from a DESI value-added catalogue. Many mock galaxies share a TARGETID. |
| `LOGM` | log10(M_sun) | Stellar mass from the CIGALE VAC (Siudek et al. 2024), as in the VAC |
| `LOGSFR` | log10(M_sun yr⁻¹) | Star formation rate from the CIGALE VAC. Star-forming/quenched split used in the paper: quenched if `LOGSFR - LOGM < -11` |
| `cigflag` | — | Source of `LOGM`/`LOGSFR`: 1 = the matched BGS galaxy has valid VAC values; 2 = taken from a donor galaxy close in redshift, M_r and colour (first pass); 3 = taken from the nearest-redshift donor within a colour–magnitude box (second pass); −1 = no donor found (NaN). Donor values are scaled by the luminosity ratio |
| `LOGMSTAR` | log10(M_sun) | Stellar mass from the FastSpecFit VAC (Moustakas et al. 2023), **converted to M_sun** (see note below) |
| `SFR` | M_sun yr⁻¹ (linear) | Star formation rate from the FastSpecFit VAC, **converted to M_sun yr⁻¹** (see note below) |
| `fsfflag` | — | Source of `LOGMSTAR`/`SFR`, same codes as `cigflag` |
| `CAP` | — | `'NGC'` or `'SGC'` (galactic latitude b > 0 is NGC) |
| `PHOTSYS` | — | Photometric region of the Legacy Surveys imaging: `'N'` (BASS/MzLS, 85° < RA < 305° and DEC > 32.375°, all within the NGC) or `'S'` (DECaLS) |

All floating-point columns are single precision (float32).

**Absolute magnitudes.** Absolute magnitudes depend on many conventions:
the choice of band, of K-correction and of reference redshift, and on any
evolution correction. Rather than using `ABSMAG_RP1`, `ABSMAG_GP1` or
`ABSMAG_R` directly, it is usually better to start from the "observed"
quantities `rmag`, `gmag` and `Zobs` and compute your own absolute magnitudes
with the same choices you make when analysing the real data.

**FastSpecFit units.** The FastSpecFit VAC gives stellar masses and SFRs in
h⁻² M_sun and h⁻² M_sun yr⁻¹. In these mocks they have been converted to
M_sun and M_sun yr⁻¹ (h = 0.674), the same units as the CIGALE values:
`LOGMSTAR` and `log10(SFR)` are the VAC values plus 2 log10(1/0.674) =
+0.3427 dex. **They will therefore not agree with the numbers in the
FastSpecFit VAC**; subtract 0.3427 to recover them. Specific SFRs are
unaffected. The remaining median offset between `LOGMSTAR` and `LOGM`
(≈ 0.3 dex) is real and comes from the different modelling assumptions of
the two codes (M. Siudek, priv. comm.).

## Header information

The header of extension 1 records how the mock was made. In astropy it is
available as the table's `meta` dictionary:

```python
from astropy.table import Table
t = Table.read("BGS_BRIGHT_DR2_Uchuu_DirectSHAM_cutsky_v1.fits")
print(t.meta["FSKY"], t.meta["SIGLGVREF"], t.meta["SIGLGVSLP"], t.meta["ALPHA"])
for key, value in t.meta.items():
    print(key, value)
```

or without reading the table: `fitsio.read_header(filename, ext=1)` or
`astropy.io.fits.getheader(filename, 1)`, which also show each key's comment.

| Key | Value | Meaning |
|---|---|---|
| `RELEASE`, `MOCKTYPE` | v1, cutsky / lightcone | Release version and type of mock |
| `SURVEY`, `SIM` | DESI DR2 BGS BRIGHT, Uchuu | Sample modelled and simulation used |
| `PAPER`, `CODE`, `CODEVER` | | Paper, pipeline repository and the git commit that wrote the file |
| `BGSFILE` | | DESI LSS catalogue the BGS galaxies were taken from (Loa v1, LSS v2.1) |
| `CIGVAC`, `FSFVAC` | | The CIGALE and FastSpecFit value-added catalogues used |
| `FSKY` | 0.3486 | Fraction of the sky covered (NGC + SGC); multiply by 4π sr for the solid angle, e.g. for number densities |
| `OBS_X`, `OBS_Y`, `OBS_Z` | 1000, 1000, 1000 | Observer position in the Uchuu box (h⁻¹ Mpc) |
| `SIGLGVREF`, `SIGLGVSLP`, `LGVPIVOT` | 0.24, 0.42, 2.6 | σ_v,0, σ_v,1 and pivot of the V_peak scatter, σ_v = σ_v,0 + σ_v,1 (log10 V_peak − pivot) |
| `ALPHA` | 0.03 | α_v, the assembly-history-correlated scatter |
| `FCOLOUR` | 0.0 | σ_col, the scatter in the colour assignment |
| `OBS_SEED` | 0 | Observer placement: 0 = box centre (the Uchuu box is 2000 h⁻¹ Mpc) |
| `MIN_VPEAK` | 70 | Minimum Uchuu V_peak read (km s⁻¹) |
| `NNVPEAK`, `NNLUM` | 1000, 50 | Neighbours used for the assembly-history rank and for the colour assignment |
| `FAINT_N`, `FAINT_S` | 19.54, 19.5 | BGS BRIGHT apparent r-magnitude limits in the North and South |
| `QR_N`, `QG_N` (and `_S`) | 0.78, 0.91 | Evolution-correction parameters Q for the r and g bands |
| `APPMAGZ` | Z | `rmag` and `gmag` are evaluated at the redshift `Z` |
| `ZINSUF` | 0.025 (cut-sky), 0.028 (lightcone) | Redshift below which the simulation does not have enough subhaloes to match the faintest galaxies; samples in the paper use z > 0.02 |
| `H0`, `OM0`, `TCMB0` | 100, 0.313, 2.725 | Cosmology of the catalogue |
| `OM0_SIM` | 0.3089 | Uchuu cosmology, used to convert simulation positions to redshifts |

## Code

The pipeline is at https://github.com/ShaunMCole/DirectSHAM (version used
for the paper: tag `cwr-dec2026`; the script that wrote these release files,
`make_release.py`, is on branch `cwr-release`; the v1 files were written by commit `67e5d07`, recorded in the header as `CODEVER`), with documentation in its
wiki (see [[Pipeline]] for the full pipeline).
