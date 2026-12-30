# `dockerfile`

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

## Credits & License

Licensed under the **MIT License** — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md) for full upstream attribution (`HewlettPackard/dockerfile-parser-rs` @ `08f37891c84d4162daa8d05918e1fdd8f1528624`).
