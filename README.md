<div align="center">

<img src="IMAGES/logo.svg" width="120" alt="NexGama logo" />

# NexGama

**Infinite play, zero clutter.**

NexGama unlocks **2,000+ worlds** in one sleek interface. Play online, or keep going offline.

<a href="https://play.google.com/store/apps/details?id=com.betapix.nexgama">
  <img src="https://img.shields.io/badge/Google%20Play-Download-3DDC84?style=for-the-badge&logo=googleplay&logoColor=white" alt="Get it on Google Play" />
</a>
<a href="https://github.com/am-abdulmueed/nexgamacode/releases/latest">
  <img src="https://img.shields.io/github/v/release/am-abdulmueed/nexgamacode?style=for-the-badge&label=latest%20release" alt="Latest release" />
</a>

<img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Platform: Android" />
<img src="https://img.shields.io/badge/Min%20SDK-24-3DDC84?style=for-the-badge" alt="Min SDK 24" />
<img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="License: MIT" />

</div>

---

<div align="center">
  <img src="IMAGES/Galary.jpeg" width="820" alt="NexGama running on multiple phones" />
</div>

## 📖 About

**NexGama** is a free Android gaming hub that brings **thousands of web-based games** into a single, distraction-free app. Every title is streamed and rendered inside a hardened, optimized **WebView**, so you can jump into a game instantly without downloads, installs, or waiting.

- 🎮 **2,000+ games** — from dino chases and stickman battles to hidden-object mysteries and merge puzzles.
- 🌐 **Online games** — jump in when you're connected and always find something new.
- 📴 **Offline games** — no internet? Bundled offline titles keep you playing.
- 🧊 **One clean interface** — a modern, games-first layout built with Jetpack Compose & Material 3.
- 🔓 **No account, no login** — privacy-first by design; your progress stays on your device.

## 🖼️ Showcase

<div align="center">
  <img src="IMAGES/Moke.png" width="820" alt="NexGama game library across many phones" />
</div>

## ✨ Features

| Feature | What it does |
| :--- | :--- |
| 🎯 **Huge catalog** | **2,000+** hand-picked online & offline games across every genre. |
| ▶️ **Play history** | Every game you play is remembered — jump back in and beat your high score. |
| ⭐ **Watchlist** | Save the games you're dying to play and build your dream collection. |
| 🔎 **Fast search** | Instant search with an expanded, full-screen search experience. |
| 👤 **Profiles** | Create multiple profiles with an avatar, name, and an optional **PIN lock**. |
| 🧩 **Providers & repositories** | Add, remove, or manage game providers and online repositories to extend your catalog. |
| 🔄 **App updates** | Built-in update checks so you always run the newest build. |
| 📶 **Offline mode** | A graceful "You're offline / Back online" experience that never blocks you. |
| 🎨 **Theming** | Dark, neon-inspired design language with a clean, modern layout. |

## 🎨 Onboarding artwork

NexGama ships with a curated set of **local artwork** used across onboarding and profile setup — no network round-trips, just instant, offline-safe visuals.

<div align="center">
  <img src="IMAGES/onboarding_1.jpg" width="130" />
  <img src="IMAGES/onboarding_2.jpg" width="130" />
  <img src="IMAGES/onboarding_3.jpg" width="130" />
  <img src="IMAGES/onboarding_4.jpg" width="130" />
  <img src="IMAGES/onboarding_5.jpg" width="130" />
  <img src="IMAGES/onboarding_6.jpg" width="130" />
  <img src="IMAGES/onboarding_7.jpg" width="130" />
  <img src="IMAGES/onboarding_8.jpg" width="130" />
  <img src="IMAGES/onboarding_9.jpg" width="130" />
  <img src="IMAGES/onboarding_10.jpg" width="130" />
  <img src="IMAGES/onboarding_11.jpg" width="130" />
  <img src="IMAGES/onboarding_12.jpg" width="130" />
</div>

## 🧱 Tech stack

- **Language:** Kotlin
- **UI:** Jetpack Compose + Material 3 (with Compose Destinations for navigation)
- **DI:** Hilt
- **Async:** Kotlin Coroutines
- **Images:** Coil
- **Game runtime:** Android `WebView`
- **Build system:** Gradle (Kotlin DSL) with a custom `build-logic` convention plugin
- **Min / Target / Compile SDK:** 24 / 36 / 36 (Java 17)
- **Analytics & Stability:** Firebase Analytics + Firebase Crashlytics
- **Consent:** Google User Messaging Platform (UMP) — GDPR / US State Privacy compliant

