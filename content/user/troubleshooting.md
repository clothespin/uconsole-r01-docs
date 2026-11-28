# Troubleshooting

**Audience:** user. Something's not working and you want to know why quickly.

Symptom, fastest check, what it usually is. From the project's lab work.

## Board appears dead

**Symptom:** nothing answers a ping.
**Check:** panel lit? New `/dev/ttyACM*` on USB plug-in?
**What it is:** often not a dead board. A board with no address is indistinguishable from a dead board from the network side. The original error in this project was to ping a remembered address, assume "card is down" and pull the card. Resolve the name or look at the USB console first.

## No console, board powered

**Symptom:** expected USB serial node doesn't exist or reader can't open it.
**Check:** `ls /dev/ttyACM*` (`ls -l /dev/serial/by-id/`).
**What it is:** gadget renumbers on re-enumeration. Tools hard-coded to `ttyACM0` fail with `FileNotFoundError` and appear to be "console dead". Resolve the node each time.

## Page or service says console is `ttyS0`

**What it is:** the board's UART isn't brought out and the command line intentionally does **not** have `console=ttyS0`. If it does (after `console=tty0`) the serial port becomes the primary console, systemd claims it and `getty` never starts on the panel (looks like a hang). The command line is in the device tree's `/chosen/bootargs`, not `boot.scr`, and a stray `extlinux.conf` also breaks the boot by taking U-Boot down the distro boot path.

## Wi-Fi: interface there, nothing to connect to

**Symptom:** no network on fresh image.
**Check:** `iwctl station wlan0 scan`.
**What it is:** expected. No profile in the image; join an access point ([Wi-Fi and Bluetooth](wireless.md)). If `wlan0` itself is missing, it's the firmware files ([these three](wireless.md#why-the-image-carries-firmware-files)).

## Wi-Fi: `iwd` restarts, then the board reboots in a loop

**What it is:** stock `rfkill-regulatory` drop-in makes `iwd` retry a regulatory domain request endlessly. The lab cards have it removed; the image has no `iwd` drop-in at all - it runs Arch's `iwd` as packaged ([Wi-Fi and Bluetooth](wireless.md)). Don't add it back.

## Bluetooth adapter exists, nothing pairs

**Check:** `btmgmt info` (not just the existence of `hci0`).
**What it is:** if `btmgmt` works then the adapter works, it's the profile, device or audio path ([Audio](audio.md) for "paired but no sound").

## 4G: module still on after stop

**Check:** `lsusb | grep 1e0e` after `r01-4g-off` (after a minute).
**What it is:** shouldn't be there. `r01-4g-off` and `systemctl stop uconsole-4g.target` power the module down (4.5 s press of the power key). If it's still there, `sudo r01-4g-power-cycle`. `systemctl start uconsole-4g-power` won't do anything if the unit is already active - stop it first.

## 4G: `usb0` missing, or no address

**Check:** `r01-4g-status`; module's USB id from `lsusb`.
**What it is:** the stack wants the module's RNDIS personality (`1e0e:9011`). A fresh module will be `1e0e:9001`, `uconsole-4g-assist` switches it at stack start, and the link watchdog does the same if it finds one later. This cures itself in a minute or two. `1e0e:9011` but no lease: take 30-60 s to register on the network; watchdog restarts the data unit every minute until it gets a lease. No SIM, or no service on SIM, looks the same.

## 4G: IPv6 works but IPv4 doesn't

**What it is:** not seen on the SIM this was tested with (shares a native IPv4 connection). It's what a SIM with only an IPv6-only connection would look like; there's no translator for that case in this image. See [Cellular data](cellular-4g.md).

## GNSS: no satellites

**Check:** `r01-gnss-status`; `cat /run/uconsole-4g/gnss-state`.
**What it is:** `no-sats` or `weak` means the receiver is up and hearing little. That's the normal state with a poor antenna indoors. Check assistance is getting through: `journalctl -u uconsole-4g-gps -u uconsole-4g-assist` shows the assisted start (`AT+CGPS=1,2`) and any orbit file injection. Without a SIM and before the first fix there's nothing to seed the search with; can take a long time under open sky. See [GNSS](gnss.md).

## GNSS: stream stops ~50 min after it started

**What it is:** the modem turns the GNSS engine off 3000 s after it turns it on. It can't be restarted without a power cycle. The watcher prevents this by stopping the engine shortly before then and starting it shortly after (at the cost of ~50 s without a stream). If the state is `no-stream` for more than a few minutes, a recovery unit power cycles the module; manually it's `sudo r01-4g-power-cycle`, or `r01-4g-off` and `r01-4g-on`.

