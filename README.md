# EirenYu — Unofficial MangaBaka App for iOS (iPhone & iPad)

<img src=".github/readme-images/eirenyu512.png" alt="EirenYu app icon" width="84" />

**EirenYu** (formerly MangaBaka iOS) is a free, open-source, unofficial app for [MangaBaka](https://mangabaka.org/) on iPhone and iPad. It is built specifically to let you access the MangaBaka database, manage your MangaBaka library and track your reading on iOS and iPadOS.

Sign in with your existing MangaBaka account to manage your manga, manhwa, manhua and light novel library, update chapter and volume progress, discover new titles and explore your reading statistics. You can also browse the MangaBaka catalogue without signing in.

[Download the latest release](https://github.com/Brainer-00/EirenYu/releases/latest) · [Installation](#install-on-iphone-or-ipad) · [FAQ](#frequently-asked-questions) · [💬 Discord forum](https://discord.com/channels/1345354242163998764/1555045381363081256)

![EirenYu MangaBaka iOS app showing reading statistics, discovery, library filters, and chapter progress on iPhone](.github/readme-images/eirenyu-readme-poster-4k.webp)

## Features

### Manage your MangaBaka library

- Track chapters, volumes, reading status, personal ratings, rereads, dates and notes.
- Organize your library with My Lists, search alternative titles, and filter or sort by reading status, format, genres, tags, rating and more.
- Long-press supported covers for quick library actions, or use the +1 chapter button to update progress without opening the full entry.
- Create your own curated Stacks and discover, save or follow public Stacks.

### Discover something new

- Explore personalized recommendations, trending titles, new releases, publisher catalogues and detailed search filters.
- **Surprise Me:** roll the animated dice for a reading suggestion, choose a format and hide unwanted picks.
- **Mix:** select up to 25 favorite titles to discover series with related characteristics. Adjust popularity influence and explore the tag-weight breakdown behind your Mix.
- Search English, native and romanized title variants; choose your preferred title languages. Use the barcode scanner to look up supported book identifiers.

### Explore your reading statistics

- View your profile, activity timeline, reading pace, library growth and completion statistics.
- Explore interactive charts for scores, formats, genres, themes, publication years, authors, artists and publishers.
- Compare your own ratings with community ratings and customize your profile banner.

### Make it yours

- Choose curated light and dark themes, custom accent colors and 32 alternate Home Screen icons.
- Pick from four selectable list and grid layouts, with shared or separate Library and Browse styles.
- Customize chapter/volume progress displays, Stack cover styles, title languages and content preferences.
- Use layouts adapted for iPhone and iPad, with reduced-motion and accessibility improvements.

### Bring your library with you

- Import AniList manga lists by public username or account authorization, MyAnimeList XML/XML.GZ, MangaUpdates JSON, ComicK CSV, custom CSV/JSON and pasted titles.
- Extract titles from supported Mihon-compatible backups, or follow guided Kitsu and Anime-Planet conversion steps.
- Review matches and resolve ambiguous entries before saving to MangaBaka.
- Export selected library data as portable JSON or MyAnimeList XML to Files or Share, with controls for private entries.

See the [v2.0.0 release notes](https://github.com/Brainer-00/EirenYu/releases/tag/v2.0.0) for the full feature and improvement list.

## Install on iPhone or iPad

EirenYu supports **iOS and iPadOS 15 or later**. It is currently distributed through GitHub as an unsigned IPA, not through the App Store.

1. Open the [latest EirenYu release](https://github.com/Brainer-00/EirenYu/releases/latest) and download the `EirenYu-v…-unsigned.ipa` and matching `.sha256` file.
2. Verify the downloaded IPA before signing it. Run `shasum -a 256 <ipa-file>` on macOS or `Get-FileHash -Algorithm SHA256 -LiteralPath <ipa-file>` in PowerShell, substituting the actual filename. The complete hash should match the checksum file. Download again if it differs.
3. Sign and install the IPA with your preferred iOS sideloading tool. Your signing method determines device eligibility and whether the installation needs periodic refreshes.

**Updates:** Settings → App Update checks for eligible GitHub releases and displays release notes. Get IPA opens the corresponding release page; installation still requires your signing tool.

**Coming from MangaBaka iOS v1?** EirenYu v2 installs separately. Keep v1 until you have signed in to EirenYu with the same MangaBaka account and verified your server-stored library. Save any local-only data you need before removing v1. Local preferences, cache and sign-in do not transfer.

## Frequently asked questions

### Is there a MangaBaka app for iPhone or iPad?

EirenYu is an independently maintained MangaBaka app for iOS and iPadOS. It connects directly to the MangaBaka API so you can browse the database, manage your existing MangaBaka library, update reading progress and discover titles on your Apple device. It is available as a free, open-source IPA through GitHub. EirenYu is not the official MangaBaka app and is not affiliated with or endorsed by MangaBaka.

### Is EirenYu a manga reader or a manga tracker?

It is a tracking and discovery app. You can browse title information, record what you have read and find recommendations, but EirenYu does not host, download or display manga chapters. Read through your preferred publisher or reading service.

### Can I use EirenYu for manhwa, manhua and light novels?

Yes. You can discover and track manga, Korean manhwa, Chinese manhua, light novels and other formats available in the MangaBaka catalogue. Search and filter by format, title, genres, themes and other supported metadata.

### Can I use my existing MangaBaka account and library on iOS?

Yes. Sign in with your existing MangaBaka account to access your library, save reading progress and use personalized account features. EirenYu reads and updates your account's library through the MangaBaka API, so you can manage the same library on your iPhone, iPad and the MangaBaka website. Guest browsing and search are also available. Internet access is required for fresh catalogue data and server synchronization; EirenYu is not a fully offline catalogue.

### Can I use EirenYu with AniList, MyAnimeList or other trackers?

EirenYu uses MangaBaka as its tracking service. Import your AniList manga list using a public username or account authorization, or import supported MyAnimeList, MangaUpdates and ComicK export files. Other supported formats and guided conversions are described above. Imports let you review title matches before saving; they are not continuous two-way synchronization with those services.

### How do recommendations work?

Use Recommendations for You for available MangaBaka personalized suggestions, Surprise Me for an individual discovery pick, or Mix to explore titles related to a selection of up to 25 series. Mix also offers popularity controls, filters and a breakdown of relative tag weights.

### What is the difference between My Lists and Stacks?

My Lists organize entries in your own library. Stacks are curated groups of titles that can be drafted privately, published when eligible, and discovered, saved or followed by other users. You can also add selected titles from a Stack to your library.

### Can I take my reading list with me if I stop using EirenYu?

Yes. The Library Transfer hub exports selected library entries as portable JSON or MyAnimeList XML, with options for scope and private data. Some fields are format-dependent; check the export preview before saving or sharing. Your MangaBaka account library is held by MangaBaka independently of the EirenYu installation.

### Is EirenYu free, open source and private?

EirenYu's application code is available under the [Apache License 2.0](LICENSE), and the app is free to download. The app does not currently include advertising, behavioral analytics or third-party crash-reporting SDKs. Sign-in uses MangaBaka's browser-based authorization; tokens are stored in iOS Keychain-backed storage. Catalogue, account and optional import requests go to the relevant services. See the [Privacy Policy](PRIVACY.md) for local storage, external requests and data controls.

### Is there an Android or App Store version?

This repository's published app targets iPhone and iPad. The current release is an unsigned IPA distributed through GitHub; no Android or App Store release is provided here.

## Community, updates and support

**[💬 EirenYu Discord forum](https://discord.com/channels/1345354242163998764/1555045381363081256)**

EirenYu has a dedicated project discussion in the `#share-your-project` forum on the official MangaBaka Discord server. Follow the thread for EirenYu release announcements and updates, ask questions, report app bugs or unexpected behavior, and share feature requests or suggestions.

Not a member yet? [Join the official MangaBaka Discord server](https://mangabaka.org/discord), then open the [EirenYu project thread](https://discord.com/channels/1345354242163998764/1555045381363081256) and follow it to keep up with new posts.

You can also report bugs or request features through [GitHub Issues](https://github.com/Brainer-00/EirenYu/issues). EirenYu is independently maintained; its project thread is hosted in the MangaBaka community, but the app is not an official MangaBaka release.

Include your app version, iOS/iPadOS version, steps to reproduce and relevant screenshots if possible. Remove personal information and credentials before sharing logs. Report security issues privately using the [security policy](SECURITY.md).

- [Contributing and building from source](CONTRIBUTING.md)
- [Privacy Policy](PRIVACY.md) · [Terms](TERMS.md)
- [Attribution and data sources](ATTRIBUTION.md) · [Apache License 2.0](LICENSE)

EirenYu builds on the original open-source [MangaBaka App by Oazzies and contributors](https://github.com/Oazzies/MangaBaka-App). It is independently maintained; MangaBaka data, service marks and third-party artwork remain subject to their respective terms and rights.
