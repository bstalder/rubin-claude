---
name: performance-tracking
description: Use when computing or reading Rubin system-performance metrics from the Performance Tracking Hub (ROSP Jira project, lsst/sp_notebooks tracking_hub) — delivered image quality (DIQ/sDIQ), ellipticity, availability, open-shutter fraction, time-loss accounting, fault rate/MTTR — or when attributing night time to weather, fault, engineering or downtime. Gives the ROSP metric map, the loss-cause taxonomy and its precedence, the observatory-state override file schema, the v1.0 visit-selection rules, and how to check current definitions.
---

# Performance Tracking Hub (ROSP) metrics and the time-loss ledger

The Performance Tracking Hub (PTH) is the Rubin Operations effort that defines a small set of system-performance metrics, each with a steward, a notebook and a baseline. Definitions are decided in the ROSP Jira project and its Confluence Decision Log, and they change through a "Method Change" issue. **This file is a dated snapshot (2026-12-17). Read the ticket before quoting a definition:** ROSP Jira is readable without credentials (see the observing-logs skill for the calls).

First measurement cycle: dayObs 20260629 → 20261231. Methods were frozen as v1.0 on 2026-11-30. The first report is due in January 2027.

## Metric map

Epics ROSP-1 … ROSP-12 are the twelve Tier 1 metrics (names as in Jira, 2026-12-17). Notebooks live in `lsst/sp_notebooks` under `tracking_hub/<area>/rosp-NN_<name>/rosp-NN_<name>.ipynb`, and Times Square renders them.

| Epic | Metric | Area folder | Notes |
|---|---|---|---|
| ROSP-1 | Single-visit and coadded depth by band | `data_production` | v1 uses ConsDB `eff_time_zero_point_scale_median`; low airmass only; in practice a transparency proxy (fS) |
| ROSP-2 | Delivered image quality, including atmosphere (DIQ) | `data_production` | the template notebook for the others |
| ROSP-3 | Alert generation latency and completeness | `data_delivery` | |
| ROSP-4 | Survey progress vs. 10-year projection | `data_production` | needs a pinned reference simulation |
| ROSP-5 | Data release query and image retrieval latency | `data_delivery` | |
| ROSP-6 | Effective survey speed (normalized étendue, fE = fO·fA·fS) | `data_production` | fO is ROSP-21 (`fO_metric`) |
| ROSP-7 | System delivered image quality (sDIQ) | `data_production` | DIQ with the atmosphere removed; atmosphere options in `rosp-15_atmospheric_seeing_metric_options` |
| ROSP-8 | Field star ellipticity | `data_production` | |
| ROSP-9 | System availability / uptime | `ops` | observable-night definition in `observable_night_definition_ROSP-22` |
| ROSP-10 | Open-shutter fraction and slew/settle time | `ops` | inter-visit breakdown in `inter-visit_interval_breakdown_rosp-23` |
| ROSP-11 | Time-loss accounting (weather / fault / scheduled) | `ops` | the ledger; diagnostics `fault_downtime`, `weather_downtime_analysis`, `allsky_cloud_analysis` |
| ROSP-12 | Fault rate, MTTR and top fault categories | `ops` | fault episodes come from the ROSP-11 ledger |

Having a notebook file on `main` does not mean the metric is implemented: several are stubs (sidecar tag `stub`). Check the notebook and the epic's status.

## Visit selection and IQ method (v1.0)

