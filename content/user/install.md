# Flash the image

**Audience:** user. You have a uConsole R-01 and a microSD card and a card reader.

## Where to get the image

Images are published on the `uconsole-r01-rootfs-arch` GitHub Releases page, in two kinds:

- **Release** - an image that has passed the project's acceptance tests on a uConsole. Start here if you want an image someone has run on the hardware, then update its packages with `pacman -Syu`. The kernel is not one of them yet: no package repository serves it, so a newer kernel comes with a newer image. The newest is always at **[github.com/clothespin/uconsole-r01-rootfs-arch/releases/latest](https://github.com/clothespin/uconsole-r01-rootfs-arch/releases/latest)**.
- **Pre-release** (`nightly-<date>`) - built every night from the `main` branches of every repo and the day's Arch RISC-V packages, checked by `verify-image.sh` and booted in QEMU, but not run on a uConsole. Start here for the newest packages and kernel. When kernel.org publishes a new stable kernel, the nightly moves to it by itself if the project's patches still apply and the image still boots in QEMU. Only the newest three nightlies are kept.

Both are listed at [github.com/clothespin/uconsole-r01-rootfs-arch/releases](https://github.com/clothespin/uconsole-r01-rootfs-arch/releases). Download `uconsole-r01-arch.img.xz` (the image) and `SHA256SUMS` (verification data). The release notes give the kernel package version, the package count, the `verify-image.sh` and QEMU boot results, and the commits of `uconsole-r01-rootfs-arch`, `uconsole-r01-kernel-arch`, `uconsole-r01-patches`, `uconsole-r01-board` and `uconsole-r01-image-arch` it was built from.

If you want to build the image yourself, read the Arch image repo's `README.md`. The kernel package is built from `uconsole-r01-kernel-arch`, the root filesystem is built from `uconsole-r01-rootfs-arch`, the board files from `uconsole-r01-board`, and the vendor boot region comes from the Arch image repo.

## What you need

- Image and `SHA256SUMS` files.
- A microSD card the same size as the image or larger. The default builder image is 4096 MiB. That is larger than a "4 GB" microSD card.
- A card reader on your computer. The commands on this page are for Linux.
- A 5V USB-C power supply for the first boot.

## What's in the image

The partitions are the same sizes and offsets as the standard ClockworkPi image, because the vendor's boot loader expects that partition table. Sectors are 512 bytes.

| Region | Size | Filesystem | What it's for |
| --- | --- | --- | --- |
| Sectors 0-8191 | 4 MiB | - | Protected. **Partition 1 does not exist.** Partition table at sector 0 |
| Byte 8192 to 32 MiB (sectors 16-65535) | 33546240 bytes, or 32 MiB - 8192 | - | Vendor boot loader: boot0, OpenSBI, U-Boot ([licensing](../support/license.md)). boot0 is read from byte 8192, so this region begins inside the protected one |
| p2 `R01_EFI` | Start sector 69632, 249856 sectors (122 MiB) | vfat | `uconsole.txt`, the settings file you can edit from any computer ([Settings](settings.md)), and the marker files the boot loader reads and writes ([recovery](../recovery/recovery.md)) |
| p3 `R01_BOOT` | Start sector 319488, 1001472 sectors (489 MiB) | ext4 | All boot files: kernel, device tree, `boot.scr` |
| p4 `R01_ROOT` | Start sector 1320960, up to 1 MiB before end of image | ext4 | Root filesystem |

Things to notice:

1. **The first 32 MiB isn't spare.** It's where the boot loader lives. It won't start the uConsole R-01 if there's anything else there. Write the entire image, to offset zero, and nothing else.
2. **There is no `extlinux.conf` on p3, and there must not be.** The vendor's U-Boot will look for `extlinux.conf` before `boot.scr`, and if it finds one it won't run `boot.scr` (which starts the kernel and device tree).

## Check your downloads

Where the image and the `SHA256SUMS` file are:

```sh
sha256sum -c SHA256SUMS --ignore-missing
```

`SHA256SUMS` also includes hashes of all other files in the release, and of the uncompressed image. The `--ignore-missing` option makes it only check the files you downloaded. Unpack the image, leaving the `.xz`:

```sh
xz -dk uconsole-r01-arch.img.xz
sha256sum -c SHA256SUMS --ignore-missing     # now checks uconsole-r01-arch.img too
```

## Write the image to the card

Write to the entire card (`/dev/sdX`), not to a partition or as a file on a partition:

```sh
sudo dd if=uconsole-r01-arch.img of=/dev/sdX bs=4M conv=fsync status=progress
sync
```

`/dev/sdX` is your card; check with `lsblk` first. This will overwrite everything on the card. There's no getting back from a bad `/dev/sdX`.

The Arch image repo also has a card writer (`scripts/write-image.sh`). It runs the same `dd` commands after checking the image against a `SHA256SUMS` file in the same directory:

```sh
scripts/write-image.sh --target /dev/sdX --image <image> --show
scripts/write-image.sh --target /dev/sdX --image <image> --expect-serial <serial> --yes
```

`--show` just prints what it'll write to, and quits. `--yes` and `--expect-serial` are both required for a real write. `--expect-serial` takes the target's own serial (udev `ID_SERIAL_SHORT`); with a USB card reader that is the reader's serial. Device names (like `/dev/sdX`) can be reassigned to other things. In this project, `/dev/sdX` was reassigned to another USB device, and that device got overwritten. The writer will also clear out the card's previous contents - partition tables and filesystem signatures. If a reused card had a GPT partition table, a copy is stored in its last sector. That's far beyond the end of the image.

## Verify the write

A completed `dd` is not a complete image. Read the image back off the card and compare the checksum:

```sh
IMG="uconsole-r01-arch.img"
sha256sum "$IMG"
sudo blockdev --flushbufs /dev/sdX
sudo head -c "$(stat -c %s "$IMG")" /dev/sdX | sha256sum
```

The `blockdev` command will drop any cached version of `/dev/sdX` on your system. The second checksum is of the data that's actually on the card. They must match. If they don't, the card or the card reader is bad. Rewriting the card is better than trying to debug a bad checksum on the device. `write-image.sh` does a readback over the whole image because a 40KiB range was written 64KiB away from the correct offset with no I/O error on 2026-11-24, and comparing the first MiB of the image didn't find the mismatch.

## Before first boot

The little vfat partition p2 is labelled `R01_EFI`. If you want SSH access with a key, or the hostname and timezone set for you, mount it on your machine and put one or both of these files in its root:

* `authorized_keys` will enable SSH logins with that public key. First-boot will install it for root and delete it from p2.
* `r01-firstboot.conf` will set hostname and timezone.

See [first-boot.md](first-boot.md) for details of both, and for what logging in looks like without a key. Do not leave any other files on p2. It's the boot loader's marker channel.

## If it won't boot

[Recovery](../recovery/recovery.md) covers a board that never reaches a login, including what the boot loader's marker files on p2 do and how to replace the kernel from a card reader.

## Evidence

* Image offsets, sizes, labels, and the "no partition 1" rule: `parts/layout.sh` from the Arch image repo. `scripts/make-image.sh` generates the partition table from this script. `scripts/verify-image.sh` checks the partition table against it.
* Output file name and `SHA256SUMS` file: `scripts/make-image.sh`. Release files, names, notes: `uconsole-r01-rootfs-arch/.github/workflows/nightly.yml`
* Requirements for building an image and where they're found: `parts/inputs.sh` and `README.md` in the Arch image repo. For the root filesystem, `provision/inputs.conf` in `uconsole-r01-rootfs-arch`.
* No `extlinux.conf`: `parts/boot.cmd` header explains why, including the order in which vendor U-Boot looks. `parts/layout.sh` also says p3 will have boot files and nothing else.
* Kernel, device tree and `boot.scr` in p3: `scripts/make-image.sh`, the section that populates p3.
* The two files on p2 and what's done with them: `parts/firstboot/uconsole-firstboot.sh`
* Boot region: `scripts/make-image.sh` refuses to use a boot region that lacks the boot0 header. Comment says that such a file "flashes fine and never boots".
* `write-image.sh` command line options: `scripts/write-image.sh` usage. The offset error and the overwritten USB device, both on 2026-11-24: comments in `scripts/write-image.sh` and `scripts/lib/target-identity.sh`

## Not verified

* **Nightly image is only checked in QEMU.** This page hasn't been tested with a card written from a nightly image. Images built from the repos booted on the lab board 2026-11-28 using `write-image.sh` and a locally-built image.
* Raspberry Pi Imager and balenaEtcher will accept the `.img.xz` files. Neither has been tested by this project.
* `write-image.sh` was used to write one card from the image in the repos (2026-11-28). Serial number from the card reader was verified, old partition table cleared, the whole 4GiB image read back and matched. It took 14 minutes 27 s with that card (writes at about 2-3 MB/s). Faster cards will be faster.
* Writing images from Windows or macOS: untested by this project. `write-image.sh` is Linux only.
