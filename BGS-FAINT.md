# BGS-FAINT

Extending the direct-SHAM mocks from BGS-BRIGHT (r < 19.5) to BGS-FAINT
(19.5 ≤ r < 20.175). Work is on the `bgs-faint` branch; the CWR version of the
BRIGHT mocks is frozen at tag `cwr-dec2026` (see the README, *Branches,
versions and reproducibility*).

## Terminology

- **SHAM class** (or just *class*): the set of galaxies with the same
  e-corrected absolute magnitude M_r and rest-frame colour 0.1(g−r). These
  are redshift-independent, so a clone keeps its class when it is moved to
  another redshift. Members of a class (in the same photometric region) share
  `zmax` (where they leave BRIGHT, r = 19.5) and `zfmax` (where they leave
  FAINT, r = 20.175), computed with the colour-dependent K-correction. At a
  given redshift they also share M^SHAM, but M^SHAM = M_r + K(z, c) − K(z, 0.77)
  depends on redshift at fixed colour, so it cannot define the class.

  At a given redshift the SHAM assigns subhaloes by rank in M^SHAM, mapped to
  rank in Vpeak after the scatter and α steps. Members of a class share
  M^SHAM at that redshift, so they are assigned statistically identical
  subhaloes. So at fixed redshift the model's clustering depends only on the
  class, not on properties such as stellar mass or SFR that vary within it.
  The relation between class and subhalo is not the same at all redshifts:
  M^SHAM differs from M_r by the colour term K(z, c) − K(z, 0.77), and
  abundance matching at each redshift follows the evolving luminosity
  function, which the Q e-correction removes only on average (around M*).
  M^SHAM is used rather than M_r because the sample is complete to a single
  M^SHAM limit at each redshift, whereas no single M_r limit is complete for
  all colours. On an M_r–z diagram a class is a horizontal line.
- **Slice**: a very narrow redshift interval of the target sample, as in the
  BRIGHT paper. In principle a slice is so narrow that it holds at most one
  galaxy; in practice 200 or more slices are used.
- **Shell**: the wider, volume-limited redshift interval that the donors for
  a slice come from.

## Method

As in footnote 2 of Cole et al. (2026), using the same slice/shell scheme as
the BRIGHT direct SHAM:

1. The abundance matching is defined in **M^SHAM** = r − g(z), with
   g(z) = DM(z) + k(z, 0.77) − Q (z − 0.1): one global K-correction at
   0.1(g−r) = 0.77 and the Q = 0.78 e-correction. It is used only for the
   matching.
2. **Which classes to clone.** For a FAINT slice at z_f, the donors are
   members of the classes that are FAINT at z_f, i.e. `zmax` ≤ z_f < `zfmax`
   (`catalogue_analysis.compute_zmax`; `sample='FAINT'` gives `zfmax`).
3. **Where the donor shell goes.** The donors are BRIGHT galaxies in a lower
   shell that is complete for all of those classes: each donor needs
   `zmax` ≥ the top of the shell. The faintest class that is FAINT at z_f
   leaves BRIGHT at z_b(z_f), where the horizontal line from the FAINT limit at
   z_f meets the BRIGHT limit. With a single colour this is exactly the
   mapping at fixed M^SHAM (`faint_zmap.FaintBrightZMap`; z_b/z_f ≈ 0.75 at
   low z, 0.84 at z = 0.6). Classes of different colours meet the BRIGHT limit
   at slightly different redshifts, so the shell must end at the smallest of
   them: z_b(z_f) less a **colour margin**, ≈ 0.004 in z at z_f = 0.30 and
   ≈ 0.007 at 0.40. As in the BRIGHT paper, the shell width is a choice:
   enough donors, but not so wide that evolution across it matters.
4. **Fibre cut.** The fibre-magnitude cut is applied afterwards, by
   recomputing each clone's fibre magnitude at its new redshift from its
   Tractor model profile, keeping its physical size (see *Fibre magnitudes
   of clones* below). The infrastructure is done and tested; applying it in
   the slice algorithm is not yet implemented.

![Donor shell for a FAINT slice](images/donor_schematic_S.png)

*Placing the donor shell for a FAINT slice at z_f = 0.40 (S, Loa
K-corrections; `plot_donor_schematic.py`). Solid curves: the BRIGHT limit;
dashed: the FAINT limit. Thick bars: the SHAM classes that are FAINT at the
slice. The dotted horizontal lines follow those classes back to lower redshift.
(a) One colour: the faintest class reaches the BRIGHT limit at z_b(z_f) (dot),
so a shell ending there is complete for all of them. (b) Two extreme colours,
0.0 and 1.1: their faintest classes reach the BRIGHT limit at different
redshifts, and the shell must end at the smaller one. Shaded rectangles: the
donors of those classes inside the shell.*

