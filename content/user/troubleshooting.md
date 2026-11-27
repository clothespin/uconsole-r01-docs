# Troubleshooting

**Audience:** user. Something is not working and you want the shortest path to knowing why.

Each entry is a symptom, the fastest check, and what it usually is. These are curated from the
project's trap log, which keeps its numbering for ever (`docs/07-traps.md`); the number is given so a
report can name the same thing the notes do.

## The board looks dead

**Symptom:** nothing answers a ping.
**Check:** is the panel lit? Does a new `/dev/ttyACM*` appear when you plug in USB?
**What it is:** usually not a dead board. A board with no address looks identical to a dead one from
the network side; the original mistake in this project was pinging a remembered address, concluding
"the card is down", and pulling the card. Resolve the name or look at the USB console before
touching hardware.

## No console, but the board is powered

**Symptom:** the USB serial node you expect does not exist, or your reader cannot open it.
**Check:** `ls /dev/ttyACM*` (and `ls -l /dev/serial/by-id/`).
**What it is:** the gadget renumbers on re-enumeration. A tool hard-coded to `ttyACM0` fails with
`FileNotFoundError`, which reads as "the console is dead". Resolve the node each time.

## A page or service says the console is on `ttyS0`

**What it is:** this board's UART is not brought out and the kernel command line deliberately does
**not** list `console=ttyS0`. Listing it after `console=tty0` makes the serial port the primary
console, systemd grabs it, and `getty` never starts on the panel — which looks exactly like a hang.
If you are editing the command line, it lives in the device tree's `/chosen/bootargs`, not in
`boot.scr` and not in an `extlinux.conf` (a stray `extlinux.conf` also breaks the boot by sending
U-Boot down the distro-boot path).

## Wi-Fi: interface exists, nothing to connect to

