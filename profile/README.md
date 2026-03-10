# Welcome to the Vaachak Platform

**Vaachak** is an open-source, privacy-first ecosystem designed for the modern reader. We build software that respects your attention, your hardware, and your data. 

Spearheaded by Piyush Daiya, Vaachak bridges the gap between high-performance Android engineering and secure, edge-based cloud architectures, with a special focus on the unique constraints of e-ink technology.

## 🧭 Our Core Philosophy

1. **Hardware Awareness:** Software should adapt to the medium. Our mobile applications are engineered specifically to eliminate ghosting and reduce refresh rates on e-ink displays.
2. **Zero-Knowledge by Default:** User data is a liability, not an asset. Our synchronization architecture guarantees that all reading progress, highlights, and bookmarks are encrypted client-side using AES-256-GCM before ever leaving the device. 
3. **Edge-Native Performance:** By leveraging global edge computing (Cloudflare Workers), we ensure sub-millisecond sync routing regardless of where the reader is located geographically.

## 📦 Repositories

* [**📱 vaachak-mobile**](https://github.com/vaachak-platform/vaachak-mobile)
  The core Android e-reader application. Built with Kotlin, Jetpack Compose, and Room, featuring multi-user profiles and hardware-specific display optimizations.

* [**☁️ vaachak-sync-server**](https://github.com/vaachak-platform/vaachak-sync-server)
  The serverless backend engine. Written in TypeScript and deployed on Cloudflare Workers/D1, acting as a blind, high-speed relay for encrypted client data.

## 🤝 Contributing
We welcome contributions from the community! Whether it's optimizing e-ink rendering paths, expanding our Kotlin Multiplatform (KMP) footprint to iOS, or improving our edge routing, please feel free to open an issue or submit a pull request in the respective repositories.
