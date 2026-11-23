# uconsole-r01-docs

User documentation, the support matrix, the recovery guide, the build instructions, and the evidence
each claim cites. Created in WBS **R0** (`16-publish-wbs.md`) from the repo topology design
**`design-repos.md` §4.5** — that design is the source of every rule below.

Two documents bear on this repo and they do not agree on its page tree; the difference is recorded
under "Open disagreement" below rather than silently resolved.

**State after R5: pages written, placeholders listed.** `content/` holds the user-facing pages
(install, first boot, Wi-Fi/Bluetooth, cellular, GNSS, audio, battery, suspend, recovery,
troubleshooting) plus the licence position in `content/support/licence.md`. `NOTICE-image.md` and
`PROVENANCE.md` at the root are **placeholders**, and `TODO.md` lists every placeholder and every
unverified claim a reader can see. `evidence/` still holds `.gitkeep` only — pages name their
captures and quote the decisive lines, with the captures held privately (see `TODO.md`).

## What this repo owns (§2.5)

| path | what it is |
|---|---|
| `content/` | the book source: `user/`, `support/`, `recovery/`, `build/` |
| `evidence/` | the transcripts and screenshots each claim cites, one directory per matrix-row family |
| `assets/` | `images/`, `diagrams/` |
| `ci/` | `build.sh`, `link-check.sh`, `claims.sh`, `versions.sh` |
| the support matrix | the versioned statement of what works, against a kernel + rootfs + image tuple |

## What this repo must never contain (§2.5, enforced by CI)

- Build logic, binaries.
- A copy of the kernel config or of the package list — link to the repo and the tag instead.
- A claim without a resolvable evidence link. PLAN §5.4 is a hard rule: **a published doc may only
  cite an artefact this repo ships**, so an evidence file moves with the row that cites it.
- Anything on the cross-cutting forbidden list (§2.6), identical in all five repos.

## Layout (§4.5, depth 2)

```
content/    user/, support/, recovery/, build/     (book source)
evidence/   <topic>/ transcripts, screenshots, one directory per matrix-row family
assets/     images/, diagrams/
ci/         build.sh, link-check.sh, claims.sh, versions.sh
```

## Version (§3.4)

Tags are `docs-<date>`. This repo is **not** part of the release tuple's identity: it consumes no
build artefact, and its job is to *cite* the tuple the board reports (`/etc/uconsole-r01/release`
holds `series=`, `kernel=`, `rootfs=`, `image=`).

## CI: what it proves today

`ci.yml` runs exactly one job with a body, `lint`: it fails on any tracked path matching §2.6.
(After R5 the pages exist, but the other four jobs are still disabled — `TODO.md`, "Structural gaps".)

`build`, `claims`, `versions` and `prose` (§5.2) are present as **disabled** jobs
(`if: ${{ false }}`) with the work named in a TODO; enabling them is R5's. They are disabled rather
than stubbed-green because a green run must mean the job's stated assertion and nothing more (§5.1
rule 2, §5.6) — and `build` would fail today by definition, since there is no page.

When R5 finishes, a green run will prove: *the docs build, every published claim resolves to
something that was measured, and the versions the matrix names exist.* It will not prove that the
docs work for a newcomer (V2), nor that recovery works (V3) (§5.6).

## Resolved by R5: which page tree

- `design-repos.md` §4.5 (this repo's layout authority) specifies `content/` with `user/`,
  `support/`, `recovery/`, `build/`.
- `design-docs.md` (DS4) §1.1 specifies a flat tree instead — `install/`, `hardware/`, `build/`,
  `reference/`, `porting/`, `writeup/`, plus `support-matrix.md`/`.yaml` and `recovery.md` at the
  root — and argues the reading orders from it.

Both are design outputs; neither supersedes the other on this point. R0 followed §4.5 (the repo
topology design is the one that defines this repo's directories) and recorded the conflict here
instead of inventing a third tree.

**R5 resolution:** the skeleton tree wins, and DS4's pages are mapped onto it, because renaming the
directories would invalidate `book.toml`, the CI paths and this README for no reader benefit:

| DS4 page (§1.1) | this repo |
|---|---|
| `install/flash.md`, `install/first-boot.md` | `content/user/install.md`, `content/user/first-boot.md` |
| `hardware/wireless.md`, `cellular-4g.md`, `gnss.md`, `audio.md`, `battery.md` | `content/user/{wireless,cellular-4g,gnss,audio,battery}.md` |
| `hardware/overview.md`, `display.md`, `input.md` | not written yet (the status table carries their state) |
| `recovery.md` | `content/recovery/recovery.md` |
| `reference/troubleshooting.md` | `content/user/troubleshooting.md` |
| `support-matrix.yaml` + `.md` | the hand-written table in `content/README.md` (see `TODO.md`) |
| `build/*`, `porting/*`, `writeup/*` | not written yet (`content/build/` is empty) |
| the D15 licence position | `content/support/licence.md` |

Splitting `user/` and `support/` this way also gives the licence page a home DS4 did not specify.

## Resolved by R5: book engine

`design-repos.md` §4.5 allows `book.toml` **or** `mkdocs.yml` and says DS4 decides; DS4 does not name
an engine. R0 chose **mdBook** and set `src = "content"` so that §4.5's `content/` tree and mdBook's
default `src/` are the same directory. If R5 prefers mkdocs, `book.toml` is deleted, `mkdocs.yml`
appears, and the `content/` tree is unchanged — that is why nothing in the layout depends on the
choice.

**R5 keeps mdBook.** `create-missing = false` means a page listed in `content/SUMMARY.md` that does
not exist fails the build, which is the assertion the design asks for. The one cost is that mdBook
has no front matter, so each page states its `audience:` in its first line as prose rather than in a
metadata block (recorded in `TODO.md`).

## Licence — inherited, never invented (D5)

`LICENSE` is a pointer, not a licence: it records the inheritance and where the upstream texts live.
The prose is ours and no decision has been taken for our own files (`audit-licence.md` row 1), so this
repo asserts nothing it cannot back.