## GNSS: two programs, no data

**What it is:** two programs reading one serial port share its data unpredictably. `gpsd` owns the receiver's port (`/dev/sim7600/nmea`), so use its clients (`cgps`, `gpspipe`) rather than the port. It's never a `ttyUSB` number (those have moved between functions more than once).

## Audio: "passing" test is silent

**Check:** `alsamixer` (Headphone and DAC).
**What it is:** default levels are too low (Headphone -24 dB, DAC -20.88 dB in generic init). Raise them; see [Audio](audio.md). A scripted tone test that exits cleanly proves PCM and DMA, not sound.

## Suspend: resume with no network

**What it is:** the SDIO card doesn't resume; the resume hook resets the controller so the network comes back ~13 s after resume, but it only runs with a systemd suspend (`rtcwake -m mem` will always test the broken path). See [Suspend](suspend.md).

## Program exits with `Illegal instruction` (132)

**What it is:** it was compiled with an instruction this core doesn't implement. The one this project hit was `fence.tso` (`node` died on it). The kernel in this image emulates that instruction and `node` ran on the lab card, so it's some other instruction in this case. There's no local config to fix those: use a build that's been compiled for this CPU, or build the program yourself. If you're packaging, check the package's build flags don't assume extensions the D1 doesn't have (`rv64imafdc`, no vector).

## "I removed the module, it should be unloaded"

**What it is:** drivers for this board's own hardware (Wi-Fi, Bluetooth, display, the modem's USB drivers) are built into the kernel and can't be unloaded/reloaded (and changing them is a new kernel). The lab kernel this was found on didn't even have a module tree. The kernel package the image builder pins to today installs one (for other drivers).

## Something wants telnet

**What it is:** telnet fallback is gone and must not come back. It was there because the vendor kernel couldn't run sshd (it can here). It was a cleartext root shell without authentication on the LAN. The image builder disables any telnet units it finds in the image, and stops if one is still enabled.

## Evidence

- Stale address v. dead board: ping to remembered address showed 100% loss and no ARP entry, board running on a different address.
- USB node renumbering: measured 2026-11-20. After re-enumeration console node was `ttyACM1`; reader hard-coded to `ttyACM0` failed with `FileNotFoundError`.
- `console=ttyS0`, `/chosen/bootargs`, `extlinux.conf`: comments in `parts/cmdline`, `parts/boot.cmd` (image repo).
- `rfkill-regulatory` drop-in: endless reboot cycle while running vendor kernel; stopped by removing drop-in.
- 4G: acceptance run on lab card 2026-11-27: with stack up module in `1e0e:9011`, `usb0` had IPv4 lease, default route metric 100, request forced over it returned 200; after `r01-4g-off` module gone from USB. Data path without translator on [Cellular data](cellular-4g.md).
- GNSS: 3000 s engine limit, assistance: [GNSS](gnss.md). Two readers on one port: with `gpsd` running, second reader got nothing in 5s read and 182 sentences in another 6s read (2026-11-27).
- Audio levels: mixer as left by generic init, tone test that exited cleanly and was silent. Lab card 2026-11-20.
- Suspend hook, `rtcwake`: one cycle with hook 2026-11-22, [Suspend](suspend.md).
- Built-in drivers: `config/r01.config` (kernel repo). Lab kernel w/o module tree: `modprobe` and `rmmod` failed with "module not found" (Wi-Fi recovery, 2026-11-22).
- Telnet: comments in `parts/units.sh`, `scripts/make-image.sh` (image repo) record what it was (`busybox telnetd` port 2323, no credentials) and that it was removed manually from the lab card on 2026-11-21. Build-time check in the same two files.
- `Illegal instruction`: first patch of the series emulates `fence.tso` (text describes the fault). Before it, `node` exited 132 on the lab card (faulting address on `fence.tso`); with it, `node -e 'console.log(6*7)'` printed 42, kernel logged the emulation.

## Not verified

- Only `fence.tso` emulated, `node` is the only program seen dying and then running. **Unknown which other instructions prebuilt packages assume**; no package-by-package audit.
- Several entries describe intended behavior of the release image (no profile, no telnet) measured on lab images rather than a release card.
- Built-in drivers entry read from the kernel config, not from attempting to unload a driver on the kernel package the image builder pins today.
- GNSS engine wedged: recovered from, measured. Wi-Fi firmware wedged: unmeasured, power cycled every time so far.
