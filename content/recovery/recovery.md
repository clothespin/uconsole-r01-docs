# Recovery

**Audience:** user. The board doesn't boot or boots to something you can't use, you need it back.

## Before you declare it dead

Don't trust reachability. A board that's up but without an address is indistinguishable from a dead board from a ping - this project has made that mistake more than once (pinging a remembered address and saying "card is down"). Check in this order:

1. **Is the panel lit?** Power LED on but no panel is either a boot failure or a backlight/display failure (indistinguishable from outside).
2. **Does it enumerate over USB?** Console is a USB gadget, look for a new `ttyACM` on your machine. It will be numbered differently between re-enumerations - find it:

   ```sh
   ls /dev/ttyACM*        # or: ls -l /dev/serial/by-id/
   ```

3. **Only then** look for it on the network (look it up by name, not from memory).

## The recovery contract

**What's in the repos today.** Only half of this contract is in the repos the image is built from. The bootloader's half is: if p3 has a known-good device tree (`uconsole-r01-good.dtb`) and there's no OK marker then `boot.scr` will boot with that device tree instead of the shipped one. The Linux half is a hook that writes/clears markers and maintains the known-good device tree. That's a lab script only, neither the image builder nor the overlay includes it. The image doesn't have a `uconsole-r01-good.dtb`. There won't be a marker written and no rollback on an image built from those repos as-is. Measurements below are from lab cards with the hook.

Bootloader reads a set of **marker files in the root of p2** (small vfat partition). They're files not a state database because the bootloader can write files but not delete them (they're removed from Linux after a successful boot):

| marker | written by | meaning |
|---|---|---|
| `r01-ML-OK.txt` | successful-boot hook (last step) | "Previous boot reached userspace and was judged good - the shipped device tree may be used" |
| `r01-dtb-ROLLED-BACK.txt` | bootloader (when it boots known-good device tree) | "This boot used the fallback - don't promote the shipped one" |

If a known-good device tree is in p3 and there's no `r01-ML-OK.txt`, the bootloader will load the known-good device tree and write the rollback marker. The hook will either maintain the fallback (shipped device tree byte-identical to known-good - retry will loop) or, if the shipped device tree has changed, clear the rollback marker, re-arm the OK marker and allow exactly one retry.

Markers are trusted by presence only (FAT timestamps in the bootloader are fake, there's no order to read).

## Un-pin a rolled-back device tree

If you have a card with the hook and a boot rolled back (`r01-dtb-ROLLED-BACK.txt` on p2) and you've installed a fixed device tree:

```sh
# either: install the fixed tree and reboot — it is retried once automatically
# or: un-pin by hand
mount -o remount,rw /p2 && : > /p2/r01-ML-OK.txt && rm -f /p2/r01-dtb-ROLLED-BACK.txt
```

Commands assume p2 is mounted at `/p2` (lab cards did that by lab script; it's not part of the image). **Neither the image builder nor the overlay mounts p2.** The image doesn't boot with an initramfs; the one entry in `/etc/fstab` (p3 as `/boot`) isn't mounted at boot. The first-boot unit mounts p2 to a temporary dir and unmounts it. Mount p2 yourself, read-write (vfat partition, `R01_EFI`), use that path instead of `/p2`.

If p2 is already mounted read-only `mount -o rw` will silently fail with "source write-protected". Only `mount -o remount,rw` works.

## Replacing a kernel from a card reader

If the board doesn't reach userspace at all then recovery means card in a reader (there's no network path to a board that doesn't boot):

- Kernel, device tree and `boot.scr` are on **p3** (ext4). Mount it on your machine, replace the file, unmount cleanly.
- p2 and p3 are both small and both required. Don't reformat either. A reflash of the full image always results in a clean marker state (image's p2 is built empty and the write will replace the whole partition).
- If you want to modify anything on p2 from Linux on the device, mount it read-write first (previous section - the image doesn't mount it).

## Blanket recovery: reflash

If in doubt, re-flash ([Flash the image](../user/install.md)). It'll cost you your data (and nothing else) because partitions are built from the image (including markers) and the vendor boot region (first 32 MiB) will be written back byte-for-byte from the same image.

Have a copy of the image you flashed. Without it "reflash" = "find the right release again".

## Watchdog: where it recovers you

Watchdog exists so that a wedged userspace resets the board rather than staying wedged. Twice, lab cards running with nothing feeding it stayed wedged (kernel up, no userspace) until recovered manually.

The image arms the SoC's own watchdog with a 16s timeout (running and rebooting). It's the max it can count. A larger value was tried first to prevent a single slow core resetting in the middle of a long upgrade but systemd won't arm a timeout the hardware doesn't have (with 300s the board had no watchdog). systemd pets it every 8s from its own event loop (upgrades, `fsck` and builds run in other processes), so a reset means systemd itself made no progress for 16s, not that the core was busy.

This doesn't recover from a wedged **kernel** (board will reboot or stay stuck). If the board spontaneously reboots repeatedly then suspect the boot path not the watchdog.

## Evidence

- Bootloader half of the contract, marker names, and condition for rollback: `parts/boot.cmd` in image repo.
- Whole contract with one-retry branch: measured on lab card 2026-11-20 with lab hook script. Lab selftest that day reports known-good marker present, no rollback pending.
- Presence-only markers (bootloader's FAT timestamps fake) and "source write-protected" on `mount -o rw` of mounted p2: observed on lab cards.
- No initramfs: comments in `parts/cmdline`, `parts/boot.cmd` (boots kernel w/o ramdisk). The single `/etc/fstab` entry: `fstab` in overlay image is built from. First-boot unit's mount of p2: `parts/firstboot/uconsole-firstboot.sh`.
- p2 built empty, kernel/device tree/`boot.scr` in p3: `scripts/make-image.sh`
- USB console node renumbering: measured 2026-11-20. After re-enumeration console was `ttyACM1`; reader hard-coded to `ttyACM0` failed with `FileNotFoundError`.
- "Stale address indistinguishable from dead board": ping to remembered address showed 100% loss and no ARP entry, board was up on a different address. Misread as dead board multiple times.
- 16s watchdog on card built from repos 2026-11-28: "Watchdog running with a hardware timeout of 16s", `/dev/watchdog0` held by PID 1 (after boot, after `daemon-reexec`); 3 reboots recorded on USB console, all finishing final phase in <2s. Earlier 300s: "Failed to set watchdog hardware timeout to 5min: Invalid argument", no process holding device. The 2026-11-23/24 hangs: comments in `system.conf.d/10-watchdog.conf` (board repo).

## Not verified

- **Rollback has never happened on an image built from the image builder + overlay as-is** (can't: hook and known-good tree missing from them - "What's in the repos today" above).
- Un-pin commands are what the lab hook prints; written for a card with p2 mounted at `/p2`. Manually mounting p2 on an image that doesn't mount it: untested.
- No rescue shell or alternate device tree in the release yet; image has one kernel and one tree. If a release kernel doesn't boot then card reader is the only path (deliberate, unmitigated).
- Recovering a board where the USB console won't enumerate at all: untested beyond reflash.
- Watchdog resetting wedged board: never provoked, no capture.
