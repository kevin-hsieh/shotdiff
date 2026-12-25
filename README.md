# ShotDiff — Phone Camera Target Shot Tracker

An offline-ready Progressive Web App (PWA) for tracking new bullet holes on already-shot paper targets at the gun range (optimized for 7 ft practice and handheld or bench-mounted phone cameras).

## Features
- **Before / After Photos (Handheld):** Snap or upload a baseline target photo and an after-string photo. Uses multi-scale edge alignment (`±64px`, `±6°`, scale) plus an optional **3-Pin Affine Align** tool for shifted camera angles.
- **Live Camera (Tripod / Bench Stand):** Streams the rear camera (`1080p`) with hardware/digital zoom, Screen Wake Lock, sway stability gating, and optional acoustic trigger assist.
- **Range Simulator:** Built-in 7 ft B-8 target pre-loaded with 38 existing holes plus simulated sway, tilt, and lighting drift for testing offline.
- **Customizable Reload Sessions & Red `✕` Markers:** Track shots between reloads with customizable session names, round caps, marker shapes (`✕`, `○`, `＋`, `◇`), 6 colors, per-shot spotlighting, and persistent `localStorage` session history.
- **Verification Views:** Switch between **Markers**, **Blink** (rapid Before/After toggle), **Wipe** split slider, and **Heatmap**.

## Install on Your Phone (Works Offline at Indoor Ranges)
1. Open the live GitHub Pages URL (`https://kevin-hsieh.github.io/shotdiff/`) in **Safari (iOS)** or **Chrome (Android)**.
2. **iOS Safari:** Tap **Share → Add to Home Screen**.
3. **Android Chrome:** Tap **Menu (⋮) → Install app / Add to Home screen**.
4. Open it once while online so the service worker caches all assets—after that, it works completely offline inside concrete indoor ranges.
