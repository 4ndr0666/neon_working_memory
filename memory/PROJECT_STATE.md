# PROJECT_STATE — repoforge & Witness Working Memory

- **Canonical Protocol Repo:** `https://github.com/4ndr0666/4NDR0MEDA` (`main` @ `b5bc6d6ce567db4106da319bb93bceac11bfe98a`, `A13` `PROTOCOL.md` v1.5)
- **Working-Memory Substrate:** `https://github.com/4ndr0666/neon_working_memory` (`main`, witness thread `c_c2c6d5d59b69f097`)
- **Active Project Repo:** `https://github.com/4ndr0666/repoforge` (`Apache-2.0`, host path `/home/git/clone/4ndr0666/repoforge`)
- **Latest Certified `repoforge` Build:** `v0.8.6` (`round-22`, commit `1d466abd2292537e5bd7d4616f7be055cbb44f37`, `24/24` tests, `8/8 CERTIFIED`, `18/18 GREEN`)
- **Secondary Project (`dashboards` — Completed):** `https://github.com/4ndr0666/dashboards` (`v12.7-round-1`, local certified tip `22a14bf4517793279474d4e417d0b969b7686935`, `4ndr0prompts_12.7_UNIFIED.html`, `4/4 CERTIFIED`, `14/14 GREEN`)

## Verified Current State (`repoforge v0.8.6`)
- **Core & Sandbox (`crates/core`):**
  - 13 July 10 dogfood manifests pinned to live upstream `commit_sha` values in `registry/manifests/*.toml` with `notes`, `repo_url`, and declared registry egress domains.
  - Real HTTP/HTTPS `CONNECT` forward proxy (`EgressBudgetProxy`) enforcing `declared_egress_domains` (`EGRESS_VIOLATION`) and hard USD spend caps (`BUDGET_EXCEEDED`).
  - Ed25519 detached signature verification (`ed25519-dalek`), deterministic 5-dimension scorecard rubric (Setup 25, OS 20, Egress 25, Cost 15, Teardown 15).
  - Bounded `SandboxRun::run_command_async_timeout` (`60s` for `RUN`, `180s` for `INSTALL DEPS`) with process-group `SIGKILL` (`terminate_pid`), read-only permission relaxation before teardown (`remove_dir_all_force`), and `/usr/bin/kill -s KILL -- -<pgid>` orphan GC.
- **Adapters & Brief (`crates/adapters`, `crates/cli`):**
  - Universal per-language toolchain isolation (`CARGO_HOME`, `CARGO_TARGET_DIR`, `UV_*` with `UV_PYTHON_DOWNLOADS=never`, `NPM_*`, `GO*`, `CLAUDE_CONFIG_DIR`) while reusing host read-only `RUSTUP_HOME` + `RUSTUP_TOOLCHAIN` so `cargo` never triggers `static.rust-lang.org` downloads.
  - Idempotent `uv venv --clear` Python recipe and deterministic `RepoBrief` extractor (`repoforge brief` + `POST /api/try/brief`) with optional `REPOFORGE_LLM_URL` 12s timeout.
- **Web UI (`crates/ui`, `tokens/3lg-tokens.json`):**
  - Full `3LG-UI-001` v1.0 (`3lectric 6lass`) plate, preserved `chamfer-box` across all console states, `escHtml()` sanitization across all `innerHTML` sites, live `EGRESS | REQ | VIOLATIONS | SPEND` telemetry strip auto-refreshed in `RUN`/`INSTALL DEPS` `finally` blocks.
  - Unambiguous `[INSTALL DEPS: OK (exit 0 · Xs)]` / `[stderr / warnings (exit 0 — install succeeded)]` vs `[FAILED]` / `[TIMEOUT]` banners, plus `GET /api/debug/events` (100-event server ring buffer) and one-click copyable **`DEBUG`** trace button in the `FILE MANAGER` header.
- **Live Host Verification (`theworkpc`, 2026-12-07):**
  - `alibaba/page-agent`: `POST /api/verify` `Pass` (`10.9s`), `POST /api/try/start` `exit=0` (`886ms`, recipe `npm ci (Node.js)`), `POST /api/try/install` `npm ci --no-audit --no-fund` `exit=0` (`53.6s`, `timed_out=false`, `violations=0`, `16 ok / 0 blk`, `$0.00 / $0.10`).
- **Verification Gates (`v0.8.6`):**
  - `node --check`: `0` errors · `cargo fmt --all -- --check`: OK · `cargo clippy --workspace --all-targets -- -D warnings`: OK · `cargo test --workspace`: `24/24` passing · `4ndr0_converge.py`: `CERTIFIED 8/8` · `4ndr0_kit.py`: `BATTERY: GREEN 18/18`.

## Pending / Open Work
1. Cross-adapter live dogfood on `theworkpc`: Python (`StarTrail-org/PixelRAG`), Rust (`ogulcancelik/herdr`), and Node (`diegosouzapw/OmniRoute` / `facebook/astryx`), plus `BRIEF` + `DESTROY SESSION` clean teardown check on `alibaba/page-agent`.
2. Next `repoforge` capability milestone (e.g., exportable Evidence Card download from UI, multi-session switcher, or v1.1 `DB-001`–`DB-012` System One integration).
3. Operator-owned optional gate `wo6_operator_live_poc_approval` (live paid-API scan / external pitch to `hi@thenextnewthing.ai`).
