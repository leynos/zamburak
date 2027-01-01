# Developers' guide

This guide records internally facing conventions and practices for working on
Zamburak's tooling and continuous integration. Project-wide implementation and
review standards live in the
[engineering standards](zamburak-engineering-standards.md).

## CodeScene coverage publication

[ADR 003](adrs/adr-0003-main-owns-codescene-coverage-publication.md) records
the decision and the options it rejected.

Main owns CodeScene. `.github/workflows/coverage-main.yml` is the one
publisher: on each push to `main` it measures coverage, writes the ratchet
baseline, and uploads the report. Pull requests measure coverage in `ci.yml`
and ratchet it against that baseline, but never contact CodeScene. The shared
uploader verifies the `cs-coverage` archive against a committed digest, so the
artefact is pinned. What cannot be pinned is the CodeScene API the tool calls,
and the tool refuses to run when that API's answers change shape. Moving the
call to `main` keeps such a change off every pull request's critical path.

- The pull-request lane sets `with-ratchet: 'true'` and
  `publish-artefact: 'false'`, and holds no CodeScene step, client, host, or
  credential. The rule covers every workflow a pull request can start,
  including local reusable workflows those workflows call and local composite
  actions their steps run, which execute in the caller's job.
- The publisher's check step runs one exact command,
  `echo "available=${{ secrets.CS_ACCESS_TOKEN != '' }}" >> "$GITHUB_OUTPUT"`.
  The upload step runs only when that output is `true` and the ref is
  `refs/heads/main`, and passes the secret straight to the uploader's
  `access-token` input. No `env` block holds the token, because the uploader is
  a composite action that hands its step's `env` to the nested steps it runs.
- The publisher's concurrency group is `coverage-main-${{ github.ref }}`, never
  cancelled. Runs for `main` never overlap, and a newer trigger replaces an
  older pending run rather than queueing behind it. GitHub does not promise to
  start runs in trigger order, so this does not guarantee commit order. A
  manual re-run of an older run keeps its SHA and its run id: it republishes
  that commit's coverage to CodeScene, but replaces no ratchet baseline unless
  the original run saved none.
- Merges made by the Dependabot automerge workflow with `GITHUB_TOKEN` fire no
  push, so they reach the publisher only through a later push or a dispatch.
- A dispatch that replaces a pending push uploads the same or a newer commit.
  generate-coverage saves the baseline only on a push, so the baseline can lag
  by more than one commit until a later push saves it.

`make test-workflow-contracts` holds this shape over the repository's own
workflows and local actions by running `cv005-contracts check`, the shared
contract library in `leynos/shared-actions` (`packages/cv005-contracts`), from
a full commit named by `CV005_CONTRACTS_REF` in the Makefile. A fix to the
rules is therefore a pin bump. The repository's only parameter is `repository`
in `.github/cv005.toml`. The library's own suite proves each rule refuses the
shape it exists to refuse, so this repository keeps no copy of the readers or
the refusal cases. Workflows are read strictly: a duplicate key, or a workflow
declaring both a quoted and an unquoted `on` key, is refused rather than
silently resolved, and a reading failure exits 2 rather than passing. The
remaining contracts in `tests/workflow_contracts` run under pytest in the same
target.

## Migration API compile test

`zamburak-policy` declares `trybuild` as a development dependency. The
`tests/migration_ui.rs` integration test registers the downstream API compile
fixture at `tests/ui/migration_api.rs`; `make test` runs this test with the
workspace suite.

## Spelling gate

`make spelling` enforces en-GB-oxendict spelling by running the
`typos-config-builder` gate, pinned by `TYPOS_CONFIG_BUILDER_VERSION` in the
`Makefile` (currently `v0.1.3`). The gate regenerates `typos.toml` from the
live shared dictionary and this repository's `typos.local.toml` overlay on
every run, runs Typos over tracked Markdown, and enforces the shared phrase
corrections that single-word checks cannot express. `typos.toml` is generated
and never drift checked in continuous integration; commit the regenerated file
when it changes, and keep repository-specific exceptions in `typos.local.toml`
as narrow patterns. The builder requires Python 3.14 or newer, so the target
passes `--python 3.14` and `uv` fetches that interpreter when the host lacks
one. Raise the pin together with the regenerated `typos.toml`, never on its own.

The script tooling no longer installs `pathspec`: the builder now owns the
tracked-file scan, so `SCRIPT_UV_DEPS` in the `Makefile` lists only the
packages the script tests import.

## Markdown formatting

`make fmt` and `make check-fmt` run `mdtablefix` over the Markdown files Git
tracks and the untracked files it does not ignore, with the repository's
configured flags. They need mdtablefix 0.6.0 or later, the first release with
`--check` and `--git`. CI installs 0.6.1 through the shared
`install-mdtablefix` action; the pin is in `.github/workflows/ci.yml`. 0.6.1
fixes the 0.6.0 bugs that changed Markdown content: `--wrap` breaking text with
no whitespace, Setext headings turned into rules, and `--renumber` changing a
list's start. Install the same version locally with
`cargo binstall mdtablefix@0.6.1`.

`--renumber` treats a fence at column 0 as the end of an ordered list, so
indent the content of every list item under its marker (three columns for `1.`
to `9.`, four for `10.` to `99.`) to keep a numbered procedure in one list.

## Fetching dependencies before tests

