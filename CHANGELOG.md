# Changelog

All notable changes to `dockerfile` are documented in this file.

## [0.1.0] - 2026-12-30

### Added
- **Lexer & Parser Directives (`lexer.blood`, `error.blood`):**
  - Top-of-file BuildKit parser directives (`# syntax=...`, `# escape=\` / `# escape=\``, `# check=...`) with duplicate and invalid-escape validation.
  - UTF-8 BOM stripping, LF/CRLF normalization, line continuation joining (`<escape>[ \t]*\r?\n`) with BuildKit mid-continuation `#` comment and blank-line skipping, multiline quoted `LABEL` support, and exact `(start_line, end_line, byte_start, byte_end)` `Span` tracking on every instruction, flag, key/value, heredoc, comment, and error.
  - Full BuildKit heredoc support (`<<EOF`, `<<-EOF` leading-tab stripping, `<<"EOF"`/`<<'EOF'` no-expansion markers, `<<-"EOF"`/`<<-'EOF'`, and multiple heredocs on a single `RUN`, `COPY`, or `ADD` line) while avoiding false positives on bash here-strings (`<<<`) and bit shifts (`1 << 2`).
- **Complete 18-Instruction AST & Recursive-Descent Parser (`ast.blood`, `parser.blood`):**
  - First-class typed AST structs for all 18 standard Dockerfile / Containerfile instructions: `FROM`, `RUN`, `CMD`, `ENTRYPOINT`, `COPY`, `ADD`, `ENV`, `ARG`, `LABEL`, `EXPOSE`, `WORKDIR`, `USER`, `VOLUME`, `SHELL`, `STOPSIGNAL`, `HEALTHCHECK`, `ONBUILD` (recursive boxed instruction), and `MAINTAINER`, plus optional `ParseOptions { allow_unknown: true }` support for custom directives.
  - Structured OCI `ImageRef { registry, repository, tag, digest }` parser/formatter supporting Docker Hub shorthand, custom registries with ports, `localhost`, `:tag`, `@digest` (with `sha256`/`sha384`/`sha512` validation), combined `:tag@digest`, and `${VAR:-default}` references.
  - Accurate `CommandForm` disambiguation between JSON exec arrays (`["cmd", "arg"]`), BuildKit heredocs, and POSIX shell commands starting with `[` (e.g. `[ -f /etc/hosts ] && echo ok`).
  - Both modern `k=v` and legacy `k v` forms for `ENV` and `LABEL`, multi-arg `ARG A=1 B=2`, and full BuildKit flag validation (`--platform`, `--mount`, `--network`, `--security`, `--from`, `--chown`, `--chmod`, `--link`, `--parents`, `--exclude`, `--keep-git-dir`, `--checksum`, `--interval`, `--timeout`, `--start-period`, `--start-interval`, `--retries`).
- **Multi-Stage Build Graph (`stages.blood`):**
  - `Dockerfile.stages()` and `Dockerfile.stage_graph()` separating `global_args` from stages `0..N` with direct `parent`, transitive `root`, `FROM <stage>` and `COPY --from=<stage|index>` dependencies, external image `--from` tracking, duplicate stage name tracking, cycle detection (`ErrorKind.StageCycle`), invalid `--from` detection (`ErrorKind.InvalidStageRef`), and deterministic Kahn `topological_order()`.
- **POSIX Variable Expansion (`expand.blood`):**
  - HashDoS-safe `VarEnv` backed by `std.SecureMap` with deterministic `SipKey` (`caps: []`).
  - `expand_word`, `expand_word_with_escape`, and `expand_word_strict` implementing `$VAR`, `${VAR}`, `${VAR:-default}`, `${VAR-default}`, `${VAR:+alt}`, `${VAR+alt}`, nested defaults, and `\$` / `<escape>$` escapes.
  - Scope-aware `global_arg_env`, `resolve_from_image`, `resolve_from_image_strict`, `stage_env_at`, and `stage_effective_env` matching Docker/BuildKit global `ARG` vs stage `ARG` + `ENV` rules.
- **Built-in Security & Best-Practice Linter (`lint.blood`):**
  - 11 built-in rules (`DL3000`, `DL3002`, `DL3004`, `DL3006`, `DL3020`, `DL3025`, `DL4000`, `DL4005`, `BL001`, `BL002`, `BL003`) with `LintOptions` and BuildKit `# check=skip=...` directive support.
- **Serializer & JSON Exporter (`format.blood`):**
  - Roundtrip-safe `to_dockerfile_string(df)` and structured RFC 8259 `to_json(df)` / `lint_to_json(diags)` powered by `std.json.Writer`.
- **Verification Suite:** 30 Blood test suites (including ported upstream `dockerfile-parser-rs` cases and 4 `std.Tape` property/fuzz tests verified across 100 seeds).