**Symptom:** a fresh image has no network.
**Check:** `iwctl station wlan0 scan`.
**What it is:** intended. The image ships no profile; join an access point (see
[Wi-Fi and Bluetooth](wireless.md)). If `wlan0` itself is missing, the firmware files are the
problem — see [the three files](wireless.md#why-the-image-carries-firmware-files).

## Wi-Fi: `iwd` restarts and then the board reboots in a loop

**What it is:** the stock `rfkill-regulatory` drop-in makes `iwd` retry a regulatory-domain
request indefinitely. The image removes it. Do not add it back.

## Bluetooth adapter present, nothing pairs

**Check:** `btmgmt info` (not just `hci0`'s existence).
**What it is:** if `btmgmt` answers, the adapter works and the problem is the profile, the device, or
the audio route — see [Audio](audio.md) for "paired, no sound".

## 4G: the module is still on after a stop

**Check:** `lsusb | grep 1e0e` a minute after `r01-4g-off`.
**What it is:** it should be gone: `r01-4g-off` and `systemctl stop uconsole-4g.target` both power
the module down with a 4.5 s press of its power key. If it is still listed, use
`sudo r01-4g-power-cycle`. Note that `systemctl start uconsole-4g-power` does nothing when the unit
is already active; stop it first.

## 4G: `usb0` is missing, or has no address

**Check:** `r01-4g-status`, and the module's USB id in `lsusb`.
**What it is:** the stack needs the module in its RNDIS personality, `1e0e:9011`. A new module
arrives as `1e0e:9001`; `uconsole-4g-assist` switches it at the start of the stack, and the link
watchdog does the same if it finds one later, so this cures itself within a minute or two. With
`1e0e:9011` and still no lease: registration on the network takes 30-60 s, and the watchdog
restarts the data unit once a minute until the lease is there. No SIM, or a SIM without service,
looks the same from here.

## 4G: IPv6 works and IPv4 does not

**What it is:** not seen with the SIM this was tested with, where the module shares a native IPv4
connection. It is what a SIM whose only connection is IPv6-only would look like, and this image has
no translator for that case. See [Cellular data](cellular-4g.md).

## GNSS: no satellites

**Check:** `r01-gnss-status`, and `cat /run/uconsole-4g/gnss-state`.
**What it is:** `no-sats` or `weak` means the receiver is running and hearing little, which with a
poor antenna is the normal state indoors. Check that assistance is getting through:
`journalctl -u uconsole-4g-gps -u uconsole-4g-assist` shows the assisted start (`AT+CGPS=1,2`) and
any orbit-file injection. Without a SIM, and before the first fix, there is nothing to seed the
search with and it can take a long time under open sky. See [GNSS](gnss.md).

## GNSS: the stream stops about 50 minutes after it started

**What it is:** the modem switches its GNSS engine off 3000 s after starting it, and it cannot be
started again without a power cycle. The watcher avoids this by stopping the engine shortly before
that moment and starting it shortly after, at the price of about 50 s without a stream. If the
state is `no-stream` for more than a few minutes, the recovery unit power-cycles the module by
itself; by hand it is `sudo r01-4g-power-cycle`, or `r01-4g-off` and `r01-4g-on`.

## GNSS: two programs, no data

**What it is:** two readers on one serial port share its data unpredictably. `gpsd` owns the
receiver's port (`/dev/sim7600/nmea`); use gpsd clients (`cgps`, `gpspipe`) rather than opening the
port. The port is never a `ttyUSB` number: those have moved between functions more than once.

## Audio: the test "passes" and the speaker is silent

**Check:** `alsamixer` — Headphone and DAC.
**What it is:** the default levels are far too quiet (Headphone −24 dB, DAC −20.88 dB in the generic
initialisation). Raise them; see [Audio](audio.md). A scripted tone that exits cleanly proves PCM and
DMA, not sound.

## Suspend: resume leaves the network dead

**What it is:** the SDIO card does not survive suspend. A resume hook resets the controller so the
network comes back about 13 s after resume — but it only runs when systemd performs the suspend, so
`rtcwake -m mem` always tests the broken path (trap #125). See [Suspend](suspend.md).

## A program dies with `Illegal instruction` (exit 132)

**What it is:** some prebuilt riscv64 binaries are compiled assuming instructions this core does not
implement (`fence.tso` is the one this project hit; `node` dies on it). There is no local
configuration fix: use a build compiled for this CPU, or build the program from source. If you are
packaging, check that the package's build flags do not assume extensions the D1 lacks (`rv64imafdc`,
no vector).

## "I removed the module, so it must be unloaded"

**What it is:** there is no module tree on this image; nothing can be unloaded or reloaded (trap
#124). Any driver change means a new kernel.

## Something wants telnet

**What it is:** the telnet fallback no longer exists and must not come back. It existed because the
vendor kernel could not run sshd; on this kernel SSH works. It was a cleartext, unauthenticated root
shell on the LAN (trap #98).

## Evidence

- Stale address vs dead board, and the USB node renumbering: `docs/06-access.md`,
  `docs/02-boot-chain.md`, and the "stale address" trap in `docs/07-traps.md`.
- `console=ttyS0` reasoning, `extlinux.conf`, and `/chosen/bootargs`: `docs/02-boot-chain.md`.
- `rfkill-regulatory` drop-in: `docs/05-device-runtime.md`.
- 4G: the two USB personalities, the stop behaviour ("`stop` really does power the module off") and
  the data path without a translator — `docs/12-4g-modem.md`, `docs/07-traps.md` #151.
- GNSS: the 3000 s engine limit, assistance, the two-reader limit — `docs/13-gps-gnss.md`,
  `docs/07-traps.md` #114, #144 and #154.
- Audio levels: `evidence/battery-audio-mainline/` (`audio-mixer-initial-84.txt`,
  `speaker-tone-84.txt`).
- Suspend hook and `rtcwake`: `docs/14-battery-runtime.md`, `docs/07-traps.md` #125.
- No module tree: `docs/07-traps.md` #124 ("There is no module tree: nothing can be unloaded or
  reloaded").
- Telnet removal as a security decision: `docs/07-traps.md` #98, `docs/06-access.md`.
- Never assert behaviour you have not printed: `docs/07-traps.md` #1 — the rule this whole book is
  built on.

Captures are held privately; the trap texts and the measurements quoted are from the lab documents
named above.

## Not verified

- The `fence.tso` entry names the one program (`node`) that has been observed dying; **the full set
  of affected binaries is unknown**, and no package-by-package audit exists.
- Several entries describe the release image's intended behaviour (no profile, no telnet, no module
  tree) that has been measured on lab images rather than on a release card.
- Recovering from a wedge of the GNSS engine is measured; recovering from a wedge of the Wi-Fi
  firmware is not — that case has only ever been resolved by power cycling.