## Selection (verified Dec 2026 against BGS_ANY_full)

All magnitudes are dereddened. North limits are South + 0.04 (the BASS
offset, Hahn et al. 2023 §2.1), except for the FAINT upper limit, which is
+0.045.

| Cut | South | North |
|-----|-------|-------|
| BRIGHT | r < 19.5 | r < 19.54 |
| FAINT | 19.5 ≤ r < 20.175 | 19.54 ≤ r < 20.22 |
| FAINT fibre limit, c < 0 | r_fib < 20.75 | r_fib < 20.79 |
| FAINT fibre limit, c ≥ 0 | r_fib < 21.5 | r_fib < 21.54 |

c = (z − W1) − 1.2 (g − r) + 1.2. When the W1 flux is ≤ 0, c is undefined and
the c < 0 limit applies. The BRIGHT fibre cut is not strictly obeyed (about
0.05% of BRIGHT violates it, probably SGA objects); no downstream BRIGHT
selection uses it. The FAINT clustering catalogue has 3.6M galaxies;
FAINT_HIP targets are 28% of the FAINT galaxies with good redshifts.

## Rest-frame colours: FastSpecFit band switching

Comparing FAINT galaxies with BRIGHT donors in volume-limited shells showed a
shift of about 0.07 in the red-sequence peak at z ≈ 0.4. The cause was traced
to the input colours. FastSpecFit's catalogue rest-frame magnitudes
(ABSMAG01_*) anchor each rest band to the nearest observed band. The anchor
band changes with redshift:

- 0.1g switches from observed g to r at z ≈ 0.30 (N) / 0.32 (S)
- 0.1r switches from observed r to z at z ≈ 0.39

So the catalogue colours step at those redshifts. The colour look-up table
and the r-band K polynomials, trained on them, inherited the steps.

**Fix (adopted Dec 10 2026).** Use FastSpecFit **model-only** rest-frame
magnitudes (ABSMAG01_SYNTH_*, Loa v2.0). K-corrections now come from fixed
observed bands: K_QB = m_B,model − DM_FSF − M_Q,model, which does not depend on
the cosmology. The colour look-up table and K polynomials are rebuilt from this
training table, so the colours, K-corrections and zmax all come from the same
model.

- `make_fsf_training.py` builds the training table: 12.8M galaxies. Its
  observed r and g − r agree exactly with the LSS photometry.
- `make_kcorr.py --source loa` builds `$DATA_DIR/kcorr_loa_model`.

Catalogue − model colour of red galaxies in the training table: −0.04 (N) and
−0.02 (S) at low z (the SED fits miss the observed colours by different
amounts in N and S); exactly 0 for 0.30 < z < 0.40; and steps at each switch
(N +0.03 at 0.30, −0.01 at 0.40).

## Validation of the new input pipeline (Dec 10–14 2026)

| Test | Result |
|------|--------|
| `make_faint_catalogue.py`, default K directory | 62/62 columns identical to `BGS_FAINT_7thDec.fits` |
| `make_kcorr.py --source iron` vs `kcorr_data` | Look-up tables identical; r polynomials agree to \|ΔK\| ≤ 1.4×10⁻⁷ mag |
| `augment_bgs.py` (Om0 = 0.313, `kcorr_data`) vs `BGS_BRIGHT_8thDec.fits` | 48/49 columns identical; `WEIGHT_OLD` differs because of the bug fix below |

**Bug fixed.** `redshift_weights.assign_redshift_weight` set `WEIGHT_OLD`
inside its loop over regions. So `WEIGHT_OLD` held recomputed weights for
every galaxy, not the clustering catalogue's `WEIGHT`. `WEIGHT` itself was
unaffected. The CWR catalogues carry the old values.

## Effect on the BRIGHT catalogue (Iron → Loa, Om0 0.313 → 0.315)

Per-galaxy changes from `compare_augmented.py`:

**Red-sequence peak.** The Iron colours rise from 0.94 to 0.98 between z = 0.2
and 0.3, then fall by about 0.02 at z = 0.30 and by about 0.025 at
z = 0.38–0.40. The Loa peak stays at 0.951–0.960 (N) and 0.952–0.955 (S) from
z = 0.1 to 0.375. Above z = 0.4 it drifts smoothly to about 0.942, which may
be real evolution.

