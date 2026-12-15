# PROJECT_STATE — repoforge & Witness Working Memory

- **Canonical Protocol Repo:** `https://github.com/4ndr0666/4NDR0MEDA` (`main` @ `b5bc6d6ce567db4106da319bb93bceac11bfe98a`, `A13` `PROTOCOL.md` v1.5)
- **Working-Memory Substrate:** `https://github.com/4ndr0666/neon_working_memory` (`main`, witness thread `c_e8986f42311e3361`)
- **Active Project Repo:** `https://github.com/4ndr0666/repoforge` (`Apache-2.0`, host path `/home/git/clone/4ndr0666/repoforge`)
- **Latest Certified `repoforge` Build:** `v1.0.4` (`d710378dcd70e8b3408df4ea71418a36d597d3f1`, PUBLISHED LIVE `https://github.com/4ndr0666/repoforge/releases/tag/v1.0.4`, `draft=false`, 4/4 cross-OS assets: `repoforge-linux-x86_64.tar.gz`, `repoforge-macos-aarch64.tar.gz`, `repoforge-windows-x86_64.zip`, `SHA256SUMS.txt`; `63/63` tests `--locked`, `cargo fmt`/`clippy -D warnings` OK; fixes Windows `\?\` canonicalize `cmd /C cd /d` failure + 5x40ms handle-release retry in `crates/core/src/sandbox.rs` and `crates/adapters/src/recipes.rs`)
- **Dogfood Target (`4ndr0mpv` — DONE / SHIPPED `v1.0.0`):** `https://github.com/4ndr0666/4ndr0mpv` (`origin/main` @ `a79bd6c002c6552f4e037de62d430b42a8ad6df5`, tag `v1.0.0` @ `e51c421a8f587bc97db018ff7b36994926c0621c`, MIT license, 70/70 payloads, 9/9 check gates, 5/5 smoke suites, 3/3 HEAD checks GREEN, 0 open CodeQL alerts; closed)
- **GitHub Automation CLI (`gh-4ndr0repo` — SHIPPED `v1.0.0`):** `https://github.com/4ndr0666/gh-4ndr0repo` (`origin/main` @ `9493ae52fdc6fe718cf51ed61603080054f02718`, signed tag `v1.0.0`, MIT license, 3LG-UI-001 `assets/banner.svg`, 3/3 HEAD checks GREEN [Build & Verify + CodeQL py/actions], zero-dep Python 3 `gh` extension for `scaffold`/`harden`/`audit`/`init`; `v1.1.0` retroactive backward-compatibility patch delivered for existing repos)
- **Product Positioning (Locked `D11`):** Curated, signed weekly episode manifest drops from *The Next New Thing* ONLY (no arbitrary `+ ADD REPO` unlock — curated weekly mandate drops are the core pitch and value proposition).
- **Secondary Project (`dashboards` — Completed):** `https://github.com/4ndr0666/dashboards` (`v12.7-round-1`, local certified tip `22a14bf4517793279474d4e417d0b969b7686935`, `4ndr0prompts_12.7_UNIFIED.html`, `4/4 CERTIFIED`, `14/14 GREEN`)

## Verified Current State (`repoforge v0.9.23`)
- **Core & Proxy (`crates/core`):**
  - 13 July 10 dogfood manifests pinned to live upstream `commit_sha` values in `registry/manifests/*.toml` with `notes`, `repo_url`, and declared registry egress domains.
  - Real HTTP/HTTPS `CONNECT` forward proxy (`EgressBudgetProxy`) enforcing `declared_egress_domains` (`EGRESS_VIOLATION`), hard USD spend caps (`BUDGET_EXCEEDED`), and lock-free real-time `AtomicU64` `bytes_transferred` counting via `pump_counted`.
  - Ed25519 detached signature verification (`ed25519-dalek`), deterministic 5-dimension scorecard rubric (Setup 25, OS 20, Egress 25, Cost 15, Teardown 15; fail-closed non-pass grading: `FAIL_PREFLIGHT` -> `F`, `UNSUPPORTED_OS` -> `N/A`, unexecuted dimensions zeroed).
  - Bounded `SandboxRun::run_command_async_timeout` (`60s` `RUN`, `180s` `INSTALL DEPS`) with process-group `SIGKILL`, `track_pid()` + `<sandbox_root>/terminal_pids.txt` reaping in `teardown_inner()` and `gc_orphans()`, and read-only permission relaxation before teardown.
- **Adapters & Cross-OS Terminal (`crates/adapters`, `crates/cli`):**
  - Universal per-language toolchain isolation (`CARGO_HOME`, `CARGO_TARGET_DIR`, `UV_*` with `UV_PYTHON_DOWNLOADS=never`, `NPM_*`, `GO*`, `CLAUDE_CONFIG_DIR`) while reusing host read-only `RUSTUP_HOME` + `RUSTUP_TOOLCHAIN`.
  - `check_deps_installed()` dependency guard (`node_modules/`, `venv/`, `target/`) + unified cross-platform `ensure_preflight_binary()` auto-bootstrap guardrail (`uv`, `zig 0.16.0`, `yt-dlp`, `whisper` isolated under `<state_dir>/tools/{uv-venv,zig,py-tools,bin}` + user-local `~/.local/bin` / `~/.cargo/bin` discovery + sandboxed `ZIG_GLOBAL_CACHE_DIR` / `ZIG_LOCAL_CACHE_DIR` inside `xdg_cache`).
  - Cross-OS novice-friendly native terminal launcher (`REPOFORGE_TERMINAL` override, Linux emulators, macOS `open -a iTerm`/`Terminal`, Windows `wt.exe`/`cmd.exe`) with 3-step `HOW TO USE` banner, auto-execution of selected server command, and tracked PID reaping on `DESTROY SESSION`.
- **Web UI (`crates/ui`, `tokens/3lg-tokens.json`):**
  - Full `3LG-UI-001` v1.0 (`3lectric 6lass`) plate, XSS-safe ANSI SGR color renderer (`renderAnsiHtml()`), live operation status bar with animated progress track + `0.1s` timer + `2s` lock-free telemetry polling (`NET: N conn · X.X MB`).
  - Clickable **`REPO ACTIONS`** bar (`#wb-actions-bar`), intuitive `FILE MANAGER` header (`INSTALL DEPS` / `✓ DEPS READY` -> `REPO ACTIONS` -> `DEBUG` -> `↑ UP` -> `↻`), Dependency Guard callout (`INSTALL DEPS NOW` / `INSTALL DEPS & RUN`), plain-English **`CLEANUP`** button (replacing `GC ORPHANS`), and one-click **`EXPORT SCORECARD (HTML)`** + **`COPY JSON`** buttons.
- **Live Host Verification (`theworkpc`, 2026-12-07):**
  - `alibaba/page-agent`: Full end-to-end verified (`VERIFY Pass`, `START TRY SESSION`, `INSTALL DEPS` `npm ci` `exit 0` `0` violations, `npm run test` `exit 0` with ANSI rendering, `npm run lint` `exit 0`, `OPEN NATIVE TERMINAL` launching Kitty + Vite `localhost:5173`, and `DESTROY SESSION` cleanly killing Kitty + Vite with `TEARDOWN CLEAN: true` and `0` leftovers).
- **Security, Reliability, Streaming, Caching, Modularity & Supply Chain (`v0.9.19`):**
  - `localhost_security_middleware` blocking DNS rebinding (non-loopback `Host`) and cross-site CSRF (`Origin`/`Sec-Fetch-Site` on mutating requests) with `403 Forbidden`, plus `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`.
  - Graceful `Ctrl-C`/`SIGTERM` shutdown (`shutdown_signal` -> `UiState::shutdown_all_sessions`) destroying all live sandboxes, egress proxies, and tracked PIDs.
  - Live line-by-line NDJSON streaming execution (`run_command_streaming_timeout` -> `exec_command_streaming` -> `POST /api/try/exec/stream` -> `runWorkbenchCmd()`).
  - Shared read-only bare Git object cache (`<state_dir>/git-cache/<slug>.git`) seeded after proxy-verified clone and reused offline on repeat `VERIFY -> START TRY SESSION`.
  - Embedded UI extracted from `crates/ui/src/lib.rs` (now 2,029 lines) into `crates/ui/src/web/index.html` (3,129 lines) via `include_str!("web/index.html")`.
  - Fail-closed Ed25519 detached `.toml.sig` verification for all 13 curated manifests against `registry/signing-key.pub` (zero private key committed) in `load_manifests_from_dir` and `dogfood_corpus.rs`.
- **Verification Gates (`v0.9.19`):**
  - `cargo fmt --check`: OK · `cargo clippy --workspace --all-targets -- -D warnings`: OK · `cargo test --workspace`: `48/48` passing (0 production `unwrap()`/`expect()`/`panic!()`) · `4ndr0_converge.py`: `CERTIFIED 8/8` · `4ndr0_validate.py`: `CERTIFIED` (0 defects, 0 unverified) · `4ndr0_kit.py`: `BATTERY: GREEN 18/18`.
- **Cross-Adapter Live PoC Matrix (`theworkpc`, 2026-12-07..09 — COMPLETE):**
  - `alibaba/page-agent` (`node_ephemeral`): PASS end-to-end (`npm ci`, `npm run test`, `npm run lint`, Kitty+Vite terminal, clean teardown).
  - `StarTrail-org/PixelRAG` (`uv_python`): PASS (`uv` auto-bootstrap guardrail, `INSTALL DEPS` `6.5s` `0` violations, `398/410` tests passing inside `$VIRTUAL_ENV`, proxy caught undeclared `release-assets.githubusercontent.com` headless Chrome download).
  - `ogulcancelik/herdr` (`native_guarded`, Rust): `zig 0.16.0` auto-bootstrap verified live on `theworkpc` (`POST /api/verify -> Pass`, cached `2.3s`), `cargo check` downloaded crates and invoked `zig build` for vendored `libghostty-vt`, where proxy cleanly blocked undeclared `deps.files.ghostty.org` (`403 Forbidden`); declared `deps.files.ghostty.org` + `codeberg.org` in `v0.9.7`.
  - `usestrix/strix` (`container`): PASS fail-closed preflight (`FAIL_PREFLIGHT | GRADE: F (35/100)`, `missing required binaries: podman|docker`).
  - `steipete/CodexBar` (`native_guarded`, `macos`-only): PASS fail-closed OS gate (`UNSUPPORTED_OS | GRADE: N/A (5/100)`).

## Pending / Open Work
1. **Apply & Tag `repoforge` `v1.0.1` (`round-53`):** Apply `repoforge-v1.0.1-round-53.patch` (`SHA-256: 86dad4945a79dcde63bd6f301c9a530c3751778e62e1f246021d01e96c21736e`) onto `repoforge@f14dcec`, push `main` + signed tag `v1.0.1` for 3-OS green CI/Release.
   - (Completed `v1.0.0` `round-52` pushed at `f14dcec`.)
   - Prior note: Apply `repoforge-v1.0.0-round-52.patch` (`SHA-256: 55e736249e481f1879ff24970228b4f828b99aec28b4a98f603c8dc41bc25483`) cleanly onto `repoforge@43b1902`, push `main` + signed tag `v1.0.0` to trigger `.github/workflows/release.yml` and `.github/workflows/codeql.yml`.
2. Operator live re-test of `ogulcancelik/herdr` in `repoforge` (`cargo check` with `deps.files.ghostty.org` + `codeberg.org` declared).
3. Operator-owned optional gate `wo6_operator_live_poc_approval` (live paid-API scan / pitch to *The Next New Thing* `hi@thenextnewthing.ai`).

## 4ndr0tools Rust Suite — Phase 1 (`4ndr0service-rs v1.6.4` + `4ndr0libs-rs`)
- **Repository:** `4ndr0666/scr` (`4ndr0tools/4ndr0libs/4ndr0libs-rs/` shared `ndr0libs v0.1.0` + `4ndr0tools/4ndr0service-rs/` `v1.6.4` + Bash `4ndr0tools/4ndr0service/plugins/scr_alias_gen.sh` parity fix)
- **Commit (sandbox `scr`):** `7eb8c561c4ab827930176a5acd951577d24e003e` (built on `origin/main` `92d06ea`)
- **Round 6 Systematic Mitigations:**
  - Fixed SCR alias poisoning in both Rust (`plugin.rs`) and Bash (`plugins/scr_alias_gen.sh`): prunes `target/`, `node_modules/`, `dist/`, `build/`, `__pycache__/`, `venv/`, `.venv/`, `vendor/`, `pkg/`, `out/`, `coverage/`, compiled library/object extensions, and `build-script-*` prefixes.
  - Self-healing `tool_aliases.zsh`: parses prior manifest before atomic rewrite and emits `unalias <stale> 2>/dev/null || true` for evicted build-dir/shadowing aliases (e.g., `4ndr0service-rs`), plus auto-triggers regeneration when defects are detected.
  - Added `audit.rs` Check #8 (`scr_aliases`) detecting stale/build-dir/PATH-shadowing aliases and auto-remediating under `--fix`.
  - Hardened `systemd.rs` (`resolve_installed_binary`) to prefer `$CARGO_HOME/bin/4ndr0service-rs` / `$XDG_BIN_HOME/4ndr0service-rs` over volatile `target/` build paths in `ExecStart`.
- **Verification:** T3 `CERTIFIED` (0 defects, 0 unverified), 37/37 tests (4 `ndr0libs` + 33 `ndr0service-core`), 0 production `unwrap()`/`expect()`/`panic!()`, 9/9 convergence gates `CERTIFIED`, 18/18 `4ndr0_kit.py` battery `GREEN` (`139 KiB`), mechanical HTML round record verified (`round-record-phase1-round-3.html`).
- **Next:** Operator applies `update-4ndr0service-rs-phase1-round-3.sh` to `scr`, rebuilds/installs `v1.6.4`, runs `4ndr0service-rs plugin scr-aliases --force` (self-heals shell manifest), and applies `update-neon-working-memory-phase1-round-3.patch` to `neon_working_memory`.

### Active Milestone — Phase 1 Round 7 (`4ndr0service-rs v1.6.5`, `scr` `6f71c6a`, `2026-12-11T09:49:06Z`)
- **Status:** T3 `CERTIFIED` (`12/12` convergence gates, `40/40` workspace tests, `18/18` kit battery `GREEN`, `0` defects / `0` unverified).
- **Architecture:** `4ndr0tools/4ndr0service-rs` is 100% self-contained (`4ndr0tools/4ndr0libs/4ndr0libs-rs` removed per operator directive).
- **Deliverables:** `update-4ndr0service-rs-phase1-round-7.sh`, `round-record-phase1-round-7.html`, `update-neon-working-memory-phase1-round-7.patch`.

### Active Milestone — Phase 1 Round 8 (`4ndr0service-rs v1.7.0`, `scr` `35fc733`, `2026-12-11T10:25:01Z`)
- **Status:** T3 `CERTIFIED` (`13/13` convergence gates, `44/44` workspace tests, `18/18` kit battery `GREEN`, `0` defects / `0` unverified).
- **Mitigations:** `hive.list` full app-name logging + `scan_hive_inventory` live Details panel; `linutil`-inspired 3-pane Ratatui TUI with wrapped-row `Scrollbar` log viewport, mouse wheel & keyboard scrolling, fullscreen output modal (`o`/`f`), multi-select batch execution (`Space`), and native in-TUI Interactive Config Editor (`c` / `config.edit`, atomic save + reload).
- **Deliverables:** `update-4ndr0service-rs-phase1-round-8.sh`, `round-record-phase1-round-8.html`, `update-neon-working-memory-phase1-round-8.patch`.

### Active Milestone — Phase 1 Round 9 (`4ndr0service-rs v1.8.0`, `scr` `d872ab2`, `2026-12-11T10:49:26Z`)
- **Status:** T3 `CERTIFIED` (`14/14` convergence gates, `48/48` workspace tests, `18/18` kit battery `GREEN`, `0` defects / `0` unverified).
- **Mitigations:** `y` clipboard yank (`wl-copy`/`xclip`/`xsel`/OSC-52), `m` live mouse select/scroll toggle (`[MOUSE:SCROLL]` <-> `[MOUSE:SELECT]`), `H` Interactive Hive Manager (`hive::adopt_hive_tool`, `hive::prune_orphaned_hive_tool`), and modular `4ndr0pac` orchestration (`crates/core/src/pac.rs`, `TaskCategory::PacmanAur`, 11 `pac.*` tasks + CLI `pac` subcommand + `pac.ui` interactive handoff, 39 total canonical tasks).
- **Deliverables:** `update-4ndr0service-rs-phase1-round-9.sh`, `round-record-phase1-round-9.html`, `update-neon-working-memory-phase1-round-9.patch`.

### Closed Milestone — `scr` (`2127e19`) + `theworkpc` `lf`/`nsxiv`/`svp-cli v3.4.0` Suite (`2026-12-14T09:12:30Z`)
- **Remote `scr` (`origin/main` @ `2127e1955ad5eeabc1e5715f99821bf85193c702`):** Landed `f79996d` (`4ndr0service v1.6.6`), `929130c` (`mkcaddy`/`mkplaylist` `v3.3.0` + `md_viewer` hardening, `14/14` runtime proofs PASS), and `2127e19` (`added lf installer`).
- **Delivered & Verified `theworkpc` Single-Run SUKs (Thread `c_994a0c030e7db975`):**
  - `update-lf-kitty-nsxiv-kit.sh`: Modernized Kitty-native `lf` + `nsxiv-mtime` (Tier-2-plus host-confirmed).
  - `update-nsxiv-lf-keys-kit.sh`: Declarative `nsxiv` + `lf` `key = action` config, shared `lf` clipboard (`~/.local/share/lf/files`), and `Button1` left-drag `nsxiv` builder (`12/12` `test_nsxiv_keyhandler.sh` PASS).
  - `update-svp-cli-v3.4.0-kit.sh`: `svp-cli v3.4.0` + zero-XSS `custom_web-ui.index.html` + `advsettings_setup.js` with `EXIT`/`INT`/`QUIT`/`TERM`/`HUP` traps, fixed `c`/`clean`, default descending date/time sort, and `mkcaddy -p svp-gateway` / `mkplaylist` parity (`20/20` `test_svp_cli_v340.sh` PASS).
  - `update-lf-kitty-fix-kit.sh`: Kitty `kitten icat` anti-stack/anti-hang PID guard + `lfub` wrapper + `SUPER+F2` bare-`PATH` fix in `UserKeybinds.lua` (`8/8` `test_lf_kitty_fix.sh` PASS; **Tier-2-plus host-confirmed working on `theworkpc`**).

### Active Milestone — `scr` Suckless Hardening: `4ndr0service v1.6.6` + `mkcaddy`/`mkplaylist` `v3.3.0` + `md_viewer` (`scr` `348369c`, `2026-12-13T10:40:11Z`)
- **Architecture:** `4ndr0tools/4ndr0service-rs` retired and removed (40 files, -11,445 lines) due to Rust build/toolchain bloat; canonical Bash `4ndr0tools/4ndr0service` (`v1.6.0`) audited and hardened under `4ndr0neering-suckless v11.1.0`.
- **Verification:** `bash -n` 0 failures across all scripts; `test/gup_runtime_gate.sh` `21/21 PASS` (including 11-assertion `suckless_v16_runtime.sh`); live `scr_alias_gen.sh --force` indexed `269` aliases with `0` junk even with `SCR_ROOT` subdirs on `PATH`; `shellcheck` `[UNVERIFIED — HOST ONLY]`.
- **Deliverables:** `4ndr0service v1.6.6` (`f79996d`) live-verified on `theworkpc` (`prunesys` exited 0 cleanly, skipping 25 read-only `__pycache__` dirs); `update-mkcaddy-mkplaylist-mdviewer-v3.3.0.patch` (`348369c`, `git am CLEAN` vs `f79996d`, `8/8` `test_mkcaddy_runtime.sh` PASS, `6/6` `test_mkplaylist_runtime.sh` PASS) + `update-neon-working-memory-mkcaddy-mkplaylist-v3.3.0.patch`.

## Active Project — Hyprland Desktop Audit (`4ndr0666_hyprland`)
- **Repository:** `https://github.com/4ndr0666/4ndr0666_hyprland` (`origin/main` @ `59acec8dc95909d7eb4a14657ebca5b8317cfb5f`)
- **Target Host:** `theworkpc` (Arch Linux, user `andro`, XDG `~/.config/hypr`)
- **Witness Thread:** `c_38819d7076b083a1` (C1 opened 2026-12-11T20:44:47Z, superseding unclosed `c_994a0c030e7db975` C2)
- **Post-Checkpoint Reconciliation (`b75e64a8..99ac3b1`, 21 commits):**
  - Hosted Golden CI fixes (`092afbf`, `82aea6e`, `9720ab6`, `99ad54e`, `dd2f130`: `fetch-depth: 0`, `lua5.4`/`ripgrep`/`zsh`, runner-independent receiver tests) landed on `origin/main`.
  - Wallust contrast & native renderer probes (`f7da34b`..`2158a8b`), Dropterminal preload (`b367bcb`, `8260165`, `e6082e8`), wallpaper owner (`7fbb77b`), MPV all-player IPC (`70749c2`), `KillActiveProcess.sh` (`f4948ed`), `ClipManager.sh` (`ffc6d42`), `Hyprsunset.sh` 0.4.0 parser fix (`1a0c152`, `6bcd921`), and refreshed `docs/DESKTOP-MIGRATION-STATUS.md` (`99ac3b1`) landed on `origin/main`.
- **Closed Desktop Audit Items (this session):**
  - **Alt+Tab (`theworkpc`, Tier-2-plus CLOSED 2026-12-11T20:53:55Z):** Live `hyprctl configerrors` returned 0 errors; `hyprctl -j binds` confirmed single `modmask: 8` (`ALT + Tab` -> `cycle next window`, `UserConfigs/UserKeybinds.lua:99`) and preserved `modmask: 64/65` (`SUPER + Tab` / `SUPER + SHIFT + Tab` -> next/prev workspace, `configs/Keybinds.lua:192-193`). Operator live-confirmed `ALT + Tab` switches windows, not workspaces.
  - **All 36/36 Non-Animation `DIFFERENT_BYTES` Active Files Audited on `99ac3b1` (Clusters 1–4 COMPLETE, 2026-12-11T21:04:33Z):**
    - **Cluster 1 (5 files):** `4ndr0666_Quick_Settings.sh`, `Refresh.sh`, `RefreshNoWaybar.sh`, `WaybarLayout.sh`, `WaybarScripts.sh` — `bash -n` OK, zero retired-route regressions; minor hygiene: unscoped `pkill rofi` (`WaybarLayout.sh:74-76`, `4ndr0666_Quick_Settings.sh:198`), missing `set -Eeuo pipefail` (`WaybarLayout.sh`).
    - **Cluster 2 (7 files):** `UserScripts/RofiNetwork.sh`, `UserScripts/Weather.py`, `scripts/keybinds_parser.py` (`py_compile` OK); `Weather.sh`, `WeatherWrap.sh`, `ThemeChanger.sh`, `WallustAwww.sh` (`bash -n` OK). `ThemeChanger.sh:63` (`wallust-hyprland.conf`) confirmed intentional Wallust template target.
    - **Cluster 3 (7 files):** `configs/ENVariables.lua`, `configs/SystemSettings.lua`, `UserConfigs/WorkSpaceRules.lua`, `initial-boot.sh` (`bash -n` OK), `monitors.lua`, `workspaces.lua`, `Monitor_Profiles/default.lua` — all clean, zero legacy `.conf` loaders.
    - **Cluster 4 (17 files):** `application-style.conf`, `Dropterminal.sh` (scripts + unused `UserScripts`), `GameMode.sh` (inert notice), `Hyprsunset.sh`, `KeyboardLayout.sh`, `RainbowBordersToggle.sh`, `UserScripts/RainbowBorders.bak.sh` (archival), `sddm_wallpaper.sh`, `Tak0-Autodispatch.sh` (scripts + UserScripts), `Tak0-Per-Window-Switch.sh`, `update_WindowRules.sh` (zero callers, self-guarded), `UserConfigsSwitcher.sh` (inert notice), `WaybarCava.sh` (hardened), `UserScripts/gtkthemes`, `wallust/wallust-hyprland.conf` — all shell scripts pass `bash -n`.
  - **Skills Maintenance (COMPLETE):** Updated `user:engineering-operations` (`references/REPOSITORY.md` safe non-force `[gone]` + linked worktree cleanup, `MANIFEST-SHA256.json` 10/10 VERIFIED); created standalone `user:diff-review-lenses` (silent-failure hunter, 4-axis type-design analyzer, `>= 80` confidence gate); kept `user:4ndr0neering-suckless` lean.
- **T3 Certified Canonical Audit Cleanup (`1a8944c`, 2026-12-11T22:21:42Z):**
  - **Retired `Tak0-Per-Window-Switch.sh`:** Converted to an inert `0755` compatibility notice (exits `0`, zero side effects); removed `SHIFT_L + ALT_L` from `config/hypr/configs/Keybinds.lua` and removed the `--init` call from `config/hypr/scripts/KeybindsLayoutInit.sh` while preserving global `ALT_L + SHIFT_L` (`KeyboardLayout.sh switch`).
  - **Hardened `WaybarLayout.sh` & User-Scoped `pkill rofi`:** Added `set -Eeuo pipefail` + safe `readlink`/cancel guards to `WaybarLayout.sh`; user-scoped `pkill -x -u "$(id -u)" -- rofi` across all 7 `config/hypr` shell scripts (`WaybarLayout.sh`, `4ndr0666_Quick_Settings.sh`, `WaybarStyles.sh`, `RofiEmoji.sh`, `RofiSearch.sh`, `UserScripts/ZshChangeTheme.sh`, `UserScripts/rofi_lancher.sh`).
  - **Tests & Status Register:** Added Golden Unit `tests/unit/test-per-window-retirement-and-rofi-scope.sh` (registered in `run-golden-units.sh`), updated `tests/test_us_keyboard_update.py` (real Lua 5.4 PASS), and updated `docs/DESKTOP-MIGRATION-STATUS.md`.
  - **Verification (`4ndr0neering v9.0.0`):** `4ndr0_converge.py` 5/5 `CERTIFIED`, `4ndr0_align.py` `VERIFIED`, `4ndr0_validate.py` `T3 CERTIFIED` (0 defects, 0 unverified, `task_complete: true`), isolated `git am` tree-parity verified, self-contained HTML round record generated (`4ndr0_report.py`).
- **Full-Repo Cohesion Sweep (`59acec8`, 2026-12-11T22:52:58Z):** Ran complete `tests/unit/run-golden-units.sh` (157 units) with `lua5.4`, `rg`, `zsh`: **156/157 PASS** (`test-bootstrap-docs.sh` PASS from repo root; sole sandbox failure is `test-link-dispatch.sh` -> `test_zsh_bookmarks.py` due to Debian 12 GNU coreutils `cp 9.1` lacking `--update=none-fail`, whereas `theworkpc`/Ubuntu 24.04 run coreutils `9.4+`). Static syntax sweep across all `config/hypr/` scripts: **75/75** bash scripts pass `bash -n`, **7/7** `.py` scripts + `RofiNetwork.sh` pass `py_compile`.
- **Session Status (`C3` CLOSED, 2026-12-11T22:52:58Z):** Both `4ndr0666_hyprland` (`59acec8`) and `neon_working_memory` (`8812007`) are pushed on `origin/main`. Thread `c_38819d7076b083a1` cleanly closed via `C3`.

## Active Parallel Track — Fellowship Applications & GitHub Profile Cohesion (`c_a83f4de7ef8b752a`, 2026-12-14T20:55:46Z)
- **Live Repo Crawl Verified (12 public repos):** `4ndr0666@3c6232b` (`muesli/readme-scribe` template `templates/README.md.tpl`), `4NDR0MEDA@b5bc6d6`, `sipe@461c53a` (zero-sorry Lean 4 `pt6_witness.lean` + live Ollama receipts), `repoforge@02411de`, `gpt@e4694f6` (`documentation/white_paper/4NDR0MEDA/paper-2-v1.7.pdf`), `4ndr0net@6471fbc` (`engine/`, `proofs/quantum_hacking_proofs.lean`, `modal_node2_live.py`), `ars0n-framework-v2-pi@023ca90`, `4ndr0cookie@1fc0f32`, `4ndr0mpv@a79bd6c`, `tinymind-4ndr0666@2b2a8f0`, `gh-4ndr0repo@f75be0c`, `gh-4ndr0tools@ed637ba`.
- **Hard Boundaries Enforced:** `neon_working_memory` excluded from all external materials (anchored on `4NDR0MEDA`); retired/deleted `4ndr0service-rs` excluded everywhere.
- **Delivered Verified Kits:** `4ndr0666-profile-cohesion.patch` (Point B non-destructive `templates/README.md.tpl` + `README.md`), `point-c-gh-repo-edit.sh` (`bash -n` OK, `--dry-run`), `point-c-readme-headers.tar.gz` (`gpt`, `4ndr0net`, `sipe` patches `git apply --check` OK), `fellowship-and-compute-applications.md` (SPAR Dec 16, MATS Dec 17, HF ZeroGPU, Modal Credits).
- **Step 4a + Step 4b Pushed Live (2026-12-15T22:28:00Z):** `4ndr0666@0b85875` (About Me, badges, 2-col layout, `metrics.yml`, Apache-2.0 `LICENSE`) and `4ndr0site@441bd02` (researcher landing `/`, `4ndr0suite-ff` at `/suite/`, `startx -> /personal/`, `/cheatsheets/`, Apache-2.0 `LICENSE`, zero deletions). Local clone paths locked to `$REPODIR` (`/home/git/clone/4ndr0666`) with nested `$REPODIR/4ndr0tools/{4ndr0site,4NDR0MEDA,4ndr0666_hyprland,4ndr0cookie,4ndr0suite,gh-4ndr0repo,gh-4ndr0tools}`.
- **repoforge v1.0.4 Published Live (2026-12-15T23:20:00Z):** `d710378` live on GitHub Releases (4/4 cross-OS assets); 10 fresh manifests delivered to `${RPFR}/manifests-batch-2026-12-15/`; *The Next New Thing* (`-6SHbxdXMRU`) outreach kit shipped.
