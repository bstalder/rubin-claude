---
name: butler-and-archives
description: Use when locating Rubin image/catalog data or raw archives at USDF — Butler repos (main, embargo, DP2 / dp2_prep), the Large File Annex (LFA) S3 bucket, the alert archive, the summit all-sky camera (allskycam) archive, DREAM cloud maps, rubin_sim / scheduler simulation databases, and external catalogs via NOIRLab Astro Data Lab — including the environment variables and credential setup each needs and their known traps.
---

# Butler repos and data archives at USDF

## Butler

- The repo index is `/sdf/group/rubin/shared/data-repos.yaml`. Aliases include `main`, `embargo`, `embargo_readonly`, `solarsystem`, `bts`, `tts` and others.
- On the RSP and in a set-up stack this is configured already. From a plain python, or when `Butler("main")` says "No repository index defined", set:

  ```bash
  export DAF_BUTLER_REPOSITORY_INDEX=/sdf/group/rubin/shared/data-repos.yaml
  export PGUSER=rubin
  export PGPASSFILE=~/.lsst/postgres-credentials.txt      # your pgpass file
  ```

  Symptoms when these are missing: `FATAL: no such user` (PGUSER defaulted to your login) or `fe_sendauth: no password supplied`.
- **Embargo repo:** also needs `AWS_SHARED_CREDENTIALS_FILE=~/.lsst/aws-credentials.ini` and `S3_ENDPOINT_URL=https://sdfembs3.sdf.slac.stanford.edu`. Use the alias `embargo`, not `embargo_readonly`, unless your pgpass has an entry for the read-only host. After April 2026 the embargo butler held only ISR runs under `LSSTCam/prompt/output-2026-04-08`.
- **DP2:**
  - Visit-level images (`preliminary_visit_image`) are in `/sdf/group/rubin/repo/dp2_prep`, collection `LSSTCam/runs/DRP/DP2`.
  - The production `/sdf/group/rubin/repo/dp2` is trimmed: coadds, catalogs and `visit_summary`, **no visit images**.
  - DP2 `deep_coadd` is on skymap `lsst_cells_v2` (197 105 patches, about 10× the Butler 20k default result limit). Constrain by tract or region, or you'll silently truncate.
- **Prompt Processing templates** are in the **embargo** repo, chain `Prompt/templates` = `LSSTCam/templates` (dataset type `template_coadd`) + `DECam/templates` (`template_coadd_decam`, added 2026-11-25), both on skymap `lsst_cells_v2`. Note the two dataset types, so a query for `template_coadd` alone misses the DECam half. `main` only has a TAGGED `LSSTCam/templates/DM-51716/SV_225`. Curated subsets of DP2 `template_coadd` (dp2_prep) are in the chain: DM-54432 wide (g r i z, May 2026) and DM-55063 SV fields (June). They carry the same inputs but **new dataset UUIDs**, so a UUID match against dp2_prep finds nothing. Compare `template_coadd.coaddInputs` visit sets instead. For area, union the **inner** patch polygons (`tractInfo[patch].getInnerSkyPolygon(tractInfo.getWcs())`); `patch.region` is the outer region and overlaps its neighbours. As of 2026-12-05, y had only 33.7 deg² (COSMOS + Rubin_SV_225_-40).
- **LSSTCam raw volume.** Raws are in `main`, run `LSSTCam/raw/all`, 197 compressed FITS per exposure (189 science + 8 wavefront; guiders are a separate `guider_raw` in `LSSTCam/raw/guider`, ~46 MB/exposure). Sizes are in registry postgres (`usdf-butler.slac.stanford.edu/lsstdb1`, schema `main_20210215`): join `dataset_tags_00000002` (dataset_type_id 2 = raw) to `file_datastore_records.file_size`. Old LSSTCam-bot paths have `file_size = -1`. A full sum over every exposure ran more than 18 min of random reads (2026-12-09), so sample ~60 exposures per img_type and period instead. As stored (2026-12-09): on-sky ≈ 3.5–3.8 GB per exposure, bias/dark ≈ 2.3 GB, flats ≈ 3.3–3.8 GB. Ingest into `main` lags a few nights.
- `butler.get("skyMap", …)` needs `lsst.skymap`. If you only need geometry, `butler.query_dimension_records("patch", …)` plus `rec.region.getCentroid()` needs only `lsst.sphgeom`.

