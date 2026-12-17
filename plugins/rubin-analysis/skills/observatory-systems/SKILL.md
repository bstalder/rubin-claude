---
name: observatory-systems
description: Use when interpreting Rubin summit hardware behaviour in telemetry or logs — MTDome louvers (motorized vs pneumatic, index/drive mapping, which report state), aperture shutter and LWS, TMA azimuth encoder heads, M2/camera hexapod motion and slips, AOS calibration blocks that dither focus, Dynalene coolant and dew-point limits, the dated dome open/close weather rules, glycol chillers and camera cooling, the DIMM, summit change control, and the 2025–2026 operations timeline (storm, road closures, downtime, data gaps). Dated facts — re-verify the ones that drift.
---

# Observatory systems: facts that change how you read the data

Every item carries the date it was established. Hardware configuration changes, so re-check anything that matters to a conclusion with a quick query.

## MTDome louvers (LLBV), aperture shutter, LWS

- **Two kinds of louver.**
  - *Motorized (drive) louvers:* B1, E1, E2, H1, H2, M1 report in `lsst.sal.MTDome.louvers` (array indices 2, 11, 12, 20, 21, 29).
  - *Pneumatic louvers* (operated manually; state **not in the EFD**: their array slots read 0, so a 0 does *not* mean closed or broken). Availability epochs (B. Stalder, 2026-12-01): **E6a** 2025-11-27 → 2026-04-28 electromechanical only; **E12** 2026-04-29 → 06-15 + A1, C1, D1, I1, L1, N1 (SUMMIT-12417); **E6b** 2026-06-16 → 11-04 electromechanical only (pneumatics down: compressor leak logged 06-16, declared non-operational 06-19, OBS-1967); **E14** from 2026-11-05 + 2 over the rear access door (F2, G2 by elimination from the 8-louver list; first use not logged, so 11-05…11-09 is uncertain; all 8 confirmed working from 11-10). "Available" does not mean opened.
- **Motorized louver mechanics.** Louver index *i* is driven by drives **2i (A) and 2i+1 (B)**.
  - `positionActual` is the mean of the two `encoderHeadCalibrated` values (~57 counts per %), so A/B desync shows up only in the A−B encoder offset.
  - `driveTemperature` always reads 0.
  - **Two parallelism-fault modes (verified 2026-11-13).** Nov–Dec 2025 (H1, M1, E1): both drives moving, A gradually outruns B by ~15–20 counts, then trip. 2026 (B1 02-18, E1 06-19, B1 11-08): **drive B side does not move at all** while A moves ~65–75 counts to the trip. In the 2026 cases drive B is electrically live: it draws the same ~1.8–3.7 A as A and its actual torque tracks its command up to the 12 Nm limit, yet its encoder doesn't change. Isolated single-louver drive faults (x002) preceded those faults by 1–9 h.
  - `logevent_brakesEngaged.brakes` is a bitmask with bit n = `Brake` enum value n (LOUVER_B1 = 7, E1 = 16, H1 = 25, M1 = 34). There is **one bit per louver, covering both drives' brakes**, with no per-drive brake signal.
    - **It is neither a brake command nor brake feedback** (verified 2026-11-19 in ts_mtdome v2.4.0 and develop). The CSC sets each louver bit from the LCS-reported motion state: "engaged" if the state is in ts_mtdomecom `BRAKES_ENGAGED_STATES` (ERROR, STOPPED_BRAKED, ENABLING_MOTOR_POWER, DISENGAGING_BRAKES, …), "released" otherwise (e.g. MOVING).
    - So "released" means only that the LCS said the louver was moving. Its events land on the same ≈1.43 s status poll as `louvers` telemetry. Louver bits exist only since SSW-1408 (resolved 2025-11-27).
  - **The LCS controller clock is not synchronised.** `louvers.timestamp` (= `tai_from_utc(LCS timestampUTC)`) minus 37 s, compared with the EFD index, was +62 min in Nov 2025, +63.7 min in Feb 2026, +24 s in Jun 2026 and **+185 s on 2026-11-08**: about +1 s/day of drift, with a reset Feb–Jun. Use the EFD index (UTC) for timing, and warn anyone matching cRIO/drive logs.
  - `louvers.encoderHeadRaw` == `encoderHeadCalibrated` exactly (ts_xml units: raw unitless, calibrated "deg"), ≈56.8 per % of travel. Telemetry cadence is ≈1.43 s (the CSC poke period is 0.5 s). There is no per-drive status or fault field anywhere in MTDome, and no speed command; the only per-drive command is `driveTorqueCommanded`.
  - Parallelism-trip level (EFD-inferred): since 2025-12-02 in (47.9, 65.8] counts of A−B change, tripping within one or two samples of power-on. The Nov 2025 trips (12.6–18.8 counts) aren't reproducible by a simple threshold.
  - `command_resetDrivesLouvers.reset[68]` is indexed by **drive** (2i, 2i+1), not by louver. Resets logged with only `reset11` (Jun 2026, for E1, whose drives are 22/23) and an all-False reset (2026-11-08 12:39) did nothing for the faulted louver.
  - Fault codes: see the efd skill's topic reference.
  - **Travel (2025-09 → 2026-11, 7,395 moves):** ≈3.1 %/s opening and closing on all six; motion starts a median 2 s (p90 5 s) after `setLouvers`. A 10 % step takes ≈6 s, 25 % ≈10 s, 50 % ≈16 s, a full stroke ≈31 s.
