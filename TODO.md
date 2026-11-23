# TODO — what this repo still owes

Written for **R5** (the docs-repo build-out). It lists what was done, and every placeholder and gap
that is still visible to a reader. Anything a reader can see but not use should appear here.

## Done in R5

- Pages written under `content/`, all sourced from the lab documents and rewritten for an outside
  reader, each with `## Evidence` and `## Not verified` sections:
  - `content/user/install.md` — image layout, writing and verifying a card.
  - `content/user/first-boot.md` — the three first-boot units, the two ways in, joining Wi-Fi.
  - `content/user/wireless.md` — AP6256, the three firmware files and the failed 43455 substitution.
  - `content/user/cellular-4g.md` — QMI, the IPv6-only context, 464XLAT, on/off/status wrappers.
  - `content/user/gnss.md` — the honest current state: engine and pipeline sound, reception
    intermittent, antenna/bias path the open variable, with the measured numbers.
  - `content/user/audio.md` — the codec route, the speaker test, and the mixer levels that make a
    silent test look like a fault.
  - `content/user/battery.md` — the per-state draw table, runtime arithmetic, the uncalibrated gauge.
  - `content/user/suspend.md` — s2idle, the dead Wi-Fi card on resume, and the unmeasured saving.
  - `content/recovery/recovery.md` — markers, un-pinning, card-reader kernel replacement, reflash.
  - `content/user/troubleshooting.md` — curated lab traps with their numbers preserved.
  - `content/support/licence.md` — the D15 position, with the takedown procedure.
- `content/README.md` (front door) with one status table, `content/SUMMARY.md` for mdBook.
- Page tree reconciled: the skeleton's `content/{user,support,recovery,build}` is kept and the
  design's flat tree is mapped onto it (recorded in `README.md`).

## Placeholders (files a reader can open and find unfinished)

| placeholder | where | what it needs |
|---|---|---|
| notice text | `NOTICE-image.md` (repo root) | the content of the lab's `docs/NOTICE-image.md`, copied and checked against the shipped artefacts |
| checksum table | `PROVENANCE.md` (repo root) | one row per redistributed binary, generated from the artefact rather than retyped |
| rendered copies | `content/` has no page for either file | mdBook cannot render files outside `src`, so both are linked from `content/support/licence.md` by relative path and are invisible to the book build |

## Placeholders inside pages

| placeholder | page | what it needs |
|---|---|---|
| published image `sha256` | `content/user/install.md` | the release artefact's hash, or the verification step cannot be followed |
| GNSS test-point figure | `content/user/gnss.md` | `docs/img/gnss-test-points.png` moved into `assets/images/` and linked (the file exists in the lab) |
| "release card has not been walked through" notes | `install.md`, `first-boot.md`, `wireless.md`, `cellular-4g.md` | a flashed release card, exercised and captured |
| `uconsole-firstboot.service` | `content/user/first-boot.md` | the unit itself (rootfs repository work); until then `authorized_keys` and `r01-firstboot.conf` on p2 do nothing |
| `uconsole-selftest` | `content/user/first-boot.md` | the released selftest binary; the rows quoted come from its lab predecessor |

## Structural gaps

- **`support-matrix.yaml` does not exist.** The status table in `content/README.md` is hand-written
  from the lab measurements rather than generated, so it can drift. The design calls for a YAML
  source of truth, a rendered page, and a `make docs-check` that fails on a row without evidence.
- **`evidence/` is empty.** Per the documentation design's "private lab" citation form, every page
  names its capture and quotes the decisive lines, and says the capture is held privately. Shipping
  the captures themselves is a later decision about the lab tree, not a docs-repo decision.
- **CI jobs `build`, `claims`, `versions` and `prose` are still disabled** (`if: ${{ false }}`), so
  nothing fails on a broken link, an unresolved claim, or a missing page today. Enabling `build`
  needs `mdbook` in CI; `claims` needs the evidence decision above.

  **mdbook build verified locally 2026-11-22**: `mdbook 0.4.x` installed on the build
  host, `mdbook build` exits 0 and writes 15 HTML pages to `book/`.  The CI job can
  rely on it; what is still unverified is the *CI runner*, not the book itself.
- **No `audience:` front matter.** mdBook has no front-matter support, so each page states its
  audience as a bolded first line instead. If the book moves to a static-site generator with front
  matter, this is a mechanical change.
- **`content/build/` is empty.** Builder pages (kernel, rootfs, image, firmware, QEMU smoke) are not
  part of this round.
- **`content/recovery/` holds one page** and no vendor-kernel recovery path: the published image
  carries one kernel (the vendor-kernel fallback is deliberately not shipped), so recovery is a card
  reader or a reflash.

## Unverified claims, collected

Every page ends with its own list; the recurring ones are:

- GNSS: the bias tee has never been measured with a meter; no fix with a proper antenna.
- Battery: no full-discharge log, so `capacity` is uncalibrated and the runtime table is arithmetic.
- Suspend: current draw while suspended is unmeasured; the resume hook is untested from a release.
- Audio: headphone jack, jack detection and microphone capture are unmeasured.
- Bluetooth: pairing and audio profiles are unmeasured.
- Cellular: one carrier and one APN; long-run stability unmeasured.
- Thermal, GPU acceleration, camera: nothing measured at all.