## Large File Annex (LFA)

- The summit LFA bucket is `s3://rubinobs-lfa-cp/`, reachable from SDF via the endpoint `https://s3dfrgw.slac.stanford.edu/`. It needs a named profile (e.g. `lfa`) in your AWS credentials file. The `default` profile can't necessarily see this bucket, so check which profile your credentials grant.
- `rubin_nights.connections.usdf_lfa(uri)` converts an LFA URI recorded in the EFD into a USDF-accessible one. `get_clients()` also sets `S3_ENDPOINT_URL` and `LSST_DISABLE_BUCKET_VALIDATION=1` for USDF.
- Contents include `AllSkyCamera/YYYY/MM/DD/` (2024-02 →) and the DREAM cloud maps (NSIDE-32 HEALPix; `.gz` companions hold the same table as the FITS: `nobs, clouds, sigma, mask_visible, flags, *_cleaned`).

## Allskycam (summit all-sky camera)

- Call it **"allskycam"** in prose, labels and column names. Bare "camera" in a Rubin notebook reads as LSSTCam.
- Disk archive `/sdf/data/rubin/offline/allsky/storage/utYYMMDD/` covers 2021-07-10 → 2024-02-26; the LFA covers 2024-02 onward.
- Frames are 1 per minute; seq 0001 = 12:00 UTC of the day_obs; EXIF times are UTC.
- **Use the raw frames, not the JPEGs:** JPEG sky is quantized to ~5 DN, which is useless for photometry. Decode with `rawpy`.
- **Camera swaps 2026-12-12 and 2026-12-14 (both daytime):** on 12-12 the Canon EOS 5D Mark IV (`.cr2`, last frame seq 112) was replaced by an EOS R6 Mark III (`.cr3` from seq 115, body 165202001728, lens 7520000165 at 8 mm). On 12-14 the R6 was taken out again (last `.cr3` seq 6, 13:15 UTC; it could not be put to sleep in the daytime) and a 5D Mark IV went back in (`.cr2` from seq 7, body 087231009127, lens 7220000545; seq 7 and 8 have an unset EXIF clock, 2026-03-01). So `.cr3` frames exist only for 2026-12-12 seq 115 → 2026-12-14 seq 6, and the R6 may return; list both extensions. What follows describes the R6 frames. LibRaw 0.22.1 (rawpy 0.27) decodes the CR3, green plane `raw_image_visible[0::2, 1::2]` 2320 × 3479 (5D: 2251 × 3372), but its per-channel black level for this body is wrong; the optical-black margins read 2048. `exifread` cannot parse CR3: the EXIF is in the `CMT1`/`CMT2`/`CMT3` TIFF boxes in the first ~30 kB (`rubin_allskycam/allsky_raw.py` reads them). The R6 camera JPEG is 6960 × 4640, about 4.3 MB (5D: 4464 × 2976, about 1 MB).
- A reduction pipeline (astrometry, star-completeness cloud index, deep index) is maintained in the GitHub repo `bstalder/rubin_allskycam`. Use its products rather than re-reducing.
- **Frames with `geometry_ok = False` are the overcast frames**, not bad data: with no stars there is no astrometric solution. On 7,296 dark frames (2026-06-29 → 11-03) every one had `ext_deep` at its 3-mag cap and standard `cloud_idx` > 0.5 (median 1.0). Dropping them is safe for clear-time screens, but it biases any cloud fraction low and turns overcast hours into "no cloud data" (on 20261025, 366 of 532 frames).
- Deep index `ext_deep` (grey extinction, mag; thickness classes 0.2 / 0.5 / 1.0) saturates near 1.5–3 mag. On warm nights it has a **thermal-noise floor** of ≈ 0.05–0.2 mag on skies that LSSTCam zero points call photometric. The allskycam body temperature (EXIF MakerNote `CameraTemperature`) runs ≈ 12 °C above the ESS:301 air (r = 0.97). At 26–30 °C, dark current raises frame noise by ~7 % and the faintest Hipparcos stars drop out. The floor follows temperature, not time: it was first seen on the 2026-11-07 warm spell and falls back within a night as the body cools, so expect it on summer nights. Don't read `ext_deep` ≲ 0.25 mag as thin cloud on warm nights. The thick class (> 1 mag) and the standard `cloud_idx` are unaffected (checked 2026-11-17).
- **Deep index vs LSSTCam (2026-10-27 → 12-01, 9.7k visits, sharp-focus stint only).** The comparison is against exposure-time-normalised `zero_point_median` (see the consdb skill).
  - **Whole-sky `ext_deep`:** below 0.2 mag it carries no information. Above about 0.5 mag it tracks LSSTCam's extinction roughly 1:1 (0.5–0.8 → 0.52 mag, 0.8–1.2 → 1.03). The κ-best thresholds for LSSTCam > 0.3 mag are `ext_deep` > 0.3–0.4 or `frac_sky_cloudy_deep` > 0.1–0.2. The standard `cloud_idx` > 0.3 catches only 9 % of those visits.
  - **AOS limit:** the AOS fails (fewer than 4 corner sensors with Zernikes in `ccdvisit1_quicklook`, or `aos_fwhm` > 0.7″) on ≤ 8 % of r/i/z/y visits up to 2.5 mag of extinction, and on 84 % above 4 mag. For u/g the limit is about 1.5 mag. `aos_fwhm` is non-null in 99.9 % of visits, so a null value does not mark failure.
  - **Use the local deep index for the AOS limit.** At the limit the whole-sky metrics are saturated (frac ≈ 0.9). The deep index within 4° of the pointing has the breakpoints: ≤ 0.8 is fine, 0.8–0.9 is the limit (22 % of visits fail), > 0.9 is failing (43 %).
  - **Eye cue:** watch V 5.5–6.5 stars within 12° of the pointing. Mostly gone while V 4–5 stars are all present is the limit; once V 4–5 stars go missing too, the AOS is failing.
  - **Patchy cloud:** extinction can swing by 3 mag between consecutive visits inside one allskycam frame, and a cloud smaller than 5° can sit on the pointing unseen.