- **Motorized louvers barely move the TMA top-ring wind (ESS:123–126), checked 2026-12-02 over 1,294 open-night hours.** With the shutter and all six open, the pooled top-ring speed is ≈0.13–0.18 × the outside (ESS:301) speed, and it reached 4 m/s on only 0.1 % of 60 s passes. Opening or closing all six changes it by ≈0.03–0.10 m/s (69 natural events), far below its pass-to-pass noise (Allan σ ≈0.17 m/s, ≈20 % of level, flat for 15–300 s windows). The top-ring flow is aperture-dominated, so these sensors are a poor feedback signal for louver control.
- **EAS v10 nighttime louver control (ts_eas `LouverModel`)** first ran on the sky on dayObs 20261201. It pools the four top-ring sonics without dropping the ≈8.65 m/s fill value. It also kept sending `setLouvers` every pass while the louver drives were faulted (TMPL.AC1 e-stop, 23:58 → 01:52 UTC): 365 commands rejected with ack −302 "incorrect state". In the 13 min of real control, it reversed direction every 15–45 s and ended with all six closed, with no change in inside wind. EAS sets louver control to idle once the louvers close past its open threshold, which is why it stopped there. Pressing that e-stop is part of the standard pneumatic-louver procedure, so expect the same rejection pattern whenever pneumatic louvers are being worked.
- Historically (2025–26) F/G louvers weren't commissioned and were excluded from night configurations. The rear access door (RAD, 180°) is always closed at night. During much of 2026 the louvers were 100 % open from May onward.
- **LWS** (light/wind screen) reduces the effective aperture-shutter area from **200 m² to 119 m²**.
- Shutter close time from full open: ~560 s until 2025-05-14, ~143 s until 2026-07-07, ~80 s from 2026-07-08. Dome open = `apertureShutter.positionActual0 > 5 %`.
- Plot dome/wind quantities against azimuth **relative to the shutter axis**, wrapped to −180°…+180°.
- **Fault recovery and failure behaviour** (operator notes, Nov 2026; not checked in telemetry). MTDome `exitFault` takes a `subSystemIds` bitmask: 0x1 azimuth, 0x4 aperture shutter, 0x8 louvers. There is no louver homing. The electromechanical louver actuators are not fail-safe: a failed one leaves the louver where it stopped. The pneumatic ones fail toward closed. Dome azimuth can stick in `ENABLING_MOTOR_POWER` (20261126 04:56 → 05:37 UTC, cleared by a cRIO restart).
- **End-of-night dome azimuth is not a pointing choice.** The shutter cabinet can be reached from Level 8 only with the dome between azimuth 220° and 360°, and the rising Sun constrains it too, so the dome is usually left near 270° in the morning. (One emergency procedure gives 215°–45° with a park position of 328°.)

## Telescope mount (TMA)

- Azimuth has 4 encoder heads; losses appear as `MTMount.logevent_warning` codes 714–717. Since ~June 2026 a head loss during tracking gives a ~80 kN·m torque kick and a ~3.3–3.6″ jump (≈1.3″ on sky), versus ~2 kN·m / 0.02″ earlier. **For any tracking "impulse", check these warnings first.**
- When a user quotes an exposure start time from ConsDB, it's TAI (37 s ahead of UTC).

## Hexapods and AOS

