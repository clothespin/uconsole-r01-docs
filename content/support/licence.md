# Licence position

**Audience:** anyone redistributing this image, or asking what they are allowed to do with it.

This page states facts and a procedure. It deliberately does **not** assert a licence over the vendor
material, and it makes no compliance claim on anyone's behalf.

## What ships, and what is claimed about it

The image contains the vendor's boot chain, bytes 8192 to 32 MiB, copied byte-for-byte from a
vendor uConsole R-01 image. Inside that region:

| part | licence material found in it |
|---|---|
| Allwinner boot0 loader | **none** — no licence text anywhere in it |
| OpenSBI (Allwinner fork, v0.9) | no BSD-2-Clause notice |
| device tree blob (model: Allwinner D1 NeZha) | no licence text |
| U-Boot 2022.01 (Allwinner build) | GPL-2.0 text present, but **no written offer of corresponding source** |

**What we claim: nothing.** We do not possess the vendor's OpenSBI patches or U-Boot configuration,
so a corresponding-source offer could not be honoured, and none is made. The image asserts no licence
over these bytes and no compliance claim for the OpenSBI or U-Boot builds inside them.

The region is committed to the image repository as `vendor/boot-region.bin.xz`, and that
repository's `NOTICE.md` records what is written above.

The builder also accepts a region you supply (`--bootloader <file>`), and uses it only if its
length, its `sha256` and the boot0 header match what the repository pins. That is the path for
anyone who would rather cut the region out of their own vendor image - the image repository's
`scripts/extract_bootloader.sh` does it, and run on the vendor's `uConsole_R01_v1.3b.img` it gives
the same region - and the path if the file is ever removed (see the takedown procedure below).

The image carries no device-unique data: no MAC addresses, keys, e-mail addresses, hostnames or
paths inside the vendor region.

## Firmware blobs

