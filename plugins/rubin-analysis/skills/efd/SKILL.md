---
name: efd
description: Use when pulling Rubin Engineering and Facility Database (EFD / Sasquatch InfluxDB) telemetry or events — lsst.sal.* topics for ESS weather/dew point/turbulence, MTDome, MTMount, MTM1M3, MTM2, MTHexapod, Scheduler observatoryStatus, Watcher alarms — from SDF or the RSP. Covers the two clients, chunking for high-rate topics and InfluxDB bucket limits, InfluxQL quirks, time scales, and a catalog of verified topic/field/index names.
---

# EFD (Engineering and Facility Database)

## Clients

Both work on the RSP and on SDF.

```python
# 1. lsst_efd_client (async). Inside Jupyter use `await`; in scripts use asyncio.run().
from lsst_efd_client import EfdClient
client = EfdClient("usdf_efd")                    # db_name="lsst.obsenv" etc. for other DBs
df = await client.select_time_series("lsst.sal.ESS.airFlow", ["speed", "direction"],
                                     t_start, t_end, index=301)   # astropy Time
df = await client.influxql_query('SELECT ... FROM "efd"."autogen"."lsst.sal.X" WHERE ...')

# 2. rubin_nights (sync, token-based, same object get_clients() returns)
from rubin_nights.connections import get_clients
efd = get_clients()["efd"]
df = efd.select_time_series("lsst.sal.ESS.airFlow", ["speed"], t_start, t_end, index=301)
df = efd.query("SELECT mean(speed) FROM ... GROUP BY time(1m)")
```

- `index=` is the SAL index (`salIndex`). Many topics are multi-instance (ESS sensors, MTHexapod 1 = camera / 2 = M2, Scheduler 1 = Simonyi).
- **Results are UTC** (tz-aware index). ConsDB `obs_start` is **TAI** (+37 s). Convert before joining.
- **`get_schema()` fails from SDF** (`Cannot connect to host sasquatch-schema-registry.sasquatch:8081`). To discover fields, use `get_fields(topic)` or run `select_time_series(topic, "*", …)` on a 5-minute window.
- The rubin_nights client can log "EFD service not available from USDF" and fall back to an empty client. If that happens, use `EfdClient("usdf_efd")` directly.
- The reverse also happens. On 2026-11-19 `EfdClient("usdf_efd")` failed every query with `InfluxDBError: authorization failed`, because the segwarides-served credentials were rejected. The token-based `rubin_nights.connections.get_clients()["efd"]` (`~/.lsst/usdf_rsp`) still worked. It is synchronous: use `select_time_series(...)` and `query(influxql)`, with no `await`.
- The reverse also happens: on 2026-11-17 `EfdClient("usdf_efd")` returned `InfluxDBError('authorization failed')` from SDF, while the token-based `rubin_nights` EFD client worked. Code that must run on SDF should try both.
- On 2026-11-20 (rubin_nights 0.18.2, SDF), only `get_clients()["efd"]` worked, with `creds_from == "repertoire"`. The `obsenv` (`usdf_obsenv`), `pp` (`usdf_prompt`) and `too` (`summit_scimma`) clients have no repertoire path. They use segwarides credentials and fail with `KeyError: 'name'` from `get_topics()`, which is a 401 underneath. The EFD client can read `lsst.prompt` on the usdf server with a database-qualified `FROM` (see the next bullet). `SHOW DATABASES` also lists `lsst.obsenv` there, but reading it the same way is untested. `EfdClient` failed at both `usdf_efd` and `usdfdev_efd`, for both `efd` and `lsst.prompt`. Check `client.creds_from` first when an influx query comes back empty.
- **Databases on the usdf server** (`SHOW DATABASES` with the repertoire `usdf_efd` credentials, 2026-11-20). All have `autogen` retention of infinite length. Repertoire publishes only `efd` and `lsst.square.metrics` (`usdfprod_metrics`, which has its own user), so none of the eight below has a repertoire entry. Read them with a qualified `FROM "<db>".."<measurement>"`.
  - `lsst.prompt` (37 measurements): Prompt Processing per-detector metrics. `lsst.prompt.prod.*` holds production runs: numDiaSources(Good/All/High/Low/NanReliability), numDipoles, numSsObjects, diffimMetadataMetric, initialPviSummaryMetrics, prepButlerTimeMetric, associationMetadata/TimingMetrics (`alert_timing_since_shutter_close`), and templateMetadataMetric. Bare `lsst.prompt.*` holds the same set from non-prod runs, plus `example.*` test rows.
  - `lsst.obsenv` (8): summit observing-environment package versions. `lsst.obsenv.summary` covers 2024-11 to now (summit_utils, ts_* configs, standardscripts, ...). `lsst.obsenv.action` logs who changed which branch. The rest are telegraf internals.
  - `lsst.MTCamera` (118), `lsst.ATCamera` (35), `lsst.CCCamera` (31): CCS camera trending (chiller, vacuum/cryo, DAQ monitors, shutter, ...). These are not in the SAL EFD.
  - `lsst.cp` (16): calibration-products per-amp metrics (bias/dark mean, noise, read noise, CR noise).
  - `lsst.verify` (62): `lsst.verify.ap.*` AP pipeline verification metrics (timing, memory, association, fakes).
  - `lsst.dm` (179): analysis_tools / pipeline metrics (timing, astrometry/photometry repeatability, `lsst.dm.test.*`).
