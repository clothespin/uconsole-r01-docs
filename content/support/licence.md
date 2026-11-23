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

The same region can be extracted from any vendor image — that is also the path if the file is
removed (see the takedown procedure below).

The image carries no device-unique data: no MAC addresses, keys, e-mail addresses, hostnames or
paths inside the vendor region.

## Firmware blobs

Three Broadcom/Cypress files must ship for Wi-Fi and Bluetooth to work at all
([why](../user/wireless.md#why-the-image-carries-firmware-files)):

| file | size | provenance |
|---|---|---|
| `brcmfmac43456-sdio.bin` | 585 884 B | vendor image, extracted by the harvest script |
| `BCM4345C5.hcd` | 55 676 B | the patch file the kernel actually loads; byte-identical to the initramfs copy |
| `brcmfmac43456-sdio.clockwork,r-01-uconsole.txt` | 2 099 B | vendor image bytes, under the only name this board's device tree can produce |

No licence file, terms statement or redistribution permission accompanies them anywhere in the tree,
and **none is asserted here**. They are redistributed as the bytes that make the radio work, with
their provenance and checksums recorded so their origin is verifiable.

## Our own work

- **Kernel patches:** GPL-2.0, inherited from the files they modify. The complete series is
  published — that is the corresponding source for the kernel we ship.
- **Image and overlay scripts:** ours, with no third-party material inside them. Repository-level
  licensing for our own files is **undecided and therefore not asserted** (see `TODO.md`).
- **Third-party patches we carry:** attribution headers are preserved verbatim; do not strip them.

## Obligations, concretely

1. Kernel sources and patches are GPL-2.0. Redistributing a kernel built from them means shipping
   the full corresponding source and the configuration, as this project does.
2. Third-party patch headers stay intact.
3. The vendor boot region and the firmware blobs carry no licence claim from us. Anyone
   redistributing an image built from this tree takes that decision themselves — this page is a
   statement of facts, not a permission.
4. If a rights-holder objects, the takedown procedure below is the whole procedure.

## Takedown

The accepted position for this material is: *someone emails, and the file is deleted.* The
procedure is written down so that it is one commit rather than an afternoon.

Scope — remove only what was named:

| file | who would ask |
|---|---|
| vendor boot region (the Allwinner boot0, OpenSBI fork, device tree and U-Boot bundle) | Allwinner, ClockworkPi, or an OpenSBI/U-Boot copyright holder |
| the three Broadcom firmware files | Broadcom/Cypress or their successor |
| our kernel patch series | nobody has a claim: GPL-2.0, ours, source published — check the request, then reply |

Steps:

1. **Remove the file** from the repository and delete any release asset that embeds it (a complete
   `.img` or `.img.xz` contains the same bytes). Kernel packages, rootfs tarballs, patch series and
   device-tree builds are unaffected.
2. **Replace it with a note** telling users to extract the region from their own vendor image (the
   extraction script takes a vendor image and an output path; the assembly script already fails with
   a message naming it when the blob is absent, so a user-supplied blob works unchanged).
3. **Verify with one build** using a region extracted independently.
4. **Update the statements** that say the file ships, so the repositories do not claim to distribute
   something they no longer carry: this page, the notice, and the build instructions.
5. **Keep the facts.** The inspection record and this page stay: knowing what the bytes are is what
   makes the extraction instructions trustworthy, and it is not a redistribution.
6. **Reply** to the requester stating exactly what was removed and from which repositories and
   releases, and note that the project records provenance and licence facts but has never asserted a
   licence over the removed material. Do not argue the position in the reply.

## Related documents

- [NOTICE-image.md](../../NOTICE-image.md) — the notice that ships as `NOTICE` at the root of the
  image-builder repository. *Placeholder in this repository; see `TODO.md`.*
- [PROVENANCE.md](../../PROVENANCE.md) — per-file provenance and checksums for every redistributed
  binary. *Placeholder in this repository; see `TODO.md`.*

## Evidence

- The contents of the vendor region, the absence of licence text, and the OpenSBI/U-Boot findings:
  `evidence/bootloader-blob/README.md` (inspection of the shipped blob), summarised in the lab's
  `docs/NOTICE-image.md` §1.
- The three firmware files, sizes, checksums and the NVRAM name derivation: `docs/17-wireless.md`,
  `docs/NOTICE-image.md` §3, `evidence/nvram/README.md`.
- No device-unique data in the region: `docs/audit-pii.md` (row for the bootloader blob).
- The takedown procedure and its scope table: `docs/TAKEDOWN.md`, which is the lab copy of this
  procedure.
- Undecided repository licensing for our own files: `docs/audit-licence.md` row 1.

Captures are held privately; the findings above are quoted from the lab documents named.

## Not verified

- **No lawyer has reviewed this position.** It is a statement of facts plus a procedure, not a legal
  opinion.
- The checksums themselves are recorded in the lab; the two placeholder files in this repository
  (`NOTICE-image.md`, `PROVENANCE.md`) do not yet carry them, so this page does not publish them.
- Whether the vendor region's provenance can be established beyond "a vendor image" is open: the
  inspection identifies what the bytes are, not who owns them.