- MTHexapod salIndex **1 = camera, 2 = M2**.
- M2 strut speed was cut 500 → 100 µm/s in late 2025, so ±4 mm focus sweeps are M2-limited (~75 µm/s effective). The camera hexapod stays at 500.
- `moveInSteps` sub-steps make `inPosition` toggle mid-move; ack COMPLETE ≠ motion done. Details are in the efd topic reference.
- M2 actuators show uncommanded stick-slip transients (act 2/6/3 at ~2–3 per hour) and chatter. Act 3 chatter appears at elevation < 55°, mostly 35–45° at T ≤ 5 °C, and has been rising since 2026-05. The image impact so far is negligible (≤ 0.007″ FWHM).
- **AOS calibration blocks are not passive stares.** `BLOCK-T698`/`T703` usually *command* hexapod focus dithers (tens to hundreds of µm), so Z4 "wander" there is the commanded dither. Some T698 blocks instead freeze M2. Check `MTHexapod.application` demand ptp for each block.
  - `BLOCK-T614` (img_type `cwfs`) is the open-loop focus test.
  - `BLOCK-T709` doesn't exist.
  - During survey the LUT commands focus essentially every exposure, so "hexapod-static" science samples are nearly empty.

## Thermal, humidity and coolant limits

- **Watcher alarm text is not the operating rule.** The Watcher thresholds (from the alarm text) are: dew-point depression < 2.0 °C → "Close the dome" (2.5 serious, 3.0 check); RH > 80 % at the weather tower; M1M3/M2/camera RH 70/80/90 %. The rules the observers follow are on the Confluence "Weather Constraints" page (space OOD, needs a login), which says to follow the page where the Watcher disagrees.
- **Dome open/close rules changed four times in 2026.** Pick the regime in force on the night before you reproduce a closure from telemetry or call one "outside the limits". Compiled from the page's version history in Nov 2026; "spread" is ESS:301 temperature minus dew point.

  | Regime | In force (dayObs) | Close | Open / re-open |
  |---|---|---|---|
  | R1 | 20260120 → 20261004 | spread < 2 °C, immediately; any inside sensor (ESS:111/112/113) within 2 °C of dew point for ~20 min; gusts ≥ 18 m/s; cloud only if "heavy and dark" | do not open with RH > 70 %; stable for 30 min and > 1 h before sunrise; after wind, ≥ 15 min with gusts < 15 m/s |
  | R2 | 20261005 → 20261101 | as R1, except wind: 5-min mean ≥ 20 m/s, or gusts ≥ 25 m/s for several samples | as R1; after wind, ≥ 15 min under 20 m/s (between 15 and 20 m/s adjust pointing and watch the dust counters) |
  | R3 | 20261102 → 20261106 | as R2 | as R2 without the RH > 70 % rule (struck 2026-11-02 21:40 UTC) |
  | R4 | 20261107 → | spread < 1 °C immediately, or < 2 °C continuously for ~20 min; precipitation; wind as R2; M1M3 glass within 2 °C of the ESS:113 dew point | first opening: spread > 2 °C and stable or rising over 30–60 min, gusts < 20 m/s, > 1 h before morning −12°. Re-opening after a weather closure: 30-min median spread > 5 °C **and** 30-min minimum > 2 °C |

  - The R2 wind limit was approved on 2026-10-05; the page text changed on 10-14, and the telescope was off the sky in between.
  - Under R4 there is **no humidity criterion and no cloud criterion** (cloud is a scheduler question). The inside air sensors are informational. The Dynalene margin (< 2 °C) is a camera/telescope-support alarm, not a dome-close order.
  - So "15 m/s sustained / 18 m/s gust" was never a pair of closing limits: 18 m/s gust was the R1 close level and 15 m/s its re-open level. The design degraded-operations spec is 20 m/s sustained / 25 m/s gust, the same numbers as the R2 limit. The 20 m/s limit is untested on the sky: through 2026-07-13 the highest sustained wind while observing was 18.9 m/s.
  - The morning margin counts from sunrise in R1–R3 and from morning −12° in R4. Sunrise comes 52–58 min after −12° in Oct–Nov, so the old margin reached only a few minutes into the night.
  - Not reproducible from telemetry: forecast-based rules, "outside observations" and logged observer judgment. A reasonable convention for the rest: "several samples" = at least 3 of the last 5 minutes; "~20 min" = 20 consecutive minutes.
  - The page names a bare `ESS:115 temperatureItem3` for the glass. That field interleaves six thermocouple channels unless you filter on `sensorName` (see the efd topic reference), so say which channel you used.
