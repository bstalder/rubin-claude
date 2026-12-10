---
name: consdb
description: Use when querying the Rubin Consolidated Database (ConsDB) — per-exposure/visit metadata for LSSTCam, LSSTComCam, LATISS (cdb_lsstcam.exposure, visit1, visit1_quicklook, ccdvisit1_quicklook, exposure_quicklook) — from SDF or the RSP, or when a ConsDB column looks wrong (nulls, NaN-as-value, stale wind, TAI times, Zernikes, DIMM seeing, aos_fwhm). Includes access methods, schema traps and a portable query script.
---

# ConsDB (Consolidated Database)

## Access: pick by environment

| Method | Works on | How |
|---|---|---|
| `rubin_nights` FastAPI | RSP **and** SDF (needs an RSP token) | `from rubin_nights.connections import get_clients; c = get_clients(); df = c["consdb"].query(sql)` |
| `rubin_nights` TAP | RSP and SDF | `c["consdb_tap"].query(sql)` (ADQL subset; same tables) |
| `lsst.summit.utils.ConsDbClient` | in-cluster (RSP) | `ConsDbClient("http://consdb-pq.consdb:8080/consdb")` |
| Direct Postgres | SDF only | host `usdf-summitdb-logical-replica-svc.sdf.slac.stanford.edu`, db `exposurelog`, user `usdf`, password via `PGPASSFILE` |

- `ConsDbClient` on the in-cluster URL fails from SDF with `NameResolutionError ... Failed to resolve 'consdb-pq.consdb'`. Code that must run both on Times Square and on SDF can check `socket.getaddrinfo(host, None)` and fall back to `get_clients()["consdb"]` (done in sp_notebooks ROSP-8, 2026-11-16).
- **Default to `get_clients()`** for code others will run: it works in both places. On 2026-11-11 the FastAPI, TAP, narrative-log, night-report and EFD clients all worked from an SDF node with a token in `~/.lsst/usdf_rsp`. Older notes claiming "the REST API gives 401 from SSH" were missing a token.
- Use direct Postgres on SDF for big pulls (no HTTP row limits, faster). Other hostnames (`usdf-summitdb.slac.stanford.edu`, `usdf-summitdb-replica*`) time out or don't resolve.
- The same replica also serves the `narrativelog` and `nightreport` databases with the **same `usdf` password**. A pgpass line is matched on the database name, so either use `*` in the database field (`host:5432:*:usdf:<pw>`) or add one line per database.
- Don't make code depend on a `CONSDB_HOST` environment variable without a default: nothing sets it, so you get a `KeyError`. Use `os.environ.get("CONSDB_HOST", "<replica host>")`.
- Legacy LATISS-only database (2023-11 to 2024-06): host `usdf-butler.slac.stanford.edu`, db `lsstdb1`, user `rubin`.
- Script: [`scripts/consdb_query.py`](scripts/consdb_query.py) `"SELECT ..." [-o out.parquet] [--pg]`.

## Schemas and tables

Schemas: `cdb_lsstcam`, `cdb_lsstcomcam`, `cdb_latiss`, `cdb_lsstcomcamsim`, `cdb_startrackerfast|narrow|wide`.

`cdb_lsstcam` tables:
- `exposure`: one row per exposure (`exposure_id`, `day_obs`, `seq_num`, `img_type`, `science_program`, `observation_reason`, `band`, `obs_start`/`obs_end`, `obs_start_mjd`, `exp_time`, `exp_midpt`, `s_ra`, `s_dec`, `altitude`, `azimuth`, `airmass`, `sky_rotation`, `zenith_distance_start/end`, `air_temp`, `pressure`, `humidity`, `wind_speed`, `wind_dir`, `dimm_seeing`, `focus_z`, `vignette`, `can_see_sky`, `scheduler_note`).
- `visit1`: one row per visit.
- `visit1_quicklook` (join `visit_id = exposure_id`): `psf_sigma_median`, `zero_point_median`, `eff_time`, `seeing_zenith_500nm_median`, Zernikes `z4`–`z28`, guider metrics, `aos_fwhm`, `donut_blur_fwhm`.
- `exposure_quicklook`: `mount_jitter_rms`, `mount_motion_image_degradation`.
- `ccdexposure`, `ccdexposure_camera`, `ccdexposure_quicklook`, `ccdvisit1` and `ccdvisit1_quicklook` (join `USING (ccdvisit_id)`): per-detector rows.
- `exposure_flexdata`, `ccdexposure_flexdata`: flexible key/value metadata.

**Column definitions** (units, time scales, descriptions) are in `sdm_schemas`: `python/lsst/sdm/schemas/cdb_lsstcam.yaml` in the stack (`$SDM_SCHEMAS_DIR` after `setup lsst_distrib`), or at https://sdm-schemas.lsst.io. Check there before guessing what a column means.

