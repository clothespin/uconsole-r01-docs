# uconsole-r01-docs

User documentation, support matrix, recovery guide, build instructions, and the evidence for each claim.

**Status: pages written, placeholders listed.** `content/` has the user-facing pages (install, first boot, Wi-Fi/Bluetooth, cellular, GNSS, audio, battery, suspend, recovery, troubleshooting) and `content/support/license.md` has the license position. `TODO.md` lists all unverified claims the reader can see. `evidence/` has `.gitkeep` only - pages describe their measurements and quote the decisive lines (`TODO.md`).

## What this repository owns

| path | what it is |
|---|---|
| `content/` | book source (`user/`, `support/`, `recovery/`, `build/`) |
| `evidence/` | for the transcripts and screenshots claims cite; empty so far - pages describe each measurement instead (`TODO.md`) |
| `assets/` | `images/`, `diagrams/`; empty so far |
| `ci/` | empty: the `lint`, `build` and `prose` jobs run inline in `.github/workflows/ci.yml`, and `claims` and `versions` have no script yet |
| support matrix | versioned statement of what works (against kernel+rootfs+image tuple) |

## What this repository must never contain

- Build logic, binaries.
- Copy of kernel config or package list (link to repo+tag).
- Claim without resolvable evidence link (**hard rule: published doc may only cite artifact this repo ships**, evidence file travels with its matrix row; not enforced yet - the `claims` job is disabled).
- Anything on the cross-cutting forbidden list (enforced by the `lint` job in `.github/workflows/ci.yml`, same in all 5 repos).

## Layout (depth 2)

```
content/    user/, support/, recovery/, build/   (book source)
evidence/   <topic>/ transcripts, screenshots (one directory per matrix row family)
assets/     images/, diagrams/
ci/         build.sh, link-check.sh, claims.sh, versions.sh
```

## Version

`docs-<date>` tags. Not in the release tuple's identity (consumes no build artifact). Cites the tuple the board reports (`/etc/uconsole-r01/release` has `series=`, `kernel=`, `rootfs=`, `image=`).

## CI: what it proves today

`ci.yml` runs `lint` (fails on tracked paths on the forbidden list), `build` (book with mdbook) and `prose` on every push. `claims` and `versions` are present as **disabled** jobs (`if: ${{ false }}` with work named in a TODO). Disabled rather than stubbed-green (green run must mean the job's stated assertion and nothing else).

When they all run: green run will prove *docs build, every published claim resolves to something measured, and versions the matrix names exist*. It won't prove docs work for a newcomer or that recovery works.

## Page tree

This book has the tree the repository was created with: `content/` (`user/`, `support/`, `recovery/`, `build/`). Pages were first planned in a flat tree (`install/`, `hardware/`, `build/`, `reference/`, `porting/`, `writeup/` and `support-matrix.md`/`.yaml`, `recovery.md` in the root). Planned pages map to the skeleton tree (renaming directories would invalidate `book.toml`, CI paths and this README for no reader benefit):

| planned page | this repo |
|---|---|
| `install/flash.md`, `install/first-boot.md` | `content/user/install.md`, `content/user/first-boot.md` |
| `hardware/wireless.md`, `cellular-4g.md`, `gnss.md`, `audio.md`, `battery.md` | `content/user/{wireless,cellular-4g,gnss,audio,battery}.md` |
| `hardware/overview.md`, `display.md`, `input.md` | not written yet (state in status table) |
| `recovery.md` | `content/recovery/recovery.md` |
| `reference/troubleshooting.md` | `content/user/troubleshooting.md` |
| `support-matrix.yaml`+`.md` | hand-written table in `content/README.md` (see `TODO.md`) |
| `build/*`, `porting/*`, `writeup/*` | not written yet (`content/build/` empty) |
| license position | `content/support/license.md` |

Splitting `user/` and `support/` gives the license page a place the flat tree didn't specify.

## Book engine

Repo layout allows `book.toml` or `mkdocs.yml`. This book uses **mdBook** (`src = "content"` - layout's `content/` tree == mdBook's default `src/`). Switching to mkdocs would delete `book.toml` and add `mkdocs.yml` (and `content/` tree wouldn't change - why nothing in the layout depends on it).

`create-missing = false`: page in `content/SUMMARY.md` that doesn't exist will fail the build (assertion the `build` job exists to make). Cost: mdBook has no front matter, pages state `audience:` in their first line as prose not metadata (`TODO.md`).

## License

MIT (`LICENSE`). Pages name third-party material (vendor boot region, firmware, Arch packages) that retains its own terms (`content/support/license.md`).