- **Precipitation recovery is a draft** (Confluence, Nov 2026; not adopted when checked). Rain with the temperature above 0 °C: 30 min dry, then a dome drain (at least 5 rotations), then open. Icing (0 °C or below reached while the structures are wet), snow or sleet: stay closed until a daytime thaw or an inspection. Treat these as weather standby in an attribution only when the night report or narrative log records precipitation, ice or wet structures (see the observing-logs skill).
- **Dynalene coolant** reads warmer than its source setpoint along the line: e.g. −2 °C setpoint → ~1.4 °C at the chiller, ~2 °C at the TMA supply, ~3.6 °C at the camera. Use the measured temperature where you need it.
  - Condensation has been observed on **non-insulated Dynalene pipes near the TEA** (20251225–28, 20260111, 20260220–22), mostly with the dome closed and the TMA at horizon.
  - Season scan, 20250415 → 20261101, 5-min bins, counted while the outside spread was ≥ 2 °C: Dynalene (`coolPipeSplyTemp`) minus the ESS:111 dew point is the **only inside margin that goes below its limit before the outside rule does.** It was below 0 °C on 30 nights (14 of them with the dome open), reached −2.85 °C (20251219), and went below 0 °C only from October to March. The inside air spreads (ESS:111/112/113) never fell below 4.3 °C, and glass minus the ESS:113 dew point never fell below 3.5 °C.
  - **A gap in Dynalene telemetry from 2026-01-24 to 03-04 is a telemetry outage** (after a software rollback), not the coolant being off. The −2 °C set point is not in the EFD.
  - Operating guideline (log, 2026-11-13): when Dynalene − dew point (in-dome ESS:111, as in Watcher `DynaleneNearElWrap`) has been **< 0 °C for ~1 h**, observing pauses for a "non-invasive" Level 8 inspection of the TMA Dynalene lines. Logged wetting mostly came after 8–52 h below 0 °C (dome closed, TMA at horizon), and inspections after ≤ 6 h below 0 °C (margins down to −3.7 °C) found the lines dry or slightly damp. Time below 0 °C is still a poor predictor: 20260111 was wet after about 100 min, and 20251219 was dry after about 225 min.
- **M1M3 glass temperature** comes from the ESS:114–117 thermocouples, not an `MTM1M3TS` topic. Map channels to thermocouples (front/mid/back) with ts_xml `ThermocoupleTable`; see the efd topic reference.
- The M1M3 force controller's mirror-moment fault band is ±11 000 N·m. Measured wind moments are ~100× below it.

## Glycol, chillers and camera cooling

Compiled 2026-12-03 from fault tickets, logs and the Watcher configuration; the EFD was not re-queried for these, so check a value before you rely on it.

- **LSSTCam has two cooling loops.** The pumped coolant system (PCS) cools the cold plate and readout electronics. Six cryo refrigeration circuits cool the cryo plate and CCDs. The PCS compressor is itself glycol-cooled, so a facility chiller problem can stop the camera.
- **PCS glycol source in 2026:** the general-purpose loop on Chiller 3 (fixed set point near 2 °C, PCS inlet about 3 °C) until about 03-04; the cold-glycol loop on Chillers 1–2 (set point tracked by EAS, inlet 5–12 °C) from about 03-04 to 06-08/09; Chiller 3 again since then. Normal PCS glycol flow is about 6 gpm.
- EAS has controlled the Chiller 1–2 set points at night since April 2026 and drove them to −3.5 °C in early July. Chiller 2 trips on low evaporator flow at set points below about 2 °C.
- **When Chiller 4 fails, the computer-room load moves to Chiller 3 and the PCS loses flow** (2026-07-13, 6.2 → 3.3 gpm; 2026-10-19, the PCS could not start). Chiller 3 stops on 2026-11-11 (about 10 min, PCS trip) and 11-17 (about 25 s) also reached the camera. Low PCS flow in March–May 2026 was a clogged PCS filter, replaced 05-06..09.
- **Telemetry traps.** HVAC topic and field names changed with ts_xml 27 on 2026-04-22, so a query written for one side of that date returns nothing on the other. The recirculation-pump state has a gap from 04-22 to 06-26. The camera's and the HVAC's flow readings for the same line disagree. Zeros on the Dynalene glycol side come from its controller, not the flow.
- **Watcher coverage is thin here** (ts_config_ocs `Watcher/v6/_summit.yaml`, read 2026-12-03). The `Hvac` rule reads only the HVAC CSC, and no rule can put limits on MTCamera telemetry such as PCS glycol flow. The Chiller 1–3 rule computes `activeSetpoint − waterEvaporatorSupplyTemp > 5`, so it fires only when the supply is *colder* than the set point (plus an absolute 30 °C limit). There is no Chiller 4 rule. Only the ATCameraDewar, DewPointDepression and Enabled/Heartbeat alarms page the on-call person. Absence of a Watcher alarm is not evidence that the glycol system was healthy.
- Watcher `DewPointDepression.DynaleneNearElWrap` was removed from the summit configuration on 2026-07-20 and came back with a Watcher rollback on 2026-10-27, so its alarm history has a hole.

