# Changelog

All notable user-facing changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

This file describes changes delivered by extension updates, including updates to the managed [JETLS](https://github.com/aviatesk/JETLS.jl) language server. Language-server sections link to the upstream release notes.

Changes before version 0.2.0 are recorded in the corresponding [Zed extension registry pull requests](https://github.com/zed-industries/extensions/pulls?q=is%3Apr+julia+in%3Atitle).

## Unreleased

- Commit: [`HEAD`](https://github.com/JuliaEditorSupport/zed-julia/commit/HEAD)
- Diff: [`v0.2.10...HEAD`](https://github.com/JuliaEditorSupport/zed-julia/compare/v0.2.10...HEAD)
- Pinned JETLS: <!-- Set during release preparation; do not edit by hand. -->

### Language server

<!-- Generated during release preparation; do not edit by hand. -->

### Zed extension

## v0.2.10

- Commit: [`v0.2.10`](https://github.com/JuliaEditorSupport/zed-julia/commit/v0.2.10)
- Diff: [`v0.2.9...v0.2.10`](https://github.com/JuliaEditorSupport/zed-julia/compare/v0.2.9...v0.2.10)
- Pinned JETLS: [`2026-12-08`](https://github.com/aviatesk/JETLS.jl/releases/tag/2026-12-08)

### Language server

Updated managed JETLS from `2026-11-14` to `2026-12-08`.

- [Release notes for 2026-11-16](https://github.com/aviatesk/JETLS.jl/releases/tag/2026-11-16)
- [Release notes for 2026-11-20](https://github.com/aviatesk/JETLS.jl/releases/tag/2026-11-20)
- [Release notes for 2026-11-23](https://github.com/aviatesk/JETLS.jl/releases/tag/2026-11-23)
- [Release notes for 2026-12-03](https://github.com/aviatesk/JETLS.jl/releases/tag/2026-12-03)
- [Release notes for 2026-12-08](https://github.com/aviatesk/JETLS.jl/releases/tag/2026-12-08)
- [Full server diff](https://github.com/aviatesk/JETLS.jl/compare/2026-11-14...2026-12-08)

### Zed extension

No changes to the extension itself.

## v0.2.9

- Commit: [`v0.2.9`](https://github.com/JuliaEditorSupport/zed-julia/commit/v0.2.9)
- Diff: [`v0.2.8...v0.2.9`](https://github.com/JuliaEditorSupport/zed-julia/compare/v0.2.8...v0.2.9)
- Pinned JETLS: [`2026-11-14`](https://github.com/aviatesk/JETLS.jl/releases/tag/2026-11-14)

### Language server

Updated managed JETLS from `2026-11-04` to `2026-11-14`.

- [Release notes for 2026-11-14](https://github.com/aviatesk/JETLS.jl/releases/tag/2026-11-14)
- [Full server diff](https://github.com/aviatesk/JETLS.jl/compare/2026-11-04...2026-11-14)

### Zed extension

No changes to the extension itself.

## v0.2.8

- Commit: [`v0.2.8`](https://github.com/JuliaEditorSupport/zed-julia/commit/v0.2.8)
- Diff: [`v0.2.7...v0.2.8`](https://github.com/JuliaEditorSupport/zed-julia/compare/v0.2.7...v0.2.8)
- Pinned JETLS: [`2026-11-04`](https://github.com/aviatesk/JETLS.jl/releases/tag/2026-11-04)

### Language server

Updated managed JETLS from `2026-10-26` to `2026-11-04`.

- [Release notes for 2026-11-04](https://github.com/aviatesk/JETLS.jl/releases/tag/2026-11-04)
- [Full server diff](https://github.com/aviatesk/JETLS.jl/compare/2026-10-26...2026-11-04)

### Zed extension

No changes to the extension itself.

## v0.2.7

- Commit: [`v0.2.7`](https://github.com/JuliaEditorSupport/zed-julia/commit/v0.2.7)
- Diff: [`v0.2.6...v0.2.7`](https://github.com/JuliaEditorSupport/zed-julia/compare/v0.2.6...v0.2.7)
- Pinned JETLS: [`2026-10-26`](https://github.com/aviatesk/JETLS.jl/releases/tag/2026-10-26)

### Language server

Updated managed JETLS from `2026-10-21` to `2026-10-26`.

- [Release notes for 2026-10-26](https://github.com/aviatesk/JETLS.jl/releases/tag/2026-10-26)
- [Full server diff](https://github.com/aviatesk/JETLS.jl/compare/2026-10-21...2026-10-26)

### Zed extension

- Added support for Julia 1.14 and Julia 1.15 nightly builds, following the pinned JETLS.
  The extension previously refused to start JETLS on Julia newer than 1.13. Nightly builds may break at any time as Julia changes.\
  JETLS runs faster on Julia 1.14 than on Julia 1.13, and even faster on [the experimental optimized builds of Julia 1.14](https://discourse.julialang.org/t/julia-v1-14-0-alpha1-is-now-available/140136#p-648514-new-optimized-and-assertion-builds-experimental-1), which juliaup provides as the `+opt` channels (compared with Julia 1.13, `jetls check` on an optimized build takes about 14% less time on the JETLS repository and 35–50% less on mid-sized packages like [Graphs.jl](https://github.com/JuliaGraphs/Graphs.jl)); [Julia for JETLS](./README.md#julia-for-jetls) shows how to select an optimized build for JETLS with `binary.env`.

## v0.2.6

- Commit: [`v0.2.6`](https://github.com/JuliaEditorSupport/zed-julia/commit/v0.2.6)
- Diff: [`v0.2.5...v0.2.6`](https://github.com/JuliaEditorSupport/zed-julia/compare/v0.2.5...v0.2.6)
- Pinned JETLS: [`2026-10-21`](https://github.com/aviatesk/JETLS.jl/releases/tag/2026-10-21)

### Language server

Updated managed JETLS from `2026-10-18` to `2026-10-21`.

- [Release notes for 2026-10-21](https://github.com/aviatesk/JETLS.jl/releases/tag/2026-10-21)
- [Full server diff](https://github.com/aviatesk/JETLS.jl/compare/2026-10-18...2026-10-21)

### Zed extension

No changes to the extension itself.

## v0.2.5

- Commit: [`v0.2.5`](https://github.com/JuliaEditorSupport/zed-julia/commit/v0.2.5)
- Diff: [`v0.2.4...v0.2.5`](https://github.com/JuliaEditorSupport/zed-julia/compare/v0.2.4...v0.2.5)
- Pinned JETLS: [`2026-10-18`](https://github.com/aviatesk/JETLS.jl/releases/tag/2026-10-18)

### Language server

Updated managed JETLS from `2026-10-14` to `2026-10-18`.

- [Release notes for 2026-10-18](https://github.com/aviatesk/JETLS.jl/releases/tag/2026-10-18)
- [Full server diff](https://github.com/aviatesk/JETLS.jl/compare/2026-10-14...2026-10-18)

### Zed extension

No changes to the extension itself.

## v0.2.4

- Commit: [`v0.2.4`](https://github.com/JuliaEditorSupport/zed-julia/commit/v0.2.4)
- Diff: [`v0.2.3...v0.2.4`](https://github.com/JuliaEditorSupport/zed-julia/compare/v0.2.3...v0.2.4)
- Pinned JETLS: [`2026-10-14`](https://github.com/aviatesk/JETLS.jl/releases/tag/2026-10-14)

### Language server

Updated managed JETLS from `2026-10-08` to `2026-10-14`.

- [Release notes for 2026-10-11](https://github.com/aviatesk/JETLS.jl/releases/tag/2026-10-11)
- [Release notes for 2026-10-14](https://github.com/aviatesk/JETLS.jl/releases/tag/2026-10-14)
- [Full server diff](https://github.com/aviatesk/JETLS.jl/compare/2026-10-08...2026-10-14)

### Zed extension

No changes to the extension itself.

## v0.2.3

- Commit: [`v0.2.3`](https://github.com/JuliaEditorSupport/zed-julia/commit/v0.2.3)
- Diff: [`v0.2.2...v0.2.3`](https://github.com/JuliaEditorSupport/zed-julia/compare/v0.2.2...v0.2.3)
- Pinned JETLS: [`2026-10-08`](https://github.com/aviatesk/JETLS.jl/releases/tag/2026-10-08)

### Language server

Updated managed JETLS from `2026-10-04` to `2026-10-08`.

- [Release notes for 2026-10-08](https://github.com/aviatesk/JETLS.jl/releases/tag/2026-10-08)
- [Full server diff](https://github.com/aviatesk/JETLS.jl/compare/2026-10-04...2026-10-08)

### Zed extension

No changes to the extension itself.

## v0.2.2

- Commit: [`v0.2.2`](https://github.com/JuliaEditorSupport/zed-julia/commit/v0.2.2)
- Diff: [`v0.2.1...v0.2.2`](https://github.com/JuliaEditorSupport/zed-julia/compare/v0.2.1...v0.2.2)
- Pinned JETLS: [`2026-10-04`](https://github.com/aviatesk/JETLS.jl/releases/tag/2026-10-04)

### Language server

Updated managed JETLS from `2026-09-27` to `2026-10-04`.

- [Release notes for 2026-10-04](https://github.com/aviatesk/JETLS.jl/releases/tag/2026-10-04)
- [Full server diff](https://github.com/aviatesk/JETLS.jl/compare/2026-09-27...2026-10-04)

### Zed extension

No changes to the extension itself.

## v0.2.1

- Commit: [`v0.2.1`](https://github.com/JuliaEditorSupport/zed-julia/commit/v0.2.1)
- Diff: [`v0.2.0...v0.2.1`](https://github.com/JuliaEditorSupport/zed-julia/compare/v0.2.0...v0.2.1)
- Pinned JETLS: [`2026-09-27`](https://github.com/aviatesk/JETLS.jl/releases/tag/2026-09-27)

### Language server

Updated managed JETLS from `2026-09-23` to `2026-09-27`.

- [Release notes for 2026-09-25](https://github.com/aviatesk/JETLS.jl/releases/tag/2026-09-25)
- [Release notes for 2026-09-27](https://github.com/aviatesk/JETLS.jl/releases/tag/2026-09-27)
- [Full server diff](https://github.com/aviatesk/JETLS.jl/compare/2026-09-23...2026-09-27)

### Zed extension

#### Changed

- Zed now pulls [`JETLS/live`](https://aviatesk.github.io/JETLS.jl/release/diagnostic/#diagnostic/source) diagnostics of open files from JETLS through [`textDocument/diagnostic`](https://microsoft.github.io/language-server-protocol/specifications/lsp/3.18/specification/#textDocument_diagnostic) instead of receiving them as pushed notifications, so that, as the LSP specification [intends for pull diagnostics](https://microsoft.github.io/language-server-protocol/specifications/lsp/3.18/specification/#textDocument_pullDiagnostics), the editor decides for which files and when they are computed. The extension sets the [`pull_diagnostics`](https://aviatesk.github.io/JETLS.jl/release/launching/#init-options/pull_diagnostics) initialization option unless `lsp.jetls.initialization_options` already specifies it.
  JETLS launched from a [source checkout](./README.md#running-jetls-from-a-source-checkout) or a [custom command](./README.md#custom-jetls-command) must therefore be `2026-09-22` or later: earlier releases reject the unknown option, show a warning on every start, and fall back to the default initialization options, ignoring any other options set in `lsp.jetls.initialization_options`.

#### Fixed

- Fixed project symbol labels for primitive types, `@enum` types, and enum values, which were shown without highlighting, and for `@main` entry points, which were labeled as macros.
- Fixed string macro completions such as `r""` to be highlighted as macros instead of function calls.

## v0.2.0

- Commit: [`v0.2.0`](https://github.com/JuliaEditorSupport/zed-julia/commit/v0.2.0)
- Diff: [`2ff6b4e...v0.2.0`](https://github.com/JuliaEditorSupport/zed-julia/compare/2ff6b4e...v0.2.0)
- Pinned JETLS: [`2026-09-23`](https://github.com/aviatesk/JETLS.jl/releases/tag/2026-09-23)

### Zed extension

#### Breaking

- Replaced the default [LanguageServer.jl](https://github.com/julia-vscode/LanguageServer.jl) backend with [JETLS](https://github.com/aviatesk/JETLS.jl). JETLS requires Julia 1.12.2 through 1.13, and language server settings move from `lsp.julia` to `lsp.jetls` without migration. See [Migrating to version 0.2](./README.md#migrating-to-version-02).

#### Added

- Added [automatic installation and updates](./README.md#automatic-installation-and-updates) of the pinned JETLS release in extension-private storage, including [per-project Julia selection](./README.md#julia-for-jetls), custom [launch configuration](./README.md#launch-configuration), and [server configuration](./README.md#server-configuration).
- Added built-in tasks for `Pkg.instantiate`, `Pkg.precompile`, `Pkg.update`, and `Pkg.resolve` alongside the existing `Pkg.test` task.
- Added bracket matching for block keywords such as `function`/`end` and `begin`/`end`.
- Added highlighting of struct field declarations as `@variable.member`.

#### Changed

- Renamed the built-in `julia test` task to `Julia: Pkg.jl test`. Package tasks now run from the worktree root and hide their terminals after successful completion.