**Other changes:**
- Red galaxies are redder by +0.02 (N) and +0.005 (S) at 0.1 < z < 0.2, and by
  +0.015 at z > 0.4.
- M_r changes by at most 0.009 for 0.1 < z < 0.4, with a step of −0.01 at
  z = 0.40.
- zmax changes by < 3×10⁻⁴ (median), zfmax by ≤ 1.4×10⁻³.
- The cosmology change accounts for only 0.0003–0.0015 mag of the M_r change.

## Colour comparison with the Loa catalogues (Dec 14 2026)

`compare_faint_bright.py --kcorr_dir kcorr_loa_model` on `LOA_14thDec`.

**Evolution control (top row).** BRIGHT galaxies with `zmax` ≥ z_f,hi in the
z_f shell and in a lower shell: the same SHAM classes, seen in two volumes. Up
to z_f = 0.25 the two colour distributions match in N and S. From z_f = 0.30 the
lower-z sample's red sequence is redder: by about 0.02 at z_f = 0.30 and 0.03 at
0.40. The offset at z_f = 0.40 (S) fell from ≈ 0.07 with the Iron catalogue
colours to 0.03 with Loa: the band-switch part is gone.

The FastSpecFit Iron **model-only** colours, taken straight from each galaxy's
SED fit with no look-up table or polynomials, give the same 0.03 (S: 0.948 vs
0.978). So the remaining offset does not come from our pipeline. It is either
real evolution of luminous red galaxies over z ≈ 0.29 → 0.40, or a systematic
in the FSF SED models, which Iron and Loa share. The offset does not grow
smoothly with redshift: about 0 at z_f = 0.10, 0.01 at 0.25, 0.03 at 0.40,
across shell separations of Δz ≈ 0.04, 0.08 and 0.11. If this were evolution,
the rate would be steepening above z ≈ 0.3.

**FAINT vs donors (middle and bottom rows).** This is a shell-to-shell
diagnostic, not the slice algorithm:
- FAINT galaxies in a z_f shell of width 0.02, no `zmax` cut.
- Donors: BRIGHT galaxies in a lower shell with `zmax` ≥ its top, each
  weighted by the fraction of the z_f shell's volume in which it would be
  FAINT.
- Comparing whole shells needs the donor shell to be complete for the
  faintest class anywhere in the z_f shell, so it is placed below
  z_b(z_f,lo), not on the mapped shell. The mapped shell would lose 36% of the
  weight at z_f = 0.10 and 14% at 0.40. The slice algorithm does not need this.
- The donors have no fibre cut, so they do not match FAINT in normalisation
  (survival 0.46–0.74) or necessarily in shape: the fibre limit depends on
  observed colour, and redder galaxies get the stricter limit.

Below (g−r) ≈ 0.9 the FAINT/donor density ratio is flat with colour, and it
follows the control ratio. The differences are confined to the red tail, as
in the control. The real test needs the slice algorithm with the fibre cut
applied to the clones.

(The dashed and dotted curves in the top row are Iron FSF catalogue and
model-only colours for the ≈ 52% of galaxies matched to Iron DR1. They served
the tests above and can be omitted from now on with `--fsf none`.)

## Fibre magnitudes of clones (Dec 15 2026)

**Definition.** `FIBERFLUX` is a model quantity. legacypipe
(`runbrick.get_fiber_fluxes`, DR9.6.7) renders each source's Tractor model on
0.262″ pixels with a 1″ FWHM Gaussian PSF, and sums it with photutils in a
circular aperture of diameter 1.5″ centred on the source. So FIBERFLUX/FLUX
depends only on the profile: type (PSF, REX, EXP, DEV, SER), Sérsic index,
|e| and angular half-light radius. It does not depend on orientation, since
the aperture is circular.

**Look-up table.** `make_fibre_table.py` runs in the DR9 legacypipe container
(`shifter --image=legacysurvey/legacypipe:DR9.6.7`, Python 3.6). It renders
unit-flux models exactly as legacypipe does, using the classes of the DR9
catalogue reader, on a grid:
- REX, EXP, DEV, and SER with n = 0.5–6 in steps of 0.25
- |e| = 0–0.95
- 150 radii, 0.02–30″
- each point averaged over 3 sub-pixel positions (scatter ≤ 0.001)

It takes 13 min. Table: `$DATA_DIR/fibre/fibre_fraction_dr9.fits`
(`config.FIBRE_TABLE`). The rendered point-source fraction is 0.778, against
0.788 for an analytic Gaussian: Tractor integrates the model over pixels.

