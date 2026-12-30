# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.18] - 2026-12-30

Automated dependency release; no code changes.

### Changed

- deps: bump fastmcp from 4.2.10 to 4.2.11 in the python-minor-patch group (#64)

## [0.2.17] - 2026-12-23

Automated dependency release; no code changes.

### Changed

- ci: bump github/codeql-action from 4.39.6 to 4.39.7 in the actions-minor-patch group (#61)
- deps: bump the python-minor-patch group with 2 updates (#62)

## [0.2.16] - 2026-12-16

Automated dependency release; no code changes.

### Changed

- ci: bump github/codeql-action from 4.39.5 to 4.39.6 in the actions-minor-patch group (#58)
- deps: bump fastmcp from 4.2.6 to 4.2.8 in the python-minor-patch group (#59)

## [0.2.15] - 2026-12-10

Dependency release; no code changes.

### Changed

- deps: bump fastmcp from 4.2.0 to 4.2.3 in the python-minor-patch group (#54)
- deps: bump the python-minor-patch group (#52, #56)
- deps: bump faker from 40.63.0 to 40.69.0 in the python-minor-patch group (#57)
- Gate dependency resolution at 3 days (#51)
- ci: bump github/codeql-action (#53, #55)

## [0.2.14] - 2026-11-18

Automated dependency release; no code changes.

### Changed

- deps: bump opentelemetry-api from 1.45.1 to 1.45.2 (#46)
- deps: bump dnspython from 2.9.1 to 2.9.2 (#47)
- ci: bump github/codeql-action from 4.39.1 to 4.39.3 in the actions-minor-patch group (#48)
- deps: bump fastmcp from 4.1.5 to 4.1.6 in the python-minor-patch group (#49)

## [0.2.13] - 2026-11-11

Automated dependency release; no code changes.

### Changed

- deps: bump the python-minor-patch group with 4 updates (#44)

## [0.2.12] - 2026-11-04

Automated dependency release; no code changes.

### Changed

- ci: bump github/codeql-action from 4.39.0 to 4.39.1 in the actions-minor-patch group (#41)
- deps: bump fastmcp from 4.1.2 to 4.1.4 in the python-minor-patch group (#42)

## [0.2.11] - 2026-11-02

Security release; no code changes.

### Security

- `authlib` 1.7.2 → 1.9.2: CVE-2026-96760 (CRITICAL, signature verification
  bypass), CVE-2026-114615, CVE-2026-114616, CVE-2026-116672 (HIGH).
- `dnspython` 2.8.0 → 2.9.1: CVE-2026-114605 (HIGH, denial of service).
- `joserfc` → 1.7.7: CVE-2026-119283 (HIGH, denial of service).

All three are transitive (`fastmcp`, `pydantic[email]`) and were flagged by
the Trivy `image-scan` on `main`.

### Changed

- docs: CLAUDE.md release lessons from 2026-10-20 (#29)
- ci: bump github/codeql-action from 4.38.3 to 4.39.0 in the actions-minor-patch group (#30)
- deps: bump fastmcp from 4.1.0 to 4.1.1 in the python-minor-patch group (#31)
- deps: bump opentelemetry-api from 1.43.0 to 1.45.1 (#33)
- deps: bump fastmcp-slim from 4.1.1 to 4.1.2 (#34)
- deps: bump fastmcp from 4.1.1 to 4.1.2 (#32)
- ci: weekly auto-release of bot-merged dependency updates (#35)
- deps: bump authlib, dnspython and joserfc for image-scan CVEs (#37)

## [0.2.10] - 2026-10-20

Dependency-refresh release; no behavior or API changes.

### Changed

- `fastmcp` 4.0.11 → 4.1.0 and `faker` 40.41.0 → 40.43.0 (#26). Lockfile only.
- CI: the required `scan` check now starts the built image and runs
  `make docker-smoke` (an MCP `initialize`) against it, so an image that builds
  but crashes at startup fails the PR (#28).
- Docs: corrected the required-checks list in the `dependabot-auto-merge.yml`
  header (#27).

## [0.2.9] - 2026-10-13

### Changed

- `fastmcp` 3.4.3 → 4.0.11 (#25), which brings `mcp` 1.28.1 → 2.3.0 and swaps
  `httpx`/`httpcore` for `httpx2`/`httpcore2`. Lockfile only — the
  `pyproject.toml` constraints are unchanged, and the unit and BDD suites pass
  on the new stack. The published 0.2.8 images still run FastMCP 3.
- `faker` 40.28.1 → 40.41.0 (#23).
- Dev: `pytest-bdd` 8.1.0 → 9.0.0 (#24).
- CI: `github/codeql-action` 4.38.2 → 4.38.3 (#21).
- **Fewer Dependabot PRs.** Each ecosystem (`docker`, `github-actions`, `uv`)
  now groups its minor + patch bumps into a single weekly PR, and a 7-day
  `cooldown` skips releases until they have settled, so a burst of upstream
  releases arrives as one bump to the latest rather than a PR each. Major bumps
  still come as individual PRs, and security updates are not delayed by the
  cooldown.

### Fixed

- Dependabot never ran scheduled updates for this project's Python
  dependencies: the config declared the `pip` ecosystem, which does not pick up
  `uv.lock`, so every Python bump to date arrived only as a security update.
  It now uses the `uv` ecosystem (matching mcp-hello-server).

## [0.2.8] - 2026-10-12

### Fixed

- The image builds and runs on Python 3.15. The `cgr.dev/chainguard/python`
  `latest` / `latest-dev` bases moved to 3.15, which broke the build (`cffi`
  2.0.0 has no cp315 wheel, so `uv` tried to compile it and failed on a missing
  `ffi.h`) and would then have crashed the server at import (`beartype` 0.22.9
  imports `typing.no_type_check_decorator`, removed in 3.15). Bumped `cffi`
  2.0.0 → 2.1.1 and `beartype` 0.22.9 → 0.23.1 in `uv.lock` (#19).

### Security

- Ships the `pyjwt` 2.13.0 → 2.15.0 fix intended for 0.2.7 (see below).

## [0.2.7] - 2026-10-12

_Not published: both image publish workflows failed on the Python 3.15 base
change fixed in 0.2.8, so no 0.2.7 images exist. Its changes ship in 0.2.8._

### Security

- `pyjwt` 2.13.0 → 2.15.0 in `uv.lock` (#17), which includes security fixes
  (see the upstream 2.14.0 changelog). It is a transitive dependency of the
  FastMCP auth stack; the image installs `uv sync --frozen`, so the fix only
  reaches users in a published release.

### Changed

- `anyio` 4.14.1 → 4.14.2 (#14).
- CI: `github/codeql-action` 4.37.4 → 4.38.2 (#9–#13, #15, #16).

## [0.2.6] - 2026-08-05

### Security

- Bumped **cryptography** 49.0.0 → 50.0.0 in `uv.lock`
  ([GHSA advisory](https://github.com/advisories), high severity): PKCS#7
  `EnvelopedData` decryption exposed a Bleichenbacher oracle through
  distinguishable errors and timing. The package is a transitive dependency
  (via `authlib` / `joserfc` / `pyjwt` in the FastMCP auth stack) and this
  server does not use PKCS#7 `EnvelopedData`, so exposure was minimal — but the
  image installs `uv sync --frozen`, so the fix only reaches users in a
  published release.

### Changed

- Dependabot auto-merge now matches the **`uv`** package ecosystem. The
  condition tested `package-ecosystem == 'pip'` — the name declared in
  `dependabot.yml` — but the metadata action reports Dependabot's internal
  identifier, which is `uv` for a project resolved through `uv.lock`. The
  Python branch therefore never matched and no Python bump could auto-merge.
  It went unnoticed because the only Python PR so far was a major, which is
  excluded by design anyway.
- `make release` now creates the matching **GitHub Release** automatically
  (`gh release create`) after pushing the tag, using that version's
  `CHANGELOG.md` section as the release notes (extracted with `awk`).
  Previously the target only pushed the tag, so the Releases page drifted
  behind the tags and published images.
- `make release` now verifies that `CHANGELOG.md` has a `## [X.Y.Z]` section for
  the version being released **before** it bumps, tags, or pushes anything. The
  target version is computed with `uv version --dry-run` (no mutation), and the
  release aborts early with a helpful message if the entry is missing — so a
  release can no longer be cut with empty auto-generated GitHub Release notes.

## [0.2.5] - 2026-07-13

### Changed

- Switched the Docker base image from `python:3.12-slim-bookworm` (Debian) to a
  distroless **Chainguard/Wolfi** Python base (`cgr.dev/chainguard/python`). The
  Debian base carried numerous OS-package CVEs (perl, zlib, sqlite, util-linux,
  ncurses) with **no upstream fix available**; the Wolfi image ships those
  packages away entirely and scans **0 vulnerabilities at every severity**. The
  venv is built on the matching `-dev` image so its interpreter resolves at
  runtime; the image still runs as a non-root user. The previous `apt-get
  upgrade` and `useradd` steps are gone (no package manager / already non-root).
- `make scan` now fails on fixable CRITICAL/HIGH vulnerabilities
  (`--severity CRITICAL,HIGH --ignore-unfixed --exit-code 1`), matching the CI
  gate for local parity.

### Security

- Automated container image vulnerability scanning with Trivy. The new
  `image-scan` workflow builds the image and fails the build on **fixable**
  CRITICAL/HIGH vulnerabilities on every pull request and push to `main`, and
  the `publish` / `publish-dockerhub` workflows run the same gate **before**
  pushing so a vulnerable image can't reach GHCR or Docker Hub.
- Added a `scan-scheduled` workflow that re-scans the published `:latest` image
  daily and uploads results (all severities, including unfixed) to the GitHub
  Security tab, catching CVEs disclosed after build time.
- Added a Dependabot config (`.github/dependabot.yml`) opening weekly update PRs
  for the Docker base image, GitHub Actions, and Python dependencies, and
  enabled Dependabot alerts + security updates on the repository.

## [0.2.4] - 2026-07-09

### Added

- `server_info()` now reports a `source` field (the GitHub repository URL) and an
  `author` field (`Mitch Allen (https://mitchallen.com)`) alongside the existing
  status/version metadata.

## [0.2.3] - 2026-07-08

### Documentation

- Correct the HTTP endpoint path in the README: the streamable-HTTP endpoint is
  `/mcp` (no trailing slash). FastMCP 3.4.3 serves it there and 307-redirects
  `/mcp/` to it, so the examples and the "Notes for remote use" bullet now point
  at `/mcp` to skip the redirect round-trip (and work with clients that don't
  follow redirects).

## [0.2.2] - 2026-07-08

### Documentation

- Expand the "add the MCP server" examples so each install option gives full,
  copy-paste command lines for **both** registries (GitHub Container Registry
  and Docker Hub) instead of swapping just the image path, including a Docker
  Hub `mcpServers` JSON block for the client-launched stdio option.
- Document the `claude mcp add` scope flag across all options: `local` (the
  default, current project) vs `--scope user` (every project on your machine),
  and note `project` for a checked-in `.mcp.json`.

## [0.2.1] - 2026-07-06

### Documentation

- Explain why the server has no built-in rate limiting: the workload is a pure
  in-memory lookup (nothing expensive to protect), limiting only applies to the
  shared HTTP transport, without auth there's no per-client identity to key on
  (a global limit would recreate the shared-instance fairness problem and
  wouldn't coordinate across replicas), and the reverse proxy / gateway is the
  right layer for it.

## [0.2.0] - 2026-07-06

### Changed

- **`regenerate` is now opt-in and disabled by default.** It reseeds the single
  process-wide pool shared by every client on an instance, so on a shared
  deployment one caller could reshuffle records out from under everyone else. It
  is now gated behind the new `ALLOW_REGENERATE` environment variable; when
  unset the tool is not registered at all — absent from the tool list and not
  callable. Enable it (`ALLOW_REGENERATE=1`) only for single-user / per-session
  (client-launched stdio) deployments where reseeding affects just that caller.
  **This is a behavior change:** clients that relied on `regenerate` being
  present must now set the flag.

### Added

- `ALLOW_REGENERATE` environment variable (accepts `1`/`true`/`yes`/`on`).
- `server_info` now reports an `allow_regenerate` field so clients can tell
  whether reseeding is available.

### Documentation

- New **Determinism & idempotency of records** section in the README explaining
  what stays stable and what changes across calls, restarts, shared instances,
  and seeds, plus a scenario table and the `regenerate` opt-in guidance.
- Documented the verified client setups and clarified developer (from-source)
  vs consumer (published image / remote) MCP client configuration.

## [0.1.3] - 2026-07-06

### Added

- Report the package version in the MCP `initialize` handshake (instead of
  FastMCP's own framework version).
- `make inspect` target for a quick server summary.
- pytest-bdd layer mirroring random-server's Cucumber features, with coverage
  for `get_record`, `count_records`, and `regenerate`, run as its own CI job
  with a dedicated badge.

## [0.1.2] - 2026-07-06

### Added

- Make targets to pull and run the published image locally
  (`docker-up`/`docker-smoke`/`docker-down`/`docker-test`).
- Post-publish smoke check on both publish workflows (fails the release if the
  just-published image doesn't answer an MCP `initialize`).
- README badges (version, Docker Hub, CI) and Claude Code example prompts.

## [0.1.1] - 2026-07-06

### Added

- `make release` target (version bump + commit + tag + push).
- Expanded Docker usage section in the README.

## [0.1.0] - 2026-07-06

### Added

- Initial release: FastMCP server exposing the random-server API as MCP tools
  (`server_info`, `list_records`, `get_record`, `count_records`, `regenerate`).
- CI test/bdd workflows and GHCR + Docker Hub publish workflows.

[unreleased]: https://github.com/mitchallen/random-mcp-server/compare/v0.2.18...HEAD
[0.2.18]: https://github.com/mitchallen/random-mcp-server/compare/v0.2.17...v0.2.18
[0.2.17]: https://github.com/mitchallen/random-mcp-server/compare/v0.2.16...v0.2.17
[0.2.16]: https://github.com/mitchallen/random-mcp-server/compare/v0.2.15...v0.2.16
[0.2.15]: https://github.com/mitchallen/random-mcp-server/compare/v0.2.14...v0.2.15
[0.2.14]: https://github.com/mitchallen/random-mcp-server/compare/v0.2.13...v0.2.14
[0.2.13]: https://github.com/mitchallen/random-mcp-server/compare/v0.2.12...v0.2.13
[0.2.12]: https://github.com/mitchallen/random-mcp-server/compare/v0.2.11...v0.2.12
[0.2.11]: https://github.com/mitchallen/random-mcp-server/compare/v0.2.10...v0.2.11
[0.2.10]: https://github.com/mitchallen/random-mcp-server/compare/v0.2.9...v0.2.10
[0.2.9]: https://github.com/mitchallen/random-mcp-server/compare/v0.2.8...v0.2.9
[0.2.8]: https://github.com/mitchallen/random-mcp-server/compare/v0.2.7...v0.2.8
[0.2.7]: https://github.com/mitchallen/random-mcp-server/compare/v0.2.6...v0.2.7
[0.2.6]: https://github.com/mitchallen/random-mcp-server/compare/v0.2.5...v0.2.6
[0.2.5]: https://github.com/mitchallen/random-mcp-server/compare/v0.2.4...v0.2.5
[0.2.4]: https://github.com/mitchallen/random-mcp-server/compare/v0.2.3...v0.2.4
[0.2.3]: https://github.com/mitchallen/random-mcp-server/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/mitchallen/random-mcp-server/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/mitchallen/random-mcp-server/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/mitchallen/random-mcp-server/compare/v0.1.3...v0.2.0
[0.1.3]: https://github.com/mitchallen/random-mcp-server/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/mitchallen/random-mcp-server/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/mitchallen/random-mcp-server/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/mitchallen/random-mcp-server/releases/tag/v0.1.0