- **Survey-mode visits only** for the IQ metrics (ROSP-2/7/8): science visits, excluding `observation_reason` `filter_change_close_loop` and `twilight_near_sun` (ROSP-59). DDF visits stay in. (See the consdb skill for how survey visits are labelled.)
- **DIQ (ROSP-2):** ConsDB `psf_sigma_median` converted to FWHM, corrected to zenith and 500 nm, visits with at least 50 PSF stars (keeps 99.7 % of visits; the p75 moves by less than 0.005″), no FWHM cut. The headline is the all-band median, with per-band values beneath it. No DCR correction in v1.0.
- **sDIQ (ROSP-7):** DIQ minus the atmosphere in quadrature. The atmosphere comes from the first available monitor in the order RINGSS → DIMM → guider, with a von Kármán outer-scale correction (L0 = 30 m for RINGSS and DIMM, 25 m for the guider). In practice coverage is thin because the monitors are often silent (see the consdb and observatory-systems skills), so always state how many nights the sDIQ number rests on.
- **Time-scale bug class:** ConsDB `exp_midpt` and `obs_start` are TAI. Parsing them as UTC shifts the seeing-monitor match by 37 s.
- **Inter-visit interval (ROSP-10/23):** the headline is the median shutter-close → next shutter-open time for survey-to-survey pairs, compared with OSS-REQ-0289. The expected overhead is the modelled slew time plus a fixed allowance (3 s as of 2026-11-30). Do not call the excess "idle": that word is an observatory state and a ledger category.
- Preliminary first-cycle values (2026-11-21; re-run before quoting): DIQ median 0.99″ (p25 0.87, p75 1.19; 14,172 visits on 24 nights), field-star |e| median 0.0625 per detector, sDIQ 0.62″ from only nine July nights with DIMM.

## Time-loss ledger: the loss-cause taxonomy (ROSP-24, v1.0)

Every hour of the **observable night** goes to exactly one cause. The observable night runs from Sun −12° in the evening to −12° in the morning, with weather **not** removed (ROSP-22).

**Precedence when causes overlap: B1 → C → B2 → D (D2, D1, D4, D3) → E → A → F.** Weather sits above engineering and faults: a fault that starts under a weather closure is not charged until conditions would have allowed reopening.

| Code | Category | Definition |
|---|---|---|
| A1 | Science, open shutter | survey shutter-open time |
| A2 | Science, modelled overhead | slew, settle and filter change within the slew model |
| A3 | Science, start-up allowance | about 10 min after −12° for initial alignment, measured to the first science visit; an overrun is D1 |
| B1 | Planned maintenance | DOWNTIME that is in the planned-downtime record with at least 4 weeks' notice |
| B2a | Engineering, on sky | system available, dome open, not in survey operations (engineering and calibration blocks) |
| B2b | Engineering, closed dome | calibrations and tests in good conditions; only if the system is available |
| C1 | Weather, closed by limits | humidity, dew point, wind, precipitation/ice or cloud beyond the limits in force that night |
| C2 | Weather, open but unusable | dome open, conditions too poor for science |
| C3 | Weather standby | waiting on conditions (re-opening wait, post-precipitation) |
| C4 | Summit road closed | access closed by parties external to Rubin |
| C5 | Weather by external record | no EFD data: the night is lost if SOAR, Gemini-S and Blanco each report > 50 % lost (applied to 1–14 Sep 2026) |
| D1 | Short fault | any FAULT interval that is not a whole-night loss; MTTR is censored at the end of the night |
| D2 | Long fault | an observable night with no science visits because of a FAULT; counted in whole nights |
| D3 | Unreported fault | visit-gap excess beyond the slew model |
| D4 | Unscheduled downtime | DOWNTIME not in the planned record, including a closed dome in good conditions with nothing running |
| E | Operational idle | system available, dome open, no visit, no fault or engineering block (reported together with D1) |
| F | Unattributed | the remainder; reported every cycle |

Rules that decide the hard cases:

- **D4 vs fault is decided by which state was set.** DOWNTIME declared → D4, charged to the subsystem that prompted it or to "Operations decision". FAULT inside an operational night → D1 or D2.
- **Fault attribution** is the first CSC that entered FAULT, mapped to one of ten groups: mount, optics/AOS, camera, dome, facility utilities, safety, control software, IT/networks, operations decision, site/external. Logs confirm or correct the group but are not used for hours. A hand-set FAULT with no CSC takes the group named in the narrative log.
- **Fault episodes:** FAULT stretches of the same CSC with no science visit between them are one episode. Never join across an override night.
- **Measured weather wins over the recorded WEATHER flag**, in both directions (tower within limits and allskycam clear → not weather, whatever the flag or night report says).
- **Engineering = "system available but not in survey operations".** Calibration nights count as engineering. If the system is unavailable, calibrations that ran anyway do not make the time B2b.
- **A shadow record** keeps what precedence hides (faults and calibrations under a weather closure, weather during planned maintenance). It is never added to the ledger, so the ledger always closes to the length of the night.
- **Initial alignment (`BLOCK-T539`, `T767`) is not engineering.** The first run after −12° with no weather or fault before it is start-up (A3). The same block is also run mid-night for recovery; those runs go with the interruption they follow.
- **Denominators.** Availability (ROSP-9) = observable night minus weather, following the OSS-REQ-0080 discussion text. Open-shutter fraction (ROSP-10) = observable night − B1 − C − D2 − D4, with engineering kept in the denominator and out of the numerator.
- **Simulation buckets.** D2 is reported in whole-night episodes and D1 in hours per episode and episodes per night, so the ledger can be compared with the scheduler's downtime model (see the butler-and-archives skill, "Simulations and site models").
- A proposed rule (ROSP-62, not yet accepted on 2026-12-17) counts an in-use CSC taken OFFLINE at night as entering FAULT for attribution. Without it the ledger reads only `summaryState` FAULT, and a camera that goes OFFLINE is charged to whatever faulted next.

First-cycle worked examples (in the override file): mid-July → 1 Sep 2026 is C1 (storm; weather, not a long fault); 1–6 Sep C4/C5; 14 Sep → 5 Oct noon UTC is B1; 5–26 Oct is D4 with weather carved out; the return to sky on 20261027 has no ramp overrides.

## The observatory-state override file

`lsst/sp_notebooks` `tracking_hub/ops/observatory_state_overrides/observatory_state_overrides.csv` is the one place where the ledger departs from the recorded Scheduler state: nights where the EFD record is missing (the Scheduler status gap from mid-July 2026) or demonstrably wrong. Each row names its evidence.

- Columns (checked on `main` 2026-12-17, 123 rows): `day_obs, start_utc, end_utc, kind, states, planned_downtime, category, group, source, notes`.
  - `kind` is `state` (replace the recorded state over the interval), `group` (reassign the fault group) or `episode` (one fault episode spanning nights).
  - `states` uses the Scheduler names joined by `|` (`DOWNTIME|WEATHER`, `FAULT`, …). `category` is a taxonomy code. `group` is one of the fault groups.
  - **`start_utc` / `end_utc` are UTC**, to whole seconds. ConsDB times in the same notebook are TAI.
- Notebooks read it from `main` at run time through `raw.githubusercontent.com` (Times Square has no repo checkout) and print the version they used. Record that version with any number you quote.
- The ROSP-11 notebook loads its logic from a sibling module, `rosp11_ledger.py`, the same way. A Times Square PR preview therefore runs `main`'s copy of the module unless the notebook's ref parameter (`ledger_ref`) points at the branch.
- Cloud-dependent hours move by tenths of an hour when the allskycam deep index is rebuilt (20261101 D1 went from 1.73 to 2.48 h with no code change). Record the allskycam product date with each run.

## Where definitions are decided

- Jira `ROSP`: epics for the metrics, tasks for rules, and a "Method Change" issue type for anything that would break a series. A rule is settled when its ticket says so, not when a notebook implements it.
- Confluence space `ROSP` (needs an Atlassian login): the hub page, the Decision Log (one dated row per decision, with its effect on the trend) and one page per metric. Ask the user for the Decision Log row when a ticket and a notebook disagree.
- Pull requests on `lsst/sp_notebooks` need an approving review. One official `rosp-NN_<name>.ipynb` per PR; supporting notebooks are tagged `diagnostic` in the sidecar yaml.
