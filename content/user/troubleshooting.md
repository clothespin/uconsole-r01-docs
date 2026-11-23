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

## 4G: `systemctl stop uconsole-4g.target` leaves the module on

**What it is:** known and recorded. The target's stop returns immediately; the power unit has
`RemainAfterExit=yes` and no `ExecStop`, so stopping the target does not remove power. Use
`r01-4g-off`, or `sudo r01-4g-power-cycle` for a hard cycle. Restarting
`uconsole-4g-power.service` alone does **not** power-cycle the module either.

## 4G: the module answers AT commands but never registers

**Check:** `r01-4g-status`, then the serving-system state.
**What it is:** registration takes roughly 30–60 s. Dialling before it completes fails with
`QMI protocol error (14): CallFailed` and `call end reason (3): generic-no-service`. The data unit
waits and retries; a hand-typed dial does not.

## 4G: `wwan0` transmits and never receives

**What it is:** the interface is not in raw-IP mode. `echo Y > /sys/class/net/wwan0/qmi/raw_ip`
with the link down. `r01-4g-status` prints the current state.

## 4G: IPv4 does not work, IPv6 does

**What it is:** expected on an IPv6-only APN without a CLAT. Check that `clatd` is running and that
`64:ff9b::/96` is routed at the modem. IPv4-only traffic needs the CLAT; see
[Cellular data](cellular-4g.md#ipv4-applications-464xlat).

## GNSS: no satellites

**Check:** `r01-gnss-check` (about 20 s).
**What it is:** read the verdict line. `engine on, hearing nothing` means the receiver is running and
the sky is empty — which on this board is usually the antenna, not the software. Make sure you are
reading the right port: NMEA is on `/dev/ttyUSB3`, **not** `ttyUSB1` as several recipes say, and it
appears only after `AT+CGPSINFOCFG=1,255` (trap #97). See [GNSS](gnss.md).

## GNSS: the engine runs but the stream has stopped for good

**What it is:** the engine can wedge: it answers `+CGPS: 1,1` and emits sentences once per second
while searching for nothing. Only genuine power removal clears it — `AT+CFUN=1,1`, a reset pulse and
a USB host reload were all tried. Use `sudo r01-4g-power-cycle`.

## GNSS: two programs, no data

**What it is:** NMEA is not broadcast to two readers on one tty (trap #114). One process owns the
port. Use the `r01-gnss-*` tools, which read through `gpsd` instead of opening the device.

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
- 4G: registration timing, raw-IP, CLAT — `docs/12-4g-modem.md`; the `RemainAfterExit`/no-`ExecStop`
  stop behaviour is measured there ("`stop` really does power the module off" contrasts with the
  target stop).
- GNSS: engine wedge, port `ttyUSB3`, two-reader limit — `docs/13-gps-gnss.md`,
  `docs/07-traps.md` #97 and #114.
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
