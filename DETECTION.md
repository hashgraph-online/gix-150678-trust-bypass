# Detection and monitoring: CVE-2026-150678 (gix)

Source: [HOL writeup](https://hol.org/blog/gix-150678-trust-bypass)

No exploitation has been reported, and neither CVE is in the CISA KEV catalog as of December 13, 2026. These notes help confirm exposure and spot suspicious repositories.

## Exposure inventory

- Inventory Cargo.lock files across repositories and build images for gix at 0.90.0 or lower, gix-config at 0.62.2 or lower, and gix-submodule at 0.36.1 or lower.
- Use your software composition analysis or `cargo audit` tooling to flag GHSA-8585-r84j-3fx3 and the two CVE ids.
- List internal tools, CI steps and agents that open repositories they did not create.

## Signs worth reviewing

- Repositories received from outside your organization whose .git/config defines filter drivers, core.sshCommand or credential.helper.
- Repositories whose configured worktree points at a directory owned by another user or at a path that does not exist.
- .gitmodules files that git and other tools report with different submodule URLs.
- Unexpected child processes spawned by Git tooling during checkout, filtering, fetch or credential prompts.

## After upgrading

- Confirm every lockfile and shipped binary resolves gix 0.91.0 or later.
- Review recent runs of automation that opened untrusted repositories on old versions, and rotate SSH keys or credentials those environments could reach if anything above looks off.
