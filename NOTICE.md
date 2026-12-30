# Third-Party Notices and Attribution

This package (`dockerfile`) is an independent, clean-room implementation of a **Dockerfile / Containerfile** parser, AST, BuildKit heredoc processor, multi-stage dependency graph engine, POSIX Docker variable expander, security/best-practice linter, formatter, and JSON exporter written in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`, zero I/O, zero external dependencies, compatible with native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Upstream References Studied

### 1. `HewlettPackard/dockerfile-parser-rs`
- **Repository:** <https://github.com/HewlettPackard/dockerfile-parser-rs>
- **Commit studied:** `08f37891c84d4162daa8d05918e1fdd8f1528624`
- **Original License:** MIT (`SPDX-License-Identifier: MIT`)
- **Original Copyright:** `(C) Copyright 2019-2020 Hewlett Packard Enterprise Development LP`

The grammar structure, image reference parsing rules (`src/image.rs`), multi-stage parent/root semantics (`src/stage.rs`), line continuation / inline comment behavior, and real-world test cases (`tests/parsing.rs`, `Dockerfile.test`, `src/instructions/*.rs`) from `HewlettPackard/dockerfile-parser-rs` were studied and ported to pure Blood, then extended to cover all 18 standard Dockerfile instructions, BuildKit parser directives (`# syntax=`, `# escape=\``, `# check=`), BuildKit heredocs, full POSIX `${VAR:-default}`/`${VAR-default}`/`${VAR:+alt}`/`${VAR+alt}` expansion, DAG cycle detection & topological sorting, a built-in Hadolint/BuildKit-inspired linter, and clean Dockerfile / RFC 8259 JSON serialization.

### 2. Docker & BuildKit Dockerfile Frontend Specifications
- **Dockerfile Reference:** <https://docs.docker.com/reference/dockerfile/>
- **BuildKit Dockerfile Frontend (`moby/buildkit`):** parser directives, heredoc syntax (`<<EOF`, `<<-EOF`, `<<"EOF"`, `<<'EOF'`), instruction flags (`--mount`, `--link`, `--parents`, `--exclude`, `--start-interval`, `--checksum`, `--keep-git-dir`), and POSIX shell word expansion semantics.
- **Hadolint Rule Conventions:** `DL3000`, `DL3002`, `DL3004`, `DL3006`, `DL3020`, `DL3025`, `DL4000`, `DL4005` diagnostic rule identifiers and semantics.
