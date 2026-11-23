# PROVENANCE — placeholder

**This file is a placeholder.** No checksum table has been copied into this repository yet.

## What this file will be

One row per redistributed binary, with its size, its `sha256`, and where the bytes came from:

| artefact | what to record |
|---|---|
| vendor boot region (bytes 8192–32 MiB of the image, distributed as a compressed blob) | size of the region (33 546 240 bytes), `sha256` of the region and of the distributed file, the vendor image it was extracted from, and the extraction script |
| `brcmfmac43456-sdio.bin` | 585 884 B, `sha256`, extracted from the vendor image by the harvest script |
| `BCM4345C5.hcd` | 55 676 B, `sha256`, and the note that it is the patch the kernel actually loads |
| `brcmfmac43456-sdio.clockwork,r-01-uconsole.txt` | 2 099 B, `sha256`, vendor bytes under the only name this board's device tree produces |
| kernel patch series | the repository form is the provenance; no binary row |

## Where the numbers are today

All of the above are recorded in the lab documents that inspected the material:
`evidence/bootloader-blob/README.md` for the boot region, `docs/17-wireless.md` for the firmware,
and `docs/NOTICE-image.md` for the summary of both. They are published there with the checksums
alongside the findings.

## Why it is a placeholder

Copying the checksums here is a mechanical step, but doing it from memory is exactly the failure this
project is built to avoid: a checksum that is nearly right is worse than an absent one. It will be
generated from the artefacts, not retyped.

## Not verified

- No row in this file is filled in. The licence page links here for checksums and therefore links to
  nothing usable yet.
