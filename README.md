# uconsole-r01-docs

User documentation, the support matrix, the recovery guide, the build instructions, and the evidence
each claim cites.

**State: pages written, placeholders listed.** `content/` holds the user-facing pages
(install, first boot, Wi-Fi/Bluetooth, cellular, GNSS, audio, battery, suspend, recovery,
troubleshooting) plus the licence position in `content/support/licence.md`, and `TODO.md` lists
every unverified claim a reader can see. `evidence/` still holds `.gitkeep` only — pages describe
each measurement and quote the decisive lines instead (see `TODO.md`).

## What this repo owns

| path | what it is |
|---|---|
| `content/` | the book source: `user/`, `support/`, `recovery/`, `build/` |
| `evidence/` | for the transcripts and screenshots claims cite; empty so far - pages describe each measurement instead (`TODO.md`) |
| `assets/` | `images/`, `diagrams/`; empty so far |
| `ci/` | empty: the `lint`, `build` and `prose` jobs run inline in `.github/workflows/ci.yml`, and `claims` and `versions` have no script yet |
| the support matrix | the versioned statement of what works, against a kernel + rootfs + image tuple |

## What this repo must never contain (enforced by CI)

- Build logic, binaries.
- A copy of the kernel config or of the package list — link to the repo and the tag instead.
- A claim without a resolvable evidence link. This is a hard rule: **a published doc may only
  cite an artefact this repo ships**, so an evidence file moves with the row that cites it.
- Anything on the cross-cutting forbidden list (the `lint` job in `.github/workflows/ci.yml`),
  identical in all five repos.

## Layout (depth 2)

```
content/    user/, support/, recovery/, build/     (book source)
evidence/   <topic>/ transcripts, screenshots, one directory per matrix-row family
assets/     images/, diagrams/
ci/         build.sh, link-check.sh, claims.sh, versions.sh
```

## Version

Tags are `docs-<date>`. This repo is **not** part of the release tuple's identity: it consumes no
build artefact, and its job is to *cite* the tuple the board reports (`/etc/uconsole-r01/release`
holds `series=`, `kernel=`, `rootfs=`, `image=`).

## CI: what it proves today

`ci.yml` runs `lint` (it fails on any tracked path on the forbidden list), `build` (the book,
with `mdbook`) and `prose` on every push. `claims` and `versions` are present as **disabled** jobs
(`if: ${{ false }}`) with the work named in a TODO: disabled rather than stubbed-green, because a
green run must mean the job's stated assertion and nothing more.

Once all of them run, a green run will prove: *the docs build, every published claim resolves to
something that was measured, and the versions the matrix names exist.* It will not prove that the
docs work for a newcomer, nor that recovery works.

## Page tree

The book keeps the tree this repository was created with: `content/` with `user/`, `support/`,
`recovery/`, `build/`. The pages were first planned in a flat tree instead — `install/`,
`hardware/`, `build/`, `reference/`, `porting/`, `writeup/`, plus `support-matrix.md`/`.yaml` and
`recovery.md` at the root. The planned pages are mapped onto the skeleton tree, because renaming
the directories would invalidate `book.toml`, the CI paths and this README for no reader benefit:

| planned page | this repo |
|---|---|
| `install/flash.md`, `install/first-boot.md` | `content/user/install.md`, `content/user/first-boot.md` |
| `hardware/wireless.md`, `cellular-4g.md`, `gnss.md`, `audio.md`, `battery.md` | `content/user/{wireless,cellular-4g,gnss,audio,battery}.md` |
| `hardware/overview.md`, `display.md`, `input.md` | not written yet (the status table carries their state) |
| `recovery.md` | `content/recovery/recovery.md` |
| `reference/troubleshooting.md` | `content/user/troubleshooting.md` |
| `support-matrix.yaml` + `.md` | the hand-written table in `content/README.md` (see `TODO.md`) |
| `build/*`, `porting/*`, `writeup/*` | not written yet (`content/build/` is empty) |
| the licence position | `content/support/licence.md` |

Splitting `user/` and `support/` this way also gives the licence page a home the flat tree did not
specify.

## Book engine

The repository layout allows `book.toml` **or** `mkdocs.yml`. The book uses **mdBook**, with
`src = "content"` so that the layout's `content/` tree and mdBook's default `src/` are the same
directory. A move to mkdocs would delete `book.toml` and add `mkdocs.yml`, and the `content/` tree
would not change — that is why nothing in the layout depends on the choice.

`create-missing = false` means a page listed in `content/SUMMARY.md` that does not exist fails the
build, which is the assertion the `build` job is there to make. The one cost is that mdBook has no
front matter, so each page states its `audience:` in its first line as prose rather than in a
metadata block (recorded in `TODO.md`).

## Licence

MIT (`LICENSE`). The pages name third-party material - the vendor boot region, firmware, Arch
packages - that keeps its own terms; `content/support/licence.md` says which.
