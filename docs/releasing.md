# Releasing

This document covers releases of `colourme` and, when its API changes,
`colour_utils`.

## Versioning

`colourme` is pre-1.0:

- **patch** (`0.2.1`): bug fixes and documentation
- **minor** (`0.3.0`): features, and potentially breaking CLI/config/template
  changes
- **1.0**: when the CLI, config schema, and template language are stable

Breaking changes must be called out in the changelog before release.

`colour_utils` follows the same pre-1.0 rule. Publish a new `colour_utils`
version first when its public API changes, then update `colourme`'s dependency.

## Prepare

1. Update `CHANGELOG.md`:
   - move relevant items from `[Unreleased]` into the new version;
   - add the release date;
   - leave a fresh empty `[Unreleased]` section.
2. Bump the version in `Cargo.toml`.
3. Bump the hard-coded `version` in `flake.nix`.
4. Refresh `Cargo.lock` with `cargo check`.
5. Commit:

   ```bash
   git add Cargo.toml Cargo.lock flake.nix CHANGELOG.md
   git commit -m "chore: release X.Y.Z"
   ```

## Verify

Run the full gate from a clean checkout:

```bash
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
cargo package
nix flake check

cargo run -- \
  --config examples/basic/config.toml \
  --schemes-dir examples/basic/schemes \
  --dest-root /tmp/colourme-release-example \
  Example
```

Also verify the clean install path:

```bash
cargo install --path . --root /tmp/colourme-install
/tmp/colourme-install/bin/colourme --version
```

## Publish

`colourme` is not on crates.io until issue #30 is complete. Once it is:

```bash
cargo publish --dry-run
cargo publish
```

This requires a verified crates.io account and a local `cargo login`.

## Tag and release

```bash
git tag -a vX.Y.Z -m "colourme X.Y.Z"
git push origin main
git push origin vX.Y.Z
gh release create vX.Y.Z \
  --title "colourme X.Y.Z" \
  --notes-file /tmp/colourme-release-notes.md
```

Release notes should summarise user-visible changes and call out breaking
changes.

## Post-release

- Confirm docs.rs builds the published crate.
- Confirm the crates.io version and README/licence links are correct.
- Update the Home Manager/NixOS configuration to the new tag or version.
- Close the release milestone.
