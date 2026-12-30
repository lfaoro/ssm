# [Unreleased]

## Add
- `ssm exec --header` (or `SSM_EXEC_HEADER`): choose the line printed above each host's output, with `$host` replaced by the host name; an empty value prints none. The default stays `[$host]` (issue #243).
- SFTP: press `/` to filter the active pane. `Ctrl+/` still opens directory navigation.
- New `Nix build` CI workflow: builds `.#ssm` from the flake and smoke-tests the binary on pushes/PRs touching `flake.nix`, `flake.lock`, `go.mod`, or `go.sum`. Catches `vendorHash` drift at PR time instead of at release time (as happened with 2.6.1). Consequence: dependency bumps that change `go.sum` now need a matching `vendorHash` update in the same PR.
## Fix
- `get.sh` (install script): a rate-limited GitHub API response killed the script *silently* at the version-extraction step (`set -e` + `pipefail` + grep miss), making the intended `debug: raw API response` fallback unreachable and producing a bare `exit 1` — seen in the CI `install_script_path_modification` failure. Extraction now falls through to the debug output and a proper error. Same fix applied to the `browser_download_url` listing in the download-URL error path.
- `Install tests` workflow: pass `GITHUB_TOKEN` to every job that runs `get.sh` (the script already prefers it when present). Unauthenticated API calls from GitHub-hosted runners share a 60 req/hr per-IP quota and intermittently fail; authenticated calls use the per-token 5000 req/hr quota.
- Nix flake: regenerate `vendorHash` to match the go-modules derivation under the updated nixpkgs lock (Go 1.27.4 toolchain). The stale hash broke `nix profile install github:lfaoro/ssm` — surfaced as the `install_nix` failure in the 2.6.1 release live-install workflow.
- CodeQL workflow: align `init` with `autobuild`/`analyze` at v4.39.5. Dependabot bumped the pins in separate PRs and the workflow refused to run with mixed versions (`autobuild` step failure). Dependabot now groups all `github/codeql-action/*` pins into a single update PR so the three steps cannot drift apart again.
- Dependabot auto-merge: remove the `pull_request_target` checkout of the PR head. Nothing executed it, but checking out untrusted PR code inside a job holding `contents: write` + `pull-requests: write` is one added build step away from a supply-chain compromise; `dependabot/fetch-metadata` needs no checkout.
- ShellCheck workflow: trigger on `main` push/PR only instead of every branch push — same-repo PR branches were checked twice per commit.
- Scorecard workflow: upload SARIF to GitHub code scanning via `codeql-action/upload-sarif` (in addition to the 5-day artifact) so findings surface as security alerts instead of only as a downloadable file.
## Docs
## Refactor
## Test
- Correct the `TestRunBatchRemoteCommands_Params` comment: it runs the real `ssh` binary (hardcoded in `RunBatchRemoteCommands`), not the `false` binary; the test verifies the runner completes without hanging, it is not hermetic.
## Internal
- SHA-pin all remaining floating action refs (`setup-go`, `govulncheck-action`, `golangci-lint-action`, `install-nix-action`, `fetch-metadata`; floating `checkout@v4` aligned to the repo's existing v4.2.2 pin). Floating tags are mutable and flagged by OpenSSF Scorecard. Dependabot now groups ALL GitHub Actions updates into one PR (superset of the codeql-action group), so every pinned step bumps atomically and versions can never mix.
- `persist-credentials: false` on every `actions/checkout` step; no workflow pushes code back, so none needs the persisted token.
- Go Tests: run govulncheck on the `stable` matrix leg only — with Go 1.27 as current stable, both legs are the same toolchain and the scan ran twice.
- Fix three shellcheck SC2155 warnings in `install_tests.yml` run blocks (split `export HOME=$(mktemp -d)` into assign-then-export so a failed `mktemp` is not masked); `actionlint` now passes clean on all workflows.

# [2.6.1] November 29, 2026

## Add
## Fix
- Batch command execution (`ssm exec` and the legacy `-r` path) no longer emits doubled blank lines after each host's output: trailing newlines from the remote command are trimmed so each per-host block ends with a single separator line (issue #243).
## Docs
## Refactor
- Modernize `errors.As` to `errors.AsType` in the ping error helpers, clearing the last two golangci-lint `modernize` findings.
## Test
## Internal
- Upgrade Go toolchain to 1.27.4: `go.mod` (1.26.11 → 1.27.4), `.mise.toml` (go 1.27.4, golangci-lint 2.15.0 — 2.12.2 cannot lint a Go 1.27 module), `flake.nix` dev shell (`go_1_26` → `go_1_27` + regenerated `flake.lock`), and CI Go matrix/versions (1.26 → 1.27).

# [2.6.0] June 5, 2026

## Add
- `--backend` flag and `SSM_BACKEND` env var to select the default connection backend at TUI startup (`ssh` or `mosh`). Example: `ssm --backend mosh` or `SSM_BACKEND=mosh ssm`. `Tab` continues to toggle at runtime. List title now dynamically reflects active backend (previously always "SSH"). mosh only affects direct Enter connections (Ctrl+r run-command and batch exec remain ssh-only).

## Fix
- `--exit` handoff now correctly uses mosh (with `SSH_CONFIG` env + appropriate argv) when the backend is mosh (or defaulted via `--backend`/`SSM_BACKEND`). Previously this path hardcoded ssh argv/flags even when `m.Cmd` was mosh.
- Nix flake: replace hardcoded version `2.2.1` with dynamic derivation from flake metadata (`lastModifiedDate` + `shortRev`); add `BuildDate` and `BuildSHA` ldflags for build info parity with goreleaser; regenerate stale `vendorHash` to match current dependencies.
## Docs
## Refactor
## Test

# [2.5.2] May 30, 2026

## Add
- `ssm exec [tag] 'command'` subcommand (with short alias `e`) for non-interactive batch execution. Supports `--delay`, `--threads`/`-t` (aliases `-j`, `--jobs`), and `--jitter-max`. A modest automatic jitter is applied by default to avoid connection storms on macOS and hosts with low `MaxStartups`. The previous `-r` / `--command` root flag is preserved as a compatibility shim (its help text now recommends the new subcommand).
- TUI: `y` / `Y` while scrolling the host list copies the selected host's name (the SSH config `Host` alias / connectable server name) to the system clipboard. Shows transient "Copied: ..." status. Uses `github.com/atotto/clipboard` (pure Go + exec fallbacks, compatible with CGO_ENABLED=0 static builds). Respects filter mode (does not interfere with search input).

## Fix
- Batch command execution (`ssm exec` and the legacy `-r` path) now spaces SSH connection attempts with a modest automatic jitter (plus user-tunable `--delay` and `--jitter-max`). This prevents the widespread "exit status 255 / Connection closed" failures previously observed on macOS and other systems when running against fleets of non-trivial size.
- TUI: `--show`/`-s`, `--theme`/`-t`, and `Ctrl+e` (reload config) now trigger a layout refresh so the config panel and list render correctly on startup (previously the list was visually squished or 0-sized until the terminal was resized).

## Docs
- Root-level TUI-only and legacy flags (`--show`, `--exit`, `--order`, `--ping`, `--theme`, `-r/--command`) are now marked `Local` so they no longer appear in the "GLOBAL OPTIONS" section of `ssm exec --help` / `ssm sync --help`. Only `--debug` and `--config` remain truly global/persistent.
- Major redesign of README.md for better scannability, visual impact, and accuracy:
  - Prominent hero screenshot using the existing `data/demo.png`
  - Removed broken "Demo coming soon" asciinema placeholder
  - Updated ping concurrency description to the current dynamic CPU-based model
  - Better promotion of recent power features (`-r`/`--command` batch execution, `y`/`Y` clipboard copy, `--ping` startup flag)
  - Cleaner structure with focused sections instead of repetitive capability tables
  - Improved quick-start flow and keybindings reference

## Refactor
- Remove unused `make stats` target, `scripts/stats.go`, and `data/stats.json`. The README uses GitHub's standard downloads badge (`img.shields.io/github/downloads/lfaoro/ssm/total`); the custom stats generator was no longer referenced by any code, CI, or active documentation. This eliminates a manual post-release step and removes documentation drift.

## Test
- Remove the two tests for the small `y`/`Y` clipboard copy feature (`TestModel_Update_YKey_CopiesHost` and `TestModel_Update_YKey_NoSelection_Errors`). The implementation is a thin filter guard + thin wrapper around `atotto/clipboard`; the tests provided little ongoing value relative to their maintenance cost in CI.
- Remove `TestPingSelectedCmd_ReturnsCmd`, `TestPingAllCmd_ReturnsCmd` (trivial "returns non-nil cmd" smoke tests with almost no regression value) and the entire `themes_test.go` (minimal smoke test for theme map existence).
- Remove additional low-value tests from `model_test.go`: `TestTick`, `TestModel_Update_LivenessCheck`, `TestModel_Update_CtrlC`, and `TestModel_Update_CtrlC_WhileFiltering` (mostly boilerplate "returns command" or thin key-handling checks with limited regression protection).

# [2.5.0] May 27, 2026

## Add
- `--command` / `-r` flag for non-interactive batch command execution: `ssm [tag] -r 'whoami && pwd'`.
  Run arbitrary commands across all hosts or a filtered subset (by tag). Fully scriptable, works without a TTY, reuses the project's hardened SSH invocation style (`-T`, `--` delimiter), bounded concurrency, sanitized output, and exits non-zero if any host fails.

## Docs
- Major redesign of AGENTS.md to be much more effective for AI coding agents and humans: prioritized actionable verification commands, architecture contracts (especially the parser lock model), non-obvious decisions & gotchas, and hard rules. Removed all stale test counts and coverage percentages.

## Internal
- Extracted reusable `execOnHost` and `hostsForBatch` helpers.
- Exported `ConcurrencyLimit()` for consistent worker pool sizing across batch features (ping + remote commands).

# [2.3.1] May 25, 2026

## Fix
- Mosh connection failure on macOS: replace fragile `--ssh=` quoting with `SSH_CONFIG` env var (closes #45)

# [2.3.0] May 22, 2026

## Fix
- Filtering bug after ping cleared host list
- Fix changelog versions (2.1.2 renamed to 2.2.0, add missing 2.2.1 section)

## Add
- `aur-push` target and script for AUR package publishing
- Nix package output via flake.nix (`nix run`, `nix profile install`)
- `nix-lock` target: regenerate flake.lock, auto-staged for release
- `gofmt` in `make check` target for formatting consistency

## Docs
- Nix run and profile install in quick-start section
- Fix Nix table entries in readme
- Add Ailton Baúque to AUTHORS

## Build
- Bump `actions/checkout` from 4 to 6
- Bump `actions/setup-go` from 5 to 6
- Bump `golangci/golangci-lint-action` from 8 to 9
- Bump `dependabot/fetch-metadata` from 2 to 3
- Bump `github/codeql-action` from 4.35.4 to 4.35.5
- Disable AUR upload in goreleaser (`skip_upload: true`), defer to `aur-push.sh`

# [2.2.1] May 19, 2026

## Add
- Per-theme terminal background: solid dark via `tea.View.BackgroundColor`

# [2.2.0] May 18, 2026

## Security
- Add `--` delimiter before hostname in SFTP connection (anti-injection, matches SSH/mosh)
- Shell-escape mosh `--ssh` config path (prevents metacharacter injection)
- `filepath.Clean` on Include paths to prevent directory traversal

## Add
- 9 new linters: `misspell`, `unconvert`, `bodyclose`, `noctx`, `nilnil`, `prealloc`, `dupword`, `intrange`, `perfsprint`
- `make check` target: lint + go-mod-tidy-check + test + build (pre-commit)
- `go-mod-tidy-check` target: verify go.mod/go.sum consistency via `go mod tidy -diff`
- Mise and Nix dev environments: `.mise.toml` (Go + toolchain), `flake.nix`, `.envrc` (direnv)
- Nix: package via flake.nix (`nix run github:lfaoro/ssm`, `nix profile install github:lfaoro/ssm`)
- SFTP: Esc clears active pane selections, second Esc/q exits to main
- SFTP: auto-deselect after batch transfer
- README: feature list section

## Fix
- SftpModel: return base on bad cast instead of crashing with panic
- SftpModel: bounds-check `GlobalIndex()` before indexing hosts, use `GetHosts()` API
- SFTP: use remote `Getwd()` root directory instead of hardcoded `/tmp`
- `cmdModel.currentCmd` data race fixed with `sync.Mutex`
- Elm architecture: `vp.Style` moved from `View()` to `syncViewportStyle()` in `Update()`
- Zero-value theme on initial render — `skyTheme()` applied before `listFrom()`
- Version check goroutine guarded with `atomic.Bool` shutdown flag
- SFTP: `handleEnter` remote directory nil `sftpClient` crash guard
- SFTP: `batchTransfer` nil `sftpClient` crash guard
- SFTP: per-pane selection maps prevent cross-pane clearing
- SFTP: `close()` no longer calls `Process.Wait()` under `connectMutex`
- SFTP: `sftpConnectMsg` error path clears stale `s.connecting` reference

## Refactor
- `sync.Mutex` → `sync.RWMutex` in SSH config parser (concurrent reads no longer block)
- Loop-invariant `c.order == TagOrder` check hoisted out of scanner loop
- `fileExists()` simplified — removed dead nested return
- `%v` → `%w` in `latestTag` and `connect` error wrapping
- `resolvePingTarget` explicit return (no naked return)
- Shadowed `err` → `statErr` in parser permission check
- `pingAllCmd` capped at 50 concurrent TCP dials via semaphore
- `exec.Command` → `exec.CommandContext(context.Background())` — all packages
- `fmt.Errorf` → `errors.New` for constant-string calls (perfsprint)
- `fmt.Sprintf` single placeholder → string concatenation (perfsprint)
- SFTP: removed unimplemented `handleMkdir` handler, `modeMkdir` constant, `m` keybinding

## Test
- Parser: include depth limit exceeded and within limit
- Parser: cyclic include detection (A→B→A)
- Parser: include glob pattern expansion
- Parser: include relative path resolution
- Parser: path traversal with `filepath.Clean` (`sub/../sub/safe`)
- Parser: `Parse()` default config path via `$HOME/.ssh/config`

# [2.1.1] May 18, 2026

## Fix
- Preserve filter state after ping — `p`/`P` no longer clears filtered host list

# [2.1.0] May 18, 2026

## Add
- `p`/`P` key bindings to ping servers via TCP dial to the SSH port
  - `p` pings the selected host, `P` (Shift+p) pings all hosts in parallel
  - Shows latency next to each host (e.g. `42ms`, `timeout`, `unreachable`)
  - No privileges needed — uses `net.Dialer` (same permissions as SSH)
- `--ping` CLI flag triggers liveness check on all hosts at startup

# [2.0.0] May 17, 2026

## Security
- Add `--` delimiter before hostname in SSH command to prevent flag injection
- Fix mosh `--ssh` flag quoting (remove single quotes that broke parsing)

## Fix
- Fix `tea.Batch` type mismatch in `ExecProcess` callback (returned `tea.Cmd` instead of `tea.Msg`)
- Replace magic number `1` with `list.Filtering` constant for filter state comparison
- Fix editor lookup to respect `EDITOR` env var (was overwritten by first editor found in PATH)
- Remove hardcoded black background color (broke light terminal themes)
- Fix tag order test threshold (8 tagged hosts)

## Refactor
- Move `sensitiveKeys` map and `isSensitiveKey` from `pkg/tui/model.go` to `pkg/sshconf/parser.go`
- Add exported `sshconf.RemoveComments()` and `sshconf.IsSensitiveKey()` wrappers for benchmarking
- Simplify debug log joining with `strings.Join` instead of manual loop
- Replace custom `contains`/`searchSubstring` with `strings.Contains` in tests

## Add
- SFTP file browser (`ctrl+s`) — dual-pane local ↔ remote file transfer using `github.com/pkg/sftp`
  - Upload/download with file size display and transfer history buffer (50 entries)
  - Overwrite confirmation dialog and delete operations on both panes
  - Symlink detection in directory listings
  - SSH batch mode (`StrictHostKeyChecking=no`, `BatchMode=yes`, `RequestTTY=no`)
  - Theme-consistent UI with solid background bar headers and adaptive colors
  - Remote pane starts in `/tmp` by default
- `make lint` target (golangci-lint if available, fallback to go fmt + go vet)
- `make bench`, `make bench-cpu`, `make bench-mem`, `make bench-compare` targets
- Benchmark suite for `sshconf` (ParsePath, GetHost, GetHosts, GetParamFor, RemoveComments, IsSensitiveKey)
- Benchmark suite for `tui` (setConfig, formatHost, sanitizeOutput, sanitizeStderr)

## Test
- Add comprehensive TUI test suite (132+ tests, 85%+ coverage)
- Add `testdata/test_config` fixture and shared test helpers
- Add SFTP test suite (`sftp_test.go`, 40+ tests covering file items, panes, transfers, confirmations, history limit)

# [1.0.2] May 15, 2026

## Fix
- Fix Escape key quitting app when filter not active
- Update readme keys table split `q` (quit) and `esc` (exit filter)
- Expand `data/config_example` with real-world host groups

# [1.0.1] May 14, 2026

## Release
- Reduce release matrix to 4 OSes × 2 arches (drop netbsd, solaris, 386, arm)
- Add AUR package support
- Add download stats badge to readme
- Add `make stats` target and `scripts/stats.go`
- Add copyright headers to all `.go` files

# [1.0.0] Apr 29, 2026

## Security Audit & Hardening
- audit all injection vectors, file access, secrets, concurrency, and logging
- filter sensitive SSH keys (identityfile, proxycommand, etc.) from config viewport
- add `--` delimiter before hostname in all SSH/mosh/syscall invocations
- resolve symlinks on config paths, add Include recursion depth limit + cycle detection
- check config file permissions, warn if not 0600
- strip ANSI escape sequences from remote command output
- sanitize SSH stderr before displaying (truncate at 500 chars)
- don't collect debug log entries when debug mode is disabled
- track version-check goroutine in WaitGroup to prevent leak
- lock all Config read paths (GetHost, GetParamFor, GetHosts)
- migrate google/go-github v17 → v69 (8yr stale dep)
- upgrade Go to 1.26.2 (resolves 7 stdlib CVEs)

## All 0.4.x changes
- migrate charmbracelet bubbletea/bubbles/lipgloss from github.com to charm.land
- remove segfault.net hardcoded password and special-case logic
- add table-driven tests: parser, log, themes
- replace O(n²) list insertion with O(n) SetItems
- add CI workflow: go vet, go test -race, go build
- update dependencies, fix bugs, remove dead code

# [0.4.2] Apr 29, 2026
- migrate charmbracelet bubbletea/bubbles/lipgloss from github.com to charm.land
- upgrade View() from string to tea.View, rewrite Init() commands
- update Go to 1.26, upgrade all dependencies to latest
- add ci workflow: go vet, go test -race, go build
- add AGENTS.md

# [0.4.1] Apr 29, 2026
- remove segfault.net hardcoded password and special-case logic
- fix relative path fallback in config discovery
- fix inverted debug view (messages now shown when debug active)
- remove dead code: state.go, run.go, keywords.go, styles.go
- clean up commented-out code blocks
- add table-driven tests: parser (9 subtests), log (11 subtests), themes (3)
- replace O(n²) list insertion with O(n) SetItems
- add 5s context timeout to GitHub API version check
- only fire tick loop in debug mode
- fix runcmd window resize to account for bar height
- update Go to 1.26, upgrade dependencies

# [0.4.0] Jul 29, 2025
- add run command feature (ctrl+r)
- add themes `--theme matrix` editable from themes.go

# [0.3.5] May 14, 2025
- add use ENV variables to configure FLAGS
- fix bug causing high cpu usage

# [0.3.4] May 9, 2025
- resize list dynamically when error
- add ctrl+c to quit the app
- remove segfault auto add

# [0.3.3] May 5, 2025
- add #tagorder key to show `#tag` hosts first
- add `--order` flag to show `#tag` hosts first
- add clear filter using `backspace`
- fix could not resolve hostname bug
- fix show Host when HostName is missing
- refactor ssh config parser
- add when EDITOR not set search for vim,vi,nano,ed

# [0.3.2] April 30, 2025
- fix error/log message alignment
- add emacs keys: ctrl+p/n/b/f(up/down/left/right)
- update libraries

# [0.3.1] April 30, 2025
- fix exithost invalid character ssh error
- exit filtering on enter key if prompt is empty
- remove watcher from parser
- skip parsing wildcard(*) hosts

# [0.3.0] April 30, 2025
- add cursor while filtering
- restructure codebase

# [0.2.2] April 29, 2025
- return error when EDITOR env is not set
- add version check
- inform via msg when new version is released
- fix custom config path
- improve codebase

# [0.2.1] April 25, 2025
- fix crash on segfault
- remove windows release
- upgrade deps
- general improvements

# [0.2.0] April 24, 2025
- add exit flag `--exit / -e`: ssm will exit after connecting to a host
- add `ctrl+v`: view full config for selected host
- add ordered map for config options
- fix filtering hosts
- improve cli helpfile
- improve readme

# [0.1.2] - April 21, 2025
- fix parsing of tag keys

# [0.1.1] - April 21, 2025
- fix parsing comments on same line as config keys
- move segfault free server at the bottom
- resolve absolute path from custom --config
- add help section to readme
- add ssh config example in data/config_example

# [0.1.0] - April 20, 2025
- extend pkg/sshconf to support #tag: keys e.g. #tag: admin,vpn
- add arg for tags e.g. `ssm admin` will show only admin tagged hosts
- add `--config, -c` flag to provide custom config location other than default search paths

# [0.0.1] - April 18, 2025
- initial release
- pkg/sshconf: parse, watch logic 
- pkg/tui: bubbletea UI implementation
- main.go: initilization logic, args & flags handling

[0.0.1]: https://github.com/lfaoro/ssm/releases/tag/0.0.1
[0.1.0]: https://github.com/lfaoro/ssm/compare/0.0.1...0.1.0
[0.1.1]: https://github.com/lfaoro/ssm/compare/0.1.0...0.1.1
[0.1.2]: https://github.com/lfaoro/ssm/compare/0.1.1...0.1.2
[0.2.0]: https://github.com/lfaoro/ssm/compare/0.1.2...0.2.0
[0.2.1]: https://github.com/lfaoro/ssm/compare/0.2.0...0.2.1
[0.2.2]: https://github.com/lfaoro/ssm/compare/0.2.1...0.2.2
[0.3.0]: https://github.com/lfaoro/ssm/compare/0.2.2...0.3.0
[0.3.1]: https://github.com/lfaoro/ssm/compare/0.3.0...0.3.1
[0.3.2]: https://github.com/lfaoro/ssm/compare/0.3.1...0.3.2
[0.3.3]: https://github.com/lfaoro/ssm/compare/0.3.2...0.3.3
[0.3.4]: https://github.com/lfaoro/ssm/compare/0.3.3...0.3.4
[0.3.5]: https://github.com/lfaoro/ssm/compare/0.3.4...0.3.5
[0.4.0]: https://github.com/lfaoro/ssm/compare/0.3.5...0.4.0
[0.4.1]: https://github.com/lfaoro/ssm/compare/0.4.0...0.4.1
[0.4.2]: https://github.com/lfaoro/ssm/compare/0.4.1...0.4.2
[1.0.0]: https://github.com/lfaoro/ssm/compare/0.4.2...1.0.0
[1.0.1]: https://github.com/lfaoro/ssm/compare/1.0.0...1.0.1
[1.0.2]: https://github.com/lfaoro/ssm/compare/1.0.1...1.0.2
[2.0.0]: https://github.com/lfaoro/ssm/compare/1.0.2...2.0.0
[Unreleased]: https://github.com/lfaoro/ssm/compare/2.0.0...HEAD
