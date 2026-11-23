# NOTICE — placeholder

**This file is a placeholder.** The repository does not yet carry the notice text it is named for.

## What this file will be

The notice that ships as `NOTICE` at the root of the image-builder repository, covering the
artefacts of the image build: the assembly scripts, the kernel patch series, the rootfs overlay, and
the third-party material those rely on. That text exists today as `docs/NOTICE-image.md` in the
project's lab tree, and it is written to be published: it records what each redistributed binary is,
where it came from, and what licence material it does and does not contain.

## What it will say, in short

- The vendor boot region (bytes 8192–32 MiB) ships byte-for-byte. It contains no licence text in the
  boot loader, no notice in the OpenSBI fork, and a U-Boot build with no written offer of
  corresponding source. **No licence is asserted over it and no compliance claim is made.**
- Three Broadcom/Cypress firmware files ship because Wi-Fi and Bluetooth do not work without them.
  **No licence grant is asserted over them**; provenance and checksums are recorded.
- The kernel patch series is GPL-2.0 and is published in full — that is the corresponding source.
- Repository-level licensing for our own files is undecided, so nothing is claimed here.

The same position, written for a reader rather than a redistributor, is
[the licence page](content/support/licence.md). Per-file checksums belong in
[PROVENANCE.md](PROVENANCE.md), which is also a placeholder.

## Not verified

- The full notice text, including the exact wording of the obligations section, has not been copied
  into this repository. Until it is, this file asserts nothing on its own authority.
