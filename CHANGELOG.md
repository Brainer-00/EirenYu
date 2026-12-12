# Changelog

This changelog covers EirenYu and the original MangaBaka iOS release.

## EirenYu 2.0.0

Hey everyone! I know it's been a while, but here we are. v2.0.0 is finally here, and MangaBaka iOS has a new name: **EirenYu**.

What started as a few improvements turned into a much bigger update than I originally planned. There are new ways to organize your library, a lot more to discover, more control over how the app looks, and even a dice button for when you can't decide what to read next. (Choosing something from your Plan to Read list is apparently too easy.)

**Coming from MangaBaka iOS v1?** EirenYu installs as a separate app. Sign in with your existing MangaBaka account and check that your library is there before removing the old app. Local preferences, cached data and other local-only information do not transfer automatically.

### ✨ Added

**Library & organization**

- **My Lists & Collections:** create and manage personal lists, organize library entries into collections, and search within them.
- **Stacks:** create and edit curated Stacks, start with a private draft, publish eligible Stacks, discover public Stacks, and save, follow or vote on them. View your created, saved and followed Stacks separately.
- Add selected titles from a Stack to your library in one operation. Sort Stack contents by their original order, series rating or your reading status.
- **Long-press quick actions:** press and hold a supported series cover to open an iOS-style cover preview and action menu. View details, add to Library, edit an entry, update progress, rate the series, add it to a Stack or share it, depending on your account permissions and the title's Library status.

**Discovery**

- **Publishers:** a new Home section and dedicated publisher directory, with publisher logos, languages, catalogues, information, statistics and shareable pages.
- **Surprise Me 🎲:** roll the animated 3D dice for a new reading suggestion. Discover personalized picks, see real recommendation reasons when available, choose a format, roll again, hide unwanted picks and add a title directly to your library. Adult picks require explicit permission within your content preferences.
- **Expanded Recommendations for You:** open View All to explore the complete available recommendation feed from MangaBaka, beyond the small Home preview. Results load page by page and can be filtered by format and other supported criteria, or sorted by title and community rating. The app respects content settings and indicates incomplete results if the feed cannot be fully retrieved.
- Dedicated View All pages for Top In, Trending, Rising in Libraries and New Releases, alongside public Stack and publisher discovery.

**Profile & statistics**

- **Overview, Activity and Statistics:** a redesigned profile with a dedicated activity timeline, additions/removals, reading-state changes, score and progress events, grouped updates and event filters.
- Customize your profile biography, links and banner; reposition and zoom the banner image, preview profile artwork full-screen and copy your username.
- **Reading statistics:** completion and finished rates, rereads, library age, reading pace, growth over time, standout titles and a public-activity heatmap.
- Explore interactive score distributions, media and content-rating charts, publication years, favorite themes and tags, and top authors, artists and publishers. Compare your personal scores with community ratings in an interactive scatter chart.

**Appearance & customization**

- A new EirenYu identity, app logo, splash screen and signature Crimson Moon accent.
- Curated light and dark themes with independent presets, live Home previews, custom accent colors and independently customizable logo colors.
- **32 alternate Home Screen icons**, coordinated with the app's accent choices.
- Five list styles: Comfortable, Compact, Minimal List, Cover Only Grid and Compact Grid. Use shared styles or separate Library and Browse layouts.
- Choose Classic or Fanned covers for Stack cards. Customize progress display, chapter/volume tracking, remaining progress and quick-progress controls.

**Library transfer & updates**

- A dedicated Import / Export hub with swipeable tabs.
- Import AniList manga lists by public username or account authorization, MyAnimeList XML/XML.GZ, MangaUpdates JSON, ComicK CSV, custom CSV/JSON and pasted titles.
- Guided conversion from Kitsu and Anime-Planet via MyAnimeList-format files, title extraction from Mihon-compatible backups, and links to MangaBaka's website backup and tracker-relink tools.
- **Portable JSON and MyAnimeList XML exports:** preview your file, choose reading states and list scope, control private entries and optional portable fields, then save to Files or share.
- **App Update:** check GitHub releases in Settings, view installed version/build, What's New and release history. Eligible updates are checked once on launch; Get IPA opens the matching release page.

### 🎨 Improved

**Search & filtering**

- **Bottom search button:** a floating magnifying-glass button within supported results screens makes search easier to reach one-handed. Tap it to open and focus the search field; the button changes to a close icon to clear and collapse it.
- A consistent search experience across Browse, Library, My Lists, Stacks and supported expanded discovery screens. Existing queries stay useful while scrolling, with improved keyboard handling and search transitions.
- Browse search provides more direct relevance results, refined autocomplete and context-aware series, staff and publisher search.
- **Library filters:** use All Library or reading-state views alongside quick-filter pills for sort, format, content rating and categories. Include or exclude publication states, genres and tags; combine tags using all/any matching, filter community ratings, publication years and licensing, and clear filters more easily.
- Sort your Library by recently updated or recently added, title, score, chapter count, unread chapters or randomly. Search now matches known alternate titles and handles punctuation and native scripts better.
- **Browse and discovery filters:** redesigned sheets with active-filter counts, removable chips, quick filters and consistent reset behavior. Use supported publication states, genres, tags, rating ranges, original/available languages, publishers, staff, licensing and anime-adaptation filters. Set precise publication years and chapter/volume ranges where supported.
- Context-specific filtering and sorting keep controls relevant to Recommendations, Top In, Mix and Library rather than showing options that the selected feed does not support.
- A bottom-center scroll-to-top action and smoother, automatic pagination make long lists easier to navigate.

