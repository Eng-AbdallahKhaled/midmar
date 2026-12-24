<div align="center">
  <img src="./cover.jpeg" alt="منصة مِضْمَار — المسابقات والامتحانات التفاعلية" width="100%">

  # مِضْمَار — Midmar Platform

  **منصة عربية تفاعلية للمسابقات والامتحانات (PWA)**

  An RTL-first Arabic competitions and interactive exam platform built as a lightweight single-page web app with a serverless Google Apps Script + Google Sheets backend.

  [![Live Platform](https://img.shields.io/badge/Live%20Platform-Launch%20Midmar-124e3c?style=for-the-badge)](https://eng-abdallahkhaled.github.io/midmar/)
  [![Report Bug / Suggest Feature](https://img.shields.io/badge/Issues-Feedback%20%26%20Bugs-b88b26?style=for-the-badge&logo=github)](https://github.com/Eng-AbdallahKhaled/midmar/issues)
  [![Author](https://img.shields.io/badge/Author-Eng.%20Abdallah%20Khaled-0f4233?style=for-the-badge&logo=github)](https://github.com/Eng-AbdallahKhaled)

  ### Live Platform Stats (Auto-updated Daily)

  ![Registered Users](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FEng-AbdallahKhaled%2FEng-AbdallahKhaled%2Fmain%2Fstats.json&query=%24.students&label=Registered%20Users&color=124e3c&style=flat-square)
  ![Completed Attempts](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FEng-AbdallahKhaled%2FEng-AbdallahKhaled%2Fmain%2Fstats.json&query=%24.completed&label=Completed%20Attempts&color=15803d&style=flat-square)
  ![Total Attempts](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FEng-AbdallahKhaled%2FEng-AbdallahKhaled%2Fmain%2Fstats.json&query=%24.attempts&label=Total%20Attempts&color=1b6b53&style=flat-square)
  ![Question Bank](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FEng-AbdallahKhaled%2FEng-AbdallahKhaled%2Fmain%2Fstats.json&query=%24.questions&label=Questions&color=b88b26&style=flat-square)
  ![Published Exams](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FEng-AbdallahKhaled%2FEng-AbdallahKhaled%2Fmain%2Fstats.json&query=%24.exams&label=Published%20Exams&color=0f4233&style=flat-square)
</div>

---

## Features — المميزات

- **RTL-First Arabic Interface:** Designed natively for Arabic (`lang="ar"`, `dir="rtl"`) with **Amiri** & **Cairo** typography.
- **Light & Dark Themes:** Full theme switching with persistent user preference.
- **Installable PWA:** Supports mobile and desktop installation via `manifest.webmanifest`, maskable icons, and a service worker (`sw.js`).
- **Organized Exams & Progress Sync:** Collapsible exam categories with saved state, unified resume/review flows, and training answer synchronization.
- **Competitions & Recognition:** Live leaderboard (لوحة الشرف), personal achievements page (إنجازاتي), and certificates for high scorers.
- **Role-Based Admin Panel:** Built-in management dashboard for exams, results, and operations.
- **Rich Social Previews:** Optimized Open Graph & Twitter Card metadata (`1200×630` cover).

---

## Architecture

| Layer | Technology |
| :--- | :--- |
| **Frontend** | Single-file Vanilla HTML / CSS / JavaScript (`index.html`) |
| **PWA** | Web App Manifest + Service Worker (`sw.js`) |
| **Hosting** | GitHub Pages |
| **Backend & Data** | Google Apps Script + Google Sheets *(kept private outside this repo for security)* |
| **Live Metrics** | Anonymized aggregate JSON endpoint updated daily via GitHub Actions |

> Only the public frontend and static PWA assets live in this repository. Question banks, server-side grading, deterministic shuffling, and authentication logic run securely on the private backend.

---

## Repository Structure

```text
midmar/
├── index.html             # Single-page application (UI, routing, themes, admin panel)
├── manifest.webmanifest   # PWA manifest (icons, colors, standalone mode)
├── sw.js                  # Service worker for app shell caching & offline fallback
├── logo.webp              # Platform emblem
├── cover.jpeg             # 1200×630 Open Graph / social preview banner
├── icon-192.png           # PWA icon (192×192)
├── icon-512.png           # PWA icon (512×512)
└── icon-512-maskable.png  # Adaptive maskable icon for Android launchers
```

---

## Feedback & Support

Found a bug or have a feature idea? Please open an issue on the [Issues page](https://github.com/Eng-AbdallahKhaled/midmar/issues).

---

## Author

Developed by **م. عبد الله خالد (Eng. Abdallah Khaled)** — Systems & Computers Engineering Student.  
GitHub: [@Eng-AbdallahKhaled](https://github.com/Eng-AbdallahKhaled)
