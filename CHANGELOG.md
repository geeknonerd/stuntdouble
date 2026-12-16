# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.9.12](https://github.com/geeknonerd/stuntdouble/compare/v1.9.11...v1.9.12) - 2026-12-16

### Other

- update Cargo.lock dependencies

## [1.9.11](https://github.com/geeknonerd/stuntdouble/compare/v1.9.10...v1.9.11) - 2026-12-16

### Fixed

- *(release)* align dependabot prefix and changelog ([#280](https://github.com/geeknonerd/stuntdouble/pull/280))

## [1.9.10](https://github.com/geeknonerd/stuntdouble/compare/v1.9.9...v1.9.10) - 2026-12-14

### Other

- update Cargo.lock dependencies
- *(actions)* bump the actions group with 2 updates ([#278](https://github.com/geeknonerd/stuntdouble/pull/278))
- *(spike)* bump the patch group in `research/spikes/175-shared-state-ipc` with 2 updates ([#277](https://github.com/geeknonerd/stuntdouble/pull/277))

## [1.9.9](https://github.com/geeknonerd/stuntdouble/compare/v1.9.8...v1.9.9) - 2026-12-10

### Fixed

- *(release)* publish a stable container image reference ([#273](https://github.com/geeknonerd/stuntdouble/pull/273))

## [1.9.8](https://github.com/geeknonerd/stuntdouble/compare/v1.9.7...v1.9.8) - 2026-12-09

### Fixed

- *(deps)* upgrade serde to 1.0.230 ([#271](https://github.com/geeknonerd/stuntdouble/pull/271))

### Other

- update container tag and remove duplicate README line ([#270](https://github.com/geeknonerd/stuntdouble/pull/270))
- *(actions)* bump release-plz/action ([#266](https://github.com/geeknonerd/stuntdouble/pull/266))

## [1.9.7](https://github.com/geeknonerd/stuntdouble/compare/v1.9.6...v1.9.7) - 2026-12-08

### Other

- *(deps)* bump hyper from 1.12.0 to 1.13.0 ([#265](https://github.com/geeknonerd/stuntdouble/pull/265))
- *(deps)* bump windows-sys from 0.61.2 to 0.101.0 ([#264](https://github.com/geeknonerd/stuntdouble/pull/264))
- *(deps)* bump rlimit from 0.11.0 to 0.12.0 ([#263](https://github.com/geeknonerd/stuntdouble/pull/263))

## [1.9.6](https://github.com/geeknonerd/stuntdouble/compare/v1.9.5...v1.9.6) - 2026-12-08

### Fixed

- *(release)* trigger version PR for lockfile dependency updates ([#267](https://github.com/geeknonerd/stuntdouble/pull/267))
- *(deps)* upgrade serde_json to 1.0.157, fixing the RustSec advisory reported on #262

### Other

- *(release)* keep actions and spike updates out of version PRs ([#261](https://github.com/geeknonerd/stuntdouble/pull/261))

## [1.9.5](https://github.com/geeknonerd/stuntdouble/compare/v1.9.4...v1.9.5) - 2026-12-07

### Other

- *(deps)* bump the actions group with 4 updates ([#259](https://github.com/geeknonerd/stuntdouble/pull/259))

## [1.9.4](https://github.com/geeknonerd/stuntdouble/compare/v1.9.3...v1.9.4) - 2026-12-07

### Fixed

- *(deps)* upgrade url to 2.5.9 and pin-project-lite to 0.2.19 ([#255](https://github.com/geeknonerd/stuntdouble/pull/255))

### Other

- *(deps)* bump debian from `734a72b` to `e67eeea` ([#251](https://github.com/geeknonerd/stuntdouble/pull/251))
- *(deps)* bump the patch group across 1 directory with 6 updates ([#256](https://github.com/geeknonerd/stuntdouble/pull/256))

## [1.9.3](https://github.com/geeknonerd/stuntdouble/compare/v1.9.2...v1.9.3) - 2026-11-16

### Fixed

- *(state)* reject ttl_ms on read operations ([#243](https://github.com/geeknonerd/stuntdouble/pull/243))
- *(files)* simplify link-like checks ([#242](https://github.com/geeknonerd/stuntdouble/pull/242))

### Other

- *(deps)* bump debian from `99c0b25` to `734a72b` ([#247](https://github.com/geeknonerd/stuntdouble/pull/247))
- *(deps)* bump toml ([#246](https://github.com/geeknonerd/stuntdouble/pull/246))
- *(deps)* bump rust from 9181b56 to e6f2cff ([#245](https://github.com/geeknonerd/stuntdouble/pull/245))
- *(script)* route host bridge through typed calls ([#244](https://github.com/geeknonerd/stuntdouble/pull/244))
- *(state)* encapsulate shared state store ([#240](https://github.com/geeknonerd/stuntdouble/pull/240))

## [1.9.2](https://github.com/geeknonerd/stuntdouble/compare/v1.9.1...v1.9.2) - 2026-11-10

### Other

- *(deps)* bump toml from 1.1.8+spec-1.1.0 to 1.2.0+spec-1.1.0 ([#234](https://github.com/geeknonerd/stuntdouble/pull/234))
- *(deps)* bump the actions group with 5 updates ([#235](https://github.com/geeknonerd/stuntdouble/pull/235))
- *(deps)* bump ureq from 3.5.0 to 3.5.1 ([#233](https://github.com/geeknonerd/stuntdouble/pull/233))

## [1.9.1](https://github.com/geeknonerd/stuntdouble/compare/v1.9.0...v1.9.1) - 2026-11-08

### Fixed

- *(files)* align file-write contract, deadline, and concurrency test ([#236](https://github.com/geeknonerd/stuntdouble/pull/236))
- *(docs)* clarify file-write error precedence and which failed writes appear in `file_calls` (ADR 0022)

### Other

- *(files)* document write deadline and bridge-scoped file_calls ([#238](https://github.com/geeknonerd/stuntdouble/pull/238))

## [1.9.0](https://github.com/geeknonerd/stuntdouble/compare/v1.8.2...v1.9.0) - 2026-11-07

### Added

- *(files)* add opt-in atomic script file writes (ADR 0022): `ctx.file.writeText` / `ctx.file.writeBytes` support atomic replacement with same-root path and symlink restrictions, an 8 MiB per-call cap, and a per-request `files.write_max_bytes` budget; writes stay disabled unless `files.writable = true` and persist as artifact output across requests and restarts ([#230](https://github.com/geeknonerd/stuntdouble/pull/230))

### Fixed

- *(files)* serialize Windows concurrent replacements ([#232](https://github.com/geeknonerd/stuntdouble/pull/232))

## [1.8.2](https://github.com/geeknonerd/stuntdouble/compare/v1.8.1...v1.8.2) - 2026-11-03

### Added

- *(demo)* publish OAuth authorization mock demo with English and Chinese user guides ([#181](https://github.com/geeknonerd/stuntdouble/issues/181))
- *(docs)* publish Now / Next / Later post-v1 roadmap ([#181](https://github.com/geeknonerd/stuntdouble/issues/181))

### Fixed

- *(upstream)* classify a `ctx.http.pipe` redirect without a `Location` header as catchable `upstream_redirect_error`, matching the documented contract ([#228](https://github.com/geeknonerd/stuntdouble/pull/228))

## [1.8.1](https://github.com/geeknonerd/stuntdouble/compare/v1.8.0...v1.8.1) - 2026-11-02

### Fixed

- *(ci)* pin macOS release builds to macos-latest ([#223](https://github.com/geeknonerd/stuntdouble/pull/223))

## [1.8.0](https://github.com/geeknonerd/stuntdouble/compare/v1.7.0...v1.8.0) - 2026-11-01

### Added

- *(demo)* serve OAuth userinfo ([#216](https://github.com/geeknonerd/stuntdouble/pull/216))
- *(demo)* prove OAuth authorization mock acceptance ([#221](https://github.com/geeknonerd/stuntdouble/pull/221))

### Other

- *(deps)* bump the actions group with 2 updates ([#219](https://github.com/geeknonerd/stuntdouble/pull/219))
- *(deps)* bump debian from `7ff6ba3` to `99c0b25` ([#218](https://github.com/geeknonerd/stuntdouble/pull/218))
- *(deps)* bump rust from `114c7a4` to `9181b56` ([#217](https://github.com/geeknonerd/stuntdouble/pull/217))
- *(ci)* document test assertion cleartext-logging and sync OAuth acceptance status ([#222](https://github.com/geeknonerd/stuntdouble/pull/222))

## [1.7.0](https://github.com/geeknonerd/stuntdouble/compare/v1.6.0...v1.7.0) - 2026-10-31

### Added

- *(demo)* exchange OAuth codes for access tokens ([#212](https://github.com/geeknonerd/stuntdouble/pull/212))

### Other

- *(ci)* document CodeQL merge-ref alert handling ([#214](https://github.com/geeknonerd/stuntdouble/pull/214))
- add OAuth authorization mock demo documentation ([#211](https://github.com/geeknonerd/stuntdouble/pull/211))
- *(demo)* strengthen OAuth authorize with state boundary tests ([#210](https://github.com/geeknonerd/stuntdouble/pull/210))

## [1.6.0](https://github.com/geeknonerd/stuntdouble/compare/v1.5.1...v1.6.0) - 2026-10-28

### Added

- *(config)* return 405 with Allow on method mismatch ([#208](https://github.com/geeknonerd/stuntdouble/pull/208))
- `[fallback]` scripts now handle method mismatches as `ctx.match.kind = "method_not_allowed"`, receive the deduplicated, declaration-ordered `ctx.match.allowedMethods`, must return 405, and the host injects `Allow`; without a fallback the engine keeps its 404

### Changed

- `[fallback]` now answers known-path/wrong-method requests as `method_not_allowed`/405 instead of the previous engine 404. Existing `[fallback]` scripts that returned 404 for such paths now fail-closed to 500 `script_error`; update them to answer 405 (host injects `Allow`). No pub API removed.

### Other

- refresh RST solution code anchors to current tree ([#207](https://github.com/geeknonerd/stuntdouble/pull/207))

## [1.5.1](https://github.com/geeknonerd/stuntdouble/compare/v1.5.0...v1.5.1) - 2026-10-27

### Fixed

- *(test)* tolerate a connection reset after a complete chunked 413 ([#202](https://github.com/geeknonerd/stuntdouble/pull/202))

### Other

- record second RST hit on the chunked path and track issue 204 ([#206](https://github.com/geeknonerd/stuntdouble/pull/206))
- record second RST hit on the chunked path and track refusal-envelope delivery as issue 204 ([#205](https://github.com/geeknonerd/stuntdouble/pull/205))
- document fallback in getting started guide and sync repository status ([#201](https://github.com/geeknonerd/stuntdouble/pull/201))

## [1.5.0](https://github.com/geeknonerd/stuntdouble/compare/v1.4.0...v1.5.0) - 2026-10-25

### Added

- *(config)* add scriptable fallback route for unknown paths ([#198](https://github.com/geeknonerd/stuntdouble/pull/198))

### Other

- document fallback contract and align script error semantics ([#200](https://github.com/geeknonerd/stuntdouble/pull/200))
- *(config)* add optional `[fallback]` table: a scriptable fallback route that runs when no Route matches the request path at all, exposed to scripts as `ctx.match = { kind: "not_found", allowedMethods: [] }` ([#173](https://github.com/geeknonerd/stuntdouble/issues/173))

## [1.4.0](https://github.com/geeknonerd/stuntdouble/compare/v1.3.0...v1.4.0) - 2026-10-25

### Added

- *(sandbox)* expose rawQuery and bodyBytes in request snapshot ([#194](https://github.com/geeknonerd/stuntdouble/pull/194))

### Other

- *(release)* disable semver_check for unpublished binary workspace ([#197](https://github.com/geeknonerd/stuntdouble/pull/197))
- *(deps)* bump sha2 to 0.11 and hmac to 0.13 ([#196](https://github.com/geeknonerd/stuntdouble/pull/196))
- *(deps)* bump the actions group with 3 updates ([#193](https://github.com/geeknonerd/stuntdouble/pull/193))
- *(deps)* bump ureq from 3.4.2 to 3.5.0 ([#192](https://github.com/geeknonerd/stuntdouble/pull/192))
- *(deps)* bump tokio from 1.53.3 to 1.54.1 ([#189](https://github.com/geeknonerd/stuntdouble/pull/189))
- *(deps)* bump debian from `7c7b2c9` to `7ff6ba3` ([#188](https://github.com/geeknonerd/stuntdouble/pull/188))
- document host crypto API in contract and README indexes ([#187](https://github.com/geeknonerd/stuntdouble/pull/187))

### Added

- add `ctx.request.bodyBytes` (exact request body as a `Uint8Array`, `null` when the body was not read) and `ctx.request.rawQuery` (raw query component preserving duplicate names, order, and percent-encoding) to the `apiVersion` 1 request snapshot ([#171](https://github.com/geeknonerd/stuntdouble/issues/171))

## [1.3.0](https://github.com/geeknonerd/stuntdouble/compare/v1.2.0...v1.3.0) - 2026-10-24

### Added

- *(sandbox)* add host crypto API ([#185](https://github.com/geeknonerd/stuntdouble/pull/185))

### Added

- *(sandbox)* add host crypto API (`randomBytes`, `sha256`, `hmacSha256`, `timingSafeEqual`) under `ctx.crypto` ([#172](https://github.com/geeknonerd/stuntdouble/issues/172))

## [1.2.0](https://github.com/geeknonerd/stuntdouble/compare/v1.1.1...v1.2.0) - 2026-10-24

### Added

- add process-local `ctx.state` with deep-copy reads, atomic `take` / `setIfAbsent`, per-key monotonic TTL, fixed capacity, and restart clearing; remains an additive `apiVersion` 1 change ([#184](https://github.com/geeknonerd/stuntdouble/pull/184))

### Fixed

- *(deps)* update rustls-webpki and webpki-root-certs ([#169](https://github.com/geeknonerd/stuntdouble/pull/169))

### Other

- *(deps)* bump release-plz/action ([#183](https://github.com/geeknonerd/stuntdouble/pull/183))
- *(sandbox)* spike shared state over worker IPC ([#182](https://github.com/geeknonerd/stuntdouble/pull/182))
- add OAuth authorization mock plan and ADRs ([#168](https://github.com/geeknonerd/stuntdouble/pull/168))
- *(dist)* pin cargo-dist bootstrap override ([#167](https://github.com/geeknonerd/stuntdouble/pull/167))
- *(dist)* harden cargo-dist bootstrap verification ([#166](https://github.com/geeknonerd/stuntdouble/pull/166))

### Changed

- bound parent/worker JSON Lines protocol messages to 64 MiB so a corrupt worker cannot grow one IPC allocation without limit
- harden the `ctx.state` bridge with structured request and environment injection, host-authoritative depth and capacity checks, protected prelude intrinsics, and host compact JSON value accounting ([#176](https://github.com/geeknonerd/stuntdouble/issues/176))

## [1.1.1](https://github.com/geeknonerd/stuntdouble/compare/v1.1.0...v1.1.1) - 2026-10-19

### Other

- *(deps)* bump the patch group across 1 directory with 3 updates ([#148](https://github.com/geeknonerd/stuntdouble/pull/148))
- *(deps)* bump the actions group with 3 updates ([#149](https://github.com/geeknonerd/stuntdouble/pull/149))

## [1.1.0](https://github.com/geeknonerd/stuntdouble/compare/v1.0.3...v1.1.0) - 2026-10-19

### Added

- bound Windows script workers with a per-worker Job Object: the configured `sandbox.script_memory_limit_mb` now caps committed memory, and kill-on-close cleans up workers when a hard-killed server dies ([#150](https://github.com/geeknonerd/stuntdouble/pull/150))

### Other

- fix anchor sweep follow-up defects ([#164](https://github.com/geeknonerd/stuntdouble/pull/164))
- re-anchor request read deadline references ([#162](https://github.com/geeknonerd/stuntdouble/pull/162))
- re-anchor arm64 container build references ([#161](https://github.com/geeknonerd/stuntdouble/pull/161))
- re-anchor clippy assert-is-empty references ([#160](https://github.com/geeknonerd/stuntdouble/pull/160))
- re-anchor upload temp directory references ([#159](https://github.com/geeknonerd/stuntdouble/pull/159))
- re-anchor semantic anchor refresh examples ([#158](https://github.com/geeknonerd/stuntdouble/pull/158))
- re-anchor host boundary references ([#157](https://github.com/geeknonerd/stuntdouble/pull/157))
- re-anchor script worker capacity references ([#156](https://github.com/geeknonerd/stuntdouble/pull/156))
- re-anchor multipart budget references ([#155](https://github.com/geeknonerd/stuntdouble/pull/155))
- re-anchor blocking upstream bridge references ([#154](https://github.com/geeknonerd/stuntdouble/pull/154))
- refresh the shutdown learning's CI coverage and code anchors ([#152](https://github.com/geeknonerd/stuntdouble/pull/152))
- run the test suite on macOS and Windows ([#147](https://github.com/geeknonerd/stuntdouble/pull/147))
- refresh release-recovery docs and document the undraft 403 recovery path ([#145](https://github.com/geeknonerd/stuntdouble/pull/145))

## [1.0.3](https://github.com/geeknonerd/stuntdouble/compare/v1.0.2...v1.0.3) - 2026-10-12

### Other

- name the .github/ language boundary in ADR 0013 ([#144](https://github.com/geeknonerd/stuntdouble/pull/144))
- *(deps)* bump actions/download-artifact from 8.0.1 to 8.0.2 in the dist-managed group ([#143](https://github.com/geeknonerd/stuntdouble/pull/143))
- replace dependabot ignores with scoped scanning and pin checks ([#142](https://github.com/geeknonerd/stuntdouble/pull/142))
- *(deps)* bump the actions group with 3 updates ([#140](https://github.com/geeknonerd/stuntdouble/pull/140))

## [1.0.2](https://github.com/geeknonerd/stuntdouble/compare/v1.0.1...v1.0.2) - 2026-10-11

### Other

- keep dist-managed actions out of dependabot and check release.yml drift ([#139](https://github.com/geeknonerd/stuntdouble/pull/139))
- *(deps)* bump the patch group across 1 directory with 2 updates ([#135](https://github.com/geeknonerd/stuntdouble/pull/135))
- *(deps)* bump debian from `3783cc0` to `7c7b2c9` ([#134](https://github.com/geeknonerd/stuntdouble/pull/134))
- *(deps)* bump hyper from 1.11.1 to 1.12.0 ([#136](https://github.com/geeknonerd/stuntdouble/pull/136))
- *(deps)* bump rust from 1.98-bookworm to 1.99-bookworm ([#133](https://github.com/geeknonerd/stuntdouble/pull/133))
- clarify prebuilt installation and quickstart ([#132](https://github.com/geeknonerd/stuntdouble/pull/132))
- restructure readme around offline quickstart ([#131](https://github.com/geeknonerd/stuntdouble/pull/131))
- cut dev profile debug info to shrink target ([#130](https://github.com/geeknonerd/stuntdouble/pull/130))
- cut dev profile debug info to shrink target ([#129](https://github.com/geeknonerd/stuntdouble/pull/129))
- keep assert-is-empty under new clippy lint with MSRV-compatible allow ([#128](https://github.com/geeknonerd/stuntdouble/pull/128))

## [1.0.1](https://github.com/geeknonerd/stuntdouble/compare/v1.0.0...v1.0.1) - 2026-10-03

### Other

- unify upstream and file call chains in request_log ([#125](https://github.com/geeknonerd/stuntdouble/pull/125))
- converge post-1.0 tense after v1.0.0 release ([#122](https://github.com/geeknonerd/stuntdouble/pull/122))

## [1.0.0](https://github.com/geeknonerd/stuntdouble/compare/v0.5.3...v1.0.0) - 2026-09-30

### Other

- record draft cleanup protocol for cargo-dist release reruns ([#115](https://github.com/geeknonerd/stuntdouble/pull/115))
- defer Python runtime to v2 ([#116](https://github.com/geeknonerd/stuntdouble/pull/116))
- cut pending ctx capabilities from v1 ([#117](https://github.com/geeknonerd/stuntdouble/pull/117))
- define v1 release readiness and defer three pending items ([#118](https://github.com/geeknonerd/stuntdouble/pull/118))
- correct SECURITY supported versions for pre-1.0 line ([#119](https://github.com/geeknonerd/stuntdouble/pull/119))
- sync index status with process-isolated script workers ([#120](https://github.com/geeknonerd/stuntdouble/pull/120))

## [0.5.3](https://github.com/geeknonerd/stuntdouble/compare/v0.5.2...v0.5.3) - 2026-09-29

### Fixed

- *(dist)* align release recovery runbook and guard draft lifecycle ([#113](https://github.com/geeknonerd/stuntdouble/pull/113))

### Other

- publish releases through a verified draft ([#41](https://github.com/geeknonerd/stuntdouble/pull/41)) ([#112](https://github.com/geeknonerd/stuntdouble/pull/112))
- *(adr)* record cargo-dist 0.33 capability check for #41 ([#111](https://github.com/geeknonerd/stuntdouble/pull/111))
- add learning on deriving release assets from the dist manifest ([#110](https://github.com/geeknonerd/stuntdouble/pull/110))
- update cross-compile learning with verified multi-platform releases ([#109](https://github.com/geeknonerd/stuntdouble/pull/109))
- derive required release assets from the dist manifest ([#108](https://github.com/geeknonerd/stuntdouble/pull/108))

## [0.5.2](https://github.com/geeknonerd/stuntdouble/compare/v0.5.1...v0.5.2) - 2026-09-29

### Other

- *(sandbox)* re-anchor blocking upstream bridge test references ([#107](https://github.com/geeknonerd/stuntdouble/pull/107))
- *(sandbox)* refresh script worker learnings and capture re-anchoring method ([#106](https://github.com/geeknonerd/stuntdouble/pull/106))
- *(sandbox)* type script worker protocol ([#104](https://github.com/geeknonerd/stuntdouble/pull/104))
- *(sandbox)* archive S3 memory budget and isolation contracts ([#103](https://github.com/geeknonerd/stuntdouble/pull/103))

### Other

- *(docs)* record the final script-worker memory budget and isolation contracts ([#93](https://github.com/geeknonerd/stuntdouble/issues/93))

## [0.5.1](https://github.com/geeknonerd/stuntdouble/compare/v0.5.0...v0.5.1) - 2026-09-28

### Fixed

- *(sandbox)* reap orphaned script workers ([#100](https://github.com/geeknonerd/stuntdouble/pull/100))

## [0.5.0](https://github.com/geeknonerd/stuntdouble/compare/v0.4.0...v0.5.0) - 2026-09-28

### Added

- *(sandbox)* enforce `sandbox.script_memory_limit_mb` as a Linux `RLIMIT_AS` bound with a 256 MiB default, 64 MiB floor, and stable verbose memory-limit detail ([#98](https://github.com/geeknonerd/stuntdouble/pull/98))

## [0.4.0](https://github.com/geeknonerd/stuntdouble/compare/v0.3.1...v0.4.0) - 2026-09-28

### Added

- *(sandbox)* run route scripts in per-request worker processes ([#96](https://github.com/geeknonerd/stuntdouble/pull/96))

### Other

- record macOS RLIMIT_AS limitation and refresh worker guidance ([#94](https://github.com/geeknonerd/stuntdouble/pull/94))

## [0.3.1](https://github.com/geeknonerd/stuntdouble/compare/v0.3.0...v0.3.1) - 2026-09-27

### Other

- add ADR 0014 for process-isolated script runner ([#87](https://github.com/geeknonerd/stuntdouble/pull/87))
- *(deps)* bump the actions group with 2 updates ([#85](https://github.com/geeknonerd/stuntdouble/pull/85))

## [0.3.0](https://github.com/geeknonerd/stuntdouble/compare/v0.2.1...v0.3.0) - 2026-09-26

### Added

- *(sandbox)* bound concurrent script workers and fail fast when the limit is reached ([#82](https://github.com/geeknonerd/stuntdouble/pull/82), [#29](https://github.com/geeknonerd/stuntdouble/issues/29))

### Other

- refresh learnings and sync script worker contract ([#84](https://github.com/geeknonerd/stuntdouble/pull/84))
- *(release)* publish the container image for linux/amd64 and linux/arm64 ([#81](https://github.com/geeknonerd/stuntdouble/pull/81))
- *(solutions)* link the multipart budget learning to the test lesson ([#80](https://github.com/geeknonerd/stuntdouble/pull/80))
- *(solutions)* refresh the learnings the new test lesson points at ([#79](https://github.com/geeknonerd/stuntdouble/pull/79))
- *(solutions)* record the transient upload temp dir test lesson ([#78](https://github.com/geeknonerd/stuntdouble/pull/78))
- *(files)* hold the upload temp dir with an unfinished request body ([#77](https://github.com/geeknonerd/stuntdouble/pull/77))
- *(ci)* correct the node20 audit notes after review ([#75](https://github.com/geeknonerd/stuntdouble/pull/75))
- *(audit)* replace the node20 audit action with a pinned cargo-audit ([#74](https://github.com/geeknonerd/stuntdouble/pull/74))
- add task-oriented mock recipes ([#73](https://github.com/geeknonerd/stuntdouble/pull/73))
- *(release)* filter the commits that trigger a release ([#72](https://github.com/geeknonerd/stuntdouble/pull/72))
- *(ci)* record the CodeQL merge protection decision ([#71](https://github.com/geeknonerd/stuntdouble/pull/71))
- *(cli)* keep fixture values out of the redaction assertion message ([#70](https://github.com/geeknonerd/stuntdouble/pull/70))
- *(dist)* record GHCR package visibility inheritance ([#68](https://github.com/geeknonerd/stuntdouble/pull/68))

## [0.2.1](https://github.com/geeknonerd/stuntdouble/compare/v0.2.0...v0.2.1) - 2026-09-23

### Other

- exempt release-plz pull requests from the DCO check ([#66](https://github.com/geeknonerd/stuntdouble/pull/66))
- sync release status and capture the release-plz learning ([#63](https://github.com/geeknonerd/stuntdouble/pull/63))

## [0.2.0](https://github.com/geeknonerd/stuntdouble/releases/tag/v0.2.0) - 2026-09-23

### Added

- *(files)* add rooted `ctx.file` reads and streamed local file responses with single-range support ([#52](https://github.com/geeknonerd/stuntdouble/issues/52))
- *(files)* add multipart uploads with request-scoped temporary storage and `ctx.request.files` ([#53](https://github.com/geeknonerd/stuntdouble/issues/53))
- *(demo)* add offline local manifest, local download, and upload routes to the document fixture ([#54](https://github.com/geeknonerd/stuntdouble/issues/54))
- *(server)* bound request head and body reads with `server.request_timeout_ms` ([#56](https://github.com/geeknonerd/stuntdouble/issues/56))

## [0.1.0-alpha.1](https://github.com/geeknonerd/stuntdouble/releases/tag/v0.1.0-alpha.1) - 2026-09-22

### Added

- *(dist)* activate release automation and artifact pipeline
- *(server)* add graceful shutdown on SIGINT and SIGTERM ([#40](https://github.com/geeknonerd/stuntdouble/pull/40))
- *(sandbox)* pin script resource limits and isolate engine panics ([#30](https://github.com/geeknonerd/stuntdouble/pull/30))
- *(obs)* complete request logs and verbose diagnostics ([#25](https://github.com/geeknonerd/stuntdouble/pull/25))
- *(source)* stream upstream downloads through ctx.http.pipe ([#19](https://github.com/geeknonerd/stuntdouble/pull/19))
- *(response)* add the manifest demo fixture with CSV generation ([#18](https://github.com/geeknonerd/stuntdouble/pull/18))
- *(source)* add allowlisted upstream HTTP via ctx.http.get ([#16](https://github.com/geeknonerd/stuntdouble/pull/16))
- *(transform)* execute route scripts in the embedded Boa runtime ([#15](https://github.com/geeknonerd/stuntdouble/pull/15))
- implement T1 — Configuration, CLI, routing and request_id ([#13](https://github.com/geeknonerd/stuntdouble/pull/13))

### Fixed

- *(server)* classify completed pipe streams correctly ([#39](https://github.com/geeknonerd/stuntdouble/pull/39))
- *(tests)* stabilize e2e ephemeral-port fixture startup ([#38](https://github.com/geeknonerd/stuntdouble/pull/38))
- *(dist)* close T8 contract review gaps ([#36](https://github.com/geeknonerd/stuntdouble/pull/36))

### Other

- record T3 sandbox limits in the status docs ([#31](https://github.com/geeknonerd/stuntdouble/pull/31))
- refresh script-owned upstream error mapping ([#27](https://github.com/geeknonerd/stuntdouble/pull/27))
- compound stream completion logging learning ([#26](https://github.com/geeknonerd/stuntdouble/pull/26))
- sync the structure references with the new layout
- fix the language switch rendering on the Pages site
- complete the bilingual public documentation
- write the development documentation in Chinese
- define the documentation language policy
- sync T4 project status and release artifacts ([#17](https://github.com/geeknonerd/stuntdouble/pull/17))
- record T1 learnings and refresh project state ([#14](https://github.com/geeknonerd/stuntdouble/pull/14))
- *(deps)* bump the actions group with 3 updates ([#1](https://github.com/geeknonerd/stuntdouble/pull/1))
- add documentation indexes and refresh agent guidance ([#2](https://github.com/geeknonerd/stuntdouble/pull/2))
- run pr-title and dco checks on main
- add required token for audit check
- define git, release, and compatibility workflows
- add GitHub Pages landing page
- add code of conduct and open-source governance
- restructure repository for open-source release
- update label vocabulary and usage rules
- document issue labels and privacy rules
- initialize open-source documentation

### Added

- Ninth implementation slice (T9): release automation is configured. `release-plz` owns version PRs,
  tags, and changelog updates (`publish = false`, `git_only = true`) and dispatches cargo-dist for
  each tag. cargo-dist builds Linux x86_64, macOS arm64, and Windows x86_64 `.tar.gz`/`.zip`
  archives with per-file checksums and `sha256.sum`, attaches `SHA256SUMS` and
  `types/ctx-api-v1.d.ts`, and creates GitHub artifact attestations. A post-announce job generates a
  CycloneDX SBOM, publishes the multi-stage container image to
  `ghcr.io/geeknonerd/stuntdouble:<tag>` with an `actions/attest-build-provenance` attestation and a
  digest asset, verifies the released Linux archive and container attestations with
  `gh attestation verify`, and asserts that every required release asset is attached. An incomplete
  release is moved back to draft when the extras job fails or is cancelled. GHCR tags are never
  overwritten: an existing tag is reused only after its existing attestation verifies, inconclusive
  existence checks fail closed, and release builds require a strict
  `vMAJOR.MINOR.PATCH[-prerelease]` tag reachable from `main`. CodeQL advanced scanning runs on
  `main`, pull requests, and a weekly schedule, and the MSRV job now checks the locked dependency
  graph. Repository setup enables GitHub Actions-created pull requests;
  a fine-grained `RELEASE_PLZ_TOKEN` secret is optional and makes release-PR CI run automatically.
- Tenth implementation slice (T10): `serve` now handles Ctrl-C (SIGINT) on all platforms and
  SIGTERM on Unix. The first signal stops accepting new connections and drains in-flight requests
  through `axum::serve(...).with_graceful_shutdown(...)` before exiting `0`; a second signal observed
  after the first has started the shutdown abandons the drain and terminates immediately with exit
  code `130` (SIGINT/Ctrl-C) or `143` (SIGTERM). Standard signals are not queued, so back-to-back
  signals delivered before the first is observed may coalesce into that first signal's normal drain.
  Signal handling lives at the CLI boundary: `server::run` takes a shutdown future and only owns the
  drain. Unix end-to-end tests cover both first signals, SIGINT/SIGTERM draining, the forced
  second-signal path, and the coalesced-signal fallback. Migration: scripts that treated `130`/`143`
  as the normal stop code should accept `0`; those codes now mean the operator forced an immediate
  stop. The ADR 0011 T10 amendment records the exit-code and platform semantics.
- Eighth implementation slice (T8): the first vertical slice's public contracts are frozen.
  `docs/contracts/config.md`, `docs/contracts/cli.md`, and `docs/contracts/ctx-api.md` now document the
  complete configuration schema, the actual CLI exit codes and output, and the implemented
  `apiVersion` 1 subset; incomplete capabilities (`ctx.request.bodyBytes`, `ctx.http.request`,
  `ctx.file.*`, `ctx.local`, and timers) are marked pending explicitly. `types/ctx-api-v1.d.ts` is the
  public editor type definition for the implemented subset; the release artifact contract requires
  it, and T9 configures that pipeline. The manifest and PDF download demo scenarios remain validated by
  end-to-end tests.
- Sandbox hardening slice (T3): one script run now has an explicit resource envelope — the
  configured `sandbox.script_timeout_ms` deadline, a loop-iteration backstop, and pinned Boa
  recursion/VM-stack limits — and an engine panic is contained by the host guard and mapped to
  500 `script_error` instead of unwinding into the server task. Regression tests cover the
  deadline actually firing, runaway recursion in one route leaving other routes healthy, and the
  absence of raw `fetch`/`fs`/`process`/`require` and host bridge globals from the script realm.
  Boa 0.22 exposes no heap metric or interrupt hook, so ADR 0003 and the `ctx-api` contract's
  security boundary record that the documented ~64MB heap cap cannot be enforced in-process; the
  remaining bounds and the subprocess upgrade path are documented there.
- Seventh implementation slice (T7): every request now writes one structured log line with the
  matched route, script duration, ordered upstream call chain (`api`, `host`, `path`, `status`,
  `response_bytes`, `duration_ms`, `redirects`, `error`/`kind`), request/response body sizes, and
  allowlisted headers; request and response bodies, cookies, and authorization headers are never
  logged by the host. A streamed `ctx.http.pipe` response logs when its body ends instead of when
  headers arrive: the line carries the relayed byte count and classifies a mid-stream upstream read
  failure as `upstream_stream_error` (or `client_disconnected` when the client leaves first) while
  the already-sent 2xx status stays unchanged. `serve --verbose` now attaches a stable `detail`
  string to engine-generated 500/502 JSON error bodies (for example
  `upstream transport failure: timeout`); without the flag, error bodies keep only `error` and
  `request_id`. Stack traces, script messages, upstream bodies, hostnames, and URLs never reach
  clients in either mode, and a client `X-Request-ID` is recorded as `client_request_id` but never
  adopted or forwarded upstream. `script_logs[].message` is script-authored and unredacted, so
  `ctx.log.*` must keep bodies and secrets out, and runtime log lines are operator-facing
  diagnostics that must be redacted before being published.
- `docs/guide/getting-started.md` and its `.zh-CN.md` translation walk through the first route, `validate`/`serve`, and an allowlisted `ctx.http.get` call; the Chinese translations of the public contracts, the Pages landing page, and the demo README ship alongside it.
- Sixth implementation slice (T6): `ctx.http.pipe(url, {status, headers})` streams one allowlisted
  upstream 2xx body straight to the client without entering the script heap. The client `Range` request
  header is forwarded, an upstream 206 keeps its `Content-Range` header and status, `status` defaults
  to the upstream 2xx status; a final non-2xx answer raises `upstream_http_error`, a URL that does not
  parse or is not http/https raises `upstream_url_invalid`, and an unfollowable redirect chain raises
  `upstream_redirect_error`, so route scripts keep their own error mapping. The T6 amendment to
  ADR 0005 records why `ctx.http.pipe` cannot treat a non-2xx answer as data, and why a mid-body
  upstream failure can only truncate a stream already on the wire. The
  repository also ships the demo download route `GET /demo/documents/download/:document_id` from
  `plans/demo-document-catalog.md` §3.2: exact `code` matching, 404 `document_not_found`, 502
  `pdf_url_invalid`, 502 `pdf_bad_gateway`, and `Content-Type`/`Content-Disposition` headers. End-to-end
  tests cover the streaming path, Range passthrough, error mapping, and a body larger than the 8 MiB
  `ctx.http.get` cap.
- New dependency: `tokio-stream` 0.1 (MIT) adapts the piped body channel into the HTTP response
  stream; tokio supplies the channel, but neither the standard library nor the existing dependencies
  provide a `Stream` adapter for it.
- Fifth implementation slice (T5): the repository ships the runnable demo fixture from
  `plans/demo-document-catalog.md` §3.1 (`demo/stuntdouble.toml` plus `demo/scripts/manifest.js`).
  `GET /demo/documents/manifest/:group` reads upstream metadata through `ctx.http.get` and answers
  `text/plain; charset=utf-8` CSV with the fixed `文件编码,文件标题,系统代码` header, quoting any field
  that contains a comma, a double quote, CR, or LF; an empty `data` array answers the header row plus
  one trailing newline. Metadata responses that are non-2xx, unreadable as JSON, or missing the `data`
  array, plus metadata transport failures, answer 502 `metadata_bad_gateway`; allowlist and URL policy
  failures stay 500 `script_error`, per ADR 0005. End-to-end tests drive the built binary against the
  in-repo fixture with a stdlib fake upstream.
- Fourth implementation slice (T4): `ctx.http.get` performs allowlisted upstream HTTP GETs from route scripts. `[upstream] allow_hosts`/`timeout_ms` and per-call `opts.timeout_ms` bound access; redirects are followed manually for at most 3 hops with protocol and host re-validation on every hop. Upstream 4xx/5xx responses are data, transport failures are catchable script exceptions, and uncaught transport failures map to 502 `upstream_unreachable` with a `request_id`.
- `ctx.http.get` now caps upstream bodies at 8 MiB and carries them as base64, decoding into a `Uint8Array` only when `bytes()` is called; larger bodies will use `ctx.http.pipe` (T6). Upstream requests are direct and ignore environment proxy variables. The `apiVersion` 1 type definition source lives at `types/ctx-api-v1.d.ts` and is part of the frozen v1 contract (T8).
- New dependencies: `ureq` 3.4 (MIT OR Apache-2.0) with rustls and the platform certificate verifier for HTTPS, `rustls` 0.23 with the ring provider, `base64` 0.23 (MIT OR Apache-2.0) for the bounded binary bridge, and `url` 2 (MIT OR Apache-2.0) for URL parsing and redirect resolution; the standard library has no HTTP, TLS, or base64 codec. TLS uses the host trust store instead of a bundled root data set.
- Second implementation slice (T2): embedded Boa runtime executes each matched route script with a host-injected `ctx` (`apiVersion`, `request`, `respond`, `log`, `env`); script errors, timeouts, and missing responses map to 500 with stable error classes and a `request_id`.
- Optional `[sandbox]` configuration table with `script_timeout_ms` (default 10000, must be positive). Timeout enforcement is deadline-based with a loop-iteration backstop, because Boa 0.22 exposes no interrupt hook.
- Route scripts may return text or byte bodies through `ctx.respond`; `ctx.log.*` records stay in server logs and never reach clients.
- Dependencies refreshed on latest compatible releases: `toml` upgraded to 1.x (the loader now calls `toml::from_str`, because toml 1.x `FromStr` parses a single value rather than a document); clap, tokio, axum, and serde_json were already current.
- MSRV is Rust 1.91, set by Boa 0.22 (clap 4.6 and toml 1.x require 1.85). Boa 0.20 / 0.21 were evaluated for their lower MSRV, but their dependency chain still uses the archived `paste` crate and keeping the MSRV low would pin `time` to a version affected by RUSTSEC-2026-0009; `cargo deny check advisories` must pass, so the advisory-clean Boa line wins.
- First implementation slice (T1): Cargo project with clap CLI (`serve`/`validate`), TOML config loader with fail-closed schema, route matching (method + path/:param), HTTP 404/501 responses with request_id correlation, and per-request structured logging.
- `stuntdouble validate` command checks configuration syntax and semantics without binding sockets; reports violations with dotted field paths, expected shapes, and actual values.
- Global `-c/--config` flag usable before or after the subcommand (`stuntdouble --config x serve` and `stuntdouble serve --config x`); defaults to `stuntdouble.toml`.
- `stuntdouble serve` starts the mock server, accepts numeric bind addresses (127.0.0.1 default) and port (3000 default). Unmatched routes return 404; matched routes return 501 `script_unimplemented` pending transform slices.
- Each request generates unique request_id (non-crypto), logged per-request and included in error responses (404/501) via body and `X-Request-ID` header.
- CI gates activated for fmt, clippy (pedantic), tests, docs, deny, audit, MSRV (1.82 candidate).
- Bin+lib crate structure enables `cargo test --doc`: src/lib.rs exports config/matcher/server modules; src/main.rs imports from stuntdouble::{config,server}. See [docs/solutions/ci/doctest-lib-target-required.md](docs/solutions/ci/doctest-lib-target-required.md).

### Changed
- Documentation now follows the three-tier language model recorded in ADR 0013: community and legal documents stay English, public documents (README, Pages landing page, `docs/guide/`, `docs/contracts/`, `demo/README.md`) ship English plus a `.zh-CN.md` translation, and development documents are Chinese. A new `docs-links` CI gate checks local Markdown links and translation pairs.
- Dependency license and advisory checks now cover the shipped platforms (Linux x86_64, macOS arm64, Windows x86_64) instead of every target in the lockfile; `rustls-platform-verifier` carries Android/wasm-only root bundles whose data license is outside the project allowlist.
- The CLI contract now documents the final shutdown behavior: the first SIGINT/SIGTERM drains in-flight requests and returns `0`, while a second signal forces an immediate `130`/`143` exit. The T8/T9 amendment to ADR 0012 records that `.d.ts` publication is a release-blocking T9 acceptance item.
- Contract documents are frozen for the v1 slice (T1–T8): `docs/contracts/config.md` includes the complete configuration and Route schema, `docs/contracts/cli.md` documents commands, flags, output, and exit codes, and `docs/contracts/ctx-api.md` marks the implemented `apiVersion` 1 subset and pending capabilities. `types/ctx-api-v1.d.ts` is the matching public type definition.

- Open-source repository baseline: README, contribution guide, security policy, code of conduct, issue templates, and pull request template.
- Dual license: MIT OR Apache-2.0.
- GitHub Pages landing page.
- Git workflow, versioning, release, compatibility, and supply-chain decision records.
- Initial draft contracts for configuration, `ctx` API, and CLI.
- Governance and development guides.
- CI, PR title, and DCO workflows.
- Dependabot configuration for Cargo and GitHub Actions.
- Repository labels for triage, area, status, and security.

### Fixed

- A fully delivered `ctx.http.pipe` response is no longer logged as `client_disconnected` when hyper
  closes the relay as soon as the announced `Content-Length` is satisfied. The completion line keeps
  `"error": ""` once the relayed bytes reach that length, and `client_disconnected` stays reserved
  for a client that leaves before the body ends.
- Script-supplied response headers are validated when `ctx.respond` or `ctx.http.pipe` is called and
  again before the Response is constructed. Malformed header names or values now return 500
  `script_error` instead of being silently dropped; `ctx.http.pipe` fails before contacting the
  upstream.
- `stuntdouble validate` now rejects unknown `config_version` values, non-IP `server.bind` values,
  and an empty `routes` array with exit code `2`, and it reports `routes` and `files.root`
  violations together, matching the frozen v1 configuration contract.
