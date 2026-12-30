# Indian Chowk: Traffic Jam

A 100% offline, single-file HTML5 2.5D mobile traffic puzzle game (`index.html`) wrapped with **Capacitor** for Android WebView and automated APK releases via **GitHub Actions**.

## Features
- **1,000 Offline Levels** across 5 Mega-Chapters (`6×6` in Ch 1–3, `7×7` in Ch 4–5), generated deterministically with `mulberry32` and validated by a built-in BFS solver.
- **4 Playable Modes** with independent `localStorage` progress:
  - **Easy** (`1×` Coins)
  - **Medium** (`1.5×` Coins)
  - **Hard** (`2×` Coins)
  - **Mix (Quick Play)** — default mode, smart dynamic rhythm across all 1,000 levels with live tier badge (`MIX • HARD (2×)`)
- **Ultra 2.5D High-DPI Canvas Graphics** (zero external images or libraries): metallic vehicles, siren bloom, rain streaks & puddles (Ch 4), night fairy lights & streetlamp cones (Ch 5), offscreen-cached asphalt textures, chai tapri steam, and marigold confetti.
- **Unique Indian Traffic Mechanics**: Ambulance (Hero), Fire Brigade (Dual Rescue in Ch 5), Auto-Rickshaws, Tractors, Trucks/Water Tankers, Sabzi Thelas, Sitting Cows (double-tap or press **HONK**), Potholes, and Police Barricades unlocked via Key tiles.
- **Retention & Meta Systems**: 7-Day Daily Login Rewards, Daily Challenge (`Aaj Ka Jam`, `2×` Coins), 8 Achievements, Garage/Skins Shop, Interactive Hand Tutorial, Emergency Timer Mode, and Hinglish / English toggle.
- **Offline Local Music Player**: Load local MP3/M4A/WAV files directly from phone storage (independent volume from game SFX).
- **Android WebView Ready**: Safe-area insets (`env(safe-area-inset-*)`), fixed 50px `#ad-banner-slot`, `window.handleAndroidBack()`, `window.onLevelComplete()`, and `window.showRewardedAd()`.

## Build & Download APK
Push to `main` (or run the **Build Android APK** workflow manually in **Actions**) to automatically build `IndianChowk-500.apk` and publish it to **GitHub Releases**.
