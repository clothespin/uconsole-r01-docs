# Flash the image

**Audience:** user. You have a uConsole R-01, a microSD card and a card reader.

## Where to get an image

Every night a new image is built from every repository's main and that day's Arch RISC-V
packages, checked, and published as the newest release of `uconsole-r01-rootfs-arch`:

**[github.com/clothespin/uconsole-r01-rootfs-arch/releases/latest](https://github.com/clothespin/uconsole-r01-rootfs-arch/releases/latest)**

Download two files from it: `uconsole-r01-arch.img.xz`, the image, and `SHA256SUMS`. The release
notes give the kernel, the package count, the commits it was built from and what was checked. Only
the newest three nightlies are kept.

To build one yourself instead, start at the image repository's `README.md`: the kernel package
comes from `uconsole-r01-kernel-arch`, the root filesystem from `uconsole-r01-rootfs-arch`, the
board files from `uconsole-r01-board`, and the vendor boot region is in the image repository.

## What you need

- An image, and the `SHA256SUMS` published with it.
- A microSD card at least as large as the image. The builder's default image is 4096 MiB, which
  is more than a card sold as "4 GB" holds.
- A card reader on your own machine. The commands on this page are for Linux.
- A 5 V USB-C supply for the first boot.

## What the image contains

The layout is the stock ClockworkPi geometry, kept because the vendor's bootloader is built around
it. Sectors are 512 bytes.

| region | size | filesystem | role |
|---|---|---|---|
| sectors 0–8191 | 4 MiB | — | protected; **partition 1 does not exist**. The partition table is in sector 0 |
| byte 8192 to 32 MiB (sectors 16–65535) | 33 546 240 bytes, which is 32 MiB − 8192 | — | vendor boot chain: boot0, OpenSBI, U-Boot (see [Licence position](../support/licence.md)). boot0 is read from byte 8192, so this region begins inside the protected one |
| p2, `R01_EFI` | from sector 69632, 249856 sectors (122 MiB) | vfat | marker channel the bootloader reads and writes (see [Recovery](../recovery/recovery.md)); ships empty |
| p3, `R01_BOOT` | from sector 319488, 1001472 sectors (489 MiB) | ext4 | everything the boot chain reads: kernel, device tree, `boot.scr` |
| p4, `R01_ROOT` | from sector 1320960 to 1 MiB short of the end of the image | ext4 | the root filesystem |

Two consequences worth knowing before you start:

- **The first 32 MiB are not spare space.** They hold the boot chain the board starts from, and a
  card with anything else there does not boot. Write the whole image, at offset zero, and nothing
  else.
- **There is no `extlinux.conf` on p3 and there must not be.** The vendor U-Boot looks for one
  before it looks for `boot.scr`, and if it finds one it never runs `boot.scr`, which is what
  loads the kernel and the device tree.

## Check the download

In the directory that holds the image and its `SHA256SUMS`:

```sh
sha256sum -c SHA256SUMS --ignore-missing
```

`SHA256SUMS` names every file of the release and the uncompressed image as well;
`--ignore-missing` checks the ones you have. Then decompress it, keeping the download:

```sh
xz -dk uconsole-r01-arch.img.xz
sha256sum -c SHA256SUMS --ignore-missing     # now checks uconsole-r01-arch.img too
```

## Write it

Write the image to the whole card, not to a partition, and not as a file copied onto one:

```sh
sudo dd if=uconsole-r01-arch.img of=/dev/sdX bs=4M conv=fsync status=progress
sync
```

`/dev/sdX` is the card. Check with `lsblk` first: the command is destructive and the wrong target
is unrecoverable.

The image repository has a writer of its own, `scripts/write-image.sh`, which runs the same `dd`
after checking the image against the `SHA256SUMS` beside it:

```sh
scripts/write-image.sh --target /dev/sdX --image <image> --show
scripts/write-image.sh --target /dev/sdX --image <image> --expect-serial <serial> --yes
```

`--show` prints what the target is and stops. A real write needs both `--yes` and
`--expect-serial`, which takes the target's own serial (udev `ID_SERIAL_SHORT`). A name such as
`/dev/sdX` is not an identity: in this project one passed from the card reader to another USB
device, and that device was overwritten. Before writing, the tool also clears what the card held
before - partition tables and filesystem signatures - because a reused card that had a GPT keeps
a copy of it in its last sector, far past the end of the image.

## Verify the write

A finished `dd` is not a written card. Read the image back off the card and compare:

```sh
IMG="uconsole-r01-arch.img"
sha256sum "$IMG"
sudo blockdev --flushbufs /dev/sdX
sudo head -c "$(stat -c %s "$IMG")" /dev/sdX | sha256sum
```

`blockdev --flushbufs` drops your machine's cached copy of the card, so the second hash is of what
the card holds, not of what was just sent to it. The two hashes must match. If they do not, the card is bad or the reader is; write it again
before booting rather than debugging a mismatch on the device. `write-image.sh` does this
read-back itself, over the whole image, for a recorded reason: on 2026-11-24 a 40 KiB range landed
64 KiB away from where it was written, with no I/O error, and a comparison of the first MiB
passed.

## Before the first boot

p2 is the small vfat partition labelled `R01_EFI`. Mount it on your machine if you want to leave
either of these in its root:

- `authorized_keys`, for SSH access with a key. The first-boot unit installs it for `root` and
  deletes it from p2.
- `r01-firstboot.conf`, to have the hostname and timezone set for you.

[First boot](first-boot.md) has the details of both, and what logging in looks like without a
key. Do not leave anything else on p2. It is the bootloader's marker channel.

## If it does not boot

[Recovery](../recovery/recovery.md) covers the board that never reaches a login, including what the
bootloader's marker files on p2 do and how to replace a kernel from a card reader.

## Evidence

- Offsets, sizes, labels and the "partition 1 does not exist" rule: `parts/layout.sh` in the image
  repository. The builder writes the partition table from it and `scripts/verify-image.sh`
  compares a built image against it.
- The output file name and the `SHA256SUMS` beside it: `scripts/make-image.sh`. The release's
  files, names and notes: `.github/workflows/nightly.yml` in `uconsole-r01-rootfs-arch`.
- What a build needs, and where it looks for each input: `parts/inputs.sh` and the image
  repository's `README.md`; for the root filesystem, `provision/inputs.conf` in
  `uconsole-r01-rootfs-arch`.
- `extlinux.conf` must be absent: the header of `parts/boot.cmd`, which records the order in
  which the vendor U-Boot looks; `parts/layout.sh` holds the rule that p3 carries the boot files
  and nothing else.
- Kernel, device tree and `boot.scr` on p3: `scripts/make-image.sh`, the step that fills p3.
- The two files on p2 and what is done with them: `parts/firstboot/uconsole-firstboot.sh`.
- The boot region as the thing the board boots from: `scripts/make-image.sh` refuses a region
  without the boot0 header, noting that such a file "flashes fine and never boots".
- The writer's options: the usage text of `scripts/write-image.sh`. The misplaced write and the
  overwritten USB device, both on 2026-11-24, are recorded in the comments of that script and of
  `scripts/lib/target-identity.sh`.

## Not verified

- **A nightly image is checked in QEMU, not on a uConsole.** No step on this page has been walked
  through with a card written from a release. Images built from the repositories booted on the lab
  board on 2026-11-28, written by `write-image.sh` from a local build.
- Raspberry Pi Imager and balenaEtcher take an `.img.xz` as it is; this project has not tried
  either.
- `write-image.sh` has written one card from the repositories' image (2026-11-28): identity by
  the reader's serial, the old partition table cleared, the whole 4 GiB read back equal. It took
  14 minutes 27 s on that card, which writes at about 2-3 MB/s; a faster card is faster.
- Writing from Windows or macOS: never tried by this project, and `write-image.sh` is
  Linux-only.
