# Changelog

[![SemVer 2.0.0][📌semver-img]][📌semver] [![Keep-A-Changelog 1.0.0][📗keep-changelog-img]][📗keep-changelog]

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog][📗keep-changelog],
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html),
and [yes][📌major-versions-not-sacred], platform and engine support are part of the [public API][📌semver-breaking].
Please file a bug if you notice a violation of semantic versioning.

[📌semver]: https://semver.org/spec/v2.0.0.html
[📌semver-img]: https://img.shields.io/badge/semver-2.0.0-FFDD67.svg?style=flat
[📌semver-breaking]: https://github.com/semver/semver/issues/716#issuecomment-869336139
[📌major-versions-not-sacred]: https://tom.preston-werner.com/2022/05/23/major-version-numbers-are-not-sacred.html
[📗keep-changelog]: https://keepachangelog.com/en/1.0.0/
[📗keep-changelog-img]: https://img.shields.io/badge/keep--a--changelog-1.0.0-FFDD67.svg?style=flat

## [Unreleased]

### Added

### Changed

### Deprecated

### Removed

### Fixed

### Security

## [0.1.33] - 2026-12-24

- TAG: [v0.1.33][0.1.33t]
- COVERAGE: 100.00% -- 149/149 lines in 5 files
- BRANCH COVERAGE: 97.50% -- 39/40 branches in 5 files
- 46.30% documented

### Added

- kettle-jem-template-20261214-001 - Templating now adds new template defaults to `patterns` and `license_eye.dependency_licenses` in `.structuredmerge/kettle-jem.yml`, keeps project-added items, and drops only items the template itself removed (tracked under `config_defaults` in `.structuredmerge/kettle-jem.lock`). Empty `.github/FUNDING.yml` platform values (`open_collective`, `ko_fi`, `liberapay`, `buy_me_a_coffee`) are filled from configured funding values; existing values are never overwritten.

### Changed

- [kc] kettle-jem/template: updated 12 project files since the last release:
  - configuration (1)
  - dependencies (9)
  - other (2)

- kettle-jem-template-20261215-001 - Default CI platforms to Linux for projects without a platform selection; macOS and Windows can be enabled in kettle-jem configuration.
- kettle-jem-template-20261216-002 - Duel performance regression guards are now enabled by default for `full`-profile gems (opt out with `workflows.duel: false`), seeding a starter `duel/boot_duel.rb` (`duel_process` using `code:` for Duel 0.4.0+) when no `duel/**/*_duel.rb` benchmarks exist yet; existing projects with custom `duel_process` benchmarks should rename `ruby:` to `code:` for Duel 0.4.0.

### Fixed

- kettle-jem-template-20261216-001 - `README.md` templating removes a stale duplicate `## 🦷 FLOSS Funding` section (with its dangling `OPENCOLLECTIVE-ORGANIZATIONS:END` marker and duplicate `[kettle-readme-backers]` reference) left by kettle-jem 8.0.0, and separates headings glued to a closing HTML tag so they are recognized.
- kettle-jem-template-20261217-001 - Copyright notices (`LICENSE.md` and related files) collapse author name aliases from kettle-jem's packaged defaults even when this project's `.structuredmerge/kettle-jem.yml` predates them, removing duplicate holder lines for the same person.
- kettle-jem-template-20261222-001 - `.gitignore` now ignores `Gemfile.local.lock` unanchored at any depth so local-path Bundler lockfiles in standalone gems and monorepo subgems are not accidentally committed.
- kettle-jem-template-20261223-001 - Ignore Combustion internal application test logs.

## [0.1.32] - 2026-12-15

- TAG: [v0.1.32][0.1.32t]
- COVERAGE: 100.00% -- 149/149 lines in 5 files
- BRANCH COVERAGE: 97.50% -- 39/40 branches in 5 files
- 46.30% documented

### Changed

- [kc] kettle-jem/template: updated 10 project files since the last release:
  - dependencies (5)
  - documentation (2)
  - other (3)

### Fixed

- kettle-jem-template-20261213-001 - `.gitignore` no longer ignores the main `Gemfile.lock`: templating removes legacy `Gemfile.lock`, `/Gemfile.lock`, and `**/Gemfile.lock` rules, because the lockfile must be committed.

- kettle-jem-template-20261213-002 - Direct-sibling Gemfile wiring now covers sibling gems checked out in a directory with a different name (for example the `ruby-openid` gem in `ruby-openid2/`), passing nomono a `subdirs:` map, so the family `*_DEV` variable resolves them locally.

