# atto-build.rs

Initial component extraction candidate. The CLI entrypoint is the exact existing public launcher wrapper from commit 4be4ea28a1bd88c07877a15c84b908f402455dce, retaining the MIT license. The root virtual workspace contains the standalone CLI crate. It delegates to the same implementation through an immutable public Git dependency; it is not yet an independent domain engine. Do not make the launcher depend on this component while it still depends on the launcher: that would introduce a dependency cycle.

Scope remains function-coverage Wasm build, not universal multi-backend build. The dependency lock is not yet resolved, and direct vs launcher-mediated real operation parity is pending. The descriptor is metadata only, not release catalog admission.

Run `cargo build` and `cargo test` to qualify the candidate and commit a Cargo-resolved lock before release. No source code was copied from private repositories.

## CLI command and option reference

Canonical launcher: `atto build FILE --coverage=functions -o OUTPUT.wasm [--compiler PROGRAM]`.

This PR's standalone candidate uses the identical pinned parser as that launcher, with binary spelling `atto-build` instead of `atto build`. The only coverage mode is `functions`; the output path (`-o` or `--output`) and source file are required. An optional explicit compiler executable overrides the pinned compiler. Output must not already exist. `-h/--help` and `-V/--version` come from clap. This is a bounded instrumented Wasm build, not a general build engine. The parser blob at the pinned dependency is b16d0414568f7e07daff816eafcfc3985d97012f.

Historical Zed-first build/cache contracts and static/dynamic/mixed linking proposals remain in [launcher #61](https://github.com/atto-lang/atto-cli/pull/61) and [#62](https://github.com/atto-lang/atto-cli/pull/62); these do not add supported flags to this candidate. Central [CLI recovery #6](https://github.com/atto-lang/atto-cli-spec.md/pull/6). Source inspection only; no new executed test claim.

### Specification and qualification

Candidate v1 sources: [commands](https://github.com/atto-lang/atto-cli-spec.md/blob/35de2dfed406db2ad4b74a78ce99ae7b6ff81362/spec/commands-v1.md), [dispatch](https://github.com/atto-lang/atto-cli-spec.md/blob/35de2dfed406db2ad4b74a78ce99ae7b6ff81362/spec/dispatch-v1.md), [manifest/distribution](https://github.com/atto-lang/atto-cli-spec.md/blob/35de2dfed406db2ad4b74a78ce99ae7b6ff81362/spec/cli-manifest-v1.md), [Rust repository layout](https://github.com/atto-lang/atto-cli-spec.md/blob/35de2dfed406db2ad4b74a78ce99ae7b6ff81362/spec/repository-layout-v1.md), [conformance](https://github.com/atto-lang/atto-cli-spec.md/blob/35de2dfed406db2ad4b74a78ce99ae7b6ff81362/spec/conformance-v1.md). These are contract requirements, not release evidence. The component owns its parser; generic launcher forwarding preserves native arguments and structured stdout. Managed installation requires a reviewed exact-version catalog, verified artifacts and qualified direct/launcher operation tests; layout/help alone is not qualification. Record unsupported and not-executed cases explicitly.
