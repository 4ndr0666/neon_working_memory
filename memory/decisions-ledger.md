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
| 2026-12-06 | D8 | Reuse host read-only `RUSTUP_HOME` + `RUSTUP_TOOLCHAIN` while isolating `CARGO_HOME`/`CARGO_TARGET_DIR`/`UV_*`/`NPM_*`/`GO*`/`CLAUDE_CONFIG_DIR` so `cargo` never triggers unapproved `static.rust-lang.org` downloads. | LOCKED | Verified `v0.8.3` (`666967f`) |
| 2026-12-07 | D9 | Bound all async sandbox commands with process-group timeouts (`60s` `RUN`, `180s` `INSTALL DEPS`) returning `exit 124` + `timed_out: true` and expose `GET /api/debug/events` + `DEBUG` trace button. | LOCKED | Verified `v0.8.6` (`1d466ab`) + live `theworkpc` trace |
| 2026-12-07 | D10 | Confirmed sandbox VM lacks Git push credentials (`git push --dry-run` failed; no SSH/`gh`/token); guarded `4ndr0_kit.py` update kits remain the canonical delivery channel to `theworkpc` and GitHub. | LOCKED | Verified via `@engineering-operations` §2 check |
| 2026-12-07 | D11 | Curated weekly episode manifest drops ONLY (no arbitrary `+ ADD REPO` daily-driver unlock) — scarcity/curation of *The Next New Thing* weekly releases is the core pitch and value proposition. | LOCKED | Operator confirmed |
| 2026-12-07 | D12 | Mandatory `@4ndr0meda-bootstrap` lockstep rule: every certified `repoforge` round ships with a matching `neon_working_memory` sync kit in the same turn so working memory never lags behind. | LOCKED | Operator mandated |

- **D13 (2026-12-10):** `neon_working_memory` is solely the Witness substrate of record; active thread `c_994a0c030e7db975` promoted as canonical witness thread. Phase 1 of the `4ndr0tools` Rust suite (`4ndr0service-rs`) resides in sibling directory `4ndr0tools/4ndr0service-rs/` inside `4ndr0666/scr`, preserving `4ndr0tools/4ndr0service/` as untouched Bash baseline.
- **D14 (2026-12-11):** Canonical `config/hypr/scripts/Tak0-Per-Window-Switch.sh` retired as an inert compatibility notice on `4ndr0666_hyprland` `main` (`59acec8`); `SHIFT_L + ALT_L` removed from `Keybinds.lua` and `--init` removed from `KeybindsLayoutInit.sh` while global `ALT_L + SHIFT_L` (`KeyboardLayout.sh switch`) remains active. All 7 `config/hypr` shell `pkill rofi` calls user-scoped (`-x -u "$(id -u)" -- rofi`) and `WaybarLayout.sh` hardened with `set -Eeuo pipefail`.
- **D15 (2026-12-11):** Keep `user:4ndr0neering-suckless` lean; safe non-force `[gone]` branch + linked worktree cleanup placed in `user:engineering-operations` (`references/REPOSITORY.md`), and high-signal diff review lenses (silent-failure hunter, 4-axis type-design analyzer, `>=80` confidence gate) placed in standalone `user:diff-review-lenses`.
