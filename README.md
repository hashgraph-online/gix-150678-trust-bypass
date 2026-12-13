# CVE-2026-150678: a supplied repo's config stays trusted in gix (defensive notes)

Defensive companion to the HOL writeup: **[How to fix CVE-2026-150678: a supplied repo's config stays trusted in gix](https://hol.org/blog/gix-150678-trust-bypass)**

This repository contains no exploit code or reproduction steps. It summarizes the public advisory and the fix described in the HOL post.

## Summary

| Field | Value |
| --- | --- |
| CVE | CVE-2026-150678 (related: CVE-2026-147644) |
| Product | gix (gitoxide), the pure-Rust Git implementation, plus gix-config and gix-submodule |
| Affected versions | gix 0.90.0 and earlier, gix-config 0.62.2 and earlier, gix-submodule 0.36.1 and earlier |
| Fixed versions | gix 0.91.0, gix-config 0.63.0, gix-submodule 0.37.0 (released November 22, 2026) |
| Severity | CVE-2026-150678: CVSS 4.0 score 7.3 (VulnCheck). CVE-2026-147644: CVSS 4.0 score 2.4 |
| Vector | Local. A tool built on gix has to open a repository someone else supplied |
| Impact | Command-carrying settings in a foreign .git/config (filter drivers, core.sshCommand, credential.helper) can be honoured with the rights of whoever opened the repository |
| Advisories | GitoxideLabs GHSA-4c7q-gfc8-47vh, GitHub Advisory Database GHSA-8585-r84j-3fx3 |
| Known exploitation | None reported. Not in the CISA KEV catalog (checked December 13, 2026, catalog version 2026.12.11) |

When gix opens a repository whose configured worktree is owned by someone else or is missing, it lowers the repository's trust level but, before the fix, left the already-read configuration sections marked as fully trusted. Settings that should have been ignored for a foreign repository were therefore treated as safe. The same advisory also covers reduced-trust config readers that skipped the trust filter (CVE-2026-147644) and a .gitmodules parsing disagreement with C git.

## What to do now

1. Upgrade to gix 0.91.0, gix-config 0.63.0 and gix-submodule 0.37.0 or later.
2. Check the version pinned in each project's Cargo.lock, since gix is usually a transitive dependency compiled into another tool. Anything at 0.90.0 or lower still carries the flaw.
3. Where a tool vendors gix, take that tool's own update that moves to the fixed version.
4. Prioritize automation that clones or opens repositories it did not create, such as CI jobs and agents that check out untrusted code.

See [MITIGATION.md](MITIGATION.md) and [DETECTION.md](DETECTION.md).

## How HOL Guard helps

AI coding agents clone repositories, run checkouts and add Rust dependencies on your behalf. HOL Guard sits between the agent and your machine and checks risky steps before they run, such as opening a repository from an untrusted source with a tool that pins gix 0.90.0 or lower, adding or keeping a vulnerable gix version in Cargo.lock, or a checkout that would register filter drivers, an SSH command or a credential helper from a repository's own config. Guard can flag or block that step so you can review it first.

- Download HOL Guard (free and open source): https://hol.org/guard/install

## References

- HOL writeup: https://hol.org/blog/gix-150678-trust-bypass
- CVE record: https://www.cve.org/CVERecord?id=CVE-2026-150678
- Related CVE record: https://www.cve.org/CVERecord?id=CVE-2026-147644
- gix changelog (0.91.0 release notes): https://github.com/GitoxideLabs/gitoxide/blob/main/gix/CHANGELOG.md

Maintained by [Hashgraph Online (HOL)](https://hol.org).
