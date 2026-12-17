# Verified EFD topics, fields and indices

These were verified from live queries during 2025–2026 early-operations analyses. Every topic in the tables was re-checked to return data on 2026-11-10/11, except where noted.

To find a sensor's last sample: `SELECT last(<field>) FROM "efd"."autogen"."<topic>" WHERE salIndex = N`. Topic and field names change with ts_xml releases, so if something returns empty, probe a short window with `"*"` before concluding that there's no data.

## Weather and environment (ESS)

| What | Topic / field | Index | Notes |
|---|---|---|---|
| Outside wind (weather tower) | `lsst.sal.ESS.airFlow` `speed`, `direction` | 301 | Use a 1-min resample for spec/threshold work (ConsDB `wind_speed` goes stale at high wind) |
| Outside pressure | `lsst.sal.ESS.pressure` `pressureItem0` | 301 | **Pa** (~74 345 at altitude), ~0.3 Hz |
| Outside temperature / dew point / RH | `lsst.sal.ESS.temperature` `temperatureItem0`, `.dewPoint` `dewPointItem`, `.relativeHumidity` `relativeHumidityItem` | 301 | gust = `airFlow.maxSpeed` (checked 2026-12-12) |
| Precipitation | `lsst.sal.ESS.logevent_precipitation` | 301 | only ever reports `raining`, never `snowing` |
| Inside dew points | `lsst.sal.ESS.dewPoint` `dewPointItem` | 111 (Camera-ESS01, 'Camera inlet plane'), 112 (M2-ESS02, 'M2'), 113 (M1M3-ESS03, 'M1M3') | 111 is used by the Watcher Dynalene alarm; 113 by the glass rule in the weather constraints (names checked 2026-12-17). The values are in `dewPointItem`. In Flux (Chronograf) this topic has no tags: `salIndex`, `sensorName` and `location` are fields, so pivot first and then filter |
| Structure temperatures | `lsst.sal.ESS.temperature` `temperatureItem0..7` | 106 (M2 tangent links A1–A6 in items 1–6), 121 (camera hexapod struts 7–12, rotator motors 1–2), 122 (M2 hexapod struts 1–6, +X/+Y and −X/−Y truss) | the `location` field lists what each item is (checked 2026-12-17) |
| M1M3 glass thermocouples | `lsst.sal.ESS.temperature` `sensorName`, `temperatureItem0..15` | 114–117 (m1m3-ts-01..04) | `MTM1M3TS.glassTemperature` **does not exist**. Each scanner publishes **6 messages per ~32 s cycle** (`sensorName` 'm1m3-ts-0N k/6', 16/16/16/16/16/15 items = 95 channels); channel = (k−1)·16 + item. Always filter on `sensorName`: a bare `temperatureItemN` query interleaves 6 different channels. The thermocouple map is ts_xml `lsst.ts.xml.tables.m1m3.ThermocoupleTable` / `find_thermocouple(Scanner, channel)` (as ts_m1m3_utils `ThermocoupleCache`): 146 glass TCs, all on channels 1–45 (50 front 'F', 26 mid 'M', 70 back 'B'; channel 0 = cold junction; channels 46–95 unmapped, checked ts_xml 28.0.1, 2026-12-01). `location` only says 'M1M3'. ESS:115 chunk-1 item 10 = MTC009B, a back-surface TC. On 2026-11-29 the all-95-channel mean ran +0.10 °C and channels 48–95 +0.17 °C above the 146-TC mean. Best single stand-in for the 146-TC median (48 nights 2025-06..2026-11, 5-min means, checked 2026-12-01): **MTC010B** (ESS:115 'm1m3-ts-02 1/6' `temperatureItem15`), rms 0.075 °C, per-night bias std 0.07; front-surface option **MTC022F** (ESS:116 'm1m3-ts-03 1/6' `temperatureItem13`), 0.095. A typical TC is 0.16 °C off; array p90−p10 spread 0.31 °C (p95 0.84), so a single TC cannot stand in for the coldest glass. For a front-glass − dew-point margin, the min of 8 front TCs (2 per scanner) tracks the min of all 50 front TCs to p99 0.10 °C on low-margin (<6 °C) days: MTC038F (114 '2/6' item 12), MTCOW12F (114 '3/6' 13), MTCIW2F (115 '1/6' 6), MTCOW2F (115 '1/6' 9), MTCOW7F (116 '3/6' 6), MTC029F (116 '3/6' 10), MTC036F (117 '2/6' 2), MTC040F (117 '3/6' 7); the 4-subset MTC038F, MTCIW2F, MTCOW7F, MTC036F (one per scanner) reaches p99 0.27 °C, random subsets 0.4–0.5. The subset min can only read warm, so raise the alarm threshold by that p99. MTC038F (core F64, +X/+Y) is the coldest front TC in 64 % of low-margin bins and matches its neighbours (a real cold region, not an offset). The coldest of all 146 is a front TC only 41 % of the time (73 days 2025-06..2026-11, 5-min means, checked 2026-12-01). |
| Inside turbulence, TMA platform | `lsst.sal.ESS.airTurbulence` `speedMagnitude`, `sonicTemperatureStdDev` | 110 | **silent since 2026-07-20** (checked 2026-11-11). `location` = 'TMA (unknown location)' until 2026-02-24, 'TMA deployable platform' from 2026-02-25 (it is not on the top ring) |
| Inside turbulence, top ring | same | 123–126 | speed saturates at **8.6 m/s** (fill-value artefact, ~8.65); clip it. Publish from 2026-01-20, but all four sat at the fill value in late Jan 2026, and `location` read 'TEA (±X/±Y)' (sensorName TEA-3D-ANEM-0N) until 2026-02-24; 'TMA Top Ring (−X/−Y, +X/−Y, +X/+Y, −X/+Y)' = 123/124/125/126 from 2026-02-25/26 |
| Louver H1/H2 anemometers, temperatures | `airFlow` 441, 443; `temperature` 442 (items 0 = H1, 1 = H2) | 441–443 | publish from 2026-03-03. The 'previous' indices 118–120 read 'MTDome-ESS10/11/12' / 'RubinWiFiTest1–3' through 2026-03-02, so they are **not** usable as louver sensors |
| Dust | `lsst.sal.ESS.particleMeasurements` `numberConcentration0..4` | 127, 128, 129 | ~1 Hz |
| Glitches | | | Td > T (RH ≈ 95 %) samples occur; mask Td > T + 0.5 °C |
| Old `lsst.sal.Environment.*` (2019-12 → 2021-02) | | | wind has hours-long > 25 m/s values; unreliable |
| Cloud nowcast | `lsst.sal.WeatherForecast.hourlyTrend` (meteoblue) | | shortest-lead forecast as a nowcast; gap 2025-01-16 → 2025-04-16 |

