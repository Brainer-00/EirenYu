# Changelog

This changelog covers EirenYu and the original MangaBaka iOS release.

## EirenYu 2.0.0

Meet **EirenYu** — a fresh identity for the independent MangaBaka app on iPhone and iPad. This is our biggest update since v1.0.0, with new ways to organize your library, discover what to read next, make the app your own, and look back on your reading journey.

**Coming from MangaBaka iOS v1?** EirenYu installs as a separate app. Sign in with your existing MangaBaka account and check that your library is there before removing the old app. Local preferences, cached data and other local-only information do not transfer automatically.

### ✨ Added

- **My Lists & Collections** — organize your library into personal lists, manage memberships and find titles within collections.
- **Stacks** — create and edit your own curated Stacks, discover public Stacks, save, follow and vote on others, and add selected titles to your library. Browse created, saved and followed Stacks separately.
- **Publishers** — explore publishers from Home or the publisher directory, browse their catalogues, view information and statistics, and share publisher pages.
- **Surprise Me 🎲** — roll the animated dice for a reading suggestion. Get personalized picks when available, see why a title was recommended, filter by format and hide unwanted picks.
- **Profile & Activity** — a redesigned profile with Overview, Activity and Statistics tabs, an activity timeline with grouping and event filters, profile bio editing, banner framing and full-screen artwork previews.
- **Reading statistics** — explore your chapters, volumes, completion rates, rereads, reading pace, activity heatmap, library growth, standout titles and favorite authors, artists, publishers, themes and tags. Compare your ratings with community scores using interactive charts.
- **Appearance** — curated light and dark palettes, independent theme choices, custom accent colors, logo color controls and live previews. Crimson Moon is the signature default.
- **Home Screen icons** — choose alternate iOS icons to match your favorite accent, with 32 compiled alternate icon options.
- **Customizations** — choose Comfortable, Compact, Minimal List, Cover Only Grid or Compact Grid layouts, share or separate list settings, and select fanned-cover or Classic Stack cards.
- **Library Transfer** — import AniList public or connected lists, MyAnimeList XML/XML.GZ, MangaUpdates JSON, ComicK CSV, custom CSV/JSON and pasted titles. Guided routes cover Kitsu and Anime-Planet conversion, Mihon title extraction and MangaBaka website backup/relink tools.
- **Export your library** — preview and export MyAnimeList XML or portable JSON, choose lists and reading states, control private data, and save to Files or share.
- **App Update** — check GitHub releases from Settings, read What's New and release history, or open the matching IPA release. Eligible updates are checked once on launch.

### 🎨 Improved

- **Home & discovery** — more personalized recommendations, rotating discovery categories, dedicated discovery pages, quick filters and more reliable recovery when a request fails.
- **Browse & Mix** — cover-first discovery, a cleaner search experience and a redesigned Mix with a persistent seed picker, popularity influence, filters, sorting, pagination and a multicolor Mix DNA breakdown.
- **Search & filters** — floating search across Home discovery, Browse, Library, My Lists and Stacks; consistent publication-year, chapter, volume and publisher filters; easier filter reset and scroll-to-top controls.
- **Reading tracker** — an All Library filter, shared entry editor, chapter and volume progress, ratings, reading dates, rereads, priority, Markdown notes, reading links and privacy controls.
- **Series details** — clearer ratings, alternate titles, cover selection, publisher relationships and consistent tracking actions across title cards and detail pages.
- **Visual design** — refreshed EirenYu branding, custom SVG navigation artwork, synchronized startup animation, Eren pull-to-refresh and loading artwork, consistent colors, typography, spacing and status indicators.
- **Interactions & accessibility** — smoother native-style navigation, swipeable sibling tabs, responsive sheets, keyboard dismissal, reduced-motion and haptic settings, and improved phone and tablet layouts.
- **Import review** — provider-ID matching, field mapping, source-list mapping, duplicate and ambiguous-match handling, privacy options, bounded matching batches and clearer result reports. Existing entries are protected from unintended bulk replacement.
- **Library sync & privacy** — account-scoped storage and synchronization, cursor-based updates, more reliable list refreshes, safer authorization and clearer offline states.
- **Settings & information** — refreshed settings, content preferences, Forum and Updates presentation, privacy/legal information and localized interface text.

### 🛠 Fixed

