# Recovery

**Audience:** user. The board does not boot, or boots to something you cannot use, and you need it
back.

## First: is it actually dead?

Reachability is not the test. A board that is up but has no address looks exactly like a dead board
from a ping, and this project has concluded "the card is down" from a remembered address more than
once. Check in this order:

1. **Is the panel lit?** A dark panel with the power LED on is either a boot failure or a
   backlight/display failure — both look the same from outside.
2. **Does the board enumerate over USB?** The console is a USB gadget; look for a new
   `ttyACM` device on your machine. The node number **changes between re-enumerations**, so look it
   up rather than assuming:

   ```sh
   ls /dev/ttyACM*        # or: ls -l /dev/serial/by-id/
   ```

3. **Only then** look for it on the network, and look it up by name rather than from memory.

## The recovery contract

**What exists today.** Only half of this contract is in the repositories the image is built
from. The bootloader's half is: when p3 holds a known-good device tree, `uconsole-r01-good.dtb`,
and the OK marker is missing, `boot.scr` boots that tree instead of the shipped one. The Linux
half is a hook that writes and clears the markers and keeps the known-good copy. It exists only
as a lab script and is in neither the image builder nor the overlay, and the image ships no
`uconsole-r01-good.dtb`. On an image built from those repositories as they are, no marker is ever
written and no rollback happens. What follows was measured on lab cards that carried the hook.

The bootloader reads a few **marker files in the root of p2** (the small vfat partition). They are
files, not a state database, because the bootloader can write files but cannot delete them — every
deletion happens from Linux, after a boot that worked:

| marker | written by | meaning |
|---|---|---|
| `r01-ML-OK.txt` | the successful-boot hook, last step | "the previous boot reached userspace and was judged good; the shipped device tree may be used" |
| `r01-dtb-ROLLED-BACK.txt` | the bootloader, when it fell back to the known-good device tree | "this boot used the fallback — do not promote the shipped one" |

If a known-good device tree is on p3 and `r01-ML-OK.txt` is absent, the bootloader loads the
known-good tree and writes the rollback marker. The hook then either keeps the fallback (the
shipped tree is byte-identical to the known-good one, so retrying would loop) or, if the shipped
tree has changed, clears the rollback marker, re-arms the OK marker, and allows exactly one retry.

Markers are trusted by **presence only**. The FAT timestamps are fake, so no ordering can be read
from them.

## Un-pin a rolled-back device tree

On a card that carries the hook, if a boot rolled back (`r01-dtb-ROLLED-BACK.txt` is on p2) and
you have installed a fixed device tree:

```sh
# either: install the fixed tree and reboot — it is retried once automatically
# or: un-pin by hand
mount -o remount,rw /p2 && : > /p2/r01-ML-OK.txt && rm -f /p2/r01-dtb-ROLLED-BACK.txt
```

Those commands assume p2 is mounted at `/p2`, as it was on the lab cards, by lab scripts that are
not part of the image. **Nothing in the image builder or the overlay mounts p2.** The image boots
without an initramfs; its `/etc/fstab` has one entry, p3 as `/boot`, and that one is not mounted
at boot; the first-boot unit mounts p2 on a temporary directory and unmounts it again. So mount p2
yourself, read-write (it is the vfat partition labelled `R01_EFI`), and use that path in place of
`/p2`.

If p2 is already mounted read-only, `mount -o rw` silently fails with "source write-protected";
only `mount -o remount,rw` works.

## Replace a kernel from a card reader

If the board does not reach userspace at all, recovery means the card in a reader — there is no
network path back to a board that does not boot.

- The kernel, the device tree and `boot.scr` live on **p3** (ext4). Mount it on your machine, replace
  the file, unmount cleanly.
- p2 and p3 are both small and both required; do not reformat either. A reflash of the full image is
  always a clean marker state, because the image's p2 is built empty and the write replaces the
  whole partition.
- To change anything on p2 from Linux on the device, mount it read-write first (previous section:
  the image does not mount it for you).

