# EirenYu — Unofficial MangaBaka App for iOS (iPhone & iPad)

<img src=".github/readme-images/eirenyu512.png" alt="EirenYu app icon" width="84" />

**EirenYu** (formerly MangaBaka iOS) is a free, independently developed, open-source app for [MangaBaka](https://mangabaka.org/) on iPhone and iPad. Manage your MangaBaka library, track manga, manhwa, manhua and light novels, discover new titles, and explore your reading statistics in an app designed for iOS and iPadOS.

[Download latest release](https://github.com/Brainer-00/EirenYu/releases/latest) · [Website](https://brainer-00.github.io/EirenYu/) · [Installation](#install-on-iphone-or-ipad) · [💬 Discord forum](https://discord.com/channels/1345354242163998764/1555045381363081256)

![EirenYu MangaBaka iOS app showing reading statistics, discovery, library filters, and chapter progress](.github/readme-images/eirenyu-readme-poster-4k.webp)

## Features

- **Library & progress** — Track chapters, volumes, reading statuses, ratings, rereads, dates and notes. Organize your library with My Lists and curated Stacks, and use long-press cover actions or the +1 chapter button for quick updates.
- **Discovery** — Browse personalized recommendations, trending titles, new releases and publisher catalogues. Explore public Stacks, save or follow them, and find your next series.
- **Surprise Me & Mix** — Roll the animated dice for a reading suggestion, or combine up to 25 favorite titles to discover related series. Adjust popularity influence and explore the tag-weight breakdown of your Mix.
- **Search & filters** — Search known alternative titles, prioritize title languages, look up supported book identifiers by barcode, and refine results by format, genres, tags, publication status, rating and other supported metadata.
- **Profile & statistics** — Explore your activity timeline, reading pace, library growth, score distributions, genres, themes and more through interactive charts. Customize your profile banner.
- **Appearance** — Choose light and dark themes, custom accent colors, four selectable list and grid layouts, 32 alternate Home Screen icons, Stack cover styles and content preferences.
- **Library transfers** — Import AniList, MyAnimeList, MangaUpdates, ComicK, supported custom CSV/JSON and pasted titles. Extract titles from Mihon-compatible backups or follow guided Kitsu and Anime-Planet conversions. Review matches before saving, and export selected entries as portable JSON or MyAnimeList XML.

See the [v2.0.0 release notes](https://github.com/Brainer-00/EirenYu/releases/tag/v2.0.0) for the full feature list.

## Install on iPhone or iPad

EirenYu supports **iOS and iPadOS 15 or later**. It is available as an unsigned IPA through GitHub, not the App Store.

1. Download the `EirenYu-v…-unsigned.ipa` and matching `.sha256` file from the [latest release](https://github.com/Brainer-00/EirenYu/releases/latest).
2. Verify the IPA before signing: run `shasum -a 256 <ipa-file>` on macOS or `Get-FileHash -Algorithm SHA256 -LiteralPath <ipa-file>` in PowerShell, replacing the placeholder with the actual filename. The complete hash must match the checksum file. Download again if it differs.
3. Sign and install the IPA using your preferred iOS sideloading tool. Device eligibility and refresh requirements depend on the signing method.

Check for future versions in **Settings → App Update**. Get IPA opens the corresponding GitHub release for manual installation.

> **Upgrading from MangaBaka iOS v1:** EirenYu v2 installs separately. Keep v1 until you have signed in with the same MangaBaka account and verified your server-stored library. Save any local-only data you need; local preferences, cache and sign-in do not transfer.

## Frequently asked questions

### Can I use my existing MangaBaka account on iOS?

Yes. Sign in with your existing account to manage the same MangaBaka library on your iPhone, iPad and the MangaBaka website. You can browse and search the catalogue as a guest. Fresh catalogue data and server synchronization require an internet connection.

### Can I read manga directly in EirenYu?

No. EirenYu is a manga tracking and discovery app, not a manga reader. It does not host, download or display chapters.

### Can I bring my library from AniList or MyAnimeList?

Yes. Use Library Transfer to import supported lists and review title matches before saving to MangaBaka. AniList supports public username or account-authorized imports. Transfers are not continuous two-way sync with other tracking services.

### Is EirenYu free, and how is my data handled?

EirenYu is free to download and its source code is licensed under Apache 2.0. It does not currently include advertising, behavioral analytics or third-party crash-reporting SDKs. Sign-in takes place through MangaBaka, with tokens stored in iOS Keychain-backed storage. See the [Privacy Policy](PRIVACY.md) for how the app stores data and communicates with services.

## Community, updates and support

**[💬 EirenYu Discord forum](https://discord.com/channels/1345354242163998764/1555045381363081256)**

Follow the EirenYu project thread in `#share-your-project` on the official MangaBaka Discord server for release announcements, app updates, questions, bug reports and feature suggestions.

Not a member yet? [Join the official MangaBaka Discord server](https://mangabaka.org/discord), then open and follow the [EirenYu project thread](https://discord.com/channels/1345354242163998764/1555045381363081256).

You can also report bugs or request features through [GitHub Issues](https://github.com/Brainer-00/EirenYu/issues). Include your app version, iOS/iPadOS version, steps to reproduce and relevant screenshots if possible. Remove personal information and credentials from shared logs. Report security issues privately using the [security policy](SECURITY.md).

## Project and credits

EirenYu started from an early version of the open-source [MangaBaka App by Oazzies and contributors](https://github.com/Oazzies/MangaBaka-App). Since then, EirenYu has been developed and maintained independently in this repository, with its own features, design, fixes and releases. It is not an official MangaBaka app and is not affiliated with or endorsed by MangaBaka.

- [Contributing and building from source](CONTRIBUTING.md)
- [Privacy Policy](PRIVACY.md) · [Terms](TERMS.md)
- [Attribution and data sources](ATTRIBUTION.md) · [Apache License 2.0](LICENSE)
