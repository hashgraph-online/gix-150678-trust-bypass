# Mitigation: CVE-2026-150678 (gix)

Source: [HOL writeup](https://hol.org/blog/gix-150678-trust-bypass)

## Fix

Upgrade to the November 22, 2026 releases or later:

- gix 0.91.0
- gix-config 0.63.0
- gix-submodule 0.37.0

These releases close CVE-2026-150678 and CVE-2026-147644. The upgrade is the whole answer; there is no separate configuration change required.

## Finding where gix is used

gix is usually compiled into another tool rather than installed directly, so the version that matters is the one pinned in each project.

- Search each Rust project's lockfile for the gix entry: `grep -A1 'name = "gix"' Cargo.lock`
- Run `cargo update -p gix` (and for gix-config and gix-submodule) in projects you control, then rebuild and redeploy.
- For third-party tools that embed or vendor gix, install the vendor release that moves to 0.91.0 or later.

## Until every tool is upgraded

- Avoid opening repositories from untrusted sources with tools that still pin gix 0.90.0 or lower.
- Run automation that clones untrusted code in isolated, low-privilege environments without access to SSH keys or stored credentials.
- Keep CI runners that process external pull requests separate from runners holding deployment secrets.
