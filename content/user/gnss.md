# GNSS

**Audience:** user, and anyone deciding whether the GNSS on this board can be relied on.

Short version: **the receiver, the engine and the software chain work and are instrumented; the
antenna path does not deliver enough signal to be useful, and that is the open problem.** This page
states the measured position rather than the intended one, because the intended one has been wrong
before.

## What is proven

- The module's GNSS engine starts on command, and the stream can be recovered when it wedges.
- NMEA reaches userspace and `gpsd` reads it: after a restart, `gpsd` reports
  `{"class":"DEVICE","path":"/dev/ttyUSB3","driver":"NMEA0183","native":0}`.
- The whole chain — engine, stream, `gpsd`, a position consumer — runs unattended, with an hourly
  acceptance record rather than a manual test.

## What is not

Reception is intermittent and weak. Across a 73 246-line capture taken over about eleven hours:

| measure | value |
|---|---|
| time in which any satellite was tracked | **28 minutes** of the whole capture |
| best satellites in view | **5**, in the 18:09–18:32 window |
| best C/N0 ever measured | **33 dB-Hz** (one satellite at 26 dB-Hz in a second boot window) |
| fixes | one, reported as quality 1 with **2 satellites**, HDOP 2.1 |
| fix availability inside the good window | **39 %** of that window |

Two board reboots, two different outcomes, same configuration:

| boot | capture | NMEA sentences | `GSV` (satellite) lines |
|---|---|---|---|
| 09:29 | 900 s | 6284 | **19** (one satellite, 26 dB-Hz) |
| 09:49 | 1800 s | 12214 | **0** |

A cold position fix needs four satellites at roughly 30 dB-Hz or better. The link is short by
something in the range of **10–20 dB**, and no AT command, NMEA mask or receiver mode adds margin —
all of those were tried and falsified (see the do-not-retest list in the lab notes).

## The current antenna, and the arithmetic

The GNSS connector is populated and its u.FL port has a bias tee; the radiator currently attached to
it is improvised from two 5 mm conductors either side of a u.FL pigtail. At 1575.42 MHz:

| antenna | length | result |
|---|---|---|
| quarter wave | 47.5 mm | what a working element looks like |
| Wi-Fi antenna balanced on the pad (2026-11-21) | ~30 mm, λ/6 | 3–5 satellites, up to 27 dB-Hz, no fix |
| two 5 mm conductors (current) | 5 mm, λ/30 | zero satellites for hours; one satellite at 26–33 dB-Hz for about a minute after each cold start |
| nothing | — | zero satellites |

A 5 mm element is a thirtieth of a wavelength; its radiation resistance is a few milliohms against a
loss resistance that is not small, so most of what it intercepts is dissipated before it reaches the
receiver. That is exactly the observed behaviour: a brief acquisition right after the search starts,
then nothing.

What would close the gap, in order of effort:

1. **An active 25 mm ceramic patch** on the existing u.FL. The board's bias tee supplies it; LNA gain
   15–30 dB turns the 26 dB-Hz satellite into ~46 dB-Hz. Nothing to tune, nothing to solder.
2. A passive patch — works, gives up the LNA gain.
3. A quarter-wave wire: 45 mm (47.5 mm minus about 5 % end effect) over a ground plane of at least
   45 × 45 mm.
4. A printed inverted-F: 30–35 mm total trace, 5–8 mm above ground, fed 10–15 % in from the short.

A known-good reference point: a healthy patch sees 8–12 satellites at 40–45 dB-Hz indoors by a
window.

## The bias path, and how to measure it

The GNSS port is DC-connected to 3.3 V through a 10 Ω resistor and a 47 nH inductor (a bias tee),
with a 10 pF series capacitor into the module. Every one of those parts is fitted on this board
(they print `NC` under the LTE ports, not here). So:

- An **active** antenna works with no extra parts.
- A **passive** antenna is harmless.
- A **shorted** connector or pigtail is invisible electrically (the series capacitor blocks DC) and
  kills the signal.

This has **not** been measured with a meter yet. The five test points and their expected readings
are recorded in the lab notes, with the decision tree that follows from them; until someone measures
them, "the antenna is bad" and "the bias side is dead" are both open.

## Using it

```sh
r01-gnss-check     # ~20 s: port, engine state, satellites, best C/N0, verdict
r01-gnss-gate      # 60 s live sample through gpsd; PASS/FAIL per gate
r01-gnss-report    # engine state, firmware, soak totals, last time anything was heard
r01-gnss-accept    # same as the gate, recorded to /var/log/gnss-accept.log
r01-map            # draw the last valid fix as a text map
```

`r01-gnss-check` on the lab card, with the engine running and the sky empty:

```
port    /dev/ttyUSB3 (20 s)
engine  +CGPS: 1,1 | OK
sats    0 with signal, best C/N0 0 dB-Hz, 0 GSV lines
verdict engine on, hearing nothing (antenna/RF or empty sky)
```

That output is the instrument that separates the two possibilities, and it is the first thing to run
before believing anything else on this page.

To start the stream by hand, after the module is powered: `AT+CGPSINFOCFG=1,255` (the mask controls
which sentence types are emitted), and read `/dev/ttyUSB3`. **NMEA is not on `ttyUSB1`**, whatever
the module's documentation and several recipes say.

## Evidence

- State of the pipeline, the two-reboot table, the whole-log parse (28 minutes of satellites in
  73 246 lines over 11 h), the per-hour sentence counts, and the `r01-gnss-check` transcript:
  `docs/13-gps-gnss.md`, captures under `evidence/gps-sky/` (`18xx-baseline.txt`,
  `reboot-reception-test.txt`, `after-powercycle-20min.txt`, `clean-state-300s.txt`,
  `all-ports-60s.txt`).
- Best-ever window figures (1905 `GSA` sentences with satellites, mean 3.2, max 5; 10 460 `GSV` C/N0
  reports, max 33 dB-Hz; 635 fix sentences vs 978 without; last fix 18:32:17 with 7 tracked and 4
  used, HDOP 1.3): `docs/13-gps-gnss.md`, `evidence/gps-sky/18xx-baseline.txt`.
- Antenna length/λ table and the bias-tee parts (10 pF series, 10 Ω + 47 nH to 3.3 V, all fitted):
  `docs/13-gps-gnss.md`, derived from `clockwork_UC_4G_Schematic.pdf`.
- Test points TP1–TP5 and their expected readings, and the decision tree: `docs/13-gps-gnss.md`;
  figure `docs/img/gnss-test-points.png` (to be moved into this book's assets).
- Port `ttyUSB3` rather than `ttyUSB1`, and `AT+CGPSINFOCFG=1,255` as the start command:
  `docs/13-gps-gnss.md`, `docs/07-traps.md` #97.
- The do-not-retest list (engine mode, masks, `CGPSCOLD`, XTRA/AGPS, QMI position injection, module
  clock, port filtering, EMI/desense, thermals): `docs/13-gps-gnss.md`.
- The 39 % fix-availability figure and the HDOP: same capture, quoted above.

Captures are held privately; the decisive lines are quoted on this page.

## Not verified

- **The bias tee has never been measured with a meter.** TP1–TP5 are named and their expected
  voltages recorded, but no reading exists. Until then the fault could be the radiator, the
  pigtail, or the bias side.
- No fix has been obtained with a proper antenna. The recommendation (active patch) is arithmetic
  from the measured C/N0, not a measurement of an active patch on this board.
- Time to first fix, position accuracy, and cold vs warm start times: not measured, because a fix
  has been available for one window only.
- Behaviour indoors vs outdoors is not isolated in the captures (some windows were by a window,
  others not).
