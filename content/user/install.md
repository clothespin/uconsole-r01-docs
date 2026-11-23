# Flash the image

**Audience:** user. You have a uConsole R-01, a microSD card and a card reader. You do not build
anything.

## What you need

- A microSD card large enough for the released image, plus its growth to the rest of the card on
  first boot (the root filesystem is grown to fill the card, so a bigger card is used, not wasted).
- A card reader on your own machine. The uConsole cannot flash itself.
- A 5 V USB-C supply for the first boot.
- The released image file and its published `sha256`.

## What the image contains

The layout is the stock ClockworkPi geometry, kept because the vendor's bootloader scans for its
boot partition there:

| region | size | filesystem | role |
|---|---|---|---|
| raw sectors 0–8191 | 4 MiB | — | protected; the loader is read from byte 8192, so **partition 1 does not exist** |
| bytes 8192 – 32 MiB | 28 MiB | — | vendor boot chain: boot0, OpenSBI, U-Boot (see [Licence position](../support/licence.md)) |
| p2, `R01_EFI` | 122 MiB | vfat | marker channel the bootloader reads and writes (see [Recovery](../recovery/recovery.md)) |
| p3, `R01_BOOT` | 489 MiB | ext4 | everything the boot chain reads: kernel, device tree, `boot.scr` |
| p4, `R01_ROOT` | rest of the card | ext4 | the root filesystem |

Two consequences worth knowing before you start:

- **The first 32 MiB are not spare space.** Writing a partition table over them, or restoring a
  "boot partition" backup into them, produces a board that does not enumerate its display at all.
  Write the whole image, at offset zero, and nothing else.
- **There is no `extlinux.conf` on p3 and there must not be.** The vendor U-Boot prefers the
  distro-boot path when it finds one, and that path skips `boot.scr`, which is what loads the
  kernel and the device tree.

## Write it

Write the `.img` (or the decompressed `.img.xz`) as a whole-disk image, not as a file copied onto a
FAT partition:

```sh
xz -dc uconsole-r01-<release>.img.xz | sudo dd of=/dev/sdX bs=4M conv=fsync status=progress
sync
```

`/dev/sdX` is the card — check with `lsblk` first; the command is destructive and the wrong target
is unrecoverable.

## Verify the write, then verify it again on the card

A finished `dd` is not a written card. Compare the card's contents against the published image:

```sh
sha256sum uconsole-r01-<release>.img
sudo dd if=/dev/sdX bs=4M count=<image size in 4 MiB blocks> | sha256sum
```

The two hashes must match. If they do not, the card is bad or the reader is; re-flash before
booting rather than debugging a mismatch on the device. A truncated transfer of a kernel is
indistinguishable from a kernel that does not boot — that sentence is in this project's notes
because it happened.

## Before the first boot

- Leave an `authorized_keys` file in the root of **p2** if you want SSH access before you have
  typed anything. The first-boot unit installs it and deletes it. If you skip it, you set a root
  password on the panel console instead — see [First boot](first-boot.md).
- Leave a `r01-firstboot.conf` in the root of p2 if you want the hostname and timezone set for you.
- Do not leave anything else on p2. It is the bootloader's marker channel.

## If it does not boot

[Recovery](../recovery/recovery.md) covers the board that never reaches a login, including what the
bootloader's marker files on p2 do and how to replace a kernel from a card reader.

## Evidence

- Partition geometry and the "p1 does not exist" rule: the image contract
  (`docs/design-image.md` §1), which cites `scripts/assemble_image.sh:10-14`.
- `extlinux.conf` must be absent: `docs/02-boot-chain.md` (the distro-boot path skips `boot.scr`).
- Kernel/device-tree/boot.scr placement on p3: `docs/02-boot-chain.md`, `docs/06-access.md`.
- First-boot units and the `authorized_keys` / `r01-firstboot.conf` contract:
  `docs/design-image.md` §4.
- Read-back-hash rule: the image contract's "an image is declared good when" list, item 3.

Capture files are held privately; the quoted lines above are from those documents, which record the
measurements they cite.

## Not verified

- **No release image exists yet.** No step on this page has been walked through on a card flashed
  from a release; the layout and the first-boot contract are those the image is being built to, and
  the flashing procedure itself was exercised only with lab-built images.
- The published `sha256` is a placeholder until the release artefacts are published (see `TODO.md`).
- Writing from Windows or macOS with a graphical flasher: expected to work for a whole-disk image,
  never tried by this project.
