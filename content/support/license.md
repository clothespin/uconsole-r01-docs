# License position

**Audience:** anyone redistributing the image, or wanting to know what you're allowed to do with it.

This page is a statement of facts and a procedure. It **does not** assert a license for the vendor material and does not make any compliance claim for anyone.

## What the image contains and what we claim about it

The image contains the vendor's boot chain, bytes 8192 to 32 MiB, copied byte-for-byte from a vendor uConsole R-01 image. Inside that:

| part | license material found |
|---|---|
| Allwinner boot0 loader | **none** (no license text anywhere) |
| OpenSBI (Allwinner fork, v0.9) | no BSD-2-Clause notice |
| device tree blob (model: Allwinner D1 NeZha) | no license text |
| U-Boot 2022.01 (Allwinner build) | GPL-2.0 text present, but **no written offer of corresponding source** |

**Claim: none.** We don't have the vendor's OpenSBI patches or U-Boot config, so a corresponding-source offer could not be honored, and none is made. The image does not assert a license for these bytes, or make a compliance claim for the OpenSBI or U-Boot builds in them.

The region is committed to the Arch image repository (`vendor/boot-region.bin.xz`) and described in its `NOTICE.md`.

The builder also takes a region you provide (`--bootloader <file>`), and uses it only if its length, `sha256` and boot0 header match what the repository pins; otherwise it stops. That's the path for anyone who would rather cut the region out of their own vendor image (the Arch image repository's `scripts/extract_bootloader.sh` does it; run on the vendor's `uConsole_R01_v1.3b.img` it produces the same region), and the path if the file is ever removed (see the takedown procedure below).

There's no device-unique data in the image: no MAC addresses, keys, e-mail addresses, hostnames or paths (in the vendor region).

## Firmware blobs

