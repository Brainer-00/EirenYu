# Release checklist

## EirenYu v2.0.0 — published December 12, 2026 (UTC)

The stable release was published on December 13, 2026 in Pakistan local time. The release tag points to commit `3238df5a07a157dbb14654b5852f7b7138762e5a`. The app version is `2.0.0+16`.

### Verified release results

- [x] Required Flutter analysis, formatting and automated tests passed on the reviewed changes.
- [x] [macOS release validation](https://github.com/Brainer-00/EirenYu/actions/runs/49020680843) passed before publication.
- [x] MangaBaka Actions configuration and native callback validated by the build.
- [x] Maintainer confirmed separate installation of the release candidate on a physical iPhone.
- [x] Required integration PRs merged through the protected branches; main security checks passed.
- [x] [Tagged release workflow](https://github.com/Brainer-00/EirenYu/actions/runs/49026939873) passed all 1,558 tests, native compilation, 32 compiled alternate icon checks, source-cleanliness checks, IPA validation and checksum verification.
- [x] [Stable public release](https://github.com/Brainer-00/EirenYu/releases/tag/v2.0.0) includes the unsigned IPA, matching checksum and fresh-install notice. The previous v1 release remains available.
- [x] Maintainer confirmed the v1 update notification displays the revised plain-text notes cleanly. The published IPA and tag were not changed.

- [x] Maintainer confirmed on an installed EirenYu v2 app that App Update reports the installed version as up to date and What's New displays the full published release notes.

### Additional device and distribution checks

The items below are retained for explicit verification; automated checks and general device acceptance do not establish each individual result.

- [ ] Verify existing-account library restoration, account switching, logout and independent storage on a device.
- [ ] Verify live AniList consent and import, Files and Share, and actual alternate icon selection on a device.
- [ ] Record final verification of artwork/provider-mark distribution rights and private security-alert settings.

See the [MangaBaka iOS v1.0.0 historical release record](RELEASE_HISTORY_V1.md) for the earlier project.