## DIMM

- **The DIMM publishes on few nights. Check before using it** (EFD `lsst.sal.DIMM.logevent_dimmMeasurement`, checked 2026-12-17): silent 2026-07-14 → 11-26; data on dayObs 20261127–20261204, 20261206 and 20261216; nothing else through 12-17 (last sample 2026-12-17 02:41 UTC).
- Why: the DIMM enclosure is a small clamshell dome whose controller stopped answering commands around 2026-11-09 (it had done the same after a power-off on 10-10). Until the controller is replaced the dome is opened and closed by hand for runs of nights, so DIMM data exist only on those nights. The focuser was replaced on 2026-12-13; from 12-14 the mount's hour-angle drive faulted at certain positions ("speed tracking error"), and the DIMM has been stopped since 03:27 UTC on 12-17.
- **An ENABLED DIMM CSC can publish nothing.** The vendor control software does not retry after it loses its focuser or mount connection, and the process stays up, so nothing restarts it. Judge the DIMM by its measurements, never by its summary state.
- RINGSS has been silent since 2026-06-15 (checked 2026-11-30), so in late 2026 there is often no independent seeing monitor at all.

## Summit change control (where to look for "what changed when")

- A summit software or configuration change follows: an RSO ticket states the request, an SSW ticket implements and tests it, and SVAB approves the deployment. **SVAB tickets are the record of what was deployed and when** (e.g. AOS versions).
- Operating guidelines and temporary policies (weather limits, workarounds) are tickets in the Jira project SCC, published to a summary page the observers read at night. The 20 / 25 m/s wind limit and the R4 weather rules above were adopted that way.
- Of these projects only RSO and SSW (and ROSP, DM, OSW) are readable without a login; see the observing-logs skill.

## Operations timeline 2025–2026 (for data windows and attribution)

| Period | What | Note |
|---|---|---|
| 2025-04-15 → 2026-07-13 | LSSTCam commissioning / science-validation on sky | ConsDB science through day_obs 20260713 |
| 2026-02-25 | `Scheduler.logevent_observatoryStatus` starts | before this there is no WEATHER flag |
| 2026-06-29 | **official LSST start**: dayObs 20260629 seq 45, Scheduler resumed 22:48 UTC | night report 20260629 |
| 2026-07-14/15 | storm; WEATHER then DOWNTIME set | 2026-07-20 02:02 UTC cascade of faults (power loss) |
| 2026-07-20 → 09-25 | EFD Scheduler status gap (67.6 d) | don't carry state across it |
| mid-Jul → 2026-09-01 | catastrophe / weather downtime (C1) | recovery counts as weather |
| 2026-09-14 → 10-05 | planned downtime (B1) | |
| 2026-07-15 → 10-22 | summit road and access closures (21 intervals) | [references/summit-access-closures-2026.md](references/summit-access-closures-2026.md) |
| 2026-10-27 | LSSTCam science resumes (LSST continues); survey visits `BLOCK-407` | restart, not survey start; the first two nights ran at reduced throughput |
| 20261112 | "ITL 40 V test night" | excluded from DM template builds; treat its images as non-standard |
| 2026-11-15 07:27 → 11-27 03:11 UTC | camera / PCS outage, one fault episode | MTCamera faulted during a filter change; FAULT set by hand from 08:36 |
| filters | u g r i z loaded from June 2026; y swapped in 2026-11-17 (observed 11-26 → 12-01, 1,654 visits), back to u on 12-01 | the carousel holds 5 of the 6 filters, so "no y visits" is usually a loading fact, not a scheduling one |
| DIMM | silent 2026-07-14 → 11-26; data on dayObs 20261127–1204, 1206, 1216 only | see the DIMM section (checked 2026-12-17) |
| RINGSS | silent since 2026-06-15 | (checked 2026-11-30) |

Curated time-loss categories and overrides live in `lsst/sp_notebooks` (`tracking_hub/ops/observatory_state_overrides/`) and the ROSP Jira tickets; the performance-tracking skill explains the categories.
