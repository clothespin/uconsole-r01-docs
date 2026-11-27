# First boot

**Audience:** user. You have flashed the card, you have not booted it yet.

No image has been published ([Flash the image](install.md)). This page says what the image
builder's code does today, and what has been decided for the first release but is in no image
yet. It keeps the two apart.

## What runs once

The image builder installs two once-only units (`parts/firstboot/` in the image repository). Each
is gated by a marker file:

| unit | runs when | what it does |
|---|---|---|
| `uconsole-firstboot.service` | `/root/.firstboot-done` does not exist | applies two optional files from p2, then creates the marker |
| `uconsole-grow-rootfs.service` | `/etc/uconsole-r01/grow-rootfs` exists and `/root/.rootfs-grown` does not | grows p4 and its filesystem to the end of the card, then creates the marker |

Delete a marker and its unit runs again at the next boot.

### The two files on p2

`uconsole-firstboot.service` is ordered before `sshd`. It mounts p2 on a temporary directory and
looks in its root for:

- **`authorized_keys`**: installed as `/root/.ssh/authorized_keys` (mode 600), then deleted from
  p2.
- **`r01-firstboot.conf`**: two optional lines, `HOSTNAME=<name>` and `TIMEZONE=<Region/City>`.
  The file is read, never executed. A hostname has to be letters, digits and hyphens, at most
  63 characters, not starting with a hyphen. A timezone has to exist under
  `/usr/share/zoneinfo/`. A value that fails its check is ignored, with a line in the journal.

It then unmounts p2 and creates `/root/.firstboot-done`. If p2 cannot be mounted read-write the
unit fails and writes no marker, so it tries again at the next boot instead of losing the key.

### Growing the root partition is opt-in

The root partition keeps the size it has in the image, whatever the size of the card, until you
ask:

```sh
sudo touch /etc/uconsole-r01/grow-rootfs
sudo systemctl start uconsole-grow-rootfs
```

Growing was automatic until 2026-11-24, when an earlier version of the script rewrote the
partition table of a card that was already grown and left it unbootable. The script now does
nothing when it cannot read a value it needs, never rewrites an entry that would not get larger,
and fails loudly if the table no longer holds its three partitions afterwards. After a successful
run `/root/.rootfs-grown` exists and the unit does not run again.

## Logging in

**Decided, and in no image yet:** the image will have two accounts, `root` and `cpi`. Each will
have a default password that is already expired, so the first login with either one makes you
set a new password. The defaults will be stated in the release notes of the image. They are not
printed here.

**Today:** no image does this. The cards used in the lab had their passwords set when the card
was built, and the image builder's own checks still enforce the rule this decision replaces: a
locked root password and no `cpi` account.

A login prompt is offered in three places:

1. **On the panel**, with the built-in keyboard. A second text login is enabled on `tty2`, in
   case the first shows nothing.
2. **Over USB.** The board presents a serial console to a connected computer, where it appears as
   a `ttyACM` device, and a login runs on it. [Recovery](../recovery/recovery.md) has how to find
   the node.
3. **Over SSH**, once the board is on a network.

To use SSH with a key instead of a password, leave `authorized_keys` on p2 as described above.

Expect to wait for the prompt: on the lab card `systemd-analyze` reported 1 min 7 s for a boot.

## SSH

- **The image builder does not enable `sshd` itself.** It enables the two units above and the two
  extra logins. `sshd` is left to the base root filesystem the image is built on, and the
  builder's verifier fails an image whose base does not enable `sshd`, `iwd`, `systemd-networkd`
  and `systemd-timesyncd`. No public base root filesystem exists yet. On the lab cards `sshd` is
  enabled and running.
- **No host key ships.** The builder deletes every `/etc/ssh/ssh_host_*` file from the image, and
  its verifier fails an image that has one. A shared private host key would let anyone intercept
  every box built from the same image.
- **Making the keys is left to the card.** The root filesystem the lab cards are built on carries
  the OpenSSH package's own key-generation unit, which `sshd.service` pulls in and which runs
  `ssh-keygen -A` when a host key is missing. The image repository also holds a unit of its own
  for this, `ssh-host-keys.service`, but the builder does not install it.
- The builder raises `sshd`'s start timeout to 180 s, because on this single 1 GHz core the first
  start overran the default while keys were still being generated.

If you clone a card after its first boot instead of flashing the image, the clone carries the
original's host keys.

## Wi-Fi

The image ships **no Wi-Fi profile**, so a fresh card comes up with no network. Join an access point
from the panel console:

```sh
iwctl
  station wlan0 scan
  station wlan0 get-networks
  station wlan0 connect <SSID>
  exit
```

`iwd` joins the network and `systemd-networkd` configures the address. Without a profile the
interface exists but has no address. That is a normal fresh-image state, not a fault.

## What is deliberately off

The 4G modem and everything GNSS-related are installed but **not enabled**, and the battery logger
is not enabled either. Nothing touches the modem at boot, so there is no `usb0` and no running
`gpsd`. Turn the stack on with `r01-4g-on` (see [Cellular data](cellular-4g.md)) or by enabling
`uconsole-4g.target`.

This is checked, not assumed: the image builder stops if any of those units is enabled in the
image it has just assembled, and its verifier reads the same list back out of the built file.

## Check the machine yourself

`uconsole-status` prints one screen that answers "did the hardware come up?": battery, display,
Wi-Fi, Bluetooth, 4G, GNSS, storage and failed units. It runs by itself at an interactive `root`
login.

A selftest, `uconsole-selftest`, is planned and **not built**. The image installs its unit,
disabled, and the unit does not start while the program is missing.

Set the timezone and hostname from p2 with `r01-firstboot.conf`, or by hand:

```sh
timedatectl set-timezone <Region/City>
hostnamectl set-hostname <name>
```

Do not trust the clock until the network has answered. The SoC has a clock (`rtc0`, the one whose
alarm wakes the board from [suspend](suspend.md)), but on the lab card it was found eight days
behind before time synchronisation corrected it.

## Evidence

- The two first-boot units, their conditions and what their scripts do: `parts/firstboot/` in the
  image repository. The 2026-11-24 incident behind the opt-in is recorded in the comments of
  `uconsole-grow-rootfs` and its unit.
- Which units the builder enables and which must stay off: `parts/units.sh`. The build stops on
  an enabled 4G, GNSS, battery or selftest unit in `scripts/make-image.sh`, and
  `scripts/verify-image.sh` has the matching row, and the row for the units the base root
  filesystem has to enable.
- Host keys deleted at build, and the 180 s `sshd` timeout with its reason:
  `scripts/make-image.sh`. That a reflashed card comes up with new host keys is noted in the
  comments of `scripts/build-rootfs-extras.sh`.
- The locked-root and no-`cpi` checks that the password decision will replace:
  `scripts/verify-image.sh`.
- `uconsole-selftest` not built: the comment in `parts/selftest/uconsole-selftest.service`.
- `uconsole-status`, its login hook, and the split between `iwd` and `systemd-networkd`: the
  files themselves, in the overlay the image is built from (`/usr/local/bin/uconsole-status`,
  `/etc/profile.d/00-uconsole-status.sh`, `/etc/iwd/main.conf`,
  `/etc/systemd/network/80-wlan.network`). `scripts/verify-image.sh` fails an image that lacks
  the status command, or that carries a stored Wi-Fi passphrase.
- The grow unit on hardware: lab acceptance runs of 2026-11-23, before growing became opt-in,
  recorded the marker file and a root filesystem larger than 44 GB (lab notes, not published).
- On the lab card: `sshd` active, the login on the USB console active, `uconsole-4g.target`
  disabled with no modem on USB, the status command exiting 0, no failed units. Acceptance run
  of 2026-11-27, 39 rows passed and none failed (lab notes, not published).
- Boot time: `systemd-analyze` on the lab card, 2026-11-20: 3.1 s in the kernel and 1 min 3.5 s
  in userspace (lab notes, not published).
- The clock: `rtc0` present on the lab card and equal to the wall clock after synchronisation,
  2026-11-20; found eight days behind before `systemd-timesyncd` stepped it (lab notes, not
  published).

## Not verified

- **Expired default passwords exist in no image.** Nothing on this page about them has been
  tried, including how an expired password behaves when a key from p2 is used for the first SSH
  login.
- `uconsole-firstboot.service` installing a key or applying `r01-firstboot.conf`: this book
  holds no capture of it. The script's own header says it was carried over from the lab and not
  tested again in the image repository.
- The opt-in path of `uconsole-grow-rootfs.service`: the captured runs are from before it became
  opt-in and before its script was hardened.
- The first generation of host keys on a card: no capture of that boot is held.
- Whether the kernel the image ships needs anything changed for `iwd` to start. The lab cards
  carry drop-ins for `iwd`, made while the board still ran the vendor's kernel, that are not in
  the overlay the image is built from.
- No image has been built on a public base root filesystem, so `sshd`, `iwd` and the network
  services being enabled is a property of the lab cards only.
