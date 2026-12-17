# Allskycam: how frames are taken, named and uploaded

Read from the summit capture host's crontab and capture script and tested there in December 2026 (B. Stalder). It explains the cadence, gaps and file names you see in the archive. Host names and accounts are left out on purpose.

## Capture chain

- A Raspberry Pi drives the camera over USB with gphoto2 from a cron job, one gphoto2 call per frame. The crontab is regenerated every day from the Sun times, so the mode boundaries move through the year.
- **Cadence depends on the mode. It is not one frame per minute all day.**

  | Mode | Cadence | Exposure |
  |---|---|---|
  | day | every 5 min | 1/5000 s |
  | twilight (12 steps, 5 min each, evening and morning) | every minute | 1/1250, 1/640, 1/320, 1/80, 1/40, 1/10, 1/5, 0.4, 1, 4, 8, 15 s |
  | night | every minute | 30 s |

  In December that is about 790 frames per day: about 467 night, 120 twilight and 205 day. The twilight ladder runs for an hour on each side of the night.
- **File name:** `asc<YYMMDD><NNNN>.{cr2|cr3,jpg}`. The date is the observing day (rolls over at 12:00 UTC). `NNNN` is a **per-day counter** that starts at 0001 at 12:00 UTC and goes up by one per frame. It is not minutes since 12:00 UTC: frame 0115 on 2026-12-12 was taken at 22:15 UTC. Get times from EXIF, never from the counter.
- EXIF `DateTimeOriginal` is the **start** of the exposure, in UTC. The camera clock is set from the host once a day, so it is good to about a second; a freshly installed body can carry a wrong date for its first frames.
- RAW and JPEG both go to the LFA (`AllSkyCamera/YYYY/MM/DD/`). Seen from USDF, new frames arrive in batches about every 18 min. The JPEG also feeds RubinTV.
- **Known losses with the 5D Mark IV script (through 2026-12-12):** a failed capture still used up a counter value (so gaps in `NNNN` are failed captures), the day and first-twilight cron entries overlapped at the boundary minute, and a RAW could be dropped when only the JPEG upload succeeded. About 177 RAW + JPEG pairs from 2026-11-08 and 11-11 never reached the LFA.

## Bodies and lenses in service (late 2026)

| From (UTC) | Body | Lens (EF 8–15 mm f/4L at 8 mm) | Files |
|---|---|---|---|
| before 2026-12-12 | 5D Mark IV 086022008323 | 7220000552 | `.cr2` |
| 2026-12-12 22:15 (seq 115) | R6 Mark III 165202001728 (EF-to-RF adapter) | 7520000165 | `.cr3` |
| 2026-12-14 15:55 (seq 7) | 5D Mark IV 087231009127 | 7220000545 | `.cr2` |

## Canon EOS R6 Mark III frames (2026-12-12 seq 115 → 2026-12-14 seq 6)

- Electronic shutter, f/4, 14-bit RAW in every mode. **ISO 400 for all frames until the night of 13–14 Dec; night frames are ISO 800 from 00:45 UTC on 14 Dec.** Day and twilight frames stay at ISO 400.
- **Black level 2048 ADU at ISO 400 and above, 512 at ISO 100–200.** Take it from the `PerChannelBlackLevel` tag or the masked border left of the image; LibRaw 0.22 / rawpy get it wrong for this body.
- Photon-transfer results (green channel, daylight pairs, 2026-12-13). The linearity limit is 12,735 ADU raw. The sensor switches to its low-noise readout between ISO 400 and 800.

  | ISO | Gain (e-/ADU) | Read noise (e-) | Linear range (e-) |
  |---|---|---|---|
  | 100 | 5.6 | 15.4 | 68,600 |
  | 200 | 2.8 | 12.1 | 34,000 |
  | 400 | 1.31 | 9.7 | 14,000 |
  | 800 | 0.60 | 2.5 | 6,400 |
  | 1600 | 0.31 | 2.1 | 3,300 |
  | 3200 | 0.16 | 2.0 | 1,700 |
  | 6400 | 0.079 | 1.8 | 840 |

- ISO 400 night frames (30 s) have about 27 e- of sky per pixel and are read-noise limited (about 9.8 e- in all). ISO 800 was predicted to give about 5.8 e-.
- **Gaps and resets.** The body reset itself over USB 8 times on 13 Dec and 5 on 14 Dec, usually losing at most one frame. There are no frames from 14:16 UTC on 13 Dec to 00:13 UTC on 14 Dec (a reset that needed a power cycle), none for 01:25–01:36 UTC on 13 Dec, and single frames are missing at 02:25 and 03:57 UTC on 13 Dec.
- **Heat.** MakerNote `CameraTemperature` read 29 °C on 30 s night frames and 46–48 °C by day with the air at 9–11 °C, 13–18 °C warmer than the 5D. The heating comes from the idle (live) state, not from readout. Expect a higher thermal-noise floor than the 5D if the R6 returns without a power-switching fix.

## Tethering a Canon RF body with gphoto2 (if the R6 goes back in)

- libgphoto2 2.5.27 does not know the R6 Mark III; 2.5.34 with gphoto2 2.5.32 works.
- **Set values by name, not by list position.** Positions differ between bodies: `imageformat=11` is RAW + JPEG on the 5D but cRAW + medium JPEG on the R6. Use `imageformat="RAW + L"`, `shutterspeed=30`, `aperture=4`, `capturetarget="Internal RAM"`.
- Bulb: open with `eosremoterelease="Press Full MF"` and close with `Release`. `Release Full` does not end the exposure.
- `syncdatetimeutc=1` sets the clock to within about a second.
- Focus by hand. `manualfocusdrive` is not repeatable. For a focus check, `viewfinder=1 eoszoom=5 eoszoomposition=X,Y --capture-preview` returns a 1:1 crop (only zoom 5 works).
- Settings that do not hold: `evfmode=0` reverts in the next gphoto2 session, and `autopoweroff` does not act while USB is connected. Re-plugging USB does not wake a sleeping body; a half-press does.
- A USB lock-up needs the camera power removed for about 10 s. Rebooting the host does not clear it.
- A 30 s frame takes 33 s from trigger to download.
