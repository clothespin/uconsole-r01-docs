# First boot

**Audience:** user. You have flashed the card, you have not booted it yet.

Images are published as nightly releases ([Flash the image](install.md)). One built from the project's repositories ran on the lab board on 2026-11-28, from a fresh card. This page says what such an image does, and what of it has been seen on the board.

## What runs once

The image builder installs two once-only units (`parts/firstboot/` in the Arch image repository). Each is gated by a marker file:

| unit | runs when | what it does |
|---|---|---|
| `uconsole-firstboot.service` | `/root/.firstboot-done` does not exist | applies what it finds on p2 (below), then creates the marker |
| `uconsole-grow-rootfs.service` | `/etc/uconsole-r01/grow-rootfs` exists and `/root/.rootfs-grown` does not | grows p4 and its filesystem to the end of the card, then creates the marker |

Delete a marker and its unit runs again at the next boot.

The root filesystem adds a third, `uconsole-pacman-keyring.service`: it makes pacman's keyring, with a master key of this card's own (the image ships none, or every card would share one). It runs in the background at the lowest priority and took about 4 minutes on the lab board, finishing well after the login prompt. pacman needs the keyring to check package signatures, so let it finish before the first `pacman -Syu`; `systemctl status uconsole-pacman-keyring` shows when it has. Switched off before then, the card starts the keyring over at the next boot.

### What it reads from p2

`uconsole-firstboot.service` is ordered before `sshd`. It mounts p2 on a temporary directory and looks in its root for:

- **`authorized_keys`**: installed as `/root/.ssh/authorized_keys` (mode 600), then deleted from p2.
- **`uconsole.txt`**: the settings file every image carries on p2 ([Settings](settings.md)). At the first boot this service applies its `hostname=` and `timezone=`; the console setting is read at every boot instead.
- **`r01-firstboot.conf`**: the older file, still read: `HOSTNAME=<name>` and `TIMEZONE=<Region/City>`. Where it and `uconsole.txt` both set a value, `uconsole.txt` wins. Both files are read, never executed. A hostname has to be letters, digits and hyphens, at most 63 characters, not starting with a hyphen. A timezone has to exist under `/usr/share/zoneinfo/`. A value that fails its check is ignored, with a line in the journal.

It then unmounts p2 and creates `/root/.firstboot-done`. If p2 cannot be mounted read-write the unit fails and writes no marker, so it tries again at the next boot instead of losing the key.

### Growing the root partition is opt-in

The root partition keeps the size it has in the image, whatever the size of the card, until you ask:

```sh
sudo touch /etc/uconsole-r01/grow-rootfs
sudo systemctl start uconsole-grow-rootfs
```

Growing was automatic until 2026-11-24, when an earlier version of the script rewrote the partition table of a card that was already grown and left it unbootable. The script now does nothing when it cannot read a value it needs, never rewrites an entry that would not get larger, and fails loudly if the table no longer holds its three partitions afterwards. After a successful run `/root/.rootfs-grown` exists and the unit does not run again.

## Logging in

The image has two accounts, `root` and `cpi`. Each has a default password that is already expired: the first login with either one makes you set a new password before anything else. The defaults are in `provision/accounts.conf` of the root filesystem repository (`uconsole-r01-rootfs-arch`) and will be repeated in the release notes of an image.

`cpi` is the administrator: it is in `wheel`, and `wheel` may use `sudo` without a password. `root` can log in on the panel and on the USB console; over SSH it can log in only with a key (next section).

**Do the first login on the device before you join a network you do not trust.** Until the passwords have been changed, the default one lets anyone who can reach the device's SSH port log in as `cpi`.

A login prompt is offered in three places:

1. **On the panel**, with the built-in keyboard. This is the kernel's own console, with a login on `tty1`; a second text login is on `tty2` (Ctrl+Alt+F2). `console=kmscon` in `uconsole.txt` puts kmscon on `tty1` instead ([Settings](settings.md)).
2. **Over USB.** The board presents a serial console to a connected computer, where it appears as a `ttyACM` device, and a login runs on it. [Recovery](../recovery/recovery.md) has how to find the node.
3. **Over SSH**, once the board is on a network.

Expect to wait about a minute for the prompt: a fresh card offered a login on its USB console 61s after the console appeared (2026-11-28).

