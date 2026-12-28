# Ashen Game

The repository is being repurposed for **Ashen**, a browser-based game project supplied as `grok-workspace.zip`.

## Current source state

The supplied archive contains a React 19 + TypeScript + Vite application. The game entry point is `src/routes/index.tsx`, which renders `AshenGame`; game artwork is under `public/game/`.

## Build

```bash
npm ci
npm run build:dev
```

The Vite output is generated in `dist/`.

## Android

The Android APK packaging step is not yet configured. The web build must be imported into this repository first, then wrapped with an Android WebView/Capacitor shell and tested on a device. No APK is published until that build succeeds.