Some tests start their own `cargo`. Cargo resolves dependencies while it holds
the package-cache lock in `$CARGO_HOME`, so a nested `cargo` that resolves cold
can wait on another build for many minutes, or reach the network in the middle
of a test. `make test` therefore runs `cargo fetch --locked` first, for the
effective test target (`CARGO_BUILD_TARGET` when set, otherwise the host), and
a failed fetch stops the run before any test starts. Nested cargo calls in
tests then run offline. Prepare a direct `cargo test` or `cargo nextest` run
with the same fetch first. The estate lint rule `nested-cargo-offline-tests`
checks both halves. No Cargo configuration file here sets `build.target`; if
one ever does, the fetch must name that target too.

## Build standard

`.cargo/config.toml` makes the parallel frontend (`-Zthreads=8`) the default
for every build and adds the `mold` linker on Linux, so a bare `cargo build`
takes both. Cargo applies a single `rustflags` source rather than merging them,
and an assigned `RUSTFLAGS` replaces every source, so each source repeats the
frontend flag and the Makefile restates both flags where it assigns `RUSTFLAGS`
(`test`, `phase-gate`, the `lint` Clippy and rustdoc commands and the debug
build), adding them to any `RUSTFLAGS` the caller exports (setup-rust exports
one in CI). `make release` adds neither standard flag. The Makefile adds `mold`
only when the host and the compilation target are Linux; a `--target` passed
through `CARGO_FLAGS` is invisible to Make, so set `CARGO_BUILD_TARGET` as well
when cross-compiling. CI installs `mold` through setup-rust's `install-mold`
input before the steps that run these targets. A local Linux build needs `mold`
on the `PATH` (for example `sudo apt-get install mold`, or your distribution's
package); without it the linker flag stops a linked `cargo build`, and an empty
`RUSTFLAGS` (or `CARGO_BUILD_TARGET` naming a non-Linux triple) skips it. The
`mold` flag also needs a GCC driver of 12.1 or newer; with an older GCC,
upgrade it or select clang as the linker driver with
`CARGO_TARGET_X86_64_UNKNOWN_LINUX_GNU_LINKER=clang`.

`make lint` runs Whitaker with `RUSTFLAGS="-D warnings"` alone, because it runs
under the toolchain its installer manages and takes none of the development
standard.

Clippy does not gate cognitive complexity, because its `cognitive_complexity`
lint scores code after macro expansion and counts branching a macro generated.
Whitaker's experimental `macro_aware_cognitive_complexity` gates it at
`max_complexity = 9`, CodeScene's ceiling; `dylint.toml` opts in through the
`experimental` key in its `[whitaker]` table. The old Clippy gate reached only
the root package (the member crates do not inherit its `[lints.clippy]`), while
`make lint`'s Whitaker run passes `--workspace`, so it covers every workspace
member, including their tests, binaries and examples (DF12-120). Without
`--workspace`, Cargo selects only the root package and its path dependencies'
library targets. An older local `whitaker_suite` may not include this lint, in
which case `make lint` passes without checking complexity: rerun
`whitaker-installer` when upgrading from an older suite. Fix a finding by
extracting named helpers, never by raising the threshold.

The vendored `third_party/full-monty` checkout sits below this directory, so
Cargo reads `.cargo/config.toml` for commands run there too. It builds on the
pinned nightly and has no `rust-toolchain.toml` of its own, so both flags apply
to it as well.

### Cranelift backend support

Exception: Cranelift is not the development-profile backend. The estate adopts
it only where the full suite passes under it, and that has not been measured
here. Recorded state: the pin is `nightly-2026-11-05`; no measurement has been
taken on it, and the review is deferred to 1 April 2027, when the whole suite
is measured under both backends.

### Development build footprint

The development profile sets `incremental = false` and `debug = 0` in
`Cargo.toml`, so a dev build keeps no incremental state or debug information.
To debug, set `CARGO_PROFILE_DEV_DEBUG=true`; to rebuild incrementally, set
`CARGO_INCREMENTAL=1`. `.cargo/config.toml` also sets
`[unstable] embed-metadata = false`, the native Cargo key for nightlies from
2026-07-31.

## YAML lint

`make lint` runs `make yamllint` and `make actionlint` as prerequisites.
`make yamllint` runs `yamllint --strict` over every tracked `.yml` and `.yaml`
file, reading `.yamllint.yml`, which extends the estate base
`.yamllint-estate.yml` (a verbatim copy of the concordat canon; do not edit
it). Run it from the repository root, because yamllint resolves `extends`
against the current directory. `make actionlint` checks the GitHub Actions
workflows, accepting the runner labels in `.github/actionlint.yaml`, and runs
ShellCheck over their `run:` scripts when it is on `PATH`.

Install the tools locally with `uv tool install yamllint==1.38.0`, plus the
`actionlint` and `shellcheck` release binaries or your package manager's
builds. CI installs the same pinned versions with the `install-yaml-lint`
action of `leynos/shared-actions` before it runs `make lint`. The `YAMLLINT` and
`ACTIONLINT` variables name the commands when they are not on `PATH`.

## Running uv through the helper

Every `uv` call in the Makefile goes through `scripts/uv_gate.py`, a copy of
the helper in
[shared-actions](https://github.com/leynos/shared-actions/tree/main/uv_gate),
with one exception, which does not use the helper: the spelling baseline
requires typos-config-builder at a release tag to be called directly. The
helper cleans the environment, uses the global uv cache, runs offline first,
and goes online at most once, only when uv proves a cache entry, a managed
Python or a Git source is missing. The copy is vendored byte for byte and is
never edited in place: the concordat `uv-gate-baseline` rule audits its digest,
so the repository's file-length and scripting-stack conventions do not apply to
it. A caller's `UV=/path/to/uv` is honoured by putting that uv's directory on
`PATH`, so the executable must be named `uv`. A Git-sourced tool that is not
cached yet needs uv 0.11.28 or newer; with an older uv, running the tool once
with `uvx` warms the cache.
