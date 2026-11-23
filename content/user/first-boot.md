# First boot

**Audience:** user. You have flashed the card, you have not booted it yet.

## What happens, in order

The first boot is three once-only units, each gated by a marker file rather than by a state
database, because a marker file cannot be half-written:

| # | unit | gate | what it does |
|---|---|---|---|
| 1 | `uconsole-grow-rootfs.service` | `/root/.rootfs-grown` absent | grows p4 to the end of the card, then `resize2fs` |
| 2 | `ssh-host-keys.service` | `/etc/ssh/ssh_host_ed25519_key` absent | `ssh-keygen -A`, so every card gets its own host keys |
| 3 | `uconsole-firstboot.service` | `/root/.firstboot-done` absent | installs `/p2/authorized_keys` if present, applies `/p2/r01-firstboot.conf` (hostname, timezone) |

Order matters: the root filesystem has to be full size before anything writes logs to it.
All three are idempotent — delete the marker and the unit runs again.

Boot takes about half a minute to a login on the panel.

## Getting in the first time

The image ships **no password and no SSH host key**. Root's password field is locked. There are
exactly two ways in:

1. **On the panel.** The console is on the built-in display and the keyboard works. Type `passwd`
   at the login prompt and set a root password. There is no serial console on the case, so this is
   the path that always exists.
2. **Over the network, before you have typed anything.** Leave an `authorized_keys` file in the root
   of p2 before the first boot; the first-boot unit installs it once and deletes it. This is the only
   path that works before a password has been set.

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

`iwd` is the only network manager involved; its sandbox has to be relaxed on this kernel, which the
image's drop-in already does. Without a profile, the interface exists but has no address — that is a
normal fresh-image state, not a fault.

Host keys are generated on first boot for a reason: a shared private host key would let anyone
intercept every box built from the same image. If you cloned a card after a first boot instead of
flashing the image, the clone carries the original's host keys.

## What is deliberately off

The 4G modem and everything GNSS-related are installed but **not enabled**, and the battery logger
is not enabled either. Nothing touches the modem at boot, and `wwan0` and `gpsd` are absent. Turn
the stack on with `r01-4g-on` (see [Cellular data](cellular-4g.md)) or by enabling
`uconsole-4g.target`.

This is asserted, not assumed: the selftest's `quiescence` row checks that the target is not enabled
and that no 4G/GNSS unit is active.

## Check the machine yourself

```sh
sudo uconsole-selftest
```

It prints one line per capability with the output it judged, and exits non-zero if any row failed
or any applicable row needs a human. `PASS` proves only the row's own wording: the `lcd`
row proves the display pipeline is streaming, not that you can read the panel. Rows that need a
person (`kb-press`, `ms-move`, `lcd-visible`) stay open until someone is at the device.

Set your timezone and hostname from p2 if you left `r01-firstboot.conf`, or by hand:

```sh
timedatectl set-timezone Europe/Berlin
hostnamectl set-hostname uconsole
```

There is no RTC on this board, so the clock is wrong until the network answers; that is why time
synchronisation is part of what the image runs.

## Evidence

- The three first-boot units, their gates and their failure modes: the image contract
  (`docs/design-image.md` §4). The contract states that units 1 and 2 exist in the build today
  (`scripts/assemble_image.sh:120-168`) and that unit 3 is still to be written.
- No password hash, no `cpi` user, host keys generated on first boot, empty `machine-id`:
  `docs/design-image.md` §7.
- No Wi-Fi profile ships, and an absent profile is `SKIP` rather than `FAIL` in the selftest:
  `docs/design-image.md` §4 and §5 (`wifi` row).
- `iwd` sandbox relaxation and the missing network profile: `docs/05-device-runtime.md`.
- Selftest rows and their meaning: `docs/design-image.md` §5; the lab predecessor's raw output is
  in `evidence/boot-mainline-2026-11-20/` (35 PASS, 0 FAIL, 3 HUMAN, 10 INFO).
- `quiescence`/`secrets` assertions: `docs/design-image.md` §5.

Captures are held privately; the quoted rows are from the lab audit capture named above.

## Not verified

- **`uconsole-firstboot.service` is not written yet** (the image contract assigns it to the rootfs
  repository). Until it lands, `authorized_keys` and `r01-firstboot.conf` on p2 have no effect:
  set the root password on the panel console and set the hostname by hand.
- `uconsole-grow-rootfs.service` and `ssh-host-keys.service` exist in the build, but neither has
  been exercised from a released image — only from lab-built cards.
- The selftest binary and unit described here (`/usr/bin/uconsole-selftest`) are the target of the
  rootfs work; the rows quoted were produced by its lab predecessor, `diag/r01-selftest.sh`.
