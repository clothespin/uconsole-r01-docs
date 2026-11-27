# Troubleshooting

**Audience:** user. Something is not working and you want the shortest path to knowing why.

Each entry is a symptom, the fastest check, and what it usually is. They are taken from the
project's lab notes, which are not published.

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
request indefinitely. The lab cards have it removed; nothing in the image builder or the overlay
removes it yet (see [Wi-Fi and Bluetooth](wireless.md)). Do not add it back.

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
`rtcwake -m mem` always tests the broken path. See [Suspend](suspend.md).

## A program dies with `Illegal instruction` (exit 132)

**What it is:** a binary compiled with an instruction this core does not implement. The one this
project hit is `fence.tso`: `node` died on it. The kernel the image ships emulates that
instruction, and with it `node` ran on the lab card, so an `Illegal instruction` on this image is
some other instruction. There is no local configuration fix for those: use a build compiled for
this CPU, or build the program from source. If you are packaging, check that the package's build
flags do not assume extensions the D1 lacks (`rv64imafdc`, no vector).

## "I removed the module, so it must be unloaded"

**What it is:** the drivers for this board's own hardware (Wi-Fi, Bluetooth, the display, the
modem's USB drivers) are built into the kernel, so they cannot be unloaded or reloaded, and
changing one means a new kernel. The lab kernel this was found on had no module tree at all. The
kernel package the image builder pins today does install one, for other drivers.

## Something wants telnet

**What it is:** the telnet fallback no longer exists and must not come back. It existed because the
vendor kernel could not run sshd; on this kernel SSH works. It was a cleartext, unauthenticated root
shell on the LAN. The image builder disables any telnet unit it finds in the image and stops if
one is still enabled.

## Evidence

- Stale address against dead board: a ping to a remembered address showed 100 % loss and no ARP
  entry while the board was up on another address (lab notes, not published).
- USB node renumbering: measured 2026-11-20. After a re-enumeration the console came back as
  `ttyACM1`, and a reader hard-coded to `ttyACM0` failed with `FileNotFoundError` (lab notes, not
  published).
- `console=ttyS0`, `/chosen/bootargs` and `extlinux.conf`: the comments in `parts/cmdline` and
  `parts/boot.cmd` in the image repository.
- `rfkill-regulatory` drop-in: an endless reboot cycle while the board ran the vendor's kernel,
  ended by removing the drop-in (lab notes, not published).
- 4G: an acceptance run on the lab card, 2026-11-27. With the stack up the module was in
  `1e0e:9011`, `usb0` had an IPv4 lease and a default route at metric 100, and a request forced
  over it returned 200; after `r01-4g-off` the module was gone from USB (lab notes, not
  published). The data path without a translator is on [Cellular data](cellular-4g.md).
- GNSS: the 3000 s engine limit and assistance: listed on [GNSS](gnss.md). Two readers on one
  port: with `gpsd` running, a second reader got nothing in one 5 s read and 182 sentences in
  another 6 s read, 2026-11-27 (lab notes, not published).
- Audio levels: the mixer as the generic initialisation left it, and a tone test that exited
  cleanly and was silent, lab card, 2026-11-20 (lab notes, not published).
- Suspend hook and `rtcwake`: one cycle with the hook, 2026-11-22; see [Suspend](suspend.md)
  (lab notes, not published).
- Built-in drivers: `config/r01.config` in the kernel repository. The lab kernel without a module
  tree: `modprobe` and `rmmod` failed with "module not found" during a Wi-Fi recovery on
  2026-11-22 (lab notes, not published).
- Telnet: the comments in `parts/units.sh` and `scripts/make-image.sh` in the image repository
  record what it was (`busybox telnetd` on port 2323, no credentials needed) and that it was
  removed from the lab card by hand on 2026-11-21. The same two files hold the build-time check.
- `Illegal instruction`: the first patch of the series makes the kernel emulate `fence.tso`, and
  its text describes the fault. Before it, `node` exited 132 on the lab card with the faulting
  address on a `fence.tso`; with it, `node -e 'console.log(6*7)'` printed 42 while the kernel
  logged the emulation (lab notes, not published).

## Not verified

- Only `fence.tso` is emulated, and `node` is the one program observed dying and then running.
  **Which other instructions prebuilt packages assume is unknown**, and no package-by-package
  audit exists.
- Several entries describe the release image's intended behaviour (no profile, no telnet) that has
  been measured on lab images rather than on a release card.
- The built-in-driver entry is read from the kernel configuration, not from an attempt to unload
  a driver on the kernel package the image builder pins today.
- Recovering from a wedge of the GNSS engine is measured; recovering from a wedge of the Wi-Fi
  firmware is not — that case has only ever been resolved by power cycling.