- **RubinTV all-sky stills** (`https://usdf-rsp.slac.stanford.edu/rubintv/event_image/summit-usdf/allsky/stills/allsky_stills_<dayObs YYYY-MM-DD>_<seq 6 digits>.jpg`). They are behind RSP auth; from SDF, `curl -H "Authorization: Bearer <RSP token>"` works. A still is **not** the camera JPEG: for 2026-12-02 it is a 2970×2970 square crop of the 4464×2976 camera JPEG (columns 748–3717, full height) with a linear ~11× stretch that saturates at camera DN ≈ 23. The camera's own JPEG is near-black (sky ≈ 2–3 DN). Describe sky conditions to operators from the stills, not from the camera JPEGs. Stills are not kept long: on 2026-12-09 the 11-30 stills returned 404, while 12-02 had worked on 12-03. For older nights, rebuild the look from the camera JPEG (crop columns 748–3717, multiply by 11, clip at 255). **That crop is hard-coded** in `lsst-so/rubintv_production` `python/lsst/rubintv/production/allSky.py` `_convertAndAnnotate` (`-crop 2970x2970+747+0`, plus N/E/S/W labels at fixed pixels) for the 5D JPEG. After the 2026-12-12 swap to the 6960 × 4640 R6 Mark III JPEG, the stills show only part of the disk, enlarged and off-centre, with misplaced compass labels, until it is changed. Use the camera JPEG directly for post-swap frames.
- DREAM `clouds` is extinction in **mag**: "cloudy" ≈ median extinction above 30° altitude > 0.5 mag. The 0.1 mag level is inside DREAM's zero-point floor. DREAM reads ~0.75× LSSTCam-measured extinction and saturates on broken cloud.

## Alert archive

