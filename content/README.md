# uConsole R-01: Arch Linux on the ClockworkPi uConsole

**Audience:** anyone who has the board, or is deciding whether to buy or flash one.

This book documents a mainline-kernel Arch Linux system for the ClockworkPi uConsole R-01
(Allwinner D1, single T-Head C906 core). It covers what works, how to flash and boot it, how the
board-specific hardware behaves (Wi-Fi, Bluetooth, 4G, GNSS, audio, battery, suspend), and how to
get out of a bad boot.

Every page carries two closing sections, `## Evidence` and `## Not verified`. The rule behind that
is the reason this book exists:

> **Every claim about the device comes from output that was actually seen.**

A claim whose capture is not in this repository names the capture and quotes the decisive line; the
raw files are held with the project's lab notes, which are not published yet. Nothing here is
asserted from memory, from a datasheet alone, or from an assumption that a datasheet implies
behaviour.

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
| suspend/resume | broken | `s2idle` resumes, then the Wi-Fi card is dead on the bus | whether suspend saves any current (never measured) |
| cellular data | verified | the module's own router (RNDIS): IPv4 lease and IPv6 `/64` on `usb0`, HTTP 200 over each; nothing is translated on the board | other carriers and SIMs; a SIM whose only connection is IPv6-only |
| GNSS | partial | with assistance data the engine acquires within seconds and reports 3D fixes; the 50-minute engine limit of the modem is handled | reception with a proper antenna (on the improvised one a fix was held about a quarter of the time); time to first fix |
| clean reboot | partial | repeated clean reboots observed on mainline | a stored boot_id pair per release |
| watchdog | verified | systemd feeds `/dev/watchdog0`, 16 s timeout | recovery from a kernel-level hang |
| package management | partial | pacman sync db, keyring, 204 packages | building every AUR package (some prebuilt binaries die of SIGILL) |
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

- Support states above: the lab selftest capture (`evidence/boot-mainline-2026-11-20/`, 35 PASS /
  0 FAIL / 3 HUMAN / 10 INFO), the audio and battery follow-up
  (`evidence/battery-audio-mainline/`), the GNSS sky captures (`evidence/gps-sky/`), the 4G
  captures (`evidence/4g-modem/`), the power sweep (`evidence/battery-runtime/sweep2.log`).
  Capture files are held privately; the decisive lines are quoted on the page that relies on them.

## Not verified

- No release image artefact exists yet, so no page here has been walked through on a card flashed
  from a release. Every page names the behaviour it inherits from the image contract and marks that
  inheritance as unverified.
- States in the table above were measured on the lab card (kernel 7.3.5 build #84/#89), not on a
  release tuple.