**Home, Browse & Mix**

- More useful personalized Home recommendations, rotating discovery categories, expanded discovery pages, reliable progressive loading and per-section retry when network requests fail.
- **Browse redesign:** a cover-first catalogue with Search and Mix, refined search and filter presentation, and discovery charts.
- **Mix redesign:** a persistent seed picker with catalogue search, removable selected titles, suggested related seeds and support for up to 25 seed series. Change seeds without rebuilding your entire selection.
- Adjust popularity influence from Off to Strong, apply supported filters, and sort by best match, most/least popular or highest/lowest rated. Results load through genuine pagination, and alternative sorting considers the available result set rather than only the first page.
- A multicolor **Mix DNA** breakdown shows the relative tag weights driving recommendations. Seed titles and duplicate results are excluded from the recommendations.
- **Personal vs. community ratings:** titles in your Library show your own score with a filled yellow star; titles outside your Library show their community score with an outlined yellow star. Unrated Library entries stay unrated rather than displaying a misleading community score. Ratings use a consistent 0–100 scale and yellow star styling.
- Consistent title cards show relevant tracking progress and metadata across discovery and Library screens.

**Titles & tracking**

- **Corrected title selection:** better English, native and romanized title handling for manga, manhwa and manhua, with consistent fallback behavior when a preferred translation is unavailable.
- **Title language priorities:** reorder preferred title languages in Settings to control which title appears throughout the app.
- **Alternative Titles:** an expandable section in Series Details with known native, romanized and alternate names, language labels where available, and individual copy buttons.
- A shared reading-entry editor with status, chapter and volume progress, personal score, start/finish dates, rereads, priority, Markdown notes, reading links, visibility and list memberships.
- **Quick progress:** update a tracked title directly from supported cards using the +1 chapter button. Improved compact tracking sheets, chapter completion actions, remaining progress, progress-reset confirmation and library quick-add controls.
- Refined Series Details, cover previews and selection, publisher relationships, expandable information, rating presentation and consistent artwork blur controls.

**Design, motion & settings**

- Refreshed EirenYu typography, semantic colors, custom SVG navigation artwork and consistent icons, spacing, status colors and theme-aware controls throughout the app.
- Synchronized liquid startup animation, custom Eren pull-to-refresh artwork, coordinated Stack loaders and refined Forum artwork.
- Smoother native-style transitions, swipeable sibling tabs with an indicator that follows your gesture, animated search fields, responsive bottom sheets and consistent keyboard dismissal.
- Improved iPhone/iPad layouts, landscape settings, accessibility, reduced motion, haptics and content preferences, including individual cover blur controls.
- Refined Settings, Forum and Updates presentation, privacy/legal screens, credits and localized interface text.

**Transfers, reliability & privacy**

- Review provider-ID matches before importing, resolve ambiguous or duplicate titles, map custom fields and source lists, select tracking data, and choose private destinations. Existing library entries are protected from unintended bulk replacement.
- Match larger imports in bounded batches, with continuation, clearer progress and separate confirmed, skipped, failed and unconfirmed results.
- Export previews explain excluded entries and unsupported or rounded fields. Private data and optional sensitive fields are controlled explicitly.
- Account-scoped library storage and cursor-based synchronization, more reliable My Lists refreshes, safer session and permission handling, and clearer offline/retry states.
- Improved app update eligibility, safe release links, privacy-conscious diagnostics and an iOS-focused build pipeline.

### 🛠 Fixed

- Incorrect or inconsistent titles, stale title metadata and missing aliases after catalogue refreshes.
- Library filtering and sorting inconsistencies, including recently updated ordering, publication statuses and score display.
- Stale account, library and profile responses replacing newer information or crossing account changes.
- Reading-state transitions, completed-chapter behavior, progress resets and restoration after failed updates.
- Stack initial loading, empty states, editing, sorting, cover geometry, save/follow actions and bulk-add recovery.
- Publisher identity, expanded publisher logos, related-title layouts, chart alignment, rating colors and cover-blur behavior.
- Repeated Surprise Me picks, recommendation recovery, Mix sorting and pagination, search focus and keyboard dismissal.
- Overlapping navigation or refresh artwork, sibling-tab indicator motion, compact sheets, startup animation, logo preferences and alternate-icon switching.
- AniList authorization handling, transfer matching and privacy validation, cancellation and native Files/Share handoffs.
- Update selection, malformed release links, request recovery and iOS packaging; the release also includes Linux and macOS test compatibility fixes.

### Installation

Download **EirenYu-v2.0.0-unsigned.ipa** and its matching SHA-256 checksum from the GitHub release. Verify the checksum, then sign and install the IPA using your iOS sideloading tool.

EirenYu is still an independent, open-source app built for MangaBaka. AniList support is for importing, not two-way tracking.

Thanks for sticking around, trying the builds and sharing your feedback. I hope you enjoy this one. Now go read something!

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
