<div align="center">

### بِسْمِ اللَّهِ الرَّحْمَٰنِ الرَّحِيمِ

# ☪️ Sunnah 24

### **Prophetic 24-Hour Lifestyle & Habit Planner**

*100% offline-first • SHA-256 integrity-verified • Built for PWA & Android 16 (API 36)*[span_0](start_span)[span_0](end_span)[span_1](start_span)[span_1](end_span)

<br>

[![Live Web App](https://img.shields.io/badge/🌐_Live_PWA-Launch_App-065f46?style=for-the-badge&labelColor=052e16)](https://sunnah-24.github.io/sunnah24/)[span_2](start_span)[span_2](end_span)
[![Download APK](https://img.shields.io/github/v/release/Sunnah-24/sunnah24?style=for-the-badge&label=📲_Android_Release&color=b45309&labelColor=052e16)](https://github.com/Sunnah-24/sunnah24/releases/latest)[span_3](start_span)[span_3](end_span)[span_4](start_span)[span_4](end_span)
[![Privacy Policy](https://img.shields.io/badge/🛡️_Privacy-Zero_Tracking-0f766e?style=for-the-badge&labelColor=052e16)](https://sunnah-24.github.io/sunnah24/privacy.html)[span_5](start_span)[span_5](end_span)
[![License](https://img.shields.io/badge/⚖️_License-AGPLv3-475569?style=for-the-badge&labelColor=052e16)](#license)[span_6](start_span)[span_6](end_span)[span_7](start_span)[span_7](end_span)

</div>

---

> *"The most beloved deeds to Allah are those that are most consistent, even if they are small."* — **Sahih al-Bukhari & Sahih Muslim**
>
> **Sunnah 24** harmonizes daily Prophetic rhythms with modern chronobiology in a private, zero-telemetry workspace—combining a **32-habit 24-hour cycle**, **primary Hadith proofs**, **haptic digital Tasbih**, **Masnoon Adhkar**, and a **cryptographically verified local vault**[span_8](start_span)[span_8](end_span)[span_9](start_span)[span_9](end_span).

---

## ✨ Core Highlights

| Pillar | What You Get |
| :--- | :--- |
| **🕒 24-Hour Prophetic Cycle** | **32 core habits** organized across **7 daily phases**—from *Tahajjud & Fajr* to *Prophetic Sleep*, alongside *Tibb Nabawi Nutrition*, *Fitrah Hygiene*, and *Akhlaq*[span_10](start_span)[span_10](end_span). |
| **📖 Hadith & Science** | Every habit pairs verified citations (*Sahih al-Bukhari*, *Sahih Muslim*, *Sunan*) with practical chronobiology and physiological insights[span_11](start_span)[span_11](end_span). |
| **📿 Haptic Tasbih & Adhkar** | Dedicated counter for post-Salah Tasbihat, Istighfar, Salawat, and Hawqalah with persistent lifetime analytics and Masnoon Adhkar[span_12](start_span)[span_12](end_span). |
| **🛡️ SHA-256 Local Vault** | Local-first storage protected by a **SHA-256 checksum digest chain**, complete with 1-click signed JSON backup and integrity verification[span_13](start_span)[span_13](end_span). |
| **☁️ Cloud-Signed Android Builds** | Built with **Capacitor 8** targeting **Android 16 (API 36)**—automatically compiled, aligned, and signed (`.apk` & `.aab`) via GitHub Actions[span_14](start_span)[span_14](end_span)[span_15](start_span)[span_15](end_span). |

---

## 🧩 Architecture

```text
sunnah24/
├── www/
│   ├── index.html               # Main PWA & Capacitor shell
│   ├── style.css                # Serene emerald & gold UI theme
│   ├── astronomy.js             # Solar & daily phase timing engine
│   ├── storage.js               # Offline vault + SHA-256 checksum chain
│   ├── ui.js                    # Interactive views, habit tracking & haptic Tasbih
│   ├── s24_apk_ota_manager.js   # Verified Android in-app update manager
│   ├── sw.js & manifest.json    # Offline service worker & PWA manifest
│   ├── icon.svg & privacy.html  # App emblem & zero-tracking privacy policy
│   └── data/
│       ├── habits-duas-data.js  # 32 habits, Hadith proofs, science notes & Adhkar
│       ├── i18n-data.js         # Localization & UI strings
│       └── locations-data.js    # Location presets & coordinates
└── .github/workflows/
    └── sunnah-24-pipeline.yml   # Automated Pages deploy + signed APK & AAB build
