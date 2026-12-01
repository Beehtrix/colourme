# Contributing to colourme

Thanks for helping improve `colourme`.

## Before you start

- Check the open issues and milestones. Each issue has acceptance criteria and
  a milestone.
- Prefer one issue per branch and pull request.
- If you want to work on something that is not yet tracked, open an issue
  first so the scope is clear.
- For security-sensitive reports, follow [docs/security.md](docs/security.md)
  instead of opening a public issue.

## Development environment

The repository has a Nix flake and a direnv configuration:

```bash
nix develop
# or, with direnv installed:
direnv allow
```

Run the same checks as CI:

```bash
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
nix flake check
```

The example is a good smoke test:

```bash
cargo run -- \
  --config examples/basic/config.toml \
  --schemes-dir examples/basic/schemes \
  --dest-root /tmp/colourme-example \
  Example
```

### Working on `colour_utils` at the same time

`colourme` depends on the published `colour_utils` crate. To use a local
checkout temporarily, add this to `Cargo.toml` and remove it before committing:

```toml
[patch.crates-io]
colour_utils = { path = "../colour_utils" }
```

## Branches and pull requests

- Branch name: `<type>/<issue-number>-<slug>`, for example
  `feat/25-list-flag`.
- Keep PRs focused. One issue per PR unless the issues are tightly coupled.
- Link the issue in the PR body with `Closes #N`.
- Make sure CI is green before asking for review.
- Add or update tests for behaviour changes.
- Update the relevant docs when the CLI, config schema, or template language
  changes.
- Do not merge without maintainer approval.

Use conventional commit prefixes where they fit:

```text
feat:     user-visible feature
fix:      bug fix
docs:     documentation only
refactor: internal change with no behaviour change
test:     tests only
ci:       CI/workflow change
chore:    tooling, metadata, dependencies
```

## Code guidelines

- Prefer small, focused modules and pure functions where practical.
- Return actionable errors; include the entry, path, or expression involved.
- Do not write to the user's real config in tests. Use temporary directories.
- Keep `main.rs` changes minimal while the library split (#10) is pending.
- Run `cargo fmt` before committing.

## Code of conduct

Be respectful and constructive. Harassment, personal attacks, and
discriminatory behaviour are not acceptable in issues, pull requests,
discussions, or other project spaces.

If a conversation becomes hostile, stop and involve the maintainer. The
maintainer may edit or remove comments, close threads, or block participants
who do not follow these expectations.

## Licence

By contributing, you agree that your contribution is dual licensed under
`MIT OR Apache-2.0`, matching the rest of the project.
