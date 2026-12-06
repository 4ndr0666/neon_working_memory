# Decisions Ledger (Append-Only)

| Date (UTC) | ID | Decision | Status | Evidence / Authority |
| --- | --- | --- | --- | --- |
| 2026-12-05 | D1 | Repo/binary name `repoforge`, license `Apache-2.0` (`4ndr0666/repoforge`). | LOCKED | Operator confirmed |
| 2026-12-05 | D2 | OCI backend: auto-detect rootless `podman` first on Linux, `docker` fallback on macOS/Windows; fail closed if neither reachable. | LOCKED | Operator confirmed |
| 2026-12-05 | D3 | Visual frontend: Rust-served `127.0.0.1` Axum web UI (`crates/ui`) for v1. | LOCKED | Operator confirmed |
| 2026-12-05 | D4 | Mandatory local HTTP/HTTPS forward proxy (`EgressBudgetProxy`) enforcing `declared_egress_domains` and hard USD cap (`$0.50` default). | LOCKED | Operator confirmed |
| 2026-12-05 | D5 | Ed25519 detached signature verification (`ed25519-dalek`) in `crates/core`. | LOCKED | Operator confirmed |
| 2026-12-05 | D6 | Deterministic-only v1 (typed `Verdict` + 5-dimension rubric); reserve `DB-001`–`DB-012` System One slot for v1.1. | LOCKED | Operator confirmed |
| 2026-12-05 | D7 | Adopt `3LG-UI-001` v1.0 (`3lectric 6lass`) visual specification and canonical tokens (`tokens/3lg-tokens.json`) while preserving `round-15` navigable `FILE MANAGER` drawer and `INSTALL DEPS`. | LOCKED | Operator attached spec + reference plate (`round-16` / `round-17`) |
