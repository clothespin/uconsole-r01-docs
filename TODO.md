# TODO — what this repo still owes

All placeholders and gaps still visible to a reader (anything the reader can see but not use goes here). Updated 2026-11-27.

## Done

- Pages in `content/` (each with `## Evidence` and `## Not verified`): install, first boot, Wi-Fi/Bluetooth, cellular data, GNSS, audio, battery, suspend, recovery, troubleshooting, license position; front page with status table; `SUMMARY.md`.
- 2026-11-27: cellular data and GNSS describe the stack that ships (RNDIS, assistance data, modem's session limit), not the QMI + 464XLAT stack that was removed.
- 2026-11-27: `install.md` and `first-boot.md` describe the image builder's code. The first-boot units exist (`parts/firstboot/` in the Arch image repository), growing the root partition is opt-in, layout table follows `parts/layout.sh`.
- 2026-11-27: Evidence sections don't cite lab paths, which the reader can't open. A line says what was measured and when, or names a file in the project's repositories.
- 2026-11-27: `suspend.md` and the status table match (one measured cycle with the resume hook).
- 2026-11-27: `license.md` reflects the boot region decision and MIT for the project's own files (each "decided, not done"). No links outside `content/`.
- 2026-11-28: `license.md` states what the repositories do now (boot region committed, all repositories MIT, firmware ships with vendor license texts). `install.md` links to nightly releases.
- 2026-11-28: `licence.md` became `license.md` (en-US spelling); the entries above use the new name.

## Placeholders (files the reader can open and find unfinished)

The notices that were placeholders here moved with what they describe on 2026-11-28 (boot region: image repository `NOTICE.md`, `TAKEDOWN.md`; firmware: board repository `NOTICE-firmware.md`). `LICENSE` is MIT.

## Waiting on things not in this repo

| what | page | waiting for |
|---|---|---|
| Download link, checksums | `install.md` | Release of image repository (no tags, image or `SHA256SUMS`) |
| Default passwords (expired on first login) | `first-boot.md` | Image that implements the decision; release notes stating the defaults |
| `uconsole-selftest` | `first-boot.md` | The program (only its disabled unit exists) |
| Linux half of device-tree rollback | `recovery.md` | Hook and known-good device tree (neither in image builder nor overlay) |
| Walk-through on a released card | all pages | Released image, flashed, exercised, captured |
| New file locations (Evidence sections) | `license.md`, `wireless.md` | Board support files moved to shared repository |

## Structural gaps

- **No `support-matrix.yaml`**: status table in `content/README.md` hand-written from lab measurements (can drift). Intended: YAML source of truth, rendered page, `make docs-check` fails on a row without evidence.
- **`evidence/` empty**: no page can link to a capture (pages describe measurements). Shipping selected captures here is open.
- **CI jobs `claims`, `versions` still disabled** (`if: ${{ false }}`) (nothing fails on unresolved claim or stale version today; `build` (mdbook) and `prose` run on every push). `claims` requires evidence decision above.

  **mdbook build checked locally 2026-11-27**: `mdbook v0.5.4`, `mdbook build` exits 0, writes 15 HTML files; all internal links/anchors in 12 pages resolve. Unverified is the *CI runner*, not the book.
- **No `audience:` front matter**: mdBook doesn't support front matter; pages have the audience as a bolded first line. If the book moves to a static site generator with front matter this is mechanical.
- **`content/build/` empty**: builder pages (kernel, rootfs, image, firmware, QEMU smoke) not part of this round.
- **`content/recovery/`**: one page, no vendor-kernel recovery (image has one kernel; vendor-kernel fallback deliberately not shipped; recovery = card reader or reflash).

## Unverified claims (collected)

All pages have their own list; the ones that recur:

- First boot: the opt-in grow unit not captured running since it became opt-in. (The first-boot unit and the expired default passwords were seen on a card written from an image built from the repositories, 2026-11-28.)
- GNSS: no fix with proper antenna; bias tee unmeasured with a meter.
- Battery: no full-discharge log (`capacity` uncalibrated, runtime table arithmetic).
- Suspend: one cycle; current while suspended unmeasured; hook untested from release.
- Recovery: rollback won't happen on an image built from the image builder + overlay as-is; no watchdog reset after hang measured on a card (the board files set 16s since 2026-11-28; their 300s of 2026-11-24 could not be programmed).
- Wi-Fi: joining from a card written from a release, and an interface coming back by itself without the lab card's restart timer. (On the kernel the image ships, `iwd` worked without the lab cards' drop-ins in both runs of 2026-11-28.)
- Audio: headphone jack, jack detection, microphone capture unmeasured.
- Bluetooth: pairing, audio profiles unmeasured.
- Cellular: one SIM, one network; long-run stability unmeasured.
- Thermal, GPU acceleration, camera: unmeasured (nothing).