- Path: `/sdf/group/rubin/shared/alert-archive/v2/alerts/<6-digit id prefix>/<diaSourceId>.avro.gz`. The format is Avro, Confluent wire format, with schemas in `v2/schemas/<id>.json`.
- Each prefix directory is about one night. v2 coverage is patchy: Feb 16 → Jul 13 2026, then Oct 29 2026 onward. The 5-digit prefix directories `17005` and `17006` duplicate the alerts in the 6-digit `17005x`/`17006x` directories (Feb 23–26 2026), so count **unique** diaSourceIds: 20.91 M files but 16.74 M unique alerts (2026-12-09).
- **v1** (`alert-archive/v1/alerts/<diaSourceId>.avro`, one flat directory of 6.13 M files; a scandir takes a few minutes) covers 2025-09-05 → 2026-02-23. It overlaps v2 by 5.11 M alerts (Feb 16–23), and 843 ids decode to a nonsense date. The v1 ∪ v2 union is 17.76 M alerts (2026-12-09). The April–July 2025 Prompt Processing runs (51 M DIA sources, median ~22k per visit) have no archived alerts.
- Only ~12 % of LSST science visits are prompt-processed (template coverage): 2,172 of 18,569 from 2026-06-29 to 12-08.
- `diaSourceId` bit layout: `detector = (id >> 19) & 0xFF`; `id >> 27 = 1267236864 + 32768 × (days since 2026-03-03) + seq_num`.
- Listing every directory takes ~10 min, so cache the listing.

## Simulations and site models

- `rubin_sim` data: `/sdf/data/rubin/shared/rubin_sim_data` (`RUBIN_SIM_DATA_DIR`).
- Scheduler sims: `/sdf/data/rubin/shared/fbs_sims/sims_featureScheduler_runs*/`. **Baseline databases can be regenerated in place under the same file name** (this happened to `baseline_v5.3.7_10yrs.db` on 2026-10-31). Record a SHA-256 of any sim db your results depend on, or copy it to a frozen location.
- `rubin_sim.data.get_baseline()` (rubin_sim 2.6.2) returns `rubin_sim_data/sim_baseline/baseline_v5.0.0_10yrs.db`. That sim starts 2025-11-01 and is **not a good stand-in for the deployed survey's DDF schedule.** On the 34 LSSTCam science nights from 2026-06-29 to 12-07, it schedules 25 % DDF visits, with EDFS_a/b sequences of about 300 visits a night. The observed share was 6.4 %. `baseline_v5.3.7` (starts 2026-06-17) gives 3.5 %, and `baseline_v5.4.0b` (`runs5.4/baseline/`, starts 2026-10-17) gives 6.5 % on the nights it covers. Both are COSMOS-led in early December, as observed. Match baseline comparisons on calendar dates, not on "first N nights of the sim". The sims start on different dates, so their first nights see a different part of the sky. DDF visits are `science_program == 'DD'` (`scheduler_note` `DD:<field>`) in the sims and `observation_reason` `ddf_<field>` in ConsDB (checked 2026-12-08).

## External catalogs: NOIRLab Astro Data Lab (from USDF)

- TAP sync `https://datalab.noirlab.edu/tap/sync` and SIA `https://datalab.noirlab.edu/sia/<collection>` work without a token. The `dl` client isn't installed; use `requests`/`pyvo`.
- **Request `FORMAT=csv`, not VOTable.** pyvo's VOTable path silently truncated computed float columns to integers (an `AVG()` came back as `2`).
- `ls_dr10.bricks_s.psfdepth_*` sentinels differ by band: 0.0 in g/r/z but **+inf in i**. Test finite AND sane range AND `nexp_<band> > 0`.
- DELVE DR2 serves no images (catalog only). `ivoa_des_dr2.siav1` `fwhm`/`seeing` columns are all zeros. SIA band column is `obs_bandpass`. DES tile corners can wrap RA = 0.
- **DELVE DR3 image coadds don't say which exposures went in** (checked 2026-12-03). There's no input table, and the coadd headers carry no input list. `ivoa_delve_dr3.exposure` is a table of tile *products* (`proctype='Stack'`, `expnum` 0), despite its name. `delve_dr3.coadd_objects.nepochs_*` counts single-epoch *detections*, not image-coadd inputs. Each tile/band coadd's `exptime` (header `EXPTIME`, "Maximum equivalent exposure time") is SWarp's sum of input exposure times over the maximal clique of mutually overlapping inputs, i.e. the exposure-time sum at the tile's deepest point. 591 tiles exist twice (requests `r4907` and `r6435`) with different values.
- Mind the ~500 requests / 15 min API cap: batch server-side with `GROUP BY` HEALPix pixel.