## Dome (MTDome)

- `lsst.sal.MTDome.azimuth.positionActual`: dome azimuth (ConsDB has none).
- `lsst.sal.MTDome.apertureShutter.positionActual0/1` (%): dome open = `positionActual0 > 5`. Full-open → closed time was ~560 s until 2025-05-14, ~143 s until 2026-07-07, and ~80 s from 2026-07-08.
- `lsst.sal.MTDome.louvers`: see the observatory-systems skill for the louver index → drive map and which louvers report.
- `lsst.sal.MTDome.logevent_louversEnabled.faultCode`: x001 parallelism, x002 drives in fault, x003 local-box e-stop, x004 torque saturated.

## Mount (MTMount)

- `lsst.sal.MTMount.elevation` / `.azimuth` `actualPosition`: ~14 Hz.
- `lsst.sal.MTMount.logevent_warning` codes **714–717** = azimuth encoder heads 1–4 (`encoderHeadReadReferenceAZ0..3`; value 0 = lost). For any mount "impulse" or tracking jump, check these first.
- Elevation-error single-sample spikes of ~0.65″ can be a timestamp artefact: the demand time is offset by −50 ms and the torque doesn't respond.

## Mirrors and hexapods

- `lsst.sal.MTM1M3.imsData` (~50 Hz): xPosition … zRotation.
- `lsst.sal.MTM1M3.hardpointActuatorData` `measuredForce0..5` (~50 Hz).
- `lsst.sal.MTM1M3.appliedBalanceForces` `mx`, `my`. The force controller's mirror-moment fault band is ±11 000 N·m (ts_config_mttcs `MTM1M3/v1/_init.yaml`).
- `lsst.sal.MTM2.positionIMS` (~20 Hz).
- `lsst.sal.MTHexapod.application` `demand0..5`, `position0..5`: index 1 = camera hexapod, 2 = M2 hexapod. `demand ≈ position` with a nonzero demand ptp means the hexapod is being *commanded*.
- `lsst.sal.MTHexapod.logevent_inPosition`: **don't** use `ackcmd` COMPLETE (it arrives ~30 ms after the command and doesn't mean the move finished). `moveInSteps` splits large moves into ~1000 µm sub-steps and `inPosition` goes True briefly between them. The end of the move is the *last* True with no later False before the next `startIntegration`.
- `lsst.sal.MTHexapod.logevent_uncompensatedPosition` fires only on commanded moves. `logevent_compensationMode` holds the LUT compensation enabled flag.
- M2 hexapod strut speed was cut from 500 to 100 µm/s in late 2025, so M2 z moves run at ~75 µm/s effective (a 4 mm move takes ~50–70 s). The camera hexapod stays at 500.
- `lsst.sal.MTAOS.logevent_wavefrontError`: Zernikes per wavefront visit. It's sparse for some test blocks.

