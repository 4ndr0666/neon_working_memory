# PROJECT_STATE — repoforge & Witness Working Memory

- **Canonical Protocol Repo:** `https://github.com/4ndr0666/4NDR0MEDA` (`main` @ `b5bc6d6ce567db4106da319bb93bceac11bfe98a`, `A13` `PROTOCOL.md` v1.5)
- **Working-Memory Substrate:** `https://github.com/4ndr0666/neon_working_memory` (`main`, witness thread `c_c2c6d5d59b69f097`)
- **Active Project Repo:** `https://github.com/4ndr0666/repoforge` (`Apache-2.0`, host path `/home/git/clone/4ndr0666/repoforge`)
- **Latest Certified Build:** `repoforge v0.8.1` (`round-17`, commit `e5aff4c5304954fac3ea46d0116ce6886a472b46`, `PIN_TIP_TREE` `feeedbf7bed13df82ba042a030886ff3c0bd84a8`)

## Verified Current State
- **Core & Adapters (`crates/core`, `crates/adapters`, `crates/cli`):**
  - 13 July 10 dogfood manifests pinned to live upstream `commit_sha` values in `registry/manifests/*.toml`.
  - Real HTTP/HTTPS `CONNECT` forward proxy (`EgressBudgetProxy`) enforcing `declared_egress_domains` (`EGRESS_VIOLATION`) and hard USD spend caps (`BUDGET_EXCEEDED`).
  - Ed25519 detached signature verification (`ed25519-dalek`), deterministic 5-dimension scorecard rubric (Setup Friction 25, Cross-Platform Parity 20, Egress & Secret Hygiene 25, Cost Transparency 15, Clean Teardown 15).
  - Non-blocking `SandboxRun::run_command_async` (`tokio::task::spawn_blocking`) + `tokio::sync::Mutex` on live Try sessions; `/usr/bin/kill -s KILL -- -<pgid>` crash-recovery & orphan GC.
- **Web UI (`crates/ui`, `tokens/3lg-tokens.json`):**
  - Implements `3LG-UI-001` v1.0 (`3lectric 6lass`): full-bleed horizontal brushed-titanium substrate, true two-layer 8-sided 45-degree chamfered borders, `Cinzel Decorative` strictly on `RepoForge` wordmark and `Ψ` core, `Orbitron` for structural display, `JetBrains Mono` for operational data, cold inactive controls, single `#15FFFF` active emitter.
  - Preserves `round-15` navigable 4-column `FILE MANAGER` drawer (`POST /api/try/ls`), subdir-anchored `RUN`, and auto-detected `INSTALL DEPS` (`POST /api/try/install`).
- **Verification Gates (`v0.8.1`):**
  - `node --check`: `0` errors.
  - `cargo fmt --all -- --check`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace`: `14/14` passing.
  - `4ndr0_converge.py`: `CERTIFIED 8/8` mandatory gates (`contracts/convergence-contract.json`).
  - `4ndr0_kit.py`: `BATTERY: GREEN 18/18` (`P0-P7`, `P1B`, `P1C`, `RED_CONTROL`).

## Pending / Open Work
1. Operator live dogfood test of an executable code repo (`diegosouzapw/OmniRoute`, `facebook/astryx`, or `StarTrail-org/PixelRAG`) via `INSTALL DEPS` in `v0.8.1`.
2. Live Egress & Budget Telemetry Strip in the Workbench header (`EGRESS`, `VIOLATIONS`, `SPEND`) wired to active `EgressBudgetProxy` counters.
3. Optional entrypoint/script auto-fill for detected Node/Python/Container repos.
4. Operator-owned optional gate `wo6_operator_live_poc_approval` (live paid-API scan / external pitch to `hi@thenextnewthing.ai`).