## SSH

- **`sshd` is enabled**, by the provisioner that builds the root filesystem.
- **Root cannot log in with a password.** That is OpenSSH's default and the image leaves it alone. Log in as `cpi`, or give root a key by leaving `authorized_keys` on p2 as described above.
- **No host key ships.** The provisioner and the image builder each refuse an image that has one; a shared private host key would let anyone intercept every box built from the same image. The keys are made on the card's first boot by OpenSSH's own key-generation unit, which `sshd.service` pulls in.
- The builder raises `sshd`'s start timeout to 180 s, because on this single 1 GHz core the first start overran the default while keys were still being generated.

If you clone a card after its first boot instead of flashing the image, the clone carries the original's host keys.

## Wi-Fi

The image ships **no Wi-Fi profile**, so a fresh card comes up with no network. Join an access point from the panel console:

```sh
iwctl
  station wlan0 scan
  station wlan0 get-networks
  station wlan0 connect <SSID>
  exit
```

`iwd` joins the network and `systemd-networkd` configures the address. Without a profile the interface exists but has no address. That is a normal fresh-image state, not a fault.

## What is deliberately off

The 4G modem and everything GNSS-related are installed but **not enabled**, and the battery logger is not enabled either. Nothing touches the modem at boot, so there is no `usb0` and no running `gpsd`. Turn the stack on with `r01-4g-on` (see [Cellular data](cellular-4g.md)) or by enabling `uconsole-4g.target`.

This is checked, not assumed: the image builder stops if any of those units is enabled in the image it has just assembled, and its verifier reads the same list back out of the built file.

## Check the machine yourself

`uconsole-status` prints one screen that answers "did the hardware come up?": battery, display, Wi-Fi, Bluetooth, 4G, GNSS, storage and failed units. It runs by itself at an interactive `root` login.

A selftest, `uconsole-selftest`, is planned and **not built**. The image installs its unit, disabled, and the unit does not start while the program is missing.

Set the timezone and hostname before the first boot with `uconsole.txt` on p2 ([Settings](settings.md)), or by hand:

```sh
timedatectl set-timezone <Region/City>
hostnamectl set-hostname <name>
```

Do not trust the clock until the network has answered. The SoC has a clock (`rtc0`, the one whose alarm wakes the board from [suspend](suspend.md)), but on the lab card it was found eight days behind before time synchronisation corrected it.

## Evidence