- Fixed stale library and profile responses crossing account changes or replacing newer data.
- Corrected reading-state transitions, chapter completion and progress reset behavior, including recovery after failed updates.
- Improved Stack loading, sorting, editing, save/follow actions and bulk-add recovery.
- Corrected publisher identity, cover layouts, rating colors, chart alignment and content-blur behavior.
- Fixed repeated Surprise Me picks, search transitions, Mix sorting and paging, and overlapping navigation or loading elements.
- Resolved startup animation, logo preference and alternate-icon switching issues.
- Improved AniList authorization handling, import/export error reporting, cancellation and native Files/Share handoffs.
- Tightened update eligibility, release URL validation, request limits and failure reporting, with cleaner iOS packaging and cross-platform test validation.

### Installation

Download **EirenYu-v2.0.0-unsigned.ipa** and its matching SHA-256 checksum from the GitHub release. Verify the checksum, then sign and install the IPA with your iOS sideloading tool.

EirenYu is independent and open source, built for MangaBaka. AniList is supported for imports, not two-way tracking. Thank you for trying the app and sharing your feedback.

See the [v2.0.0 release notes](docs/releases/v2.0.0.md).

## [1.0.0]

Initial MangaBaka iOS release.

### Added

- Independent MangaBaka iOS identity, documentation, and permanent attribution to the upstream MangaBaka App project.
- iPhone/iPad-focused unsigned IPA build and tag-driven release automation for sideload distribution.
- IPA structure and identity validation plus SHA-256 checksum generation and verification.
- Native/public MangaBaka OAuth Authorization Code flow with PKCE `S256` and system-browser authorization.
- Keychain-backed secure storage for OAuth credentials and cached profile state.
- An iOS installation sentinel that clears retained MangaBaka authentication/profile state after a detected fresh install while preserving normal update and relaunch sessions.
- Shared MangaBaka API rate-limit coordination with `Retry-After` handling.
- Central HTTPS validation for browser/application external-link launches.
- Privacy & Legal screens and release documentation for privacy, terms, attribution, OAuth, security reporting, and release readiness.
- Repository governance and security configuration, including quality checks, protected release tags, dependency monitoring, private vulnerability reporting, and main-branch rules.

### Changed

- Made `pubspec.yaml` version `1.0.0+15` the source of truth for generated application version metadata and release artifact naming.
- Hardened diagnostic logging to retain useful operational context while sanitizing OAuth values, URL queries, email addresses, local paths, raw errors, and stack traces.
- Separated stable and prerelease update selection, including fallback classification from parsed version tags when GitHub metadata is inconsistent.
- Polished the native launch experience and removed the duplicate Flutter-rendered splash overlay so the first real Flutter frame follows the native splash.
- Defaulted new installations to the Home experience while preserving an explicit saved start-page preference.
- Updated release-facing documentation for the implemented account, storage, privacy, sideloading, and support boundaries.
- Improved Home startup and refresh behavior with concurrent discovery requests, a stable first-load structure, progressive per-rail population, stale-generation protection, and retryable public-only fallback behavior.
- Reduced hot-path work across library persistence, filtering and autocomplete, browse pagination, metadata refresh, cover-image decoding, HTTP connection reuse, and shared rate-limit recovery.

### Fixed

- Automatically move Plan to Read entries to Reading when chapter or volume progress begins, without rewriting other library states.
- Make optimistic progress updates race-safe, restore progress and state together on failure, and keep progress dialogs open until an awaited update succeeds.
- Improve the mobile Import List layout at phone widths, align multiline title entry to the top-left, and keep the tall editor on normal card-radius geometry instead of the global pill shape.
- Reject declared import files larger than 16 MiB before reading them into memory while retaining internal source and decompression limits.
- Added single-flight refresh protection so concurrent authenticated requests do not race rotating refresh tokens.
- Added controlled one-time 401 recovery for authenticated GET requests without automatically replaying mutation requests.
- Preserved recoverable sessions during transient refresh failures while expiring sessions for exact structured `invalid_grant` and `invalid_token` responses.
- Ensured a fresh iOS reinstall cannot silently restore retained MangaBaka credentials from Keychain.
- Corrected profile refresh so an initial refresh restarts from page 1, replaces stale entries consistently, and resists stale pagination results.
- Corrected update selection so stable users do not receive prereleases and prerelease users can receive eligible prerelease builds.

### Security

- Enforced the exact OAuth redirect URI `io.github.brainer00.mangabaka-ios://oauthredirect` and removed any need for an embedded client secret.
- Validated raw OAuth and external-action endpoints before use and applied exact structured OAuth error classification instead of message substring matching.
- Added secure-storage compatibility and fail-closed session restoration behavior for iOS installation detection failures.
- Added bounded import/decompression handling and input validation for untrusted files and remote URL candidates.
- Added regression coverage for sanitized logs, token refresh, 401 recovery, reinstall behavior, external URLs, update channels, and rate limiting.
