# Security policy

`colourme` treats configs, schemes, and templates as trusted local input.
`post_hook` commands are executed with `sh -c`, and template values are
substituted into the command without shell quoting. Do not render untrusted
configs or schemes.

Use `--no-hooks` for untrusted configs and `--dry-run` to inspect a plan
without writing files or running hooks.

See [docs/security.md](docs/security.md) for the full trust model.

Report security-sensitive issues privately to the maintainer rather than in a
public issue.
