---
"@googleworkspace/cli": patch
---

Performance and build optimizations

- executor: build the reqwest client once before the pagination loop instead
  of on every page, reusing the connection pool/TLS state across pages.
- main: consolidate three redundant full scans of argv into a single pass that
  extracts the service name, --api-version override, and filtered subcommand
  args together.
- discovery: replace the silently-discarded cache-write error with a
  tracing::warn! so a read-only/full cache directory surfaces instead of
  silently forcing a network refetch on every run.
- Cargo.toml: add an optimized [profile.release] (thin LTO, single codegen
  unit, strip symbols) so local/dev release builds match dist builds.
- script: fix a pre-existing clippy::collapsible_match warning to keep
  `cargo clippy -- -D warnings` green.
