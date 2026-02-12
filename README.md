# Vaachak Platform 📚

The **Vaachak Platform** is an integrated e-reading ecosystem designed for seamless, cross-device synchronization. Our goal is to provide a distraction-free reading experience that keeps your library and progress in sync, whether you are on a mobile device or a dedicated E-Ink tablet.

---

## 🏗️ Architecture Overview

The platform is split into two primary components to balance high-performance local reading with low-latency global synchronization.



### 1. [vaachak-reader](https://github.com/vaachak-platform/vaachak-reader)
The front-end Android application built for speed and reliability.
* **Stack:** Kotlin, Jetpack Compose, Room (SQLite), Readium SDK, Ktor.
* **Key Feature:** **Offline-First Sync.** The app tracks reading progress using Readium CFI (Canonical Fragment Identifiers) and synchronizes data via a non-blocking background process.

### 2. [vaachak-sync-server](https://github.com/vaachak-platform/vaachak-sync-server)
The cloud infrastructure managing the shared state.
* **Worker (TypeScript):** A Cloudflare Worker handling the API edge logic. It uses **Cloudflare D1** as a high-performance SQL backend.
* **API (Go):** A secondary service for managing complex file orchestration and inbox functionality.
* **Conflict Resolution:** Implements a "Last-Write-Wins" (LWW) strategy with `device_id` filtering to prevent sync echoes and "jumping" UI behavior.

---

## 🔄 Data Synchronization Flow

We utilize a bidirectional delta-sync strategy:

1.  **Capture:** The reader captures the `totalProgression` (Double) and `locator` (JSON) upon every page turn or app exit.
2.  **Push:** Local changes are pushed to the Cloudflare Worker with a unique `device_id`.
3.  **Filter:** The Worker compares the `last_sync_timestamp`. It ignores updates from the same device to prevent redundant data cycles.
4.  **Merge:** The client receives updates from other devices and applies them to the local Room database using a specific "Conflict Resolution" logic to ensure the UI stays consistent.



---

## 🛠️ Development Setup

The platform is managed across multiple IDEs for specialized development:

* **Android App:** Managed in **IntelliJ IDEA**.
* **Sync Worker:** Managed in **VS Code** (Node/TypeScript).
* **Core API:** Managed in **GoLand** (Golang).

### SSH Authentication
The organization uses SSH keys for all Git operations. Ensure your local remote is set to:
`git@github.com:vaachak-platform/[repo-name].git`

---

## 🛡️ License

Copyright © 2026 Piyush Daiya. All rights reserved. Licensed under the MIT License.
