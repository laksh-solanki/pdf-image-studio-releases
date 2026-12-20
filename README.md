<div align="center">

<img src="build/icon.png" alt="PDF & Image Studio Logo" width="96" height="96" />

# PDF & Image Studio Desktop

**An all-in-one desktop workspace for PDF editing, conversion, merging, compression, QR sharing, and local image processing.**

[![Version](https://img.shields.io/badge/version-1.0.1-blue?style=flat-square)](https://github.com/laksh-solanki/pdf-image-studio-releases/releases)
[![Platform](https://img.shields.io/badge/platform-Windows%20x64-0078D6?style=flat-square&logo=windows&logoColor=white)](https://github.com/laksh-solanki/pdf-image-studio-releases/releases)
[![Electron](https://img.shields.io/badge/Electron-35-47848F?style=flat-square&logo=electron&logoColor=white)](https://www.electronjs.org/)
[![Vue 3](https://img.shields.io/badge/Vue-3.5-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)](https://vuejs.org/)
[![Vuetify](https://img.shields.io/badge/Vuetify-4.1-1867C0?style=flat-square&logo=vuetify&logoColor=white)](https://vuetifyjs.com/)
[![Vite](https://img.shields.io/badge/Vite-8.0-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vite.dev/)

[Download Latest Release](https://github.com/laksh-solanki/pdf-image-studio-releases/releases) · [Report an Issue](https://github.com/laksh-solanki/pdf-image-studio-desktop/issues) · [Request a Feature](https://github.com/laksh-solanki/pdf-image-studio-desktop/issues)

</div>

---

## Overview

**PDF & Image Studio Desktop** is a standalone Electron application built with Vue 3 and Vuetify that brings everyday document and image utilities into one fast, privacy-focused interface. Almost every tool processes files **100% locally** on your machine with no cloud uploads required.

---

## Features

### PDF Workflows

| Tool | Description |
| :--- | :--- |
| **Image to PDF** | Batch convert images into clean, combined PDF documents. |
| **PDF to Image** | Render and export PDF pages as JPG or PNG images. |
| **Merge PDF** | Combine multiple PDFs and reorder pages before exporting. |
| **PDF to QR** | Generate a shareable QR code link for a PDF (optional 24-hour hosted link with explicit confirmation). |
| **PDF Editor** | Edit text, inspect page objects and tables, run OCR (`eng` / `guj`), and sign pages directly in the app. |

### Optimize & Image

| Tool | Description |
| :--- | :--- |
| **Compress PDF** | Reduce PDF file sizes locally in a background Web Worker. |
| **Compress Image** | Shrink photo file sizes locally with target-size optimization. |
| **PixelForge** | Enhance, adjust, and resize images in a dedicated local workspace. |

### Desktop Capabilities

- **Local-First Processing** — All document and image tools run locally except **PDF to QR**, which asks for confirmation before uploading.
- **Light & Dark Themes** — Built-in theme toggle across all workspaces.
- **Verified In-App Updates** — Checks GitHub Releases and verifies both file size and SHA-256 digest before launching the installer.
- **Background Workers** — Heavy PDF rendering, table detection, OCR, and compression run off the main UI thread.

---

## Download & Installation

1. Go to the [Releases page](https://github.com/laksh-solanki/pdf-image-studio-releases/releases).
2. Download the latest Windows x64 Setup installer (`*Setup*.exe`).
3. Run the installer and follow the setup wizard (supports custom installation directory, desktop shortcut, and Start Menu shortcut).

---

## Tech Stack

- **Desktop Shell:** Electron 35, electron-builder (Windows NSIS x64)
- **Frontend:** Vue 3, Vue Router 5, Vuetify 4, Material Design Icons (`@mdi/js`)
- **Build Tooling:** Vite 8, pnpm
- **PDF & OCR:** `pdfjs-dist`, `pdf-lib`, `@embedpdf/pdfium`, `jspdf`, `tesseract.js` (`eng` & `guj`)
- **Utilities:** `qrcode`, `jszip`, `html2canvas`, `file-saver`

---

## Development Setup

### Prerequisites

- [Node.js](https://nodejs.org/) **v18+** (CI builds on Node.js 22)
- [pnpm](https://pnpm.io/) **v12+** (CI uses `12.30.1`)

### Install Dependencies

```bash
pnpm install
```

### Available Scripts

| Command | Description |
| :--- | :--- |
| `pnpm run dev` | Start the Vite web development server. |
| `pnpm run build` | Build the production web bundle to `dist/` and copy `pdfjs-dist` assets. |
| `pnpm run preview` | Preview the built web application locally. |
| `pnpm run electron:dev` | Launch the Electron desktop app (uses `dist/` or `VITE_DEV_SERVER_URL`). |
| `pnpm run electron:pack` | Package an unpacked Windows build into `release/win-unpacked`. |
| `pnpm run electron:build` | Build the Windows NSIS installer into `release/`. |
| `pnpm test` | Run unit tests for static serving and updater verification. |
| `pnpm run test:studio` | Build and smoke-test all 8 tools in a hidden Electron window. |

> **Note:** `pnpm run test:studio` uses generated files and a simulated sharing service. It intercepts downloads and blocks external HTTP requests.

---

## Updates & Releases

The desktop app checks the latest stable GitHub release for `laksh-solanki/pdf-image-studio-releases`. The installed version is read from `package.json`.

- **Automated CI Releases:** Pushing a tag matching `v*.*.*` triggers `.github/workflows/release.yml`, which verifies that the tag matches `package.json`, builds the Windows x64 NSIS installer, and publishes the `*Setup*.exe` and `*.blockmap` assets.
- **Integrity Verification:** The updater only offers in-app installation when GitHub provides both the asset size and a `sha256:` digest. Both are verified before opening the installer.
- **Custom Repository / Private Token:**
  - Set `STUDIO_RELEASES_REPO` (`owner/repository`) before launch to point to a different releases repo, or update `defaultRepository` in `electron/releases.mjs` before building.
  - For a private releases repo, set `STUDIO_GITHUB_TOKEN` (fine-grained token with read-only Contents access) in the desktop process environment. Never commit tokens or place them in Vite variables or installers.
- **Manual Updates:** If an update check fails, use **View releases on GitHub**. Web previews always use browser downloads.

---

## Privacy & PDF Sharing

Most tools process your files entirely on your local device.

The only feature that sends data over the network is **PDF to QR**, which asks for confirmation before uploading the selected PDF to `https://lakshsolanki-backend.vercel.app`. Anyone with the generated link can access the hosted PDF for **24 hours**.

### Self-Hosted Sharing API (Optional)

Configure these Vite environment variables **before building** to point PDF to QR to your own backend:

| Variable | Purpose |
| :--- | :--- |
| `VITE_API_URL` | Base origin of your upload API. Must return a document ID and may return a public HTTPS URL or relative path. |
| `VITE_PDF_PUBLIC_URL` | Optional separate HTTPS origin for a public PDF viewer. |
| `VITE_API_URL_1` | Optional local development API URL. |

---

## Project Structure

```text
pdf-image-studio-desktop/
├── .github/workflows/
│   └── release.yml          # Windows NSIS build & GitHub Release workflow
├── build/
│   └── icon.png             # Application icon for Electron & installer
├── electron/
│   ├── main.cjs             # Electron main process & window management
│   ├── preload.cjs          # Context-isolated preload bridge
│   ├── releases.mjs         # GitHub Releases API & version comparison
│   ├── static.cjs           # Local static server for dist/
│   └── updater.cjs          # Asset download & SHA-256 verification
├── scripts/
│   ├── copy-pdf-assets.mjs  # Copies pdfjs-dist cmaps, fonts, wasm & iccs
│   ├── electron-checksums.cjs
│   └── generate-icon.cjs    # Icon generation helper
├── src/
│   ├── components/          # Reusable UI & PDF inspector components
│   ├── composables/         # Theme, updater, PDF editor, scan & table logic
│   ├── pages/Projects/      # All 8 studio tool pages & PixelForge worker
│   ├── plugins/             # Vuetify & icon setup
│   ├── router/              # Vue Router configuration (memory history)
│   └── utils/               # PDF/image helpers, workers & QR utilities
├── tests/
│   ├── static.test.mjs      # Static server unit tests
│   ├── studio.electron.cjs  # End-to-end smoke test for all 8 tools
│   └── updater.test.mjs     # Updater & checksum verification tests
└── package.json
```

---

## Author

**Laksh Solanki** — [@laksh-solanki](https://github.com/laksh-solanki)