Three Broadcom/Cypress files are required for Wi-Fi and Bluetooth to function at all ([why](../user/wireless.md#why-the-image-carries-firmware-files)):

| file | size | provenance | license text shipped with it |
|---|---|---|---|
| `brcmfmac43456-sdio.bin` | 585884B | ClockworkPi build (read from its image `uConsole_R01_v1.3b.img`; not in linux-firmware or any other repo compared) | `LICENCE.broadcom_bcm43xx` |
| `BCM4345C5.hcd` | 55676B | byte-identical to Raspberry Pi's (`RPi-Distro/bluez-firmware`); patch loaded by the kernel (version 1052.1108), not the 50981B one in the vendor image (not loaded by anything) | `LICENCE.cypress` |
| `brcmfmac43456-sdio.clockwork,r-01-uconsole.txt` | 2099B | vendor image bytes (only name this board's device tree makes) | none (source states none) |

Texts travel with the files (like Raspberry Pi and Debian shipping this exact `.hcd` with `LICENCE.cypress` and linux-firmware shipping Broadcom brcmfmac firmware with `LICENCE.broadcom_bcm43xx`; NetBSD ships that text with its 43456 image). Raspberry Pi uses Synaptics' license for their own builds of the 43456 Wi-Fi firmware; this isn't one of them. Both texts verbatim from linux-firmware. Board files install them (with a `WHENCE`) in `/usr/share/licenses/uconsole-r01-board/`; the kernel package (which builds the same three files into the kernel, with the wireless regulatory database (`regulatory.db`, ISC)) installs them in `/usr/share/licenses/linux-uconsole-r01/`. Beyond shipping these texts nothing here asserts a license for the three files.

The kernel's help text for building firmware into the kernel (`CONFIG_EXTRA_FIRMWARE`) warns: "If you include additional firmware files into your binary kernel image that are not available under the terms of the GPL, then it may be a violation of the GPL to distribute the resulting image since it combines both GPL and non-GPL work." The three files are built in so Wi-Fi and Bluetooth can find them before the root filesystem is mounted.

## Our work

- **Kernel patches and device-tree sources:** GPL-2.0 like the kernel files they modify. Full series in the patch repository (that's the corresponding source for the kernel we ship). Files the series adds keep the license line they have (the patch repository's `NOTICE-inheritance.md` lists them).
- **Scripts, units, tooling, documentation written for this project:** MIT (`LICENSE` of the board, root filesystem, kernel packaging, image and documentation repositories).
- **Third-party files retain their own terms.** Attribution headers on third-party patches are kept verbatim; do not strip them.

## Obligations (concretely)

1. Kernel sources and patches are GPL-2.0. Redistributing a kernel built from them requires shipping the full corresponding source and config (we do).
2. Third-party patch headers intact.
3. Vendor boot region: no license claim from us; firmware files: only the vendor texts shipped with them. Anyone redistributing an image built from this tree takes that decision themselves (this is a statement of facts, not a permission).
4. If a rights-holder objects, the takedown procedure below is the whole procedure.

## Takedown

The accepted position for this material: *someone emails, we delete the file.* It's documented so it's one commit not an afternoon.

The Arch image repository's `TAKEDOWN.md` is the procedure for the boot region. A rights holder reaches the project through the repositories' issues.

Scope: remove only what was named.

| file | who would ask |
|---|---|
| vendor boot region (Allwinner boot0, OpenSBI fork, device tree and U-Boot bundle) | Allwinner, ClockworkPi or an OpenSBI/U-Boot copyright holder |
| the three Broadcom firmware files | Broadcom/Cypress or their successor |
| our kernel patch series | nobody has a claim (GPL-2.0, ours, source published - check request, reply) |

1. **Remove the file** from the repository and delete any release asset that embeds it (a complete image contains the same bytes). Removing the boot region won't affect anything else (kernel packages, patch series, device tree builds don't contain it). Firmware files are built into the kernel package too: new kernel package.
2. **Replace it with a note** telling users to supply the region from their own vendor image (`--bootloader <file>` in the builder; build without the region stops with a message naming the missing input and its hash).
3. **Verify with one build** using an independently extracted region.
4. **Update the statements** that say it ships (so the repositories don't claim to distribute something they don't): this page, the notice, build instructions.
5. **Keep the facts:** the inspection record and this page (knowing what the bytes are is what makes the extraction instructions trustworthy; it isn't a redistribution).
6. **Reply** to the requester with exactly what was removed and from which repos/releases, and that the project records provenance and license facts but has never asserted a license for the material. Don't argue the position in the reply.

## Related documents

- Image repository: `NOTICE.md` (boot region: provenance, checksums, contents and what's not claimed; whose terms apply to each part of an image), `TAKEDOWN.md` (removal).
- Board repository: `NOTICE.md`, `NOTICE-firmware.md`, `firmware/PROVENANCE.md` (firmware files, console font: provenance, checksums, license texts, removal).
- Kernel repository: `NOTICE.md`, `packaging/firmware/WHENCE` (what the kernel embeds, under which texts).

## Evidence

- Contents of the vendor region and absence of license text (inspection of 33546240B region part-by-part), that it's vendor image bytes 8192 .. 32MiB, and that it has no device-unique data: image repository `NOTICE.md`.
- Region length and `sha256` as pinned by the builder and checks on supplied region: `parts/inputs.sh`, `scripts/make-image.sh` (image repository).
- Three firmware files, sizes, checksums, sources (git blobs compared with linux-firmware, Raspberry Pi, armbian, LibreELEC repos on 2026-11-28), NVRAM file name derivation: `firmware/PROVENANCE.md`, `firmware/SHA256SUMS` (board repository). Same three files built into the kernel: `CONFIG_EXTRA_FIRMWARE` in `config/r01.config` (kernel repository).
- Patch series license inheritance and attribution that must survive regeneration: `NOTICE-inheritance.md` (patch repository; `LICENSE` is the kernel's `COPYING`).

## Not verified

- **No lawyer has reviewed this position.** It's a statement of facts + procedure, not a legal opinion.
- This page prints no checksum (boot region's is pinned in the Arch image repository, firmware files' are recorded beside them).
- Vendor region provenance beyond "a vendor image": open (inspection identifies what the bytes are, not who owns them).
