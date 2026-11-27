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
  says what was measured and when, and ends "(lab notes, not published)" or names a file in one
  of the project's repositories.
- 2026-11-27: `suspend.md` and the status table agree (one measured cycle with the resume hook).
- 2026-11-27: `licence.md` follows the decisions on the boot region and on MIT for the project's
  own files, each marked "decided, not done". It no longer links outside `content/`.

## Placeholders (files a reader can open and find unfinished)

| file | what it needs |
|---|---|
| `NOTICE-image.md` (repo root) | the notice text, checked against what ships. It still cites lab paths and still says licensing of the project's own files is undecided |
| `PROVENANCE.md` (repo root) | one row per redistributed binary, generated from the artefact rather than retyped. It still cites lab paths |
| `LICENSE`, `README.md` (repo root) | both still describe the state before the MIT decision; the README also describes lab captures as "held privately" |

`NOTICE-image.md` and `PROVENANCE.md` are outside `content/`, so the book does not render them.
The licence page names them in plain text.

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
  from the lab measurements rather than generated, so it can drift. The design calls for a YAML
  source of truth, a rendered page, and a `make docs-check` that fails on a row without evidence.
- **`evidence/` is empty, and the lab notes are not part of the beta.** So no page can link to a
  capture. Pages describe each measurement instead and mark it "(lab notes, not published)".
  Shipping selected captures here is still open.
- **CI jobs `build`, `claims`, `versions` and `prose` are still disabled** (`if: ${{ false }}`), so
  nothing fails on a broken link, an unresolved claim, or a missing page today. Enabling `build`
  needs `mdbook` in CI; `claims` needs the evidence decision above.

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

- First boot: neither first-boot unit has been captured running from the current builder code;
  expired default passwords exist in no image.
- GNSS: no fix with a proper antenna; the bias tee has never been measured with a meter.
- Battery: no full-discharge log, so `capacity` is uncalibrated and the runtime table is arithmetic.
- Suspend: one cycle only; current draw while suspended is unmeasured; the hook is untested from
  a release.
- Recovery: the rollback cannot run on an image built from the image builder and the overlay as
  they are; the 300-second watchdog has not been measured on a card.
- Wi-Fi: whether the kernel the image ships needs the `iwd` drop-ins the lab cards carry.
- Audio: headphone jack, jack detection and microphone capture are unmeasured.
- Bluetooth: pairing and audio profiles are unmeasured.
- Cellular: one SIM on one network; long-run stability unmeasured.
- Thermal, GPU acceleration, camera: nothing measured at all.