## Blanket recovery: reflash

When in doubt, re-flash ([Flash the image](../user/install.md)). It costs you your data and nothing else:
the partitions are built from the image, markers included, and the vendor boot region in the first
32 MiB is written back byte-for-byte from the same image.

Keep a copy of the image you flashed. Without it, "reflash" becomes "find the right release again".

## Watchdog: the case where it recovers itself

The watchdog is there so that a wedged userspace resets the board instead of staying wedged. Lab
cards that ran with nothing feeding it twice sat with the kernel up and no userspace until
someone recovered them by hand.

The image arms the SoC's own watchdog with a 16-second timeout, for running and for rebooting.
That is the longest it can count. A longer value was tried first, to keep a single slow core from
being reset in the middle of a long upgrade, but systemd cannot program a timeout the hardware
does not have, and when asked to it arms nothing: with 300 s the board had no watchdog at all.
systemd pets it every 8 s from its own event loop, while upgrades, `fsck` and builds run in other
processes, so a reset means systemd itself made no progress for 16 s, not that the core was busy.

A wedged **kernel** does not recover this way: the board reboots or sits there, and the watchdog is
not the tool for that. If the board reboots spontaneously and repeatedly, suspect the boot path
rather than the watchdog.

## Evidence

- The bootloader's half of the contract, the marker names and the condition for a rollback:
  `parts/boot.cmd` in the image repository.
- The whole contract, with the one-retry branch: measured on a lab card on 2026-11-20 with the
  lab's hook script. The lab's selftest of that day reports the known-good marker present and no
  rollback pending (lab notes, not published).
- Markers are presence-only because the bootloader's FAT timestamps are fake, and the
  "source write-protected" failure of `mount -o rw` on a mounted p2: both observed on lab cards
  (lab notes, not published).
- No initramfs: the comments in `parts/cmdline`, and `parts/boot.cmd`, which boots the kernel
  with no ramdisk. The single `/etc/fstab` entry: the `fstab` in the overlay the image is built
  from. The first-boot unit's own mount of p2: `parts/firstboot/uconsole-firstboot.sh`.
- p2 built empty, and the kernel, device tree and `boot.scr` on p3: `scripts/make-image.sh`.
- USB console node renumbering: measured 2026-11-20. After a re-enumeration the console came back
  as `ttyACM1`, and a reader hard-coded to `ttyACM0` failed with `FileNotFoundError` (lab notes,
  not published).
- "A stale address looks exactly like a dead board": a ping to a remembered address showed
  100 % loss and no ARP entry while the board was up on another address. It was misread as a
  dead board more than once (lab notes, not published).
- The 16 s watchdog on a card built from the repositories, 2026-11-28: "Watchdog running with a
  hardware timeout of 16s", `/dev/watchdog0` held by PID 1, after boot and after `daemon-reexec`;
  three reboots recorded on the USB console, each finishing its final phase in under 2 s. With
  the earlier 300 s: "Failed to set watchdog hardware timeout to 5min: Invalid argument", and no
  process holding the device (lab notes, not published). The two hangs of 2026-11-23 and
  2026-11-24: the comments in `system.conf.d/10-watchdog.conf` in the board repository.

## Not verified

- **The rollback has never run on an image built from the image builder and the overlay as they
  are**, and cannot: the hook and the known-good tree are missing from them (see "What exists
  today" above).
- The un-pin commands are the ones the lab's hook prints, written for a card with p2 mounted at
  `/p2`. Mounting p2 by hand on an image that does not mount it has not been walked through.
- No rescue shell or alternate device tree ships in the release yet; the image carries one kernel
  and one tree. If a release kernel does not boot, the card reader is the only path — that
  limitation is deliberate and unmitigated.
- Recovering a board whose USB console does not enumerate at all has no tested procedure beyond
  reflashing.
- The watchdog resetting a wedged board: never provoked, so no capture of it exists.
