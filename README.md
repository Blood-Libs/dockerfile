# `dockerfile`

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/dockerfile/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/dockerfile/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/dockerfile@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/dockerfile/](https://blood-libs.github.io/dockerfile/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.702 ms | 1.644 ms | **Blood 2.34× faster** |
| WASM32 `Oz` gz | 42.6 KiB | 314.7 KiB | -86% |
| Native ELF / RSS | 278.2 KiB / 2164 KiB | 1879.8 KiB / 3236 KiB | -85% ELF |
| LLVM Tests | 30/30 passed (0.81s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood `v0.0.26` **Dockerfile / Containerfile** parser, complete 18-instruction AST, BuildKit heredoc processor, multi-stage dependency graph & topological sorter, POSIX Docker variable expander, built-in security/best-practice linter, clean formatter, and RFC 8259 JSON exporter.

- **Zero capabilities (`caps: []`)**, **0 `unsafe`**, **0 external dependencies** (Blood `std` only).
- **Portable:** runs identically on native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`.
- **Performance-first:** single-pass byte-level line indexer & lexer, HashDoS-hardened `std.SecureMap` environments, exact 1-based line + byte-offset `Span`s on every AST node and error, and streaming `std.json.Writer` export.

## Installation

```sh
blood pkg add github:Blood-Libs/dockerfile@v0.1.0
```

## Quick Examples

### Parse a Multi-Stage Dockerfile with Heredocs & Directives

```blood
let src: str = r#"# syntax=docker/dockerfile:1.7
ARG GO_VER=1.22
FROM golang:${GO_VER}-alpine AS builder
WORKDIR /src
RUN --mount=type=cache,target=/go/pkg/mod <<EOF
go build -o /out/app ./cmd/app
EOF

FROM scratch AS runtime
COPY --from=builder /out/app /app
ENTRYPOINT ["/app"]
"#

let df: dockerfile.Dockerfile = dockerfile.parse(src)?
assert df.directives.syntax == .Some("docker/dockerfile:1.7")
assert df.global_args.len() == 1u64

let graph: dockerfile.StageGraph = df.stage_graph()
assert graph.stages.len() == 2u64
let order: Vec<u64> = graph.topological_order()?
assert order == [0u64, 1u64]
```

### Resolve `FROM` Images & Stage `ARG`/`ENV` Scopes

```blood
let df: dockerfile.Dockerfile = dockerfile.parse(r#"
ARG BASE=alpine
ARG TAG
FROM ${BASE}:${TAG:-3.19}
ARG TAG
ENV RELEASE="alpine-${TAG:-3.19}"
"#)?

let overrides: dockerfile.VarEnv = dockerfile.VarEnv.new()
overrides.set("TAG", "3.20")

let resolved: Option<dockerfile.ImageRef> = dockerfile.resolve_from_image(df, 0u64, overrides)
assert resolved == .Some(dockerfile.ImageRef.parse("alpine:3.20"))

let stage_env: dockerfile.VarEnv = dockerfile.stage_effective_env(df, 0u64, overrides)
assert stage_env.get("RELEASE") == .Some("alpine-3.20")
```

### Lint for Security & Best Practices + Export JSON

```blood
let bad: dockerfile.Dockerfile = dockerfile.parse(r#"
FROM ubuntu:latest
WORKDIR relative/path
ENV API_KEY=demo_hardcoded_value
USER root
CMD ./serve
"#)?

let findings: Vec<dockerfile.LintDiagnostic> = bad.lint()
// Reports DL3006, DL3000, BL001, DL3002, DL3025 with exact line/byte spans.
let ast_json: str = dockerfile.to_json(bad)
let lint_json: str = dockerfile.lint_to_json(findings)
let normalized: str = dockerfile.to_dockerfile_string(bad)
```

## Public API Overview

| Module | Key Exports |
|---|---|
| `error.blood` | `Span`, `ErrorKind`, `Error`, `Error.format` |
| `ast.blood` | `Dockerfile`, `ParserDirectives`, `Directive`, `Comment`, `Flag`, `Heredoc`, `CommandForm`, `ImageRef` (`parse`, `to_str`, `is_scratch`, `is_valid_digest`), `KeyValue`, `ArgDecl`, `PortSpec`, `HealthcheckKind`, `Instruction`, `InstructionKind`, all 18 `*Instr` structs, `ParseOptions` |
| `parser.blood` | `parse`, `parse_with`, `Dockerfile.parse`, `Dockerfile.parse_with` |
| `stages.blood` | `Stage`, `StageParent`, `DependencyKind`, `StageDependency`, `UnresolvedStageRef`, `DuplicateStageName`, `StageGraph`, `Dockerfile.stages`, `Dockerfile.stage_graph`, `StageGraph.get`, `StageGraph.get_by_name`, `StageGraph.validate`, `StageGraph.topological_order` |
| `expand.blood` | `VarEnv`, `expand_word`, `expand_word_with_escape`, `expand_word_strict`, `global_arg_env`, `resolve_from_image`, `resolve_from_image_strict`, `stage_env_at`, `stage_effective_env` |
| `lint.blood` | `Severity`, `LintDiagnostic`, `LintOptions`, `lint`, `lint_with`, `Dockerfile.lint` |
| `format.blood` | `to_dockerfile_string`, `Dockerfile.to_dockerfile_string`, `to_json`, `Dockerfile.to_json`, `lint_to_json` |

## Feature Parity & Coverage vs `HewlettPackard/dockerfile-parser-rs`

| Capability | `dockerfile-parser-rs` (`08f3789`) | `Blood-Libs/dockerfile` (`v0.1.0`) |
|---|---|---|
| Core instructions (`FROM`, `RUN`, `CMD`, `ENTRYPOINT`, `COPY`, `ENV`, `ARG`, `LABEL`) | Supported | Supported (plus modern BuildKit flags & multi-ARG) |
| Extended instructions (`ADD`, `EXPOSE`, `WORKDIR`, `USER`, `VOLUME`, `SHELL`, `STOPSIGNAL`, `HEALTHCHECK`, `ONBUILD`, `MAINTAINER`) | `Misc` catch-all only | Full typed AST & strict validation for all 18 instructions |
| Unknown/custom instructions | Always `Misc` | Strict rejection by default; opt-in `ParseOptions { allow_unknown: true }` |
| Parser directives (`# syntax=`, `# escape=\``, `# check=`) & UTF-8 BOM | Not supported | Full support (including Windows backtick escape mode) |
| Line continuations & mid-continuation `#` comments | Backslash only | Dynamic `escape` char (`\` or `` ` ``), LF & CRLF |
| BuildKit heredocs (`<<EOF`, `<<-EOF`, `<<"EOF"`, `<<'EOF'`, multi-heredoc `COPY <<A <<B`) | Not supported | Full support with tab-chomping & expansion metadata |
| OCI `ImageRef { registry, repository, tag, digest }` | Supported (`tag` OR `hash`) | Supported (including combined `:tag@digest` & `${VAR:-def}`) |
| POSIX variable expansion (`$VAR`, `${VAR}`, `:-`, `-`, `:+`, `+`, `\$`) | `$VAR` / `${VAR}` only | Full POSIX modifier suite + global vs stage `ARG`/`ENV` scoping |
| Multi-stage graph, `COPY --from` deps, cycle detection & `topological_order()` | `Stages` partition + `parent`/`root` | Full DAG with `FROM` & `COPY --from`, cycle/invalid-ref detection, Kahn topo sort |
| Built-in security & best-practice linter | Not included | 11 rules + `# check=skip=...` directive support |
| Serializer & RFC 8259 JSON export | `Splicer` text edits | `to_dockerfile_string`, `to_json`, `lint_to_json` |

## Built-in Linter Rules

| Code | Severity | Description |
|---|---|---|
| `DL3000` | `Error` | Use absolute `WORKDIR` path (POSIX `/...`, `$VAR`, or Windows drive `C:\...`) |
| `DL3002` | `Warning` | Last `USER` in a stage should not be `root` or UID `0` |
| `DL3004` | `Error` | Do not use `sudo` inside `RUN` instructions |
| `DL3006` | `Warning` | Always pin an explicit image tag or digest in `FROM` (flags untagged and `:latest`; respects global `ARG` expansion, `scratch`, and stage parents) |
| `DL3020` | `Error` | Use `COPY` instead of `ADD` for local files and directories (allows remote URLs and tar archives) |
| `DL3025` | `Warning` | Prefer JSON exec array form for `CMD` and `ENTRYPOINT` |
| `DL4000` | `Error` | `MAINTAINER` is deprecated; use `LABEL` |
| `DL4005` | `Warning` | Use `SHELL` to change the default shell instead of symlinking `/bin/sh` |
| `BL001` | `Warning` | Potential hardcoded secret (`PASSWORD`, `SECRET`, `TOKEN`, `API_KEY`, `PRIVATE_KEY`, `ACCESS_KEY`, `CREDENTIAL`, etc.) in `ENV` or `ARG` default |
| `BL002` | `Error` | `COPY --from=<ref>` references a nonexistent stage index or stage alias |
| `BL003` | `Error` | Duplicate stage alias defined by multiple `FROM ... AS <name>` instructions |

## Known Limitations

- **Text splicing (`Splicer`):** In-place byte-offset source rewriting (`Splicer` from `dockerfile-parser-rs`) is not included in `v0.1.0`; use `Span` byte offsets directly or `to_dockerfile_string` for normalized emission.
- **Shell AST parsing inside `RUN`:** `RUN` shell commands are parsed as logical strings/heredocs rather than a full POSIX/Bash AST (so deep bash-only lint rules such as `apt-get` cache cleanup are outside `v0.1.0` scope).
- **BuildKit `--mount=type=bind,from=<stage>` dependencies:** `stages.blood` tracks `FROM <stage>` and `COPY --from=<stage|index>` dependencies; extracting `from=` inside `RUN --mount` CSV options is left for a future release.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `dockerfile-parser` 0.9.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`5752582185793701041`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 65-dockerfile Benchmark Workload (Multi-Stage Dockerfile Parsing, Instruction AST & Stage Graph)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.702 ms/call | 1.644 ms/call | **Blood 2.34× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2164 KiB | 3236 KiB | -33% |
| **Native ELF binary** (stripped release) | 278.2 KiB | 1879.8 KiB | -85% |
| **Release build time** (cold) | 2.1s | 12.9s | 6.1× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 2.167 ms/call | 2.779 ms/call | **Blood 1.28× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 162.1 KiB / **54.9 KiB** | 1235.4 KiB / 370.7 KiB | -85% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 107.7 KiB / **42.6 KiB** | 902.3 KiB / 314.7 KiB | -86% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=30 executed=30 passed=30 failed=0 skipped=0 refused=0` (0.81s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 2.34× faster natively** (`0.702 ms` vs `1.644 ms`) and **Blood is 1.28× faster in WASM32** (-86% `Oz` gz), with `0 unsafe`, `caps: []`, -85% native ELF, and -33% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

Licensed under the **MIT License** — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md) for full upstream attribution (`HewlettPackard/dockerfile-parser-rs` @ `08f37891c84d4162daa8d05918e1fdd8f1528624`).