- The two first-boot units, their conditions and what their scripts do: `parts/firstboot/` in the Arch image repository. The 2026-11-24 incident behind the opt-in is recorded in the comments of `uconsole-grow-rootfs` and its unit.
- Which units the builder enables and which must stay off: `parts/units.sh`. The build stops on an enabled 4G, GNSS, battery or selftest unit in `scripts/make-image.sh`, and `scripts/verify-image.sh` has the matching row, and the row for the units the base root filesystem has to enable.
- Host keys deleted at build, and the 180 s `sshd` timeout with its reason: `scripts/make-image.sh`.
- The two accounts, the expired passwords, `sshd` enabled and the refusal of an image in which root could log in over SSH with a password: `provision/provision.sh` and `scripts/check-rootfs.py` in the root filesystem repository. `scripts/verify-image.sh` in the Arch image repository has the matching rows, and one for an autologin.
- The image built on 2026-11-28 (not published), written to a fresh card with the Arch image repository's writer and booted on the lab board, 2026-11-28. The USB console offered a login 95 s after power-on; the first login as root was made to set a new password before anything else; `systemctl is-system-running` answered `running` with no failed unit; the first-boot unit had installed root's key from p2 and left its marker; four SSH host keys and a machine-id had been made on that boot; `sshd`, `iwd`, `systemd-networkd`, `systemd-resolved`, `systemd-timesyncd`, `bluetooth` and the logins on `tty1` and the USB console were active; with a Wi-Fi profile placed on the card it joined the network, and SSH as root with the key from p2 worked; the 4G module was off and `uconsole-4g.target` disabled. The lab's acceptance script on that card: 38 rows passed, none failed, including a full 4G on/off cycle with cellular data and a GNSS fix.
- The same card written again on 2026-11-28 with an image whose kernel was built by the kernel repository's CI (Arch's cross compiler, GCC 16.2.1) instead of on the build host with the vendor's GCC 8.1, the root filesystem otherwise the same 206 packages: the same first-boot results row for row, the 16 s watchdog armed, the running kernel naming GCC 16.2.1 and its `vmlinuz` byte-identical to the one in CI's package, and the acceptance script's 38 rows passed, none failed. Its first reboot, recorded on the USB console, remounted `/` read-only and restarted about a second into the final shutdown phase, and the next boot needed no journal recovery.
- The same image started in an emulator with its own kernel (QEMU's `virt` machine, the Arch image repository's `tests/qemu-boot.py`): a login prompt 27 s after power-on; the first login as root was made to set a new password before anything else; four SSH host keys and a machine-id existed that the image does not ship; `systemctl is-system-running` answered `running` with no failed unit; the first-boot unit had run and left its marker; `uconsole-4g.target` was disabled; `cpi` was in `wheel` with `sudo`.
- `uconsole-selftest` not built: the comment in `parts/selftest/uconsole-selftest.service`.
- `uconsole-status`, its login hook, and the split between `iwd` and `systemd-networkd`: the files themselves, in the overlay the image is built from (`/usr/local/bin/uconsole-status`, `/etc/profile.d/00-uconsole-status.sh`, `/etc/iwd/main.conf`, `/etc/systemd/network/80-wlan.network`). `scripts/verify-image.sh` fails an image that lacks the status command, or that carries a stored Wi-Fi passphrase.
- The grow unit on hardware: lab acceptance runs of 2026-11-23, before growing became opt-in, recorded the marker file and a root filesystem larger than 44 GB.
- On the lab card: `sshd` active, the login on the USB console active, `uconsole-4g.target` disabled with no modem on USB, the status command exiting 0, no failed units. Acceptance run on the lab board, 2026-11-27: 39 rows passed, none failed.
- The keyring in the background: a fresh card written from `nightly-20261128` (2026-11-28) offered a login 61s after its console appeared; "Startup finished" came after 4min 17s, 3min 27s of it `uconsole-pacman-keyring.service`, which was then a oneshot the boot waited for. With the unit as it is now, on the same card with its keyring removed: "Startup finished" after 52.5s (3.2s kernel, 49.3s userspace), the keyring complete 3min 53s after it started (183 keys); a run stopped after 30s left no `trustdb.gpg`, and the next start made the keyring whole.
- Boot time of the first boot of a fresh card, written from the image built on 2026-11-28: `systemd-analyze` reported 3.4s in the kernel and 57.4s in userspace ("= 1min 759ms"). On the lab card, 2026-11-20 (not a first boot): 3.1s in the kernel and 1min 3.5s in userspace.
- `iwd` without the drop-ins the lab cards carry (they switch off its sandboxing and were made while the board still ran the vendor's kernel; the image does not have them): with all three moved out of the way on the lab card, which runs the kernel this image ships, `iwd` restarted, the board was back on the network with an address about a second later, and `iwd` ran without a restart until they were put back (2026-11-28).
- The clock: `rtc0` present on the lab card and equal to the wall clock after synchronisation, 2026-11-20; found eight days behind before `systemd-timesyncd` stepped it.

## Not verified

- **One board.** Two images built from the repositories have run on the lab board, both from the same card written twice (Evidence); neither has run on any other uConsole.
- **The panel of a clean card.** The board run was driven over the USB cable; nobody has logged in with the built-in keyboard on a card built from the repositories, or looked at its console font.
- The first reboot of the first of those images left its root filesystem needing journal recovery at the next mount. Its journal stops 0.1 s after the reboot was requested. Four later reboots recorded on the USB console were clean, among them the first reboot of the card's second image, so the case is not reproduced. Not explained.
- How an expired password behaves when a key from p2 is used for the first SSH login. Expect to have to log in once interactively before a key alone gets you in.
- `uconsole-firstboot.service` applying `hostname=`/`timezone=` from `uconsole.txt` or `r01-firstboot.conf`: not tried on the board. The logic was exercised on the build host with stand-ins for the system commands (2026-12-02). Installing a key from p2 was seen on the board (Evidence).
- The opt-in path of `uconsole-grow-rootfs.service`: the captured runs are from before it became opt-in and before its script was hardened.
