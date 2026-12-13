# atto-build.rs

Initial component extraction candidate. The CLI entrypoint is the exact existing public launcher wrapper from commit 4be4ea28a1bd88c07877a15c84b908f402455dce, retaining the MIT license. The root virtual workspace contains the standalone CLI crate. It delegates to the same implementation through an immutable public Git dependency; it is not yet an independent domain engine. Do not make the launcher depend on this component while it still depends on the launcher: that would introduce a dependency cycle.

Scope remains function-coverage Wasm build, not universal multi-backend build. The dependency lock is not yet resolved, and direct vs launcher-mediated real operation parity is pending. The descriptor is metadata only, not release catalog admission.

Run `cargo build` and `cargo test` to qualify the candidate and commit a Cargo-resolved lock before release. No source code was copied from private repositories.
