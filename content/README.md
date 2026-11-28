# uConsole R-01: Arch Linux on the ClockworkPi uConsole

**Audience:** anyone who has the board, or is deciding whether to buy or flash one.

This book documents a mainline-kernel Arch Linux system for the ClockworkPi uConsole R-01
(Allwinner D1, single T-Head C906 core). It covers what works, how to flash and boot it, how the
board-specific hardware behaves (Wi-Fi, Bluetooth, 4G, GNSS, audio, battery, suspend), and how to
get out of a bad boot.

Every page carries two closing sections, `## Evidence` and `## Not verified`. The rule behind that
is the reason this book exists:

> **Every claim about the device comes from output that was actually seen.**

An evidence line says what was measured, when, and the figure that decides it. Where the fact is
in one of the project's repositories (image, board, rootfs, kernel, patches), the line names the
file.
Where it rests on the project's lab notes and raw captures, it ends *(lab notes, not published)*:
the lab notes are not part of the beta release, so there is nothing to open. Nothing here is
asserted from memory, from a datasheet alone, or from an assumption that a datasheet implies
behaviour.

**No image has been released**: there are no releases, no tags and no checksums yet. Pages say so
where it matters.

## What works, at a glance

States: **verified** (measured on hardware), **partial** (measured, with a named limit or an
unmeasured half), **broken** (measured failing), **unverified** (never measured — including hardware
that is not present).

| capability | state | what it rests on | what it does not prove |
|---|---|---|---|
| display (pipeline) | verified | DSI_CTRL enabled + started read back through the driver; 60 vblank waits in 1041 ms = 57 Hz | that a person sees a picture |
| display (visible) | verified | operator saw the upright Arch console on the panel | colour accuracy, brightness outdoors |
| keyboard | partial | 4 input devices bind, keyboard claims 105 keys | that a keypress reaches a 24-number record (never captured) |
| trackball | partial | mouse node with relative axes present | that a rolled trackball produces motion (never captured) |
| Wi-Fi | verified | `wlan0` on `brcmfmac`, address assigned, gateway answers ping | roaming, power save, other access points |
| Bluetooth | verified | `hci0` registered, `btmgmt info` answers over HCI | pairing, audio profiles |
| audio output | verified | operator heard left and right from the built-in speakers | headphone jack, jack detection, microphone |
| battery discharge | verified | ~340 mA idle at 3.88 V, plus the per-state sweep | true pack capacity (the gauge is uncalibrated) |
| charging | verified | `Charging` at ~1.07 A with the supply connected | charge termination, thermal limits |
| suspend/resume | partial | one `s2idle` cycle on 2026-11-22: woke on the RTC alarm, the resume hook reset the Wi-Fi controller, `wlan0` usable 13 s after resume; without the hook the Wi-Fi card stays dead | more than one cycle; whether suspend saves any current (never measured) |
| cellular data | verified | the module's own router (RNDIS): IPv4 lease and IPv6 `/64` on `usb0`, HTTP 200 over each; nothing is translated on the board | other carriers and SIMs; a SIM whose only connection is IPv6-only |
| GNSS | partial | with assistance data the engine acquires within seconds and reports 3D fixes; the 50-minute engine limit of the modem is handled | reception with a proper antenna (on the improvised one a fix was held about a quarter of the time); time to first fix |
| clean reboot | partial | repeated clean reboots observed on mainline | a stored boot_id pair per release |
| watchdog | partial | systemd arms the SoC's watchdog with a 16 s timeout, the longest it can count; seen on a card built from the repositories, 2026-11-28 | a reset of a wedged board (never provoked); recovery from a kernel-level hang |
| package management | partial | pacman sync db, keyring, 204 packages | building every AUR package (binaries using `fence.tso` died of SIGILL until the kernel emulated it; other such cases are unknown) |
| GPU acceleration | unverified | — | nothing has been measured |
| camera | unverified | no camera hardware present | — |
| thermal | unverified | — | nothing has been measured |

## Where to go

- New card in hand: [Flash the image](user/install.md) → [First boot](user/first-boot.md).
- Something is broken: [Recovery](recovery/recovery.md), then
  [Troubleshooting](user/troubleshooting.md).
- Hardware behaviour: [Wi-Fi and Bluetooth](user/wireless.md),
  [Cellular data](user/cellular-4g.md), [GNSS](user/gnss.md), [Audio](user/audio.md),
  [Battery](user/battery.md), [Suspend](user/suspend.md).
- What this project does and does not claim about the redistributed vendor material:
  [Licence position](support/licence.md).

## How this book is built

The source is mdBook, with the pages under `content/` (`book.toml` sets `src = "content"` and
`create-missing = false`, so a page listed in `SUMMARY.md` that does not exist fails the build).
The page tree keeps the repository layout this repo was created with — `content/user/`,
`content/support/`, `content/recovery/`, `content/build/` — and the design's flat page tree
(`install/`, `hardware/`, `reference/`) is mapped onto it page by page rather than by renaming the
skeleton. `TODO.md` at the repository root records what is still missing.

## Evidence

- Display pipeline, keyboard and trackball devices, Wi-Fi, Bluetooth, package management and the
  16 s watchdog: one run of the lab's selftest on the lab card, 2026-11-20, kernel 7.3.5:
  35 PASS, 0 FAIL, 3 HUMAN, 10 INFO. The three HUMAN rows are a keypress, a trackball movement
  and a lit panel, which no command can observe (lab notes, not published).
- The panel showing the console the right way up: photographed on 2026-11-20. Sound from both
  built-in speakers: heard by the operator the same day (lab notes, not published).
- Battery discharge and charging: a per-state current sweep on battery, 2026-11-21, one sample
  per second, and a charge/discharge transition logged within one boot, 2026-11-20 (lab notes,
  not published). [Battery](user/battery.md) has the figures.
- Suspend: one cycle with the resume hook, 2026-11-22 (lab notes, not published).
  [Suspend](user/suspend.md) quotes the log.
- Cellular data and GNSS: measurements of 2026-11-26 and 2026-11-27, listed on
  [Cellular data](user/cellular-4g.md) and [GNSS](user/gnss.md) (lab notes, not published).
- The watchdog: on a card built from the repositories, 2026-11-28, systemd reported "Watchdog
  running with a hardware timeout of 16s" and held `/dev/watchdog0`. The setting before that,
  300 s, could not be programmed - the SoC's watchdog counts at most 16 s - and left the board
  with no watchdog at all ("Failed to set watchdog hardware timeout to 5min: Invalid argument").
  The setting is `system.conf.d/10-watchdog.conf` in the board repository (lab notes, not
  published, for the measurements).

## Not verified

- No release image artefact exists yet, so no page here has been walked through on a card flashed
  from a release. Pages that describe the image take that from the image builder's code and mark
  it as unverified on hardware.
- States in the table above were measured on lab cards: most on lab builds of kernel 7.3.5 in
  November 2026, cellular data and GNSS on the packaged kernel 7.3.5-r01.4. None was measured on a
  release tuple.
