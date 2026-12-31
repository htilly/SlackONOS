# Changelog

All notable changes to SlackONOS will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.5.1] - 2026-12-31

### Security
- **`ws` denial of service** ([GHSA-8862-65x6-997w](https://github.com/advisories/GHSA-8862-65x6-997w), [GHSA-25qv-j4h4-x525](https://github.com/advisories/GHSA-25qv-j4h4-x525), [GHSA-rx28-c24h-x234](https://github.com/advisories/GHSA-rx28-c24h-x234), [GHSA-w7p6-25gg-jppr](https://github.com/advisories/GHSA-w7p6-25gg-jppr), high) - Bumped the transitive `ws` 8.23.1 → 8.23.4 (used by `discord.js` and `openai`, so it ships in the production image). Crafted WebSocket frames could exhaust memory, block the event loop or crash the process with an uncaught `TypeError`. ([#429](https://github.com/htilly/SlackONOS/pull/429))
- **`glob` ignore-pattern bypass** ([CVE-2026-162268](https://nvd.nist.gov/vuln/detail/CVE-2026-162268) / [GHSA-w4g8-mp59-hhc3](https://github.com/advisories/GHSA-w4g8-mp59-hhc3), [CVE-2026-162270](https://nvd.nist.gov/vuln/detail/CVE-2026-162270) / [GHSA-ph72-6qx5-m2gq](https://github.com/advisories/GHSA-ph72-6qx5-m2gq), low) - Override bumped `glob` 14.0.7 → 15. Only used by the test tooling (`mocha`, `c8`), not in the production image. ([#428](https://github.com/htilly/SlackONOS/pull/428))
- **`minimatch` CPU and memory DoS** - Override bumped 11.0.10 → 11.0.31. Test tooling only. ([#427](https://github.com/htilly/SlackONOS/pull/427))

### Changed
- **Dependency upgrades** - `@slack/web-api` 8.6.0 → 8.10.0, `openai` 7.71.0 → 7.83.0, `posthog-node` 6.7.0 → 6.15.0, `discord.js` 14.28.1 → 14.29.0, `@simplewebauthn/server` → 14.2, `axios` → 1.23.0, `form-data` → 4.0.7, `js-yaml` → 4.3.3. Lock file refreshed, and the pinned `github/codeql-action` digest in the Snyk workflow updated. ([#423](https://github.com/htilly/SlackONOS/pull/423), [#424](https://github.com/htilly/SlackONOS/pull/424), [#425](https://github.com/htilly/SlackONOS/pull/425), [#426](https://github.com/htilly/SlackONOS/pull/426))

### Verification
- npm test: 907 passing
- npm audit: 0 vulnerabilities

## [2.5.0] - 2026-12-06

### Changed
- **OpenAI TTS now uses the Realtime API** - OpenAI shuts down `gpt-4o-mini-tts`, `tts-1` and `tts-1-hd` on 2027-01-06 ([deprecations](https://developers.openai.com/api/docs/deprecations)), and their replacement `gpt-realtime-2.1-mini` only works through the Realtime API. With `ttsProvider: openai`, speech is now generated over a short Realtime WebSocket session using the same `openaiApiKey`, and played on Sonos as WAV (`/tts.wav`). Google TTS is unchanged (`/tts.mp3`). Closes #413.
- **Defaults** - `openaiTtsModel` defaults to `gpt-realtime-2.1-mini` and `openaiTtsVoice` to `marin`. `openaiTtsSpeed` is limited to 0.25–1.5 (the Realtime range).
- **Dependency upgrades** - `posthog-node` 5.71.0 → 6.7.0 (major; SlackONOS only uses `capture()` and `shutdown()`, which are unchanged, and `shutdown()` no longer rejects when events can't be delivered), `openai` 7.56.0 → 7.71.0, `@slack/web-api` 8.3.0 → 8.6.0. Overrides: `axios` → 1.22.0, `undici` → 7.30.5, `glob` → 14.0.7, `minimatch` → 11.0.10, `serialize-javascript` → 7.1.5. Lock file refreshed, and the pinned `actions/setup-node` and `github/codeql-action` digests updated.

### Security
- **`ws` memory exhaustion** ([GHSA-37g9-w4hg-h9qr](https://github.com/advisories/GHSA-37g9-w4hg-h9qr), high) - Bumped the transitive `ws` (8.21.0 → 8.23.1, used by `discord.js` and `openai`). Older versions could be made to queue unbounded automatic pong responses.
- **`cross-spawn`** ([GHSA-ghv9-86vm-4v8m](https://github.com/advisories/GHSA-ghv9-86vm-4v8m), [GHSA-m6qr-m48x-3xhh](https://github.com/advisories/GHSA-m6qr-m48x-3xhh), [GHSA-w3gc-668g-rf8f](https://github.com/advisories/GHSA-w3gc-668g-rf8f)) - Bumped 7.0.6 → 7.1.2. Windows-only, and only pulled in by the test tooling (not in the production image).
- **`ip` removed** ([GHSA-2p57-rm9w-gvfp](https://github.com/advisories/GHSA-2p57-rm9w-gvfp)) - Bumped `sonos` to 1.14.4, which drops its `ip` dependency ([bencevans/node-sonos#575](https://github.com/bencevans/node-sonos/pull/575)). `npm audit` reports 0 vulnerabilities.

### Upgrade notes
- Configs that still name a retired speech model (`gpt-4o-mini-tts`, `tts-1`, `tts-1-hd`) keep working: the model is replaced with `gpt-realtime-2.1-mini` and a warning is logged. Voices only offered by the old models (`fable`, `onyx`, `nova`) fall back to `marin`.
- Restricted OpenAI API keys need Realtime access in addition to the existing permissions.

### Verification
- npm test: 907 passing
- npm audit: 0 vulnerabilities

## [2.4.2] - 2026-11-15

### Changed
- **Telemetry reports CPU architecture** - Anonymous telemetry events now include `arch` (`process.arch`, e.g. `x64`, `arm64`, `arm`), documented in `docs/TELEMETRY.md` and the privacy policy. This shows how many installs still run the 32-bit ARM (`linux/arm/v7`) image, which newer Node base images no longer publish. Telemetry can still be turned off with `telemetryEnabled: false`.
- **Dependency updates** - Switched automated dependency updates from Dependabot to Renovate.

### Upgrade notes
- None. Drop-in replacement for 2.4.1: pull the new image (or `git pull && npm ci`) and restart.

## [2.4.1] - 2026-11-14

### Security
- **Credential leak via redirects in `follow-redirects`** ([GHSA-q3jh-wrc6-jgq8](https://github.com/advisories/GHSA-q3jh-wrc6-jgq8), [GHSA-8r9p-f939-6h3c](https://github.com/advisories/GHSA-8r9p-f939-6h3c), [GHSA-mrwp-f3q8-3g9p](https://github.com/advisories/GHSA-mrwp-f3q8-3g9p), high) - Bumped the transitive `follow-redirects` (1.16.0 → 1.16.2, via `@sefinek/google-tts-api` → `axios`). Older versions could keep credential headers on a cross-origin redirect.
- **`undici` fixes** ([GHSA-2m5v-pch6-74hx](https://github.com/advisories/GHSA-2m5v-pch6-74hx), [GHSA-4w7w-5xrc-9h26](https://github.com/advisories/GHSA-4w7w-5xrc-9h26) and others, high) - Bumped `undici` (7.30.0 → 7.30.1, used by `@slack/socket-mode` and `discord.js`). Fixes a TLS certificate validation bypass, cache poisoning via cross-origin redirects, and several denial-of-service bugs.
- **Dev and test tooling** - Overrides pin `glob` (→ 14.0.3, [GHSA-3g3m-2fjr-6pw4](https://github.com/advisories/GHSA-3g3m-2fjr-6pw4)) and `minimatch` (→ 11.0.4, [GHSA-g3hv-75wg-m249](https://github.com/advisories/GHSA-g3hv-75wg-m249)), and `serialize-javascript` is bumped to 7.1.4 ([GHSA-m5mm-p8h7-m29v](https://github.com/advisories/GHSA-m5mm-p8h7-m29v)). These are only pulled in by the test tooling and are not in the production image.

### Changed
- **Dependency upgrades** - `@simplewebauthn/server` 13.3.3 → 14.1.0, `discord.js` 14.27.0 → 14.28.1, `@slack/socket-mode` 3.0.1 → 3.1.1, `@slack/web-api` 8.1.1 → 8.2.0, `openai` 7.23.0 → 7.55.0, `posthog-node` 5.53.0 → 5.66.0, `soundcraft-ui-connection` 7.0.3 → 7.1.0. Dev: `mocha` 11.8.0 → 12.0.3, `chai` 6.2.2 → 6.3.0.
- **E2E tests** - The search/add playlist tests use the "Retro Vibes" playlist, and the first integration test track is now "Oxyz - Feel It All Tonight", since the previous picks were not reliably returned by Spotify search.

### Known issues
- `npm audit` still reports `ip` ([GHSA-2p57-rm9w-gvfp](https://github.com/advisories/GHSA-2p57-rm9w-gvfp)) through `sonos`. SlackONOS can't be affected: `sonos` only calls `ip.address()` to find the machine's own LAN address and never passes outside input to `ip`. `ip` has no patched release; removing it from `sonos` is proposed upstream in [bencevans/node-sonos#575](https://github.com/bencevans/node-sonos/pull/575).

### Verification
- npm test: 891 passing

## [2.4.0] - 2026-10-03

### Removed
- **Feature-request automation** - The `featurerequest`/`fr` command, the `feature-request-enhance.yml` workflow and its `.github/agent/` LLM tooling are gone. The pipeline fed issue titles through OpenAI/Claude and committed and pushed the resulting diff from a write-scoped CI job, so a prompt-injected title could land arbitrary code on a branch. The `githubToken`/`githubApp*` config keys and `lib/github-app.js` went with it. Ideas and bugs go to GitHub issues as usual.

### Security
- **Secrets in logs** - Config changes made through the web admin were logged as `key = value`, putting `openaiApiKey` and other secrets in stdout, `docker logs` and the admin log stream. Values of sensitive keys are now redacted. Also dropped a misleading `logLevel: "debug"` from the Slack Socket Mode client.
- **Login rate limit behind a proxy** - With `trustProxy` on, the login limiter keyed on the left-most `X-Forwarded-For` entry, which the client controls, so it could be bypassed by rotating that value. It now uses the right-most entry (the one the proxy appended). The limit was raised from 5 to 50 attempts per 15 minutes so users behind a shared IP don't lock the admin out.
- **Password reset without the current password** - Any logged-in session could call the setup wizard's `password-setup` endpoint and overwrite the admin password without knowing the old one, turning a hijacked session into a permanent takeover. The endpoint now refuses (409) once a password exists; changes go through Change Password, which checks the current password and revokes other sessions.
- **Security audit logging** - Logins (password and WebAuthn), failed logins, lockouts, logouts, password setup/changes and admin config changes are now logged with the client IP under `[AUTH]`/`[AUDIT]`. WebAuthn errors no longer log a preview of the request body. Module loggers (`global.logger`) now reach the main log and the admin log stream instead of plain console output.
- **Container no longer runs as root** - The image starts as root only to take ownership of the mounted `/app/config` volume (so installs whose files were created by the old root image keep working), then drops to the unprivileged `node` user. `PUID`/`PGID` choose another user. Note: a `webPort`/`httpsPort` below 1024 now needs a port mapping instead (e.g. `80:8080`).
- **Local secrets kept out of images** - `.dockerignore` (and `docker/Dockerfile-local.dockerignore`) are now allowlists of what the image needs, so an image built from a developer checkout can no longer contain `config/*.json` backups, `config/ssl/key.pem`, `userActions.json`, the e2e bot's live config and logs under `test/`, or editor/agent settings. The dev image (`Dockerfile-local`) also runs as `node`, including the test suite.
- **AI chat stays on topic** - The AI's free-text `chat` replies are limited to short, music-related DJ lines. The prompt forbids code, technical help, homework and long answers, and the server replaces replies that contain code or run over several lines and truncates anything over 240 characters, so the bot can't be used as a free general-purpose assistant on the operator's OpenAI key.
- **Per-user chat rate limits** - Non-admins are limited to 30 commands and 10 AI requests per minute (`userCommandRateLimit`, `aiRateLimitPerUser`; `0` disables). The user is told once per window, further messages are dropped. Admins are not limited. Stops one user from flooding the queue or running up the OpenAI bill.

### Upgrade notes
- **Config folder ownership:** the container now runs as the unprivileged `node` user (uid/gid 1000). On first start it takes ownership of the mounted `/app/config`, so existing installs keep working; set `PUID`/`PGID` to run as another user.
- **Ports below 1024:** a `webPort`/`httpsPort` below 1024 now needs a port mapping (e.g. `80:8080`) instead.
- **`featurerequest` is removed:** also drop `githubToken` and `githubApp*` from your `config.json`, and revoke any GitHub token or App key that was only used for it.

### Verification
- npm test: 891 passing (up from 796 in 2.3.7)
- Full Slack + Sonos end-to-end integration suite: 111/111 passing
- Docker image (release and local) built and started as `node` against a root-owned config volume; CodeQL: no open alerts

## [2.3.7] - 2026-08-30

### Security
- **Object.prototype pollution via Discord username** (critical) - Any Discord user could pollute `Object.prototype` process-wide with zero privileges by setting their display name to `__proto__`, corrupting shared object behavior across every Slack/Discord/admin-API handler for the life of the process. Fixed via a new shared prototype-pollution guard (`lib/safe-object-key.js`), applied in `index.js`'s user-action logging and defense-in-depth in the AI context store.
- **Stored XSS in the web admin config panel** (high) - The `setconfig` chat command could plant markup that executed in the web administrator's browser session via an unescaped attribute in the config UI.
- **Unauthorized CI-agent trigger** (high) - Any chat user, not just admins, could invoke `featurerequest`, which posts to GitHub and triggers an autonomous LLM coding agent with repository write access.
- **Slack admin channel visibility** - Slack admin authorization is bare channel membership with no built-in privacy check; the bot now warns loudly (log line, channel announcement at startup, and a recurring `help` reminder) if the configured admin channel isn't private, without changing the underlying authorization model.
- **CodeQL-flagged hardening**: a ReDoS-safe rewrite of WebAuthn origin trimming, a double-escaping fix in chat command text cleaning, an open-redirect fix on the post-login `?return=` parameter, and least-privilege `permissions:` blocks added to 4 CI workflows.

### Verification
- npm test: 796 passing (17 new regression tests added for this release)
- Full Slack + Sonos end-to-end integration suite: 110/110 passing

## [2.3.6] - 2026-08-28

### Security
- **Credential leak on cross-origin redirect** ([GHSA-hq3h-g68c-hp78](https://github.com/advisories/GHSA-hq3h-g68c-hp78) / CVE-2026-55553, high) - Removed the unused `@jsfeb26/urllib-sync` dependency, which was the sole package pulling in a vulnerable transitive `urllib` (<=2.44.0) that preserves credential-bearing headers (`Authorization`, `Cookie`, etc.) across cross-origin redirects. Not referenced anywhere in the codebase, so it was dropped entirely rather than overridden.

### Changed
- **Dependency upgrade** - Bumped `posthog-node` (5.49.1 → 5.51.2), including an upstream fix for a Node 24.16+ memory leak (Blob request bodies never released) and a minor `isEnabled()` default-value option.

### Verification
- npm test: 745 passing
- Full Slack + Sonos end-to-end integration suite: 110/110 passing

## [2.3.5] - 2026-08-08

### Fixed
- **Telemetry config path** - Resolved relative to the module instead of the process working directory, fixing telemetry config loading when the bot is started from a different directory.

### Changed
- **Dependency upgrades** - Bumped `@slack/web-api` (7.19.0 → 8.0.0) and `openai` (6.49.0 → 7.4.0), both major version upgrades. Verified no usage of removed/changed APIs (error-code helpers, `files.upload`, `rtm.start`, axios-specific transport options); Node engine requirement (`>=22.0.0`) already satisfies both packages' new minimums.

### Verification
- npm test: 666 passing

## [2.3.4] - 2026-08-08

### Security
- **Dependency patch** - Closed all 18 open Dependabot alerts by bumping vulnerable transitive dependencies via `overrides`:
  - `axios` to 1.18.1+ (10 alerts: prototype pollution, DoS, proxy/auth bypass issues)
  - `undici` to 7.29.0+ (5 alerts: CRLF injection, cache/cookie handling, response desync)
  - `js-yaml` to 4.3.1 (2 alerts: quadratic-complexity DoS in merge-key handling)
  - `brace-expansion` to 2.1.4 / 5.0.9 (DoS via unbounded expansion)
- Also picked up routine bumps for `@sefinek/google-tts-api`, `@slack/web-api`, `openai`, `posthog-node`, and `soundcraft-ui-connection`.
- Remaining `ip`/`sonos` SSRF finding (`GHSA-2p57-rm9w-gvfp`) has no upstream fix available and is a known, previously-reviewed risk.

### Verification
- npm test: 666 passing
- Full Slack + Sonos end-to-end integration suite: 87/87 passing against the `:master` Docker build

## [2.3.3] - 2026-06-05

### Added
- **Personal AI music context** - The bot now keeps per-user music and interaction history so suggestions can reflect what each person has asked for, searched for, and queued.
- **AI mood mirror setting** - Added `aiMoodMirrorEnabled` so admins can let the bot reflect each user's interaction style in replies.
- **AI admin commands** - Admin channels can now route AI-understood settings commands such as enabling mood mirror, setting crossfade, and changing volume.
- **AI timing logs** - Added millisecond log timestamps plus `[AI_TIMING]` and `[TIMING]` breakdowns for OpenAI parsing, music search, queueing, Slack send, and full route handling.

### Changed
- **DJ reply style** - AI-backed replies now use a playful DJ persona by default, with personalized queue rationale instead of generic `Why:` text.
- **Batch add confirmations** - Add responses now list the actual tracks that were queued and explain how the request was interpreted.
- **OpenAI command parsing** - Natural language requests now use stricter structured parsing with scoped context and target typing for better command intent handling.

### Fixed
- **Artist matching** - Artist requests now lock to the requested artist when Spotify returns weak matches, fixing cases like U2 requests adding unrelated tracks.
- **Duplicate add summaries** - Batch add requests no longer send a second AI summary after the main add confirmation.
- **AI summary permissions** - Unauthorized admin-like requests no longer receive normal AI command summaries.


## [2.1.0] - 2025-01-27

### Added
- **Slack Thread Support** - Added `slackAlwaysThread` configuration option to send all bot messages as thread replies
- **Spotify Region Warnings** - Bot now sends messages to admin channel when tracks fail due to region restrictions (errorCode 800)
- **Enhanced AI Confirmation Detection** - Improved handling of user confirmations like "do it", "yes", "ok" for AI suggestions
- **New Screenshots** - Added 7 new screenshots to README and testing documentation showcasing features

### Changed
- **WebAuthn Enhancements** - Major improvements to WebAuthn/FIDO2 authentication
  - Enhanced WebAuthn configuration and client integration
  - Improved user verification and authenticator selection logic
  - Updated @simplewebauthn/server to v13.2.2 for better compatibility
  - Reduced WebAuthn debug logging for cleaner output
- **Admin Panel Improvements**
  - Collapsed WebAuthn section into new "Security" section with password management
  - Moved Log Level setting to Console Logs section for better organization
  - Fixed log level filtering to properly respect configured level (debug/info/warn/error)
  - Fixed duplicate log entries in admin panel log viewer
  - Improved SSE connection management with better reconnection handling
- **Branding Updates** - Complete rebrand from ZenMusic to SlackONOS
  - Replaced all ZenMusic.png references with SlackONOS.png
  - Updated CSS colors to match new SlackONOS logo and Slack-inspired palette
  - Added rounded corners and smoother logo appearance with better styling
- **UI/UX Improvements**
  - Translated entire setup wizard from Swedish to English
  - Improved Spotify region pre-fill in setup wizard (reads existing config value)
  - Enhanced login page with "Login with Yubikey!" button text
  - Better visual organization of admin panel sections

### Fixed
- **Discord Token Validation** - Fixed regex to correctly validate Discord bot tokens with varying lengths
- **SSL Certificate Generation** - Added defensive checks for ipAddress to prevent certificate generation errors
- **Log Level Not Respected** - Fixed issue where debug logs were still showing even when log level was set to info
- **Duplicate Log Entries** - Fixed duplicate log entries appearing in admin panel log viewer
- **GitHub Actions** - Fixed GITHUB_REF passing to Docker container for correct release version detection

### Dependencies
- Bumped `selfsigned` from 5.1.1 to 5.2.0
- Bumped `bcrypt` from 5.1.1 to 6.0.0
- Bumped `@simplewebauthn/server` from 12.0.0 to 13.2.2

### Documentation
- Enhanced README with detailed screenshot descriptions
- Updated Slack documentation (removed gong reactions, added thread support info)
- Improved testing documentation with new screenshots

## [2.0.1] - 2024-12-09

### 🐛 Bug Fixes
- **TTS HTTPS Issue** - Fixed TTS (text-to-speech) endpoint being blocked by HTTPS redirect
  - Sonos devices don't trust self-signed SSL certificates
  - TTS `/tts.mp3` endpoint now always served over HTTP, bypassing HTTPS redirect
  - Fixes issue where TTS stopped working when HTTPS was enabled for setup wizard
  - HTTPS remains available for setup wizard and admin interface
- **GitHub Actions Workflows** - Fixed workflows after project reorganization
  - Updated Confluence changelog workflow to use `docs/CHANGELOG.md` path
  - Updated Dependabot configuration to use `/docker` directory for Dockerfile

### 🔧 Improvements
- **Test Workflow** - Added master branch to test workflow for proper branch protection
- **Test Fixes** - Fixed boundary condition test timing issue in memory management tests
- **Branch Protection** - Enabled branch protection on master branch with required status checks

## [2.0.0] - 2024-12-09

### 🚀 Performance (Major)
- **75-90% faster command execution** - Parallelized all Sonos/Spotify API calls across commands
  - `add` command: 75-90% faster (removed 1.5s delays, parallel API calls, non-blocking playback)
  - `list` command: 50% faster (parallel state/queue/track fetching)
  - `bestof` command: 90% faster (parallel track queueing)
  - `addalbum`/`addplaylist`: 85% faster (parallel queueing with immediate user feedback)
  - `getNowPlaying`: 40-50% faster (parallel API calls)
- **Async file I/O** - Converted all synchronous file operations to async for better event loop utilization
- **Non-blocking operations** - Users get immediate feedback while background operations complete

### 🎨 Web Interface (Major)
- **Complete Setup Wizard** - Zero-config onboarding at `/setup`
  - Automatic Sonos device discovery with 15s timeout
  - Slack/Discord bot validation
  - Spotify credential verification
  - Admin password setup
  - Live configuration preview
- **Admin Panel** - Full-featured management interface at `/admin`
  - Real-time now-playing display with SSE updates
  - Playback controls (play, pause, next, volume)
  - Configuration management with live validation
  - WebAuthn/FIDO2 security key management
  - Credential caching to eliminate redundant API calls
  - SSE reconnection with exponential backoff (max 10 attempts)

### 🔐 Authentication (Major)
- **WebAuthn/FIDO2 Passwordless Login** - Modern authentication with security keys
  - Support for Touch ID, Face ID, Windows Hello
  - Yubikey and hardware security key support
  - User verification toggle for PIN vs touch-only modes
  - Multi-credential support per user
- **Password Authentication** - Traditional bcrypt-based login option
- **Session Management** - Secure cookie-based sessions with configurable expiry

### 🤖 AI Enhancements
- **Multi-turn Conversation Support** - Context-aware conversations with the bot
  - Remembers conversation history (configurable context limit)
  - Follow-up questions and clarifications
  - Seasonal awareness and personalized suggestions
- **Improved AI Handler** - Better natural language understanding
  - Enhanced reasoning and confidence scoring
  - Better error handling and user feedback
  - AI unparsed request logging for debugging
- **Memory Management** - Automatic cleanup of old conversation contexts

### 📊 Monitoring & Logging
- **Enhanced Telemetry** - Improved PostHog integration
  - Persistent instance ID for cross-restart tracking
  - Heartbeat events every 24h
  - Graceful shutdown tracking
  - Platform and version metadata
- **Better Logging** - Comprehensive Winston-based logging
  - Structured log levels (debug, info, warn, error)
  - Sensitive data redaction in all outputs
  - AI handler logging and debugging tools

### 📁 Project Organization (Major)
- **Reorganized Repository** - Cleaner, more maintainable structure
  - Moved 15 documentation files to `/docs` directory
  - Moved 3 Docker files to `/docker` directory
  - Merged old `/doc` folder into `/docs`
  - Updated README.md with new documentation links
  - Enhanced `.gitignore` (test artifacts, editor files, OS files)
- **Updated GitHub Actions** - Docker build workflow uses new paths
- **Modular Architecture** - Better separation of concerns
  - `lib/auth-handler.js` - Authentication logic
  - `lib/webauthn-handler.js` - WebAuthn implementation
  - `lib/setup-handler.js` - Setup wizard backend
  - `lib/sonos-discovery.js` - Device discovery utilities
  - Validator modules for Slack, Discord, Spotify

### 🧪 Testing Improvements
- **Expanded Test Coverage** - 622+ tests across multiple suites
  - Error handling tests (622 tests)
  - Memory management tests (330 tests)
  - Setup wizard tests (163 tests)
  - Integration test suite enhancements
- **Better Test Infrastructure** - Improved mocking and fixtures
  - Spotify response recording for consistent tests
  - Enhanced integration test validators
  - Test configuration management

### 🔧 Configuration
- **Config Validation** - Comprehensive validation for all settings
- **Safe Config Dumps** - All sensitive values properly redacted
  - API keys, tokens, secrets masked in debug output
  - Consistent redaction across all commands
- **Config Merging** - New settings merge with existing config (preserves user data)

### 🎵 Music Features
- **Source Detection** - New `source` command shows playback source
  - Identifies queue vs external source (Spotify Connect, AirPlay, etc.)
  - Helps debug playback issues
  - Smart suggestions for switching sources
- **Improved Queue Display** - Better formatting and track information
  - Shows currently playing track with metadata
  - Time remaining and total duration
  - Lock icons for immune tracks
  - Source warnings when playing external content

### 🐛 Bug Fixes
- Fixed WebAuthn user verification issues with Yubikey
- Fixed credential validation race conditions
- Fixed SSE connection handling and reconnection
- Fixed config value masking for sensitive data
- Fixed file I/O blocking event loop
- Fixed queue display position matching
- Fixed admin panel real-time update bugs

### 🔒 Security Enhancements
- **Never expose sensitive values** - Comprehensive redaction
  - API keys, tokens, secrets, passwords
  - Hashes and instance IDs
  - All debug/configdump commands sanitized
- **Secure session management** - HttpOnly cookies with expiry
- **Password hashing** - Bcrypt with proper salt rounds
- **WebAuthn challenge verification** - Proper attestation and assertion validation

### 📖 Documentation
- **Slack Setup Guide** - Comprehensive Socket Mode configuration
- **Discord Setup Guide** - Complete bot setup instructions
- **Testing Guide** - How to run and write tests
- **Telemetry Documentation** - Privacy and opt-out information
- **Troubleshooting Guide** - Common issues and solutions
- **App Directory Manifest** - Slack App Directory listing preparation
- **Privacy Policy & Terms of Service** - Legal documentation

### ⚠️ Breaking Changes
- **Repository structure changed** - Documentation moved to `/docs`, Docker files to `/docker`
- **Config format extended** - New optional fields for WebAuthn, setup wizard, AI context
- **Node.js >= 18** recommended for optimal performance (native fetch support)

### 🎯 Migration Guide
1. Update documentation links if hardcoded (use `/docs/` prefix)
2. Update Docker build paths if using custom workflows
3. Optional: Configure WebAuthn for passwordless admin access
4. Optional: Set `aiContextLimit` for conversation memory management
5. Review new config options in `config/config.json.example`

## [1.7.1] - 2025-12-02

### Fixed
- Help text and message templates are now loaded from `templates/` instead of `config/` for improved security and clarity.

## [1.7.3] - 2025-12-03

### Added
- **Persistent Telemetry Instance ID** - Anonymous telemetry now uses a persistent UUID stored in config, ensuring consistent tracking across restarts
- **Soundcraft Volume Display** - The `volume` command now shows configured Soundcraft mixer channel levels alongside Sonos volume

### Changed
- Soundcraft volume conversion now uses linear dB mapping for more accurate fader representation

## [1.7.2] - 2025-12-02

### Changed
- The `add` command now uses the same search logic as the `search` command, ensuring the top result is always added to the queue. This fixes inconsistencies when adding tracks after searching.

## [1.7.0] - 2025-12-02

### Added
- **Comprehensive Integration Test Suite** - 21 automated end-to-end tests
  - Multi-channel testing (regular + admin channels)
  - Democratic feature validation (gong, vote, flushvote)
  - Admin command access control testing
  - Strict validators with `notContainsText` support
  - Test configuration in `test/config/test-config.json`
  - Documentation in `test/INTEGRATION_TESTING.md`
  - NPM scripts: `test:integration` and `test:integration:verbose`

### Changed
- **Repository Organization** - Cleaner project structure
  - Moved message templates to `config/messages/` (gong.txt, vote.txt, tts.txt)
  - Moved help files to `config/help/` (helpText.txt, helpTextAdmin.txt)
  - Updated Docker Compose to use `htilly/slackonos:latest` image
  - Enhanced `.dockerignore` with better exclusions
- **Dependency Updates**
  - Updated sinon: 19.0.2 → 21.0.0
  - Updated chai: 6.2.0 → 6.2.1
  - Updated posthog-node: 4.3.0 → 5.15.0
  - Updated openai: 4.76.1 → 6.9.1

### Removed
- Removed unused legacy files and folders
  - Deleted empty `tools/` directory
  - Removed `.travis.yml` (using GitHub Actions)
  - Removed `.snyk` config file
  - Removed `Procfile` (Heroku deployment)
  - Removed `sound/` directory with unused audio files
  - Cleaned up `.gitignore` (removed obsolete entries)

### Fixed
- Corrected TTS server port mapping in docker-compose (8080)
- Removed local file paths from documentation

## [1.7.0] - 2025-12-02

### Added
- **Comprehensive Integration Test Suite** - 21 automated end-to-end tests
  - Multi-channel testing (regular + admin channels)
  - Democratic feature validation (gong, vote, flushvote)
  - Admin command access control testing
  - Strict validators with `notContainsText` support
  - Test configuration in `test/config/test-config.json`
  - Documentation in `test/INTEGRATION_TESTING.md`
  - NPM scripts: `test:integration` and `test:integration:verbose`

### Changed
- **Repository Organization** - Cleaner project structure
  - Moved message templates to `config/messages/` (gong.txt, vote.txt, tts.txt)
  - Moved help files to `config/help/` (helpText.txt, helpTextAdmin.txt)
  - Updated Docker Compose to use `htilly/slackonos:latest` image
  - Enhanced `.dockerignore` with better exclusions
- **Dependency Updates**
  - Updated sinon: 19.0.2 → 21.0.0
  - Updated chai: 6.2.0 → 6.2.1
  - Updated posthog-node: 4.3.0 → 5.15.0
  - Updated openai: 4.76.1 → 6.9.1

### Removed
- Removed unused legacy files and folders
  - Deleted empty `tools/` directory
  - Removed `.travis.yml` (using GitHub Actions)
  - Removed `.snyk` config file
  - Removed `Procfile` (Heroku deployment)
  - Removed `sound/` directory with unused audio files
  - Cleaned up `.gitignore` (removed obsolete entries)

### Fixed
- Corrected TTS server port mapping in docker-compose (8080)
- Removed local file paths from documentation

## [1.6.0] - 2025-12-02

### Added
- **Track Blacklist System** - Block specific tracks or artists from being added to the queue
  - `trackblacklist` command for adding/removing blacklisted tracks (admin-only)
  - Case-insensitive partial matching (blocks "Last Christmas" variations)
  - Persistent storage in `config/track-blacklist.json`
  - Works with all add methods: individual tracks, albums, playlists, and AI-generated lists
- **Album/Playlist Filtering** - Smart filtering instead of blocking entire collections
  - Automatically filters out blacklisted tracks from albums and playlists
  - Shows warning message with skipped track names (up to 5 listed)
  - Adds remaining tracks individually when filtering is needed
- **AI Blacklist Integration** - AI-generated music requests now respect blacklist
  - Music helper module checks blacklist before queueing tracks
  - Reports skipped tracks in success message
- **PostHog Telemetry** - Anonymous usage tracking for development insights
  - Migrated from Plausible to PostHog SDK (posthog-node v4.3.0)
  - Tracks startup, heartbeat (24h), and shutdown events
  - Includes OS platform, Node version, and market info
  - Fully documented in TELEMETRY.md with privacy details
  - Opt-out via `telemetryEnabled: false` in config
- **Soundcraft Ui24R Integration** - Control mixer volume on multiple buses directly from Slack/Discord
  - Multi-bus support with named channels (e.g., `setvolume receptionen 30`)
  - WebSocket-based real-time connection with auto-reconnection
  - Configuration via `soundcraftEnabled`, `soundcraftIp`, `soundcraftChannels`
  - Comprehensive documentation in SOUNDCRAFT.md
- **Channel ID Support** - Use Slack channel IDs directly in config to avoid rate limits in large workspaces (100+ channels)
- **Auto-save Channel IDs** - After first successful lookup by name, IDs are automatically saved to config.json for instant future startups
- **Smart Channel Lookup** - Detects if config uses IDs vs names; warns when scanning all channels
- **Comprehensive Test Suite** - 138 passing tests covering text cleaning, voting, parsing, and integrations
  - Text cleaning tests for Slack formatting (backticks, HTML entities, quotes)
  - Voting system tests with dynamic config changes
  - Integration tests for command logic and Spotify API

### Changed
- `setvolume` command now supports both Sonos (`setvolume 50`) and Soundcraft (`setvolume master 50`) syntax
- Channel lookup now skips API pagination if IDs are used directly
- Config file auto-updates with discovered IDs after first successful name-based lookup
- Text cleaning improvements: removes backticks, HTML entities (&gt;, &lt;, &amp;, &quot;), quote markers, number prefixes
- Music helper module now accepts optional blacklist checker function
- Album and playlist commands show track count and skipped tracks in messages

### Fixed
- Slack Socket Mode auto-reconnect prevents crashes on disconnect
- Build.txt dependency removed (was causing ENOENT errors)
- Variable redeclaration errors in album/playlist refactoring
- Private channel IDs (G...) now supported in channel lookup
- Soundcraft API calls corrected for aux/fx bus control
- ARM v7 platform support for Raspberry Pi deployments

## [1.5.0] - 2025-11-30

### Added
- **AI Natural Language Processing** - Talk to the bot naturally! "play some U2", "hit me with 50 rock songs"
- **Seasonal Awareness** - AI suggests music based on current season (winter/holiday, summer, etc.)
- **Chat Command** - Ask the bot anything, get witty responses with music suggestions
- **Multi-step Commands** - "flush and add 100 songs" works as expected
- **Follow-up Actions** - Say "do it!" after a suggestion to execute it
- **Smart Suggestions** - When admin commands are blocked, bot suggests alternatives (e.g., "vote for track X")
- **Track Limits** - Regular channels: 20 tracks, Admin channel: 200 tracks
- **music-helper.js Module** - Consolidated search, boosters, and queue logic

### Changed
- **Theme Mixing** - Venue theme (`defaultTheme`) only applies in admin channel
- **Default Query** - Uses `defaultTheme` from config instead of hardcoded "popular hits"
- **Boosters** - 24 mood/theme patterns enhance search queries (party, chill, workout, etc.)

### Fixed
- Chat command now properly handles non-music questions
- Follow-up context expires after 5 minutes to prevent stale suggestions
- Duplicate track detection improved with normalized names

## [1.4.0] - 2025-11-29

### Added
- **Discord Support** - Full Discord integration alongside Slack
- **Voting System Refactor** - Extracted to `voting.js` module
- **AI Handler** - Extracted to `ai-handler.js` module
- **Test Suite** - Mocha tests for parser, voting, AI handler, Spotify

### Changed
- Migrated from RTM API to Socket Mode for Slack
- Improved error handling and logging throughout

## [1.3.0] - 2025-11-27

### Added
- **Blacklist Persistence** - Blacklist stored in `config/blacklist.json`
- **User Action Logging** - All commands logged to `config/userActions.json`
- **Snyk Security Scanning** - Automated vulnerability scanning

### Fixed
- Bot no longer responds to its own messages
- Channel ID lookup more reliable

## [1.2.0] - 2025-11-25

### Added
- **BestOf Command** - Play top tracks from any artist
- **Gong Immunity** - Voted-up tracks protected from immediate gonging
- **Vote Limits** - Per-user vote limits prevent spam

### Changed
- Volume cap enforced via `maxVolume` config

## [1.1.0] - 2025-11-20

### Added
- **TTS (Text-to-Speech)** - Announce messages through Sonos
- **Admin Commands** - setvolume, setconfig, blacklist management
- **Queue Display** - Show current queue with track info

## [1.0.0] - 2025-11-15

### Added
- Initial release
- Slack bot with Sonos control
- Spotify integration for track search and queue
- Democratic voting system (gong to skip)
- Flush voting for queue clear
- Basic commands: add, play, pause, next, list, current, help

---

[Unreleased]: https://github.com/htilly/SlackONOS/compare/v1.6.0...HEAD
[1.6.0]: https://github.com/htilly/SlackONOS/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/htilly/SlackONOS/compare/v1.4.0...v1.5.0
[1.5.0]: https://github.com/htilly/SlackONOS/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/htilly/SlackONOS/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/htilly/SlackONOS/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/htilly/SlackONOS/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/htilly/SlackONOS/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/htilly/SlackONOS/releases/tag/v1.0.0