## Observatory state

- `lsst.sal.Scheduler.logevent_observatoryStatus`, salIndex 1, bitmask: DAYTIME=1, OPERATIONAL=2, FAULT=4, **WEATHER=8**, DOWNTIME=16, IDLE=32. It exists from **2026-02-25**. Observers set WEATHER by hand; FAULT is automatic. Some old `rubin_nights` builds lack `observatory_status.get_obs_status_messages`, so query the topic directly.
  - Naming the faulted CSC from `note` (checked 2026-11-17): only the "components **are** in <State.FAULT: 3> state: X" clause is current; the "**were** in" clause is sticky and repeats after recovery. The FAULT bit can also be set **by hand** with no clause at all ("Leaving observatory in fault state due to camera issues", 20261114), and a fault carried across twilight shows only "Nighttime started. … were in …". To find the onset, walk back through the unbroken run of FAULT-bit messages and take the *earliest* "are in" clause. Operator text can contradict the clause (20260707: "camera team works on recovery", clause MTMount).
- Watcher alarms: `lsst.sal.Watcher.logevent_alarm` (quote the `name` field). Thresholds recovered from the alarm text:
  - RH > 80 % (weather tower).
  - Dew-point depression < 2.0 °C "Close the dome" (2.5 serious, 3.0 check).
  - M1M3/M2/camera RH 70/80/90 %.
  - Wind is not a Watcher threshold. The operating wind and dew-point rules changed four times in 2026; the dated table is in the observatory-systems skill.
- Watcher `DewPointDepression.DynaleneNearElWrap` = `lsst.sal.MTCamera.utiltrunk_UT` `coolPipeSplyTemp` − ESS:111 dew point; warning 4.0, critical 3.5. (The EFD measurement is `utiltrunk_UT`; `tel_utiltrunk_UT` does not exist there, checked 2026-12-17.) Whether it's active depends on the deployed ts_config_ocs Watcher version: it was removed on 2026-07-20 and came back with a Watcher rollback on 2026-10-27.
- Watcher rules live in `lsst-ts/ts_watcher` and the summit configuration in `lsst-ts/ts_config_ocs` `Watcher/v6/_summit.yaml` (2026-12). Read that file to learn what an alarm computes and whether it is enabled; several rules that exist in ts_watcher (camera alerts, M1M3 glycol flow) are not enabled on the summit.
- A CSC going OFFLINE does not set the observatory FAULT bit automatically; a CSC entering `summaryState` FAULT (3) does. MTCamera went OFFLINE at night 17 times between 2026-06-29 and 2026-12-01, so fault accounting from the FAULT bit alone misses camera shutdowns.
- `lsst.sal.MTMount.logevent_safetyInterlocks` has ten bit-map fields (`causes`, `effects` and eight `subcauses*`) with no ts_xml enumeration (requested in SSW-3286). The bit tables are only in the TMA documentation (ts-tma.lsst.io).
- HVAC topic and field names changed with ts_xml 27 on 2026-04-22. A query for the current names returns nothing before that date.
- Dynalene coolant: HVAC `dynTMAsupTS01` (TMA supply) and the camera `coolPipeSplyTemp` read 1–2 °C warmer than the chiller setpoint. Use the measured value at the location you care about, not setpoint − offset.
