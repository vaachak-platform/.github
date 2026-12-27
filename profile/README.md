<p align="center">
  <img src="https://raw.githubusercontent.com/vaachak-platform/.github/main/profile/vaachak-platform-banner.svg" alt="Vaachak Platform banner" width="100%">
</p>
# Vaachak Platform

**Reading, without the noise.** Vaachak is an open-source ecosystem for calm, focused reading, study and listening on Android, e-paper devices and BlackBerry 10. We build separate experiences for separate reading intents, with local-first libraries and Indian-language support.

[**vaachak.org**](https://vaachak.org/) · [All products](https://vaachak.org/#products) · [Browser tools](https://vaachak.org/#tools) · [Repositories](https://github.com/orgs/vaachak-platform/repositories)

## Published products

Choose the exact release for your device. The two Supernote applications share one repository but use different tags, package IDs and libraries.

| Product | Release | What it does |
| --- | --- | --- |
| [Leisure Vaachak for Android](https://vaachak.org/mobile/) | [v3.0.0](https://github.com/vaachak-platform/vaachak-mobile/releases/tag/v3.0.0) | EPUB, CBZ/CBR, audiobooks, on-device TTS, Indian-language catalogs, optional AI and self-hosted encrypted reading-state sync. Android 11+. |
| [Vaachak Study for Android](https://vaachak.org/study/) | [v1.0.0](https://github.com/vaachak-platform/vaachak-study/releases/tag/v1.0.0) | PDF and EPUB study, private notes, handwriting, flashcards, practice, exams and authored offline Tutor. Android 11+; no Internet permission. |
| [Vaachak Study for Supernote](https://vaachak.org/supernote-study/) | [v1.0.0](https://github.com/vaachak-platform/vaachak-supernote/releases/tag/study-v1.0.0) | Native PDF/EPUB reader, handwriting notebooks, precision and whole-stroke erasing, offline Tutor, practice and exams. Targets arm64 A5 X on Android 8.1. |
| [Vaachak Leisure for Supernote](https://vaachak.org/supernote/) | [v1.0.0](https://github.com/vaachak-platform/vaachak-supernote/releases/tag/v1.0.0) | EPUB, CBZ/CBR, image folders and OPDS catalogs, with black-on-white reading and manual refresh options. Separate from Study. |
| [Vaachak OS for Xteink X4](https://vaachak.org/os/) | [v2.0.0](https://github.com/vaachak-platform/vaachak-os/releases/tag/v2.0.0) | Rust firmware for the X4: English and 11 Indian scripts covering 19 Indian languages, Wi-Fi transfer, StarDict, flashcards and SD-loaded apps. |
| [Vaachak for reTerminal Sticky](https://vaachak.org/sticky/) | [v1.0.0](https://github.com/vaachak-platform/vaachak-sticky/releases/tag/v1.0.0) | C++ touch e-paper firmware with EPUB/TXT/XTC, Home, Library, Get books, Today, tools and games. |
| [Vaachak Leisure for BlackBerry 10](https://vaachak.org/bbos10/) | [v1.1.1](https://github.com/vaachak-platform/vaachak-bbos10/releases/tag/v1.1.1) | Native Cascades reader for rooted BlackBerry 10 phones: EPUB/TXT, CBZ comics, M4B and other audio, StarDict and optional bring-your-own AI. |
| [Vaachak Text Reader](https://vaachak.org/textreader/) | [v1.4.0](https://github.com/vaachak-platform/vaachak-textreader/releases/tag/v1.4.0) | Android 7+: native TTS, text sharing, TXT import, WAV export, Latin/Devanagari OCR, camera magnifier and on-device translation. |

### Shared services and tools

- [Vaachak Sync Server](https://github.com/vaachak-platform/vaachak-sync-server/tree/main/cloud-worker) — optional self-hosted Workers/D1 relay for client-encrypted Android Leisure reading state. It is not a hosted service or a complete backup of local content, and is not used by current Study or Supernote releases.
- [EPUB/TXT converter](https://vaachak.org/convert/) — X4 prepared caches, phone EPUBs, Sticky XTC and Wikisource discovery.
- [Flashcards](https://vaachak.org/flashcards/) — create, import and review cards, and export X4 topics.
- [Dictionary packs](https://vaachak.org/dictionary/) and [image converter](https://vaachak.org/images/) — X4 dictionaries and one-bit sleep/card images. Device-specific formats differ.

## Installation and compatibility

- Android Leisure 3.0.0 has a changed signing identity from 2.0.0; verify backups before uninstalling any earlier app. [Install instructions](https://github.com/vaachak-platform/vaachak-mobile/blob/main/docs/INSTALL_INSTRUCTIONS.md).
- Android Study and Supernote Study are separate builds. Supernote Study 1.0.0 targets arm64 A5 X on API 27; full physical performance, golden/design and accessibility acceptance remain deferred. [Supernote Study guide](https://github.com/vaachak-platform/vaachak-supernote/blob/main/docs/STUDY_USER_GUIDE.md).
- BlackBerry 10 packages require rooted phones; the older signing infrastructure is unavailable.
- Verify release checksums where provided and follow device-specific installation, backup and upgrade instructions.

## Repositories

| Repository | Purpose |
| --- | --- |
| [vaachak-mobile](https://github.com/vaachak-platform/vaachak-mobile) | Android Leisure: Kotlin, Compose, Room, Readium |
| [vaachak-study](https://github.com/vaachak-platform/vaachak-study) | Android Study: academic reading and offline learning |
| [vaachak-supernote](https://github.com/vaachak-platform/vaachak-supernote) | Leisure and Study for Supernote; Kotlin and native Rust reader |
| [vaachak-bbos10](https://github.com/vaachak-platform/vaachak-bbos10) | Native Cascades / C++ BlackBerry 10 Leisure |
| [vaachak-os](https://github.com/vaachak-platform/vaachak-os) | Rust Xteink X4 firmware, browser tools and vaachak.org website |
| [vaachak-sticky](https://github.com/vaachak-platform/vaachak-sticky) | C++ reTerminal Sticky touch e-paper firmware |
| [vaachak-textreader](https://github.com/vaachak-platform/vaachak-textreader) | Android text-to-speech, OCR and translation |
| [vaachak-sync-server](https://github.com/vaachak-platform/vaachak-sync-server) | TypeScript self-hosted sync service and API contract |
| [vaachak-yuva](https://github.com/vaachak-platform/vaachak-yuva) | Public repository; no published code or release at review time |
| [.github](https://github.com/vaachak-platform/.github) | Organization profile and shared defaults |

## Platform principles

- **Attention:** separate leisure reading from academic reading and study.
- **Hardware:** adapt UI, typography and interaction to each device, especially e-paper.
- **Data ownership:** offline-first operation; optional client-encrypted sync where supported. Each product has its own privacy model and permissions.
- **Languages:** Indian-script reading, local TTS and conversion tools, subject to the supported scripts and resources on each device.

## Roadmap

Connected AI Tutor (Android Study S07), study sync, advanced research and voice are deferred or future work. Leisure PDF support and iOS are not shipped. See each repository's roadmap and release notes for current scope; this profile does not promise delivery dates.

## Contributing

Open an issue or pull request in the relevant repository. Contributions in reading engines, e-paper interaction, accessibility, Indian-language support, Android, Rust, C++ and privacy-preserving sync are welcome. Consult each repository's license, third-party notices and contribution instructions.

*Release inventory reviewed 27 December 2026.*
