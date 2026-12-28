# laravel-example-rust

Template for a Laravel Rust package. CI, releases and Renovate come from the shared workflows in
[f4llenz/.github](https://github.com/f4llenz/.github).

## After creating a repository from this template

1. Replace `example` everywhere:
   - `Cargo.toml`: name, `[lib] name`, description, repository, documentation, keywords.
   - `SECURITY.md`: the advisory link.
   - This README: replace it with the package's own README. `src/lib.rs` includes it as the crate
     documentation.

   Then run `cargo update --workspace` to put the new name in `Cargo.lock`. CI builds with `--locked`.
2. Run `bin/package-settings.sh f4llenz/<repo>` from f4llenz/.github, after the first push to
   `main`.
3. Add the repository to the matrix in f4llenz/.github `.github/workflows/framework-canary.yml`.
4. Add the repository to the Renovate app's repository list if the app does not cover all
   repositories.
5. After the first `cargo publish`, add a Trusted Publisher on crates.io: repository
   `f4llenz/<repo>`, workflow `release.yml`. Later releases publish from the tag.

## Release

Add the version's section to `CHANGELOG.md` and bump `version` in `Cargo.toml`, commit, and push a `vX.Y.Z`
tag. The release workflow does the rest.