**Interpolation.** `fibre_flux.FibreFraction` interpolates linearly in
(log r, |e|, n), in plain numpy. On the 150-radius table, linear interpolation
of the fraction is unbiased. Interpolating log(fraction) is 0.04% low, because
of interpolation across |e| and n. A 50-radius table gave errors of 0.1–0.6%.

**Check against the catalogues.** Predicted FIBERFLUX_R = FLUX_R × fraction,
compared with the catalogue (`check_fibre_flux.py`):

| Sample | N | median ratio | NMAD | p1–p99 |
|--------|---|--------------|------|--------|
| BGS-FAINT | 3.6M | 0.9999 | 0.0006 | 0.999–1.002 |
| BGS-BRIGHT | 7.9M | 1.0000 | 0.0007 | 0.998–1.002 |

The remaining scatter is the sub-pixel effect, so r_fib is reproduced to
≈ 0.001 mag.

**Clone photometry.** `clone_photometry.ClonePhotometry.move(galaxies, z_new)`
gives each clone's observed g, r, z and W1 by shifting the galaxy's own
dereddened magnitudes:

m_X(new) = m_X(old) + ΔDM + [K_X(z_new, c) − K_X(z_old, c)] − Q_X Δz

with the region's Loa K polynomials and Q_g, Q_r, Q_z, Q_W1 = 0.91, 0.78,
0.45, 0.70. This keeps each galaxy's own colours, including its scatter about
the K polynomials. It also gives:
- r_fib = r − 2.5 log₁₀ fraction, with SHAPE_R × D_A(z_old)/D_A(z_new), i.e.
  fixed physical size; colour gradients are ignored
- the fibre colour c = (z − W1) − 1.2(g − r) + 1.2, and the FAINT selection

Tests on 500k FAINT galaxies at their own redshift:
- magnitudes exact; r_fib within 0.0001 ± 0.001 mag
- c to float precision, with the fibre-limit branch identical to the
  catalogue for all galaxies
- 99.97% pass the FAINT selection; the rest lie within the table precision
  of a limit
- r agrees with the ABSMAG_RP1 route to 10⁻⁹ mag for any redshift shift

As an example, BRIGHT galaxies moved by Δz = +0.1 become 1.0 mag fainter in r
but 0.74 mag fainter in r_fib, as they shrink on the sky; 27% then pass the
FAINT selection.

The donor catalogue (`augment_bgs.py`) now carries FLUX_R and FIBERFLUX_R
(from the full catalogue) and SHAPE_E1, SHAPE_E2, SERSIC (from the shape VAC,
`config.VACSHAPE_FILE`), as the FAINT catalogue does.

## Status and next steps

- [x] FAINT selection verified; FAINT catalogue builder
- [x] zfmax for BRIGHT donors; volume-weighted donor comparison
- [x] Band-switch artefact identified; Loa model-only K-corrections; pipeline
      ported from the notebook into the repo, with regression tests
- [x] Analysis cosmology changed to Om0 = 0.315
- [x] Rechecked the colour evolution with switch-free colours: ≈ 0.03 red
      offset remains at z ≈ 0.4, also present in the FSF model colours
- [ ] Implement the FAINT slice algorithm (slices and donor shells as in the
      BRIGHT code). `MockCode.py` still reads K-corrections from `./data`
      (CWR), so it needs `set_kcorr_dir` before it is used with the Loa
      catalogues.
- [x] Fibre magnitudes from Tractor profiles: DR9-exact look-up table,
      clone photometry (`clone_photometry.py`), tested on BRIGHT and FAINT;
      shape columns added to the donor catalogue
- [ ] Apply the fibre cut to the clones in the slice algorithm
- [ ] Test: mock FAINT galaxies (with fibre cut) against BGS-FAINT
- [ ] Red-sequence colour vs z at fixed luminosity, smooth or with a kink near
      z ≈ 0.3, to decide whether donors need an evolution correction or a
      less redshift-dependent pseudo-colour. SEDs are assumed not to evolve,
      and mergers are ignored.

**Open items:**
- How the g, z and W1 K polynomials were generated originally (ask Sam Moore).
  The current Loa set fits them with the r-band method.
- At z < 0.05 the Loa colours of blue galaxies are much bluer (median −0.04 to
  −0.08) and M_r changes by −0.02 to −0.03. Is this from the look-up table or
  the SED fits?
- The model colours differ between N and S by about 0.02 for red galaxies at
  low z (the N/S photometric difference `remapfsf_rmags` was written for).
  Check before using fixed colour cuts.