Column-name traps: in `cdb_lsstcam` it's `img_type = 'science'` (LATISS/old docs use `imgtype='OBJECT'`). Open-loop/wavefront blocks use `img_type = 'cwfs'`, so a `'science'` filter silently drops them. There is **no dome azimuth** column; get it from EFD `lsst.sal.MTDome.azimuth.positionActual`.

## Value traps (each one has produced a wrong result)

1. **`obs_start`/`obs_end` (and `*_mjd`) are TAI**, not UTC (sdm_schemas: "TAI, accurate to 10ms"). TAI − UTC = 37 s. Convert before joining to EFD (UTC) or quoting times. When someone gives "exposure started at hh:mm:ss" from ConsDB, assume TAI.
2. **Never trust a remembered data window.** Run `SELECT max(day_obs) FROM cdb_lsstcam.exposure WHERE img_type='science'` (or `visit1`). One stale note about "a survey pause" silently cut an analysis to 62 % of the available nights.
3. **`dimm_seeing` missing values are stored as `NaN`, not `NULL`**, so `count(dimm_seeing)` lies. Filter with `dimm_seeing <> 'NaN'::float8` and clip to (0.2, 3.0)″: raw values up to 40″ occur. Also check the DIMM is publishing at all: it published nothing from 2026-07-14 until dayObs 20261127, when it resumed (EFD `lsst.sal.DIMM.logevent_dimmMeasurement`, about 400–500 per night; checked 2026-12-01). The ConsDB `dimm_seeing` column was not re-checked after the restart.
4. **`wind_speed` is a per-exposure summary that goes stale/held at high wind.** On 2026-05-26 it repeated one value (105 distinct values in 828 exposures) and reached 20.6 m/s, while a fresh 1-min EFD `ESS.airFlow` resample gave 18.9 m/s. The two agree overall (r ≈ 0.98) but diverge exactly in the tail that decides threshold or spec claims, so use the EFD for those.
5. **Zernikes `z4`–`z11` in `visit1_quicklook` were 100 % null for 2026-01-07 → 2026-07-01**, stored as the *string* `"None"` (dtype object). After `pd.to_numeric(errors="coerce")`, a pandas `.sum(axis=1)` over all-NaN rows returns **0.0**, which looks like real zero amplitude. Use `.sum(axis=1, min_count=1)` and gate on `.notna().sum()`.
6. `seeing_zenith_500nm_median` was 100 % null through 2026. `ccdvisit1_quicklook.pixel_scale` was NULL for every row in Nov 2026, so use the nominal 0.2″/pix.
7. **`aos_fwhm`** is the estimated *optical-system* contribution to FWHM from the measured Zernikes (z4–z28), in arcsec. It's model-derived and hasn't been validated in the FWHM domain. **`donut_blur_fwhm`** is the *atmospheric* term from donut forward modelling, **not** optics: rubintv_production `aosRecipes.computeAosResidualFwhm` writes the Danish estimator's `zernikes.meta['estimatorInfo']['fwhm']` (NaN for TIE), with no airmass/wavelength normalisation, so it is in the frame of the visit. In practice it carries every non-optical term (atmosphere, dome seeing, jitter); SPIE 2026 §5 uses it as 'IQdb'. The reference IQ decomposition is in `rubin_nights.rubin_scheduler_addons`: `idiq = sqrt(aos_fwhm² + 0.207²)` (camera term 0.207″), `atm = sqrt(fwhm_geom² − idiq²)`, wavelength ^0.2, airmass ^0.6.
8. The program label doesn't tell you what the hardware did. Some `BLOCK-T698/T703` AOS blocks actively dither hexapod focus by tens to hundreds of µm and others freeze M2. Check `lsst.sal.MTHexapod.application` demand ptp for the specific block before treating it as a passive stare.
9. **The LSST officially started on dayObs 20260629 at seq 45** (Scheduler resumed 22:48 UTC; first survey image per the night report). 2026-10-27 is only the restart after the storm/downtime, not the survey start. FBS survey visits carry `science_program = 'BLOCK-407'`, `img_type = 'science'` (BLOCK-407 was also used for pre-LSST FBS from 2025-10-24, so the label alone doesn't mark the LSST). `observation_reason` separates `pairs_*`/`singles_*`/`triplet_*` (WFD-like) from `ddf_*` and `twilight_near_sun`. Do not tag DDFs by "ddf" in `target_name`. That field lists every footprint label a pointing overlaps (e.g. `lowdust, ddf_xmm_lss` on a `pairs_gr_33.0` visit), so it also catches main-survey visits on DDF fields: 688 vs 635 real DDF visits for 2026-06-29..11-19 (checked 2026-11-20).
   Non-survey blocks seen at night in 2026 H2: `BLOCK-T539` `acq` `infocus_initial_alignment` runs at the start of most nights (median 0.36 h after −12°), `BLOCK-T698` `science` `fbs_driven_aos_stability_test`, `T720`/`T746`/`T668` AOS tests; night-time flats/biases/darks come from `BLOCK-T563`, `T339*`, `T523*`, `T556*`, `T763`–`T766`.
   **DDF sequences are rotationally dithered within a night** (checked 2026-11-19, 2025-06..2026-11-14). Since Nov 2025 (BLOCK-407/417/419/421), each successive same-band DDF visit steps `sky_rotation` by exactly −3.0° (`physical_rotator_angle` by ≈3° − Δq), and every filter change re-draws a random angle (median |Δ| 28°). That matches `CameraSmallRotPerObservationListDetailer(per_visit_rot=3)`, not the per-night `CameraRotDetailer` of the rubin_scheduler example config. 2025 BLOCK-365 used 0° (Jul), 1° (Aug) and 2° (Sep). Exceptions with no rotation: the 2×15 s snaps on 20261029 and the Jan 2026 `ddf_*_filter_change_close_loop` visits. The gap from shutter close to the next shutter open is 8.3 s median for 30 s visits (start-to-start 39 s), 9.4 s for 38 s u (48 s), 3.3–3.6 s when nothing moves, and ~136 s across a filter change.
10. Parsing times from the FastAPI: `pd.to_datetime(..., format="ISO8601")`. Without it, the inferred format misses values whose fractional seconds are zero and `errors="coerce"` turns them into NaT silently (17 of 14,172 visits).
11. **PSF moments.** `visit1_quicklook.psf_ixx/ixy/iyy_median` are medians over detectors of `ccdvisit1_quicklook.psf_ixx/...`: the PSF model's `computeShape` at each detector centre, in pixel², in the detector pixel frame. That frame is the same as the focal-plane frame for all 189 science CCDs (not the wavefront/guider sensors). |e| from the median moments is the visit-*coherent* ellipticity. It came out ~15 % below the median per-detector |e| (400 visits, 2026 H2) and 0.042 vs 0.078 for near-zenith r/i visits at 0.69″ seeing. `psf_ellipticity_median/_05/_95` are null in every row (211,367 rows, checked 2026-11-17). Join per-detector values via `ccdvisit1.ccdvisit_id` → `visit_id`, `detector`.
12. `visit1_quicklook.physical_rotator_angle` is **RotTelPos**. It equals q − `sky_rotation` − 90° (q = parallactic angle): median offset +0.16°, 93 % within 1° (verified 2026-11-17). The schema only says "Physical rotator angle in degrees".
13. **Guider tomographic seeing reads above the delivered PSF.** `guider_total_seeing` = √(`guider_ground_layer_seeing`² + `guider_mid_layer_seeing`² + `guider_free_seeing`²) exactly, because the producer splits the total with weights that sum to 1, and `free` is the high layer. Over 2026-06-29..07-13 (6,917 science visits) the total had a median of 1.26″, against a delivered FWHM of 0.99″ and `guider_psf_fwhm` of 0.995″, and exceeded the FWHM in 81 % of visits. Mid + high alone exceeded it in 75 %. Values reach 4.5″ while the FWHM stays ~1″. Don't subtract it as atmosphere without validating it first. `guider_l0` is null (the module default of L0 = 25 m applies).
14. `efd_lsstcam.visit1_efd.mt_ringss_fwhm_scintillation`: the last positive value is 20260614; it is null from July on (checked 2026-11-17). `exposure_quicklook.ra_package_versions` is null in every row (no science exposure has it since 2026-01).
15. **`visit1_quicklook.zero_point_median` scales with exposure time.** It is the zero point for the counts in the whole exposure, not per second: in the 2026-10-27..11-14 survey data, 15 s vs 30 s visits differ by +0.73 mag (g), +0.76 (i) and +0.83 (z), against 2.5 log₁₀2 = 0.75. Survey visits mix 15/30/38 s (u is 38 s, some r is 38 s), so normalize with `zp − 2.5·log10(exp_time)` before comparing visits or nights, then correct for airmass. With that, the clear-visit scatter is 0.02 mag in i, 0.05 in r and 0.10 in g. Skipping it turned a photometric night into "0.2 mag extinction" (2026-11-17).
16. **`cdb_lsstcam.exposure` can lag the camera by a night or more.** On 2026-12-01 at 15:20 UTC, the 20261130 night had 2 rows in ConsDB (afternoon darks, last `obs_start` 21:42), while the EFD showed 775 `MC_O_20261130_*` readouts. A partly ingested night looks like a night with nothing observed: a time ledger charged it all to idle. Before trusting the last night or two, compare the count per `day_obs` with `lsst.sal.MTCamera.logevent_endReadout` (`imageName` prefix `MC_O_<dayObs>`) over the same dayObs window. The counts matched exactly for complete nights (671 and 1,493 on 20261128/29).

## LSSTCam timeline (dated facts; re-check with a query)

- First photon: dayObs 20250415 (night report). ConsDB LSSTCam science starts 2025-04-15.
- Official LSST start: dayObs 20260629, seq 45, 22:48 UTC (night report 20260629).
- On-sky science ran through day_obs 2026-07-13 (2026-07-14 is calibrations only).
- The July 2026 storm and the scheduled downtime left no LSSTCam visits 2026-07-14 → 2026-10-26. Science resumed 2026-10-27.
