# TODO — what this repo still owes

Every placeholder and gap that is still visible to a reader. Anything a reader can see but not use
should appear here. Last brought up to date 2026-11-27.

## Done

- Pages under `content/`, each with `## Evidence` and `## Not verified`: install, first boot,
  Wi-Fi and Bluetooth, cellular data, GNSS, audio, battery, suspend, recovery, troubleshooting,
  licence position; plus the front page with the status table, and `SUMMARY.md`.
- 2026-11-27: cellular data and GNSS describe the stack that ships (RNDIS, assistance data, the
  modem's session limit), not the QMI and 464XLAT one that was removed.
- 2026-11-27: `install.md` and `first-boot.md` describe what the image builder's code does. The
  first-boot units exist (`parts/firstboot/` in the image repository), growing the root
  partition is opt-in, and the layout table follows `parts/layout.sh`.
- 2026-11-27: Evidence sections no longer cite lab paths, which the reader cannot open. A line
  says what was measured and when, or names a file in one of the project's repositories.
- 2026-11-27: `suspend.md` and the status table agree (one measured cycle with the resume hook).
- 2026-11-27: `licence.md` follows the decisions on the boot region and on MIT for the project's
  own files, each marked "decided, not done". It no longer links outside `content/`.
- 2026-11-28: `licence.md` says what the repositories now do: the boot region is committed, every
  repository is MIT, and the firmware ships with the vendor licence texts. `install.md` points at
  the nightly releases.

## Placeholders (files a reader can open and find unfinished)

The notices that were placeholders here live with what they describe since 2026-11-28: the boot
region's in the image repository (`NOTICE.md`, `TAKEDOWN.md`), the firmware's in the board
repository (`NOTICE-firmware.md`). `LICENSE` is MIT.

## Waiting on something outside this repo

| what | page | waits on |
|---|---|---|
| a download link and checksums | `install.md` | a release of the image repository. None exists: no tags, no image, no `SHA256SUMS` |
| default passwords, expired at first login | `first-boot.md` | an image that implements the decision, and release notes that state the defaults |
| `uconsole-selftest` | `first-boot.md` | the program; only its disabled unit exists |
| the Linux half of the device-tree rollback | `recovery.md` | the hook and the known-good tree, which are in neither the image builder nor the overlay |
| a walk-through on a released card | every page | a released image, flashed, exercised and captured |
| new file locations under Evidence | `licence.md`, `wireless.md` | the move of board-support files to a shared repository |

## Structural gaps

- **`support-matrix.yaml` does not exist.** The status table in `content/README.md` is hand-written
  from the lab measurements rather than generated, so it can drift. The intent is a YAML source
  of truth, a rendered page, and a `make docs-check` that fails on a row without evidence.
- **`evidence/` is empty.** So no page can link to a capture. Pages describe each measurement
  instead. Shipping selected captures here is still open.
- **CI jobs `claims` and `versions` are still disabled** (`if: ${{ false }}`), so nothing fails on an
  unresolved claim or a stale version today; `build` (mdbook) and `prose` run on every push.
  `claims` needs the evidence decision above.

  **mdbook build checked locally 2026-11-27**: `mdbook v0.5.4`, `mdbook build` exits 0 and writes
  15 HTML files; every internal link and anchor in the 12 pages resolves. What is still
  unverified is the *CI runner*, not the book itself.
- **No `audience:` front matter.** mdBook has no front-matter support, so each page states its
  audience as a bolded first line instead. If the book moves to a static-site generator with front
  matter, this is a mechanical change.
- **`content/build/` is empty.** Builder pages (kernel, rootfs, image, firmware, QEMU smoke) are not
  part of this round.
- **`content/recovery/` holds one page** and no vendor-kernel recovery path: the image carries one
  kernel (the vendor-kernel fallback is deliberately not shipped), so recovery is a card reader or
  a reflash.

## Unverified claims, collected

Every page ends with its own list; the recurring ones are:

- First boot: the opt-in grow unit has not been captured running since it became opt-in. (The
  first-boot unit and the expired default passwords were seen on a card written from an image built
  from the repositories, 2026-11-28.)
- GNSS: no fix with a proper antenna; the bias tee has never been measured with a meter.
- Battery: no full-discharge log, so `capacity` is uncalibrated and the runtime table is arithmetic.
- Suspend: one cycle only; current draw while suspended is unmeasured; the hook is untested from
  a release.
- Recovery: the rollback cannot run on an image built from the image builder and the overlay as
  they are; a watchdog reset after a hang has not been measured on a card (the board files set 16 s
  since 2026-11-28; their 300 s of 2026-11-24 could not be programmed).
- Wi-Fi: joining from a card written from a release, and an interface coming back by itself
  without the lab card's restart timer. (On the kernel the image ships, `iwd` worked without the
  lab cards' drop-ins in both runs of 2026-11-28.)
- Audio: headphone jack, jack detection and microphone capture are unmeasured.
- Bluetooth: pairing and audio profiles are unmeasured.
- Cellular: one SIM on one network; long-run stability unmeasured.
- Thermal, GPU acceleration, camera: nothing measured at all.
