<p align="center">
  <img src="https://raw.githubusercontent.com/vaachak-platform/.github/main/profile/vaachak-platform-banner.svg" alt="ORG banner" width="100%">
</p>
# Vaachak Platform

Vaachak Platform is an open-source reading ecosystem built for people who want calm, focused, privacy-first reading experiences across modern devices.

We are building software that respects:
- **attention** — by separating different reading intents instead of mixing everything into one app
- **hardware** — especially e-ink readers and low-distraction reading environments
- **data ownership** — through offline-first design and zero-knowledge sync principles
- **language diversity** — with a long-term goal of stronger support for Indian languages across reading and text-to-speech experiences

## Why Vaachak exists

Most reading products treat all reading as the same activity.

Vaachak takes a different approach:
- **Leisure reading** should feel immersive, quiet, and distraction-free
- **Study/work reading** needs different workflows, document types, annotation models, and UI priorities

Instead of forcing both into one experience, Vaachak Platform is being designed as a set of focused products built on shared platform foundations.

## Available now

### Leisure Vaachak (Android)
A privacy-first Android reading app for distraction-free leisure reading, optimized for phones, tablets, and e-ink devices.

Current focus:
- EPUB reading
- offline-first local library
- sync for reading progress, highlights, bookmarks, and settings
- e-ink-aware UX
- Android TTS support, including Hindi and Gujarati where available

### Vaachak Sync Server
A privacy-preserving sync backend for Vaachak clients.

Current focus:
- encrypted sync of reading metadata
- serverless / edge-native backend architecture
- support for progress, highlights, bookmarks, and reading state

## In development / planned

- PDF support in **Leisure Vaachak**
- Audiobook support in **Leisure Vaachak**
- iOS expansion of **Leisure Vaachak**
- **Study Vaachak** for study/work reading workflows
- **Device Vaachak** for focused e-ink hardware experiences

## Platform principles

### 1. Distraction-aware product design
Reading is not one activity. Leisure reading and study/work reading have different goals, different inputs, and different UI needs. Vaachak is designed to keep those experiences separate so the user can stay in the right mindset.

### 2. Privacy-first by default
User reading data should remain under user control. Vaachak is designed around offline-first behavior and zero-knowledge sync principles so progress, highlights, and bookmarks can be synchronized without turning user data into a product.

### 3. Hardware-aware UX
Software should adapt to the device. Vaachak places special focus on e-ink-friendly interaction patterns, display behavior, typography, and low-friction reading flows.

### 4. Shared platform foundation
Vaachak uses a shared platform approach so core capabilities like sync, persistence, and networking can be reused while individual apps remain specialized for their reading intent.

### 5. Indian language support
Vaachak aims to improve support for Indian languages across reading and TTS workflows over time. Leisure Vaachak already benefits from Android TTS support for languages such as Hindi and Gujarati where available on device.

## Repositories

### [vaachak-mobile](https://github.com/vaachak-platform/vaachak-mobile)
The flagship mobile repository for Leisure Vaachak.  
Built with Kotlin, Jetpack Compose, Room, Readium, and a Kotlin Multiplatform-ready core.

### [vaachak-sync-server](https://github.com/vaachak-platform/vaachak-sync-server)
The sync backend for Vaachak.  
Designed as a privacy-preserving relay for encrypted reading metadata and synchronization state.

### [.github](https://github.com/vaachak-platform/.github)
Shared organization-level workflows, templates, and repository defaults.

## Architecture direction

Vaachak Platform is evolving toward a multi-experience architecture:
- a polished leisure reading app
- a future study/work reading app
- shared sync and platform services
- future device-specific reading surfaces for dedicated e-ink hardware

## Contributing

We welcome contributors interested in:
- Android and Jetpack Compose
- Kotlin Multiplatform architecture
- privacy-preserving sync systems
- e-ink UX optimization
- reading tools and text-to-speech
- Indian language support

If that sounds interesting, open an issue or start with one of the active repositories above.
