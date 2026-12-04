# Contributing

Run the checks CI runs before you open a pull request: `cargo fmt --check`,
`cargo clippy --all-targets --all-features -- -D warnings`, `cargo test --all-targets --all-features`,
`cargo test --doc` and `RUSTDOCFLAGS="-D warnings" cargo doc --no-deps`.

- Each `rust` block in the README is a doctest. Mark a block `no_run` when it needs an application.
- Add a line to `CHANGELOG.md` under `## Unreleased`.