## [0.1.31] - 2026-12-13

- TAG: [v0.1.31][0.1.31t]
- COVERAGE: 100.00% -- 149/149 lines in 5 files
- BRANCH COVERAGE: 97.50% -- 39/40 branches in 5 files
- 46.30% documented

### Changed

- [kc] kettle-jem/template: updated 13 project files since the last release:
  - dependencies (7)
  - documentation (2)
  - other (4)

- kettle-jem-template-20261212-003 - Update the generated Discord notifier workflow to pin sarisia/actions-status-discord v1.17.0.

### Fixed

- kettle-jem-template-20261212-004 - Refresh the appraisal-root lockfile after templating changes direct sibling wiring so release tooling can find the locked nomono bootstrap gem.

- kettle-jem-template-20261212-005 - Generated `Appraisal.root.gemfile` now declares `gem "nomono"` outside the env-gated direct-sibling block (guarded by `!respond_to?(:generator_only)` and skipped below Ruby 3.2, nomono's own floor), so Bundler keeps nomono registry-locked in `Appraisal.root.gemfile.lock` across rewrites in every env while old-Ruby compatibility lanes can still bundle; previously the first plain-env `bundle` run dropped it and release bootstrap isolation failed with `Cannot isolate Gemfile bootstrap "nomono"`.

- kettle-jem-template-20261212-006 - Generated `Appraisal.root.gemfile` loads `gemfiles/modular/templating.gemfile` under plain Bundler (`bundle check`/`install`/`update`) when `K_JEM_TEMPLATING=true` or `STRUCTUREDMERGE_DEV` is set, not only inside `generator_only`, so unreleased StructuredMerge siblings resolve outside Appraisal generation.

## [0.1.30] - 2026-12-12

- TAG: [v0.1.30][0.1.30t]
- COVERAGE: 100.00% -- 149/149 lines in 5 files
- BRANCH COVERAGE: 97.50% -- 39/40 branches in 5 files
- 46.30% documented

### Added

- kettle-jem-template-20261206-002 - New optional `templates.include` / `templates.exclude` config keys layer durable per-project deviations over the template profile's default entries; both are re-applied on every templating run. Typical use: monorepos that lint at the root can exclude member RuboCop configs (`exclude: [.rubocop, .rubocop.yml, .rubocop_rspec.yml]`) without the profile sync restoring them.

### Changed

- [kc] kettle-jem/template: updated 33 project files since the last release:
  - dependencies (26)
  - documentation (2)
  - other (2)
  - workflows (3)

- kettle-jem-template-20261206-001 - The modular templating Gemfile now admits `tree_sitter_language_pack` 2.x
  (default requirements `"< 3", ">= 1.16.2"`, was `"~> 1.16", ">= 1.16.2"`), so bundles resolve the TSLP 2.0 alef-generated native binding; TSLP 2.0 requires Ruby >= 3.3, so older Rubies keep resolving 1.x.
- kettle-jem-template-20261207-001 - Documented the changelog and release policy in `AGENTS.md`: user-facing changes require an `## [Unreleased]` entry in `CHANGELOG.md` in the same PR (added via `bundle exec kettle-changelog --add-unreleased-entry`, the only approved method), purely internal changes need no entry, and no release should be proposed or cut when `## [Unreleased]` is empty.
- kettle-jem-template-20261210-003 - Gated `.github/workflows/platforms.yml` pull requests (macOS and Windows) on branch names (`platforms/*`, `macos/*`, `windows/*`, `feature/release*`) or `Release ` PR titles — matching JRuby and TruffleRuby workflows — and documented the branch conventions in `CONTRIBUTING.md`.

### Fixed

- kettle-jem-template-20261207-002 - Direct-sibling dependency blocks in generated `Gemfile`s indent the nomono bootstrap consistently with the enclosing `if` block; previously only its first line inherited indentation and the rest rendered flush-left, producing `Layout/IndentationConsistency` and `Layout/CommentIndentation` findings.

- kettle-jem-template-20261207-003 - Generated `gemfiles/modular/templating.gemfile` aligns the TSLP requirement branch with the project layout style (indented bodies, aligned `else`/`end`, no space inside hash braces).

- kettle-jem-template-20261207-004 - Generated `gemfiles/modular/style_local.gemfile` no longer ends its `local_gem_requirements` hash with a trailing comma (`Style/TrailingCommaInHashLiteral`).

- kettle-jem-template-20261207-005 - Generated `.simplecov` uses `SimpleCov::Configuration.method_defined?(:cover)`, satisfying RuboCop's `Style/ModuleMemberExistenceCheck`.

- kettle-jem-template-20261209-001 - Materialized every Ruby-series bucket and transitive modular gemfile referenced by static modular loaders (`gemfiles/modular/x_std_libs.gemfile`, `gemfiles/modular/rspec.gemfile`, `gemfiles/modular/runtime_heads.gemfile`, etc.), preventing Dependabot `dependency_file_not_found` errors on static `eval_gemfile` scans.

- kettle-jem-template-20261210-001 - Updated `.github/workflows/perf.yml` to pass HEAD's exact version-file Ruby (`steps.baseline.outputs.head_ruby`) to `setup-ruby-flash`, preventing Duel `c.ruby = :version_file` mismatches from floating minor caches or `mise.toml` task lines.

- kettle-jem-template-20261210-002 - Generated env-switched direct-sibling `eval_nomono_gems` wiring into `Appraisal.root.gemfile` (guarded by `!respond_to?(:generator_only)` so Appraisal2 skips it), allowing Bundler updates on `Appraisal.root.gemfile` to resolve unreleased sibling gems when `<FAMILY>_DEV` is set.

- kettle-jem-template-20261212-001 - License links in generated `LICENSE.md` and `README.md` percent-encode spaces in license file names (e.g. `Apache%20Software%20License%202.0.md`); raw spaces made the link target an invalid URI and crashed `rake yard` via `yard-relative_markdown_links`.

- kettle-jem-template-20261212-002 - The generated gemspec packages the RBS signature at `sig/<entrypoint_require>.rbs`, the path kettle-jem writes it to; gems whose name differs from their entrypoint (e.g. `ruby-openid` -> `openid`) no longer silently drop the signature from the package.

## [0.1.29] - 2026-12-06

- TAG: [v0.1.29][0.1.29t]
- COVERAGE: 100.00% -- 149/149 lines in 5 files
- BRANCH COVERAGE: 97.50% -- 39/40 branches in 5 files
- 46.30% documented

### Changed

- [kc] kettle-jem/template: updated 26 project files since the last release:
  - dependencies (10)
  - other (2)
  - workflows (14)

- kettle-jem-template-20261204-002 - Gated the `AGENTS.md` `autoload` loading
  guidance on Ruby `>= 3.2` (and single-threaded CLIs), recommending eager `require_relative` (`require` on `< 1.9.2`) for multi-threaded `< 3.2` or TruffleRuby libraries.

## [0.1.28] - 2026-12-04

- TAG: [v0.1.28][0.1.28t]
- COVERAGE: 100.00% -- 149/149 lines in 5 files
- BRANCH COVERAGE: 97.50% -- 39/40 branches in 5 files
- 46.30% documented

### Changed

- [kc] kettle-jem/template: updated 11 project files since the last release:
  - dependencies (9)
  - other (2)

- kettle-jem-template-20261204-001 - Documented the `autoload` library-loading
  convention and the `kettle-jem`-managed `version.rb` `require_relative` exception in `AGENTS.md`.

## [0.1.27] - 2026-12-04

- TAG: [v0.1.27][0.1.27t]
- COVERAGE: 100.00% -- 149/149 lines in 5 files
- BRANCH COVERAGE: 97.50% -- 39/40 branches in 5 files
- 46.30% documented

### Added

- kettle-jem-template-20261025-001 - Duel performance regression guards: the
  Perf workflow compares each pull request, each push to main, and, on a
  schedule, the last release, and `rake duel` compares local changes, with
  the benchmarks in `duel/`.

### Changed

- [kc] kettle-jem/template: updated 19 project files since the last release:
  - code and tests (1)
  - dependencies (10)
  - documentation (1)
  - other (3)
  - workflows (4)

- kettle-jem-template-20261203-007 - Split non-Linux CI lanes (macOS and
  Windows) out of `.github/workflows/current.yml` into `.github/workflows/platforms.yml`
  (with `fail-fast: false`) so macOS runner starvation does not turn the Current MRI badge red.

## [0.1.26] - 2026-12-03

- TAG: [v0.1.26][0.1.26t]
- COVERAGE: 100.00% -- 149/149 lines in 5 files
- BRANCH COVERAGE: 97.50% -- 39/40 branches in 5 files
- 46.30% documented

### Changed

- [kc] kettle-jem/template: updated 24 project files since the last release:
  - configuration (1)
  - dependencies (9)
  - documentation (3)
  - other (7)
  - workflows (4)

- kettle-jem-template-20261203-002 - Updated `CODE_OF_CONDUCT.md` and README
  badges from Contributor Covenant 2.1 to Contributor Covenant 3.0.
- kettle-jem-template-20261203-004 - Development Gemfiles now pass
  `relative_paths: true` to `nomono` (`>= 1.1.20`) so sibling `Gemfile.lock`
  PATH remotes stay relative and checkout-independent.
- kettle-jem-template-20261203-006 - Trimmed generated `AGENTS.md` to ~4k
  characters by removing duplicate sections, a hardcoded local path, and
  IDE-specific tool names.

### Removed

- kettle-jem-template-20261203-005 - Removed retired Tidelift funding links
  and badges; `SECURITY.md` now directs vulnerability reports to GitHub Private
  Vulnerability Reporting.

## [0.1.25] - 2026-11-27

- TAG: [v0.1.25][0.1.25t]
- COVERAGE: 100.00% -- 149/149 lines in 5 files
- BRANCH COVERAGE: 97.50% -- 39/40 branches in 5 files
- 46.30% documented

### Changed

- [kc] kettle-jem/prepare: updated 14 project files since the last release:
  - dependencies (14)

- [kc] kettle-jem/template: updated 11 project files since the last release:
  - code and tests (1)
  - dependencies (8)
  - documentation (1)
  - other (1)

## [0.1.24] - 2026-11-14

- TAG: [v0.1.24][0.1.24t]
- COVERAGE: 100.00% -- 149/149 lines in 5 files
- BRANCH COVERAGE: 97.50% -- 39/40 branches in 5 files
- 46.30% documented

### Added

- `Kettle::Ndjson::TestProgress` and the `test_progress` event type: opt-in (`KETTLE_TEST_EVENTS=1`) throttled test-suite progress events shared by turbo_tests2 and kettle-test
- `Kettle::Ndjson::Throttle`, `Kettle::Ndjson::Env` (truthy/float-seconds env helpers) and `event_stream(leading_newline:)` (default `false`), the generic pieces under `TestProgress`

### Changed

- [kc] kettle-jem/prepare: updated 10 project files:
  - dependencies (10)

- [kc] kettle-jem/template: updated 9 project files:
  - code and tests (1)
  - dependencies (2)
  - other (3)
  - workflows (3)

## [0.1.23] - 2026-10-28

- TAG: [v0.1.23][0.1.23t]
- COVERAGE: 100.00% -- 74/74 lines in 2 files
- BRANCH COVERAGE: 96.15% -- 25/26 branches in 2 files
- 25.81% documented

### Changed

- [kc] kettle-jem/prepare: updated 8 project files:
  - configuration (1)
  - dependencies (7)

- [kc] kettle-jem/template: updated 6 project files:
  - dependencies (2)
  - documentation (1)
  - other (2)
  - workflows (1)

## [0.1.22] - 2026-10-25

- TAG: [v0.1.22][0.1.22t]
- COVERAGE: 100.00% -- 74/74 lines in 2 files
- BRANCH COVERAGE: 96.15% -- 25/26 branches in 2 files
- 25.81% documented

### Changed

- [kc] kettle-jem/prepare: updated 4 project files:
  - dependencies (4)

- [kc] kettle-jem/template: updated 1 project file:
  - other (1)

## [0.1.21] - 2026-10-25

- TAG: [v0.1.21][0.1.21t]
- COVERAGE: 100.00% -- 74/74 lines in 2 files
- BRANCH COVERAGE: 96.15% -- 25/26 branches in 2 files
- 25.81% documented

### Changed

- [kc] kettle-jem/prepare: updated 20 project files:
  - dependencies (20)

- [kc] kettle-jem/template: updated 10 project files:
  - code and tests (1)
  - dependencies (2)
  - documentation (1)
  - other (1)
  - workflows (5)

## [0.1.20] - 2026-10-15

- TAG: [v0.1.20][0.1.20t]
- COVERAGE: 100.00% -- 74/74 lines in 2 files
- BRANCH COVERAGE: 96.15% -- 25/26 branches in 2 files
- 25.81% documented

### Changed

- [kc] kettle-jem/prepare: updated 8 project files:
  - configuration (1)
  - dependencies (7)

- [kc] kettle-jem/template: updated 19 project files:
  - documentation (1)
  - other (1)
  - workflows (17)

## [0.1.19] - 2026-10-10

- TAG: [v0.1.19][0.1.19t]
- COVERAGE: 100.00% -- 74/74 lines in 2 files
- BRANCH COVERAGE: 96.15% -- 25/26 branches in 2 files
- 25.81% documented

### Changed

- [kc] kettle-jem/prepare: updated 12 project files:
  - dependencies (12)

- [kc] kettle-jem/template: updated 6 project files:
  - dependencies (1)
  - documentation (1)
  - other (2)
  - workflows (2)

## [0.1.18] - 2026-09-26

- TAG: [v0.1.18][0.1.18t]
- COVERAGE: 100.00% -- 74/74 lines in 2 files
- BRANCH COVERAGE: 96.15% -- 25/26 branches in 2 files
- 25.81% documented

### Changed

- [kc] kettle-jem/prepare: updated 7 project files:
  - dependencies (7)

- [kc] kettle-jem/template: updated 1 project file:
  - other (1)

## [0.1.17] - 2026-09-26

- TAG: [v0.1.17][0.1.17t]
- COVERAGE: 100.00% -- 74/74 lines in 2 files
- BRANCH COVERAGE: 96.15% -- 25/26 branches in 2 files
- 25.81% documented

### Added

- kettle-jem-template-20260913-001 - Templating now also surfaces a review
  entry in `dependency_conflicts.resolve` when a direct development
  dependency doesn't support one or more of this project's declared
  `engines:` and has no template-managed modular home (e.g. `sqlite3` on
  `jruby`). Review each entry and pick a resolution per the project's own
  engine support needs.

### Changed

- [kc] kettle-jem/prepare: updated 12 project files:
  - dependencies (12)

- [kc] kettle-jem/template: updated 21 project files:
  - code and tests (1)
  - dependencies (1)
  - other (1)
  - workflows (18)

## [0.1.16] - 2026-09-14

- TAG: [v0.1.16][0.1.16t]
- COVERAGE: 100.00% -- 74/74 lines in 2 files
- BRANCH COVERAGE: 96.15% -- 25/26 branches in 2 files
- 25.81% documented

### Changed

- [kc] kettle-jem/prepare: updated 10 project files:
  - dependencies (10)

- [kc] kettle-jem/template: updated 4 project files:
  - dependencies (3)
  - other (1)

## [0.1.15] - 2026-08-31

- TAG: [v0.1.15][0.1.15t]
- COVERAGE: 100.00% -- 74/74 lines in 2 files
- BRANCH COVERAGE: 96.15% -- 25/26 branches in 2 files
- 25.81% documented

### Added

- Add github_release as a structured event type for GitHub Release lifecycle telemetry.

## [0.1.14] - 2026-08-31

- TAG: [v0.1.14][0.1.14t]
- COVERAGE: 100.00% -- 74/74 lines in 2 files
- BRANCH COVERAGE: 96.15% -- 25/26 branches in 2 files
- 25.81% documented

### Changed

- Upgrade the license-eye workflow action pin.

### Fixed

- Preserve logical release resume steps in NDJSON command events.

## [0.1.13] - 2026-08-28

- TAG: [v0.1.13][0.1.13t]
- COVERAGE: 100.00% -- 74/74 lines in 2 files
- BRANCH COVERAGE: 96.15% -- 25/26 branches in 2 files
- 25.81% documented

### Changed

- [kc] kettle-jem/prepare: updated 8 project files:
  - configuration (1)
  - dependencies (7)

- [kc] kettle-jem/template: updated 4 project files:
  - dependencies (1)
  - documentation (2)
  - other (1)

## [0.1.12] - 2026-08-12

- TAG: [v0.1.12][0.1.12t]
- COVERAGE: 100.00% -- 74/74 lines in 2 files
- BRANCH COVERAGE: 96.15% -- 25/26 branches in 2 files
- 25.81% documented

### Changed

- Prepare project for kettle-jem templates: updated 11 project files across dependencies (11).

- Apply kettle-jem templates: updated 7 project files across configuration (1), dependencies (1), documentation (1), other (4).

## [0.1.11] - 2026-08-03

- TAG: [v0.1.11][0.1.11t]
- COVERAGE: 100.00% -- 74/74 lines in 2 files
- BRANCH COVERAGE: 96.15% -- 25/26 branches in 2 files
- 25.81% documented

### Fixed

- kettle-jem-template-20260802-001 - Devcontainer JSON files now merge as JSONC,
  preserving comments and trailing commas during template updates.

## [0.1.10] - 2026-08-01

- TAG: [v0.1.10][0.1.10t]
- COVERAGE: 100.00% -- 74/74 lines in 2 files
- BRANCH COVERAGE: 96.15% -- 25/26 branches in 2 files
- 25.81% documented

### Changed

- kettle-jem-template-20260801-001 - Generated README gem dashboard links now
  use ClickGems instead of BestGems.

### Fixed

- kettle-jem-template-20260801-002 - Generated RSpec helpers now normalize
  managed configuration block bindings structurally, preventing mixed block
  parameter names from producing invalid configuration after a merge.
- kettle-jem-template-20260801-003 - Generated project metadata and
  documentation now normalize configured underscore hostnames to valid
  hyphenated hostnames.
- kettle-jem-template-20260801-004 - Generated organization README logos now
  use GitHub's stable organization avatar endpoint instead of assuming a
  matching Galtzo-hosted asset exists.

## [0.1.9] - 2026-07-31

- TAG: [v0.1.9][0.1.9t]
- COVERAGE: 100.00% -- 74/74 lines in 2 files
- BRANCH COVERAGE: 96.15% -- 25/26 branches in 2 files
- 25.81% documented

### Added

- `release_lockfile` and `release_probe` are now first-class NDJSON event types
  for release tooling that needs to surface lockfile reset and published-gem
  availability probe activity.

## [0.1.6] - 2026-07-31

- TAG: [v0.1.6][0.1.6t]
- COVERAGE: 100.00% -- 74/74 lines in 2 files
- BRANCH COVERAGE: 96.15% -- 25/26 branches in 2 files
- 25.81% documented

### Added

- `remote_parity` is now a first-class NDJSON event type for release tooling
  that needs to surface remote fetch, skip, failure, and parity activity.

- `ci_monitor` is now a first-class NDJSON event type for release tooling that
  needs to surface CI monitoring lifecycle activity.

- `pre_release` is now a first-class NDJSON event type for release tooling that
  needs to surface pre-release check activity.

- `changelog` is now a first-class NDJSON event type for release tooling that
  needs to surface changelog plan and coverage activity.

## [0.1.4] - 2026-07-31

- TAG: [v0.1.4][0.1.4t]
- COVERAGE: 100.00% -- 74/74 lines in 2 files
- BRANCH COVERAGE: 96.15% -- 25/26 branches in 2 files
- 25.81% documented

### Added

- `secret_provider` is now a first-class NDJSON event type for release tooling
  that needs to surface secret-provider keepalive and prompt activity.

## [0.1.3] - 2026-07-30

- TAG: [v0.1.3][0.1.3t]
- COVERAGE: 100.00% -- 74/74 lines in 2 files
- BRANCH COVERAGE: 96.15% -- 25/26 branches in 2 files
- 25.81% documented

### Added

### Fixed

- kettle-jem-template-20260728-004 - Generated dep-heads workflows now use the
  setup-ruby Bundler install path for direct appraisal Gemfiles, avoiding rv
  lockfile parser failures on Git and path dependencies.
- kettle-jem-template-20260728-005 - VersionGem bootstrap now creates the
  missing canonical version spec when a project only has shim namespace version
  specs.
- kettle-jem-template-20260730-001 - Gemspec package file enumeration now runs
  relative to the gemspec directory, so packaged template assets are included
  even when the gemspec is loaded from another working directory.

## [0.1.2] - 2026-07-28

- TAG: [v0.1.2][0.1.2t]
- COVERAGE: 100.00% -- 74/74 lines in 2 files
- BRANCH COVERAGE: 96.15% -- 25/26 branches in 2 files
- 25.81% documented

### Added

- kettle-jem-template-20260726-001 - Projects now include YARD lint
  configuration and documentation dependencies so documentation issues fail
  before generated docs are refreshed.

- kettle-jem-template-20260727-001 - Spec harness documentation now lists the
  RSpec helpers provided by `kettle-test`.

### Changed

- kettle-jem-template-20260716-002 - Gemspecs now ship fewer repository-only
  files, reducing package noise for downstream packagers.
- kettle-jem-template-20260720-002 - Development Gemfiles now use the released
  `tree_sitter_language_pack` gem 1.13.3 or newer by default.
- kettle-jem-template-20260720-003 - StructuredMerge Git diff driver config now
  uses the installed `smorg-rb` driver command.
- kettle-jem-template-20260720-005 - README Support & Community links now
  include RubyForum.
- kettle-jem-template-20260725-001 - Release pull request branches beginning
  with `feature/release` now run JRuby and TruffleRuby workflows.
- kettle-jem-template-20260725-002 - Version specs now use `anonymous_loader` to
  cover `version.rb` without redefining constants, or are removed when version
  specs are not managed for the project.

- kettle-jem-template-20260728-001 - Generated Ruby workflows now use clearer
  setup-ruby-flash planning and can prepare appraisal-only jobs without
  installing the main Gemfile bundle.

### Fixed

- kettle-jem-template-20260726-002 - Generated version files now document their
  version namespace and constants, reducing warning-only YARD lint output.

- kettle-jem-template-20260726-003 - Coverage upload steps now treat Coveralls,
  QLTY, and Codecov as optional, so provider outages do not fail CI when local
  coverage thresholds still pass.
- kettle-jem-template-20260728-002 - Generated RuboCop configs now ignore the
  same `gemfiles/vendor/bundle` tree as `.gitignore`, so vendored dependency
  installs are not reported as project lint debt.
- kettle-jem-template-20260728-003 - Generated dep-heads workflows now run
  TruffleRuby jobs with current RubyGems and Bundler, avoiding setup failures
  before the test suite starts.

## [0.1.1] - 2026-07-25

- TAG: [v0.1.1][0.1.1t]
- COVERAGE: 100.00% -- 74/74 lines in 2 files
- BRANCH COVERAGE: 96.15% -- 25/26 branches in 2 files
- 19.35% documented

### Changed

- Lowered the published runtime Ruby floor to Ruby 2.4.0 so Kettle tools that
  support older Rubies can depend on `kettle-ndjson`.

## [0.1.0] - 2026-07-25

- TAG: [v0.1.0][0.1.0t]
- COVERAGE: 100.00% -- 74/74 lines in 2 files
- BRANCH COVERAGE: 96.15% -- 25/26 branches in 2 files
- 19.35% documented
- Initial release

### Added

- Added `Kettle::Ndjson` event stream, recorder, filter, timing, step,
  diagnostic, and summary helpers for newline-delimited JSON CLI events.

### Changed

- kettle-jem-template-initial - Initial templating by kettle-jem.

[Unreleased]: https://github.com/kettle-dev/kettle-ndjson/compare/v0.1.33...HEAD
[0.1.33]: https://github.com/kettle-dev/kettle-ndjson/compare/v0.1.32...v0.1.33
[0.1.33t]: https://github.com/kettle-dev/kettle-ndjson/releases/tag/v0.1.33
[0.1.32]: https://github.com/kettle-dev/kettle-ndjson/compare/v0.1.31...v0.1.32
[0.1.32t]: https://github.com/kettle-dev/kettle-ndjson/releases/tag/v0.1.32
[0.1.31]: https://github.com/kettle-dev/kettle-ndjson/compare/v0.1.30...v0.1.31
[0.1.31t]: https://github.com/kettle-dev/kettle-ndjson/releases/tag/v0.1.31
[0.1.30]: https://github.com/kettle-dev/kettle-ndjson/compare/v0.1.29...v0.1.30
[0.1.30t]: https://github.com/kettle-dev/kettle-ndjson/releases/tag/v0.1.30
[0.1.29]: https://github.com/kettle-dev/kettle-ndjson/compare/v0.1.28...v0.1.29
[0.1.29t]: https://github.com/kettle-dev/kettle-ndjson/releases/tag/v0.1.29
[0.1.28]: https://github.com/kettle-dev/kettle-ndjson/compare/v0.1.27...v0.1.28
[0.1.28t]: https://github.com/kettle-dev/kettle-ndjson/releases/tag/v0.1.28
[0.1.27]: https://github.com/kettle-dev/kettle-ndjson/compare/v0.1.26...v0.1.27
[0.1.27t]: https://github.com/kettle-dev/kettle-ndjson/releases/tag/v0.1.27
[0.1.26]: https://github.com/kettle-dev/kettle-ndjson/compare/v0.1.25...v0.1.26
[0.1.26t]: https://github.com/kettle-dev/kettle-ndjson/releases/tag/v0.1.26
[0.1.25]: https://github.com/kettle-dev/kettle-ndjson/compare/v0.1.24...v0.1.25
[0.1.25t]: https://github.com/kettle-dev/kettle-ndjson/releases/tag/v0.1.25
[0.1.24]: https://github.com/kettle-dev/kettle-ndjson/compare/v0.1.23...v0.1.24
[0.1.24t]: https://github.com/kettle-dev/kettle-ndjson/releases/tag/v0.1.24
[0.1.23]: https://github.com/kettle-dev/kettle-ndjson/compare/v0.1.22...v0.1.23
[0.1.23t]: https://github.com/kettle-dev/kettle-ndjson/releases/tag/v0.1.23
[0.1.22]: https://github.com/kettle-dev/kettle-ndjson/compare/v0.1.21...v0.1.22
[0.1.22t]: https://github.com/kettle-dev/kettle-ndjson/releases/tag/v0.1.22
[0.1.21]: https://github.com/kettle-dev/kettle-ndjson/compare/v0.1.20...v0.1.21
[0.1.21t]: https://github.com/kettle-dev/kettle-ndjson/releases/tag/v0.1.21
[0.1.20]: https://github.com/kettle-dev/kettle-ndjson/compare/v0.1.19...v0.1.20
[0.1.20t]: https://github.com/kettle-dev/kettle-ndjson/releases/tag/v0.1.20
[0.1.19]: https://github.com/kettle-dev/kettle-ndjson/compare/v0.1.18...v0.1.19
[0.1.19t]: https://github.com/kettle-dev/kettle-ndjson/releases/tag/v0.1.19
[0.1.18]: https://github.com/kettle-dev/kettle-ndjson/compare/v0.1.17...v0.1.18
[0.1.18t]: https://github.com/kettle-dev/kettle-ndjson/releases/tag/v0.1.18
[0.1.17]: https://github.com/kettle-dev/kettle-ndjson/compare/v0.1.16...v0.1.17
[0.1.17t]: https://github.com/kettle-dev/kettle-ndjson/releases/tag/v0.1.17
[0.1.16]: https://github.com/kettle-dev/kettle-ndjson/compare/v0.1.15...v0.1.16
[0.1.16t]: https://github.com/kettle-dev/kettle-ndjson/releases/tag/v0.1.16
[0.1.15]: https://github.com/kettle-dev/kettle-ndjson/compare/v0.1.14...v0.1.15
[0.1.15t]: https://github.com/kettle-dev/kettle-ndjson/releases/tag/v0.1.15
[0.1.14]: https://github.com/kettle-dev/kettle-ndjson/compare/v0.1.13...v0.1.14
[0.1.14t]: https://github.com/kettle-dev/kettle-ndjson/releases/tag/v0.1.14
[0.1.13]: https://github.com/kettle-dev/kettle-ndjson/compare/v0.1.12...v0.1.13
[0.1.13t]: https://github.com/kettle-dev/kettle-ndjson/releases/tag/v0.1.13
[0.1.12]: https://github.com/kettle-dev/kettle-ndjson/compare/v0.1.11...v0.1.12
[0.1.12t]: https://github.com/kettle-dev/kettle-ndjson/releases/tag/v0.1.12
[0.1.11]: https://github.com/kettle-dev/kettle-ndjson/compare/v0.1.10...v0.1.11
[0.1.11t]: https://github.com/kettle-dev/kettle-ndjson/releases/tag/v0.1.11
[0.1.10]: https://github.com/kettle-dev/kettle-ndjson/compare/v0.1.9...v0.1.10
[0.1.10t]: https://github.com/kettle-dev/kettle-ndjson/releases/tag/v0.1.10
[0.1.9]: https://github.com/kettle-dev/kettle-ndjson/compare/v0.1.6...v0.1.9
[0.1.9t]: https://github.com/kettle-dev/kettle-ndjson/releases/tag/v0.1.9
[0.1.6]: https://github.com/kettle-dev/kettle-ndjson/compare/v0.1.4...v0.1.6
[0.1.6t]: https://github.com/kettle-dev/kettle-ndjson/releases/tag/v0.1.6
[0.1.4]: https://github.com/kettle-dev/kettle-ndjson/compare/v0.1.3...v0.1.4
[0.1.4t]: https://github.com/kettle-dev/kettle-ndjson/releases/tag/v0.1.4
[0.1.3]: https://github.com/kettle-dev/kettle-ndjson/compare/v0.1.2...v0.1.3
[0.1.3t]: https://github.com/kettle-dev/kettle-ndjson/releases/tag/v0.1.3
[0.1.2]: https://github.com/kettle-dev/kettle-ndjson/compare/v0.1.1...v0.1.2
[0.1.2t]: https://github.com/kettle-dev/kettle-ndjson/releases/tag/v0.1.2
[0.1.1]: https://github.com/kettle-dev/kettle-ndjson/compare/v0.1.0...v0.1.1
[0.1.1t]: https://github.com/kettle-dev/kettle-ndjson/releases/tag/v0.1.1
[0.1.0]: https://github.com/kettle-dev/kettle-ndjson/compare/b960037607f365b15262f5bf24417ded4dca5378...v0.1.0
[0.1.0t]: https://github.com/kettle-dev/kettle-ndjson/releases/tag/v0.1.0