## 🗂️ Project structure

NexGama is a **multi-module** Gradle project:

```
NexGama/
├── app-mobile/                 # Application module (com.betapix.nexgama)
├── build-logic/                # Shared Gradle convention plugins
├── core/
│   ├── common/  database/  datastore/  drawables/  navigation/
│   ├── network/  strings/  testing/  ads/
│   └── presentation/{common, mobile, player}
├── data/                       # database, provider, tmdb, app-updates, downloads
├── domain/                     # catalog, database, provider, downloads
├── feature/
│   ├── splash-screen/  app-updates/
│   └── mobile/{film, home, library-*, markdown, player, profiles,
│               search, search-expanded, see-all, settings, user-add, user-edit}
├── website/                    # Companion landing page + legal pages
└── IMAGES/                     # Brand, mockups and onboarding artwork
```

## 💰 Ads & monetization

NexGama is **free to play** and stays free through advertising served by **Google AdMob**, backed by a full **mediation stack**:

> Unity Ads · AppLovin · Meta Audience Network · ironSource · Liftoff (Vungle) · Mintegral · Pangle · Chartboost

Ad personalization is fully controllable: users can accept, decline, or customize consent through the in-app **Google UMP** form at any time.

## 🔒 Privacy

NexGama is built **privacy-first**:

- **No accounts, no login.** We never collect your name, email, phone number, or contacts.
- **Local-only data.** High scores, saves, and preferences live on your device (SharedPreferences + WebView local storage). Uninstalling the app deletes them.
- **Transparent SDKs.** Analytics, crash reporting, and ad partners are fully disclosed.

Read the full [Privacy Policy](feature/mobile/settings/src/main/assets/privacy_policy.md) and [Terms & Conditions](feature/mobile/settings/src/main/assets/terms_conditions.md), also available on the companion website.

## ⬇️ Download

Get NexGama on the Play Store:

<a href="https://play.google.com/store/apps/details?id=com.betapix.nexgama">
  <img src="https://img.shields.io/badge/Get%20it%20on-Google%20Play-black?style=for-the-badge&logo=googleplay&logoColor=white" alt="Get it on Google Play" />
</a>

Prefer to build it yourself? See **[Build from source](#build-from-source)**.

## 🛠️ Build from source

**Requirements:** Android Studio (latest), JDK 17, and the Android SDK.

```bash
# Clone
git clone https://github.com/am-abdulmueed/nexgamacode.git
cd nexgamacode

# Debug build
./gradlew assembleDebug

# Release build
./gradlew assembleRelease
```

On Windows:

```powershell
gradlew.bat assembleDebug
```

Release builds read signing credentials from `local.properties` (`signing.storeFile`, `signing.storePassword`, `signing.keyAlias`, `signing.keyPassword`).

## 🚀 CI/CD

Automated with GitHub Actions:

| Workflow | Purpose |
| :--- | :--- |
| `debug-build.yml` | Builds a debug APK on every change. |
| `release.yml` / `pre-release.yml` | Produces signed release & pre-release artifacts. |
| `unit-tests.yml` | Runs the JVM unit-test suite. |
| `instrumented-tests.yml` | Runs on-device instrumented tests. |
| `merge-check.yml` | Guards merges. |
| `pr-title-check.yml` | Enforces conventional PR titles. |

## 📄 License

Licensed under the **MIT License** — see [LICENSE](LICENSE) for details.

## 🙏 Credits

- Architecture built on the open-source **Flixclusive** foundation.
- Game catalog & runtime powered by **Playgama**.
- Brand assets and mockups live in [`BRANDING/`](BRANDING) and [`IMAGES/`](IMAGES).

## 📬 Contact

- **Developer:** Abdul Mueed — [GitHub](https://github.com/am-abdulmueed) · [Website](https://am-abdulmueed.pages.dev/)
- **Email:** am.abdulmueed1@gmail.com

<div align="center">

**NexGama — Infinite play, zero clutter.** 🎮

</div>