Three Broadcom/Cypress files must ship for Wi-Fi and Bluetooth to work at all
([why](../user/wireless.md#why-the-image-carries-firmware-files)):

| file | size | provenance | licence text shipped with it |
|---|---|---|---|
| `brcmfmac43456-sdio.bin` | 585 884 B | ClockworkPi's own build, read out of its image `uConsole_R01_v1.3b.img`; not in linux-firmware or in any other repository compared | `LICENCE.broadcom_bcm43xx` |
| `BCM4345C5.hcd` | 55 676 B | byte-identical to Raspberry Pi's (`RPi-Distro/bluez-firmware`); the patch the kernel loads (version 1052.1108), not the 50 981-byte copy in the vendor image, which nothing loads | `LICENCE.cypress` |
| `brcmfmac43456-sdio.clockwork,r-01-uconsole.txt` | 2 099 B | vendor image bytes, under the only name this board's device tree can produce | none: its source states none |

The texts travel with the files, as distributions that ship this chip's firmware do: Raspberry Pi
and Debian ship this exact `.hcd` with `LICENCE.cypress`; linux-firmware ships Broadcom's brcmfmac
firmware under `LICENCE.broadcom_bcm43xx`, and NetBSD ships that text beside its own 43456 image.
Raspberry Pi labels its own builds of the 43456 Wi-Fi firmware with Synaptics' terms; ours is not one
of them. Both texts are verbatim from linux-firmware. The board files install them, with a
`WHENCE`, in `/usr/share/licenses/uconsole-r01-board/`; the kernel package, which builds the same
three files into the kernel together with the wireless regulatory database (`regulatory.db`, ISC),
installs them in `/usr/share/licenses/linux-uconsole-r01/`. Beyond shipping those texts, nothing
here asserts a licence over the three files.

The kernel's own help text for building firmware into the kernel (`CONFIG_EXTRA_FIRMWARE`) warns
that distributing a kernel image with non-GPL firmware built in may violate the GPL. The three files
are built in so that Wi-Fi and Bluetooth find them before the root filesystem is mounted.

## Our own work

- **Kernel patches and device-tree sources:** GPL-2.0, like the kernel files they modify. The
  complete series is in the patch repository — that is the corresponding source for the kernel we
  ship. Files the series adds keep the licence line they carry; the patch repository's
  `NOTICE-inheritance.md` lists them.
- **Scripts, units, tooling and documentation written for this project:** MIT, the `LICENSE` of
  the board, root filesystem, kernel packaging, image and documentation repositories.
- **Third-party files keep their own terms.** Attribution headers on third-party patches are
  preserved verbatim; do not strip them.

## Obligations, concretely

1. Kernel sources and patches are GPL-2.0. Redistributing a kernel built from them means shipping
   the full corresponding source and the configuration, as this project does.
2. Third-party patch headers stay intact.
3. The vendor boot region carries no licence claim from us, and the firmware files carry only the
   vendor texts shipped with them. Anyone redistributing an image built from this tree takes that
   decision themselves — this page is a statement of facts, not a permission.
4. If a rights-holder objects, the takedown procedure below is the whole procedure.

## Takedown

The accepted position for this material is: *someone emails, and the file is deleted.* The
procedure is written down so that it is one commit rather than an afternoon.

The image repository's `TAKEDOWN.md` is this procedure for the boot region. A rights holder
reaches the project through the repositories' issues.

Scope — remove only what was named:

| file | who would ask |
|---|---|
| vendor boot region (the Allwinner boot0, OpenSBI fork, device tree and U-Boot bundle) | Allwinner, ClockworkPi, or an OpenSBI/U-Boot copyright holder |
| the three Broadcom firmware files | Broadcom/Cypress or their successor |
| our kernel patch series | nobody has a claim: GPL-2.0, ours, source published — check the request, then reply |

Steps:

1. **Remove the file** from the repository and delete any release asset that embeds it (a complete
   image contains the same bytes). Removing the boot region touches nothing else: kernel packages,
   the patch series and device-tree builds do not contain it. The firmware files are different.
   They are also built into the kernel package, so removing them means a new kernel package too.
2. **Replace it with a note** telling users to supply the region from their own vendor image. The
   builder's `--bootloader <file>` takes it, and a build without the region already stops with a
   message naming the missing input and its expected hash.
3. **Verify with one build** using a region extracted independently.
4. **Update the statements** that say the file ships, so the repositories do not claim to distribute
   something they no longer carry: this page, the notice, and the build instructions.
5. **Keep the facts.** The inspection record and this page stay: knowing what the bytes are is what
   makes the extraction instructions trustworthy, and it is not a redistribution.
6. **Reply** to the requester stating exactly what was removed and from which repositories and
   releases, and note that the project records provenance and licence facts but has never asserted a
   licence over the removed material. Do not argue the position in the reply.

## Related documents

- The image repository's `NOTICE.md`: the boot region - provenance, checksums, contents, and what
  is not claimed - and whose terms each part of an image carries. Its `TAKEDOWN.md`: the removal.
- The board repository's `NOTICE.md`, `NOTICE-firmware.md` and `firmware/PROVENANCE.md`: the firmware
  files and the console font, with their provenance, checksums, licence texts and removal.
- The kernel repository's `NOTICE.md` and `packaging/firmware/WHENCE`: what the kernel embeds and
  under which texts.

## Evidence

- The contents of the vendor region and the absence of licence text, from an inspection of the
  33 546 240-byte region, part by part; that it is the vendor image's own bytes 8192 .. 32 MiB;
  and that it holds no device-unique data: the image repository's `NOTICE.md`.
- The region's length and `sha256` as the builder pins them, and the checks on a supplied
  region: `parts/inputs.sh` and `scripts/make-image.sh` in the image repository.
- The three firmware files, their sizes, checksums, where each came from (git blobs compared with
  linux-firmware, Raspberry Pi's, armbian's and LibreELEC's repositories on 2026-11-28) and the
  derivation of the NVRAM file's name: `firmware/PROVENANCE.md` and `firmware/SHA256SUMS` in the
  board repository. The same three files built
  into the kernel: `CONFIG_EXTRA_FIRMWARE` in the kernel repository's `config/r01.config`.
- The patch series' licence inheritance and the attribution that has to survive regeneration:
  `NOTICE-inheritance.md` in the patch repository, whose `LICENSE` is the kernel's own `COPYING`.

## Not verified

- **No lawyer has reviewed this position.** It is a statement of facts plus a procedure, not a legal
  opinion.
- This page prints no checksum. The boot region's is pinned in the image repository and the
  firmware files' are recorded beside them.
- Whether the vendor region's provenance can be established beyond "a vendor image" is open: the
  inspection identifies what the bytes are, not who owns them.