- **Fixed in rubin_nights ≥ 0.19 (PR #35 merged 2026-11-21, #36 2026-12-03; v0.19.1).** `get_clients()` now builds every influx client from the `<site>_efd` repertoire credentials with its own `db_name`. It adds `endpoints["prompt"]` (`"pp"` is kept as a legacy alias). Checked from SDF on 2026-12-08 with the git-main code on `PYTHONPATH`: `creds_from == "repertoire @ usdf"`. `pipelines_metrics.diasource_visit_summaries(t0, t1, influx_client=endpoints["prompt"])` returned 220,968 detector rows for 2026-06-29 → 12-07 in 2 s, with no chunking needed. That is 2,155 visits and 5.10 M good DIA sources. The alert archive matches **`numAllDiaSources`**, not `numGoodDiaSources`: every DIA source becomes an alert. Per visit, the archive equals `numAllDiaSources` exactly for 69 % of visits and to within a few alerts for the rest (2026-02 → 12, rechecked 2026-12-09). "Good" (analysis_tools `NumGoodDiaSourcesMetrics`: no known bad/quality flag set) is 98.4–98.8 % of all. Keep the latest row per (visit, detector): there are re-runs (3,681 duplicate rows through 2026-12-09), and the topic also carries LATISS rows. Pass the client explicitly: the helper's default `InfluxQueryClient("usdf-dev", …)` has no token and raises in ≥ 0.19. The helper does not filter `run` to `LSSTCam/` and does not drop re-runs. Neither occurred in that season, but check before summing a different window. The bullets below describe 0.18.2, which is still what `pip --user` gives on SDF unless upgraded; there `["pp"]` still gets a 401.
- **rubin_nights code that hits the broken segwarides path (≤ 0.18.2):** `get_clients()["obsenv"]`, `["pp"]` and `["too"]`; `pipelines_metrics.diasource_visit_summaries()` (defaults to `InfluxQueryClient("usdf-dev", db_name="lsst.prompt")`); and `scriptqueue.get_consolidated_messages` / `get_scheduler_configs`, which take the obsenv client. The usdf-dev and summit servers were not checked, because the prod token is rejected there.
- **The prompt-processing metrics DB (`lsst.prompt`, e.g. `lsst.prompt.prod.numDiaSourcesGood` / `numSsObjects`) IS readable from SDF through the token-based EFD client, if the FROM clause names the database** (checked 2026-11-20, rubin_nights 0.18.2). Use `get_clients()["efd"].query('SELECT "visit","detector","numGoodDiaSources","numAllDiaSources","run" FROM "lsst.prompt".."lsst.prompt.prod.numDiaSourcesGood" WHERE time > ... AND time < ...')`. The usdf InfluxDB Enterprise server holds `efd`, `lsst.prompt`, `lsst.dm`, `lsst.obsenv`, `lsst.cp`, `lsst.verify` and the camera DBs (`SHOW DATABASES`). Three things fail:
  - `get_clients()["pp"]` and `InfluxQueryClient("usdf"|"usdf-dev", db_name="lsst.prompt")`: repertoire has no `usdf_prompt` entry, so they fall back to the segwarides credentials. Those are rejected, even for `efd`. The 401 shows up as `KeyError: 'name'` from `get_topics()`.
  - `EfdClient(..., db_name="lsst.prompt")`: same segwarides credentials, so `authorization failed`.
  - Setting `efd.db_name = "lsst.prompt"` and calling `select_time_series`: in 0.18.2 `get_topics()` is `@functools.cache`d, and `get_clients()` already called it for `efd`, so the topic check sees the stale efd list. The server does honour `db`: `SHOW MEASUREMENTS` with `db=lsst.prompt` lists the 37 prompt topics, and unqualified SELECTs work.
  - rubin_nights PR #35 (Lynne Jones, SP-3257, open 2026-11-20) drops segwarides. It points every client at the `<site>_efd` repertoire credentials with its own `db_name`, which should fix `pp` and `obsenv`. It also moves `too` to `lsst.scimma` at usdf, but that database is not on the usdf server (`SHOW DATABASES`).

  Per visit, `numAllDiaSources` equals the alert-archive count (1113: 59,725; 1114: 138,867), so the archive was complete for those nights. Only about 10 % of science visits get prompt-processed (46 + 61 visits on those nights).

## Volume and chunking

- **High-rate topics:** daily-chunk them and cache to parquet. `MTM1M3.imsData` and `MTM1M3.hardpointActuatorData` are ~50 Hz; two weeks is ~50–60 M rows per topic.
- **Wide topics:** `MTM1M3TS.thermalData` has 96 columns at ~2 Hz and hits transfer limits over multi-week windows. Chunk by day and concatenate.
- **InfluxDB max-select-buckets is 20 000.** `GROUP BY time(1m)` over more than ~14 days fails, so chunk 10 days. For 1-s aggregates, chunk 3 h.
- **Long multi-day fetches:** in a notebook they time out or hang the kernel. Use a standalone script with `asyncio.run()` that writes parquet, then load the parquet in the notebook.
- **Parquet:** `df.to_parquet` throws `ArrowNotImplementedError` on interval/categorical columns (e.g. `pd.cut` output). Stringify them first.

## InfluxQL traps

- A field called `name` (Watcher alarms) collides with the keyword. Quote and alias it: `SELECT "name" AS alarm_name …`. Unquoted it returns the measurement name or gives a 400. `select_time_series` with `"name"` in the field list errors with "found NAME".
- **Time literals need seconds.** `time > '2026-12-12T00:00:00Z'` works; `'2026-12-12T00:00'` and `'2026-12-12T00:00Z'` silently return an empty frame (no error) through `rubin_nights` `efd.query` (verified 2026-12-12). Check for an empty result before concatenating.
- Regex filters match substrings: an alarm regex `ess` also matches "Pr**ess**ure". Anchor it.
- **EFD state gaps:** don't carry the last state forward across long gaps. For example, `Scheduler.logevent_observatoryStatus` has a 67.6-day gap 2026-07-20 → 2026-09-25. Treat gaps longer than about a day as *uncovered*.
- Intervals reconstructed from open/close events (e.g. a dome-open helper) can leave a NaN close time that runs to the end of the range and wrongly marks whole nights as open. For dome-open state, use the continuous `MTDome.apertureShutter.positionActual0 > 5 %`.

## Which configuration a CSC actually loaded

- `lsst.sal.<CSC>.logevent_configurationApplied.version` is `git describe --all --long --always --dirty` of the pod's own config checkout (e.g. `/home/saluser/ts_config_ocs`). `heads/tickets/X-0-g<sha>` means local branch `tickets/X` at `<sha>`. `-dirty` means files were edited in place. `logevent_configurationsAvailable` is re-published every few seconds while the CSC is in STANDBY, so a branch switch shows up there before the next `start`.
- **Cycling a CSC (standby → start) re-reads the files but never fetches, pulls or changes branch.** Someone with access to the pod has to check out the branch. A pod restart falls back to the config tag baked into the image (EAS on 2026-12-01: `tags/v0.30.6-alpha.1`). `command_start/standby.private_identity` shows who cycled it, but no EFD topic records git operations inside a pod.
- `lsst.obsenv.action` / `summary` only cover the Nublado/ScriptQueue observing environment, not CSC pods.

## Topic catalog

See [references/topics.md](references/topics.md) for verified topic, field and index names: weather tower, dew point, glass thermocouples, turbulence, dust, dome, mount encoder heads, M1M3, M2, hexapods, AOS, Scheduler state bits and Watcher thresholds. Data sources often stop publishing, so check the last sample before you rely on one: the DIMM stopped on 2026-07-14 10:46 UTC and has published only on dayObs 20261127–1204, 1206 and 1216 since (checked 2026-12-17; the observatory-systems skill says why), and RINGSS stopped on 2026-06-15 (still silent on 20261130).
