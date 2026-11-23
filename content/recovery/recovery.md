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

The bootloader reads a few **marker files in the root of p2** (the small vfat partition). They are
files, not a state database, because the bootloader can write files but cannot delete them — every
deletion happens from Linux, after a boot that worked:

| marker | written by | meaning |
|---|---|---|
| `r01-ML-OK.txt` | the successful-boot hook, last step | "the previous boot reached userspace and was judged good; the shipped device tree may be used" |
| `r01-dtb-ROLLED-BACK.txt` | the bootloader, when it fell back to the known-good device tree | "this boot used the fallback — do not promote the shipped one" |

If `r01-ML-OK.txt` is absent, the bootloader loads the known-good device tree and writes the
rollback marker. The hook then either keeps the fallback (the shipped tree is byte-identical to the
known-good one, so retrying would loop) or, if the shipped tree has changed, clears the rollback
marker, re-arms the OK marker, and allows exactly one retry.

Markers are trusted by **presence only**. The FAT timestamps are fake, so no ordering can be read
from them.

## Un-pin a rolled-back device tree

If the selftest reports `dtb-fallback`, or you know a boot rolled back and you have installed a
fixed device tree:

```sh
# either: install the fixed tree and reboot — it is retried once automatically
# or: un-pin by hand
mount -o remount,rw /p2 && : > /p2/r01-ML-OK.txt && rm -f /p2/r01-dtb-ROLLED-BACK.txt
```

p2 is mounted read-only by the initramfs. `mount -o rw` on an already-mounted filesystem silently
fails with "source write-protected"; only `remount` works.

## Replace a kernel from a card reader

If the board does not reach userspace at all, recovery means the card in a reader — there is no
network path back to a board that does not boot.

- The kernel, the device tree and `boot.scr` live on **p3** (ext4). Mount it on your machine, replace
  the file, unmount cleanly.
- p2 and p3 are both small and both required; do not reformat either. A reflash of the full image is
  always a clean marker state, because the card writer clears stale markers before writing.
- If you are changing anything on p2 from Linux on the device, remount it read-write first:

  ```sh
  mount -o remount,rw /p2
  ```

## Blanket recovery: reflash

When in doubt, re-flash ([Flash the image](../user/install.md)). It costs you your data and nothing else:
the partitions are built from the image, markers included, and the vendor boot region in the first
32 MiB is written back byte-for-byte from the same image.

Keep a copy of the image you flashed. Without it, "reflash" becomes "find the right release again".

## Watchdog: the case where it recovers itself

systemd feeds `/dev/watchdog0` with a 16-second timeout, so a wedged userspace recovers by itself.
A wedged **kernel** does not: the board reboots or sits there, and the watchdog is not the tool for
that. If the board reboots spontaneously and repeatedly, suspect the boot path rather than the
watchdog.

## Evidence

- The marker names, who writes them, the rollback contract and the one-retry branch: the image
  contract (`docs/design-image.md` §6), which records it as measured on hardware 2026-11-20 in
  `diag/r01-mark-good.sh`.
- The `remount` failure mode ("source write-protected") and the un-pin commands: same section.
- Markers are presence-only because FAT times are fake: same section.
- USB console node renumbering, and resolving it with `ls /dev/ttyACM* | head -1`:
  `docs/06-access.md`, `docs/02-boot-chain.md`.
- "A stale address looks exactly like a dead board": `docs/07-traps.md` (the stale-address trap), and
  `AGENTS.md`'s environment rules, which were rewritten after two misdiagnoses.
- Watchdog feeding and the 16 s timeout: the selftest `wdt` row (`evidence/boot-mainline-2026-11-20/`,
  raw audit output) and the image contract §5.
- Kernel/device-tree/`boot.scr` placement on p3: `docs/02-boot-chain.md`.

Captures are held privately; the quoted rows are from the lab audit capture named above.

## Not verified

- The rollback contract is implemented and was exercised in the lab, but **not against a released
  image**: the release's device tree and markers have never been through a failed boot.
- No rescue shell or alternate device tree ships in the release yet (the lab has `diag/` variants;
  the release image carries one kernel and one tree). If a release kernel does not boot, the card
  reader is the only path — that limitation is deliberate and unmitigated.
- Recovering a board whose USB console does not enumerate at all has no tested procedure beyond
  reflashing.
