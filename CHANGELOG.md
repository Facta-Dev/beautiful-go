# Changelog

All notable changes to this project are listed here. Versions follow
[Semantic Versioning](https://semver.org/), and the version lives in both manifests,
`.claude-plugin/plugin.json` and `plugin.json`, kept in step — `scripts/check-skill.py`
fails when the two differ.

## 2026-12-14

### Changed

- Added the `robustness-reviewer` agent to `.claude/agents/backend/` — reviews Go
  diffs for bounded failure (timeouts, bounded retries, graceful shutdown, idempotency
  with at-least-once delivery, rate limits, fallbacks, observability) and reports
  severity, `file:line`, and the smallest fix. A Facta-Dev customization of the ei2
  `aap-robustness` methodology (https://facta.dev/products/ei2), MIT; provenance in
  `.claude/agents/backend/CREDITS.md`.

- The companion registry reads twenty-one implementations: the playbook rule
  (`.claude/rules/playbooks.md`) and the README sibling list now count the 1:n series
  as twenty-one Beautiful repositories, adding
  [`beautiful-devops-cli`](https://github.com/Facta-Dev/beautiful-devops-cli),
  [`beautiful-devops-extension`](https://github.com/Facta-Dev/beautiful-devops-extension),
  and [`beautiful-devops-mobile`](https://github.com/Facta-Dev/beautiful-devops-mobile).

- Ignored the cost-sync sidecar files (`.claude/.costs.json.lock` and the PID-unique
  temp file written beside it) in `.gitignore`, so serialized cost writes never show as
  untracked.

- Synced the canonical hook scripts under `.claude/hooks/`.

- Addressed the code-review findings on the Open Code Review (`ocr`) pre-pass recorded
  in [Unreleased].

- Established the changelog convention: every change to this repository ships a dated
  entry here in the same change; README.md carries the synthesis and link.

## [Unreleased]

## [0.1.2] - 2026-12-14

Released with this date's content: see the details below.


- Added an Open Code Review (`ocr`) pre-pass to the `review` skill: `ocr delegate preview|rule` selects the reviewable files and seeds the rule set, and a native `ocr review --model <tier>` pass can fold its line-level findings into the verdict.

- Added [`beautiful-devops`](https://github.com/Facta-Dev/beautiful-devops) as the fifteenth implementation; the series now reads fifteen implementations in the README and routing rule. The kit count stays thirteen.

- Added [`beautiful-mcp`](https://github.com/Facta-Dev/beautiful-mcp) as the fourteenth implementation; the series now reads fourteen implementations in the README and routing rule. The kit count stays thirteen.

- Documented the pre-code design contract ([`PLAYBOOK_BLUEPRINT.md`](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/PLAYBOOK_BLUEPRINT.md)) in the routing rule and README; corrected the series count to thirteen.

### Added

- Nothing yet; the first cut of the skills is drafted under [0.1.0].

## [0.1.1] - 2026-11-22

- Release 0.1.1.

## [0.1.0] - draft

First release, mirroring beautiful-rust 1.0.0 in shape: three skills, packaging, license,
attribution.

### Added

- **The `go-best-practices` skill**, distilled from Effective Go, the Go Code Review
  Comments wiki, the Google Go Style Guide, Go Concurrency Patterns, and the facta
  backend-go handbook, with one reference digest per source. The stack overlay
  (`backend-go-stack.md`) holds the architecture contract: hexagonal ports and adapters
  plus vertical slicing, a zero-I/O `domain.go`, consumer-defined ports, sealed slices,
  per-slice `queries.sql` paired with the migration that created its tables, and the
  `{detail, code}` error envelope written only by `httpx`.
- **The `go-review` skill.** Reviews a file, package, slice, or diff and writes a
  prioritized report: must fix, should fix, and consider. Every finding cites a
  `file:line`, the rule it breaks and its source, and the smallest code change that
  fixes it. It runs `gofmt -l`, `go vet`, `golangci-lint run`, and `go test -race` when
  a toolchain is available, and ends with what the code already does well.
- **The `go-port` skill.** Ports C, C++, Python, JavaScript, TypeScript, Java, or Rust to
  idiomatic Go with the same behavior. It ports the original tests first, maps each
  language's habits to Go (`NULL` and `None` to `nil` plus the ok pattern, error codes
  and exceptions to sentinel errors wrapped with `%w`, out-params to return values, flag
  ints and magic strings to typed constants, dict insertion order to an ordered slice
  when order is observable), keeps the port proportionate instead of reimplementing the
  source language's runtime, and writes a `PORTING.md` with API and test mappings and
  every deliberate difference.
- **Drop-in lints in `lints/.golangci.yml`** — the standard linters plus contextcheck,
  depguard, errname, errorlint, noctx, and the four depguard rules (`domain-pure`,
  `usecase-transport-free`, `slice-isolation`, `platform-no-features`). `lints/check/` is
  a throwaway Go module whose clean files must produce zero findings and whose violating
  files prove every rule fires, verified by `scripts/check-lints.sh`.
- **Packaging.** `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` make
  the repo a Claude Code plugin that is its own marketplace;
  `.agents/plugins/marketplace.json` and root `plugin.json` package the same skills for
  Codex and the ChatGPT / Codex Plugins Directory, built by
  `scripts/package-openai-plugin.py` without the eval cases.
- **Checker scripts and test suites.** `scripts/check-skill.py`, `scripts/check-examples.py`,
  and `scripts/check-lints.sh` with unittest suites in `tests/` run in CI on every push
  and pull request. All validators are stdlib-Python-only.
- **MIT license, source attribution in the README, and a plugin icon.**

[Unreleased]: https://github.com/Facta-Dev/beautiful-go/compare/v0.1.2...HEAD
[0.1.2]: https://github.com/Facta-Dev/beautiful-go/compare/v0.1.1...v0.1.2
[0.1.0]: https://github.com/Facta-Dev/beautiful-go/releases/tag/v0.1.0
[0.1.1]: https://github.com/Facta-Dev/beautiful-go/releases/tag/v0.1.1
