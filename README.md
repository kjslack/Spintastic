# Spintastic (simple, no-nonsense spinner)

A simple, cross-platform, offline spinner app for custom **numbers** or **colors**.

## Features
- **Numbers mode**: Pick an integer range (e.g., `1–6`, negative or reversed ranges supported), use quick presets (`1–2` through `1–12`), or enter a custom list of numbers. Choose from Vibrant, Pastel, or High contrast palettes and shuffle colors.
- **Colors mode**: Add, remove, edit, and optionally label any colors using your device's native color picker, or load Primary, Pastel, or High contrast presets.
- **Short random spin**: Uses unbiased `crypto.getRandomValues` rejection sampling and a snappy ease-out spin animation (`Fast (0.5 s)`, `Normal (1 s)`, or `Instant`), automatically honoring `prefers-reduced-motion`.
- **Optional no-repeat mode**: Toggle **No repeat** to pick each option once before resetting. Already-picked options stay dimmed on the wheel until reset.
- **Recent results**: Shows up to the last 8 spins with a one-click Clear button.
- **Accessible & responsive**: Works with mouse, touch, and keyboard (`Space` or `Enter` to spin), supports light and dark mode automatically, and calculates WCAG contrast text colors for any slice color.

## Usage
Open [index.html](index.html) directly in any modern browser on Windows, macOS, Linux, iOS, or Android. No server, install, or build step is required.

When hosted over HTTPS (such as GitHub Pages), Spintastic includes a web app manifest (`manifest.webmanifest`), app icons, and a same-origin offline service worker (`sw.js`) so it can be installed in Chrome and used offline.

## Privacy & Dependencies
- **Zero external dependencies**: Vanilla HTML, CSS, JS, inline SVG, and local PNG icons.
- **Zero ads, tracking, or third-party requests**: Enforced by a strict same-origin Content Security Policy (`default-src 'none'; style-src 'unsafe-inline'; script-src 'self' 'unsafe-inline'; img-src 'self' data:; manifest-src 'self'; worker-src 'self'; connect-src 'self';`).
- Settings are stored locally in `localStorage` only (and work fine if storage is disabled).
