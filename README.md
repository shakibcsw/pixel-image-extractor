# <img src="assets/logo.svg" alt="Pixel Logo" width="36" height="36" style="vertical-align: middle; margin-right: 8px;" /> Pixel — Image Extractor

<p align="center">
  <em>A high-performance Chrome Side Panel extension for extracting, inspecting, converting, and batch exporting images from any webpage.</em>
</p>

<p align="center">
  <a href="#-key-features"><img src="https://img.shields.io/badge/Manifest-V3-blue.svg?style=flat-square" alt="Manifest V3" /></a>
  <a href="#-tech-stack"><img src="https://img.shields.io/badge/React-19-61dafb.svg?style=flat-square" alt="React 19" /></a>
  <a href="#-tech-stack"><img src="https://img.shields.io/badge/TypeScript-5.9-3178c6.svg?style=flat-square" alt="TypeScript" /></a>
  <a href="#-tech-stack"><img src="https://img.shields.io/badge/Vite-8.0-646cff.svg?style=flat-square" alt="Vite" /></a>
  <a href="#-tech-stack"><img src="https://img.shields.io/badge/CRXJS-Vite%20Plugin-orange.svg?style=flat-square" alt="CRXJS" /></a>
  <a href="#-tech-stack"><img src="https://img.shields.io/badge/Styling-Pure%20CSS-f2a97e.svg?style=flat-square" alt="Pure CSS" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-green.svg?style=flat-square" alt="MIT License" /></a>
</p>

<p align="center">
  <a href="https://github.com/shakibcsw/pixel-image-extractor/releases/download/v1.0.0/pixel-image-extractor-chrome-extension-1.0.0.zip">
    <img src="https://img.shields.io/badge/Download%20Extension-v1.0.0%20ZIP-f43f5e?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Download Extension v1.0.0 ZIP" />
  </a>
  &nbsp;&nbsp;
  <a href="https://shakibcsw.github.io/pixel-image-extractor/">
    <img src="https://img.shields.io/badge/Official%20Website-Visit%20Site-10b981?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Visit Official Website" />
  </a>
  &nbsp;&nbsp;
  <a href="https://github.com/shakibcsw/pixel-image-extractor">
    <img src="https://img.shields.io/badge/GitHub%20Repo-Pixel-6366f1?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Repository" />
  </a>
</p>

> Maintained by [Shakib Khan (`@shakibcsw`)](https://github.com/shakibcsw)

---

## 📖 Overview

**Pixel — Image Extractor** is an open-source **Manifest V3** Chrome Side Panel extension and showcase site built for discovering, filtering, converting, and exporting images from any webpage.

Unlike popup-based tools that close as soon as you switch focus, Pixel runs inside Chrome's native Side Panel as a persistent workspace. Its content script recursively traverses the page DOM—including open **Shadow DOM** boundaries—to capture `<img>` tags, `<picture>` sources, inline `<svg>` / `<image>` elements, CSS `background-image` URLs, and lazy-loaded attributes. It also registers a right-click **"Pixel — Save Image As"** context menu to convert and save images directly as PNG, JPG, WebP, JFIF, GIF, or PDF completely client-side.

---

## 📸 Extension Preview

<p align="center">
  <img src="assets/extension_demos/dark.png" alt="Pixel Side Panel - Dark Mode" width="48%" />
  &nbsp;
  <img src="assets/extension_demos/light.png" alt="Pixel Side Panel - Light Mode" width="48%" />
</p>
<p align="center">
  <em>Pixel Chrome Side Panel in Dark and Light Modes</em>
</p>

---

## ✨ Key Features

### 🔍 Deep Asset Discovery & Extraction
- **Multi-Source Scanning:** Extracts `<img>` elements, `<picture>` responsive sources, `<svg>` / `<image>` graphics, and CSS `background-image: url(...)` declarations.
- **Shadow DOM Traversal:** Walks open Shadow Roots iteratively to uncover encapsulated web component assets.
- **Lazy-Load Detection:** Inspects common deferred attributes (`data-src`, `data-lazy-src`, `data-original`, `data-srcset`, `data-url`, `data-image`).
- **URL Normalization & Deduplication:** Resolves relative paths to absolute URLs and removes duplicates automatically.
- **Live Metadata Enrichment:** Runs concurrency-controlled `HEAD` requests to detect file sizes and MIME types.

### 🎛️ Filtering, Sorting & Previewing
- **Filter Bar:** Filter extracted assets by resolution presets and MIME format (`PNG`, `JPEG`, `WEBP`, `GIF`, `SVG`, etc.) with one-click reset.
- **Multi-Property Sorting:** Sort ascending or descending by file size, pixel width, pixel height, total dimensions (`width × height`), or MIME type.
- **Adaptive Themes:** Light and Dark themes synced with system preference (`prefers-color-scheme`) and pure CSS styling.

### 📦 Batch Export & Format Conversion
- **Bulk ZIP Downloads:** Select individual images or all filtered results and bundle them client-side with [JSZip](https://stuk.github.io/jszip/).
- **Metadata Export:** Download selected image metadata (URL, alt text, dimensions, file size, MIME type) as **CSV** or **JSON**.
- **Right-Click "Pixel — Save Image As":** Convert and save any image via the context menu into **PNG**, **JPG**, **WebP**, **JFIF**, **GIF** (via `omggif`), **PDF** (client-side PDF 1.4 embedding), or original format.
- **100% Local & Private:** All scraping, image encoding, and ZIP archiving happen locally in the browser with zero external servers.

---

## 🏗️ Architecture & How It Works

```mermaid
flowchart TD
    Page["Webpage DOM & Shadow DOM"] -->|"Content Script (main.tsx)"| Extractor["DOM, CSS & SVG Image Scanner"]
    Extractor -->|"Extracted Image List"| Store["Zustand Store (useImageStore)"]
    Store -->|"Filter & Sort"| SidePanel["Chrome Side Panel UI (React 19)"]
    SidePanel -->|"Bulk Export"| Export["JSZip (.zip) / CSV / JSON"]
    ContextMenu["Right-Click Context Menu"] -->|"Background Worker"| Converter["OffscreenCanvas / omggif / PDF 1.4"]
    Converter -->|"chrome.downloads"| Disk["Local Downloads"]
```

---

## 📁 Project Structure

```text
pixel-image-extractor/
├── .github/
│   ├── ISSUE_TEMPLATE/             # Standardized issue templates
│   ├── workflows/pipeline.yml      # CI build & GitHub Release automation
│   └── PULL_REQUEST_TEMPLATE.md
├── assets/
│   ├── extension_demos/            # Extension dark & light preview screenshots
│   └── logo.svg                    # Pixel vector logo
├── chrome-extension/               # Core Chrome Manifest V3 extension
│   ├── public/
│   │   ├── icons/                  # Extension icons (16, 32, 48, 128px)
│   │   ├── extension_demos/        # Bundled preview screenshots
│   │   └── logo.svg
│   ├── src/
│   │   ├── background/             # Service worker, context menus, image downloader
│   │   ├── content/                # DOM & Shadow DOM image extraction script
│   │   ├── sidepanel/              # React 19 Side Panel UI, Zustand store, filters
│   │   └── utils/                  # Client-side PDF 1.4 & GIF converters
│   ├── manifest.config.ts          # CRXJS Manifest V3 definition
│   ├── vite.config.ts              # Vite 8 + CRXJS + ZIP pack config
│   ├── package.json
│   └── README.md                   # Detailed extension documentation
├── favicon_io/                     # Showcase site favicons & webmanifest
├── index.html                      # Official landing & showcase page
├── landing.css                     # Landing page styles
├── script.js                       # Landing page interactions
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
└── LICENSE
```

---

## 🛠️ Tech Stack

- **Extension Framework:** [React 19](https://react.dev/), [TypeScript 5.9](https://www.typescriptlang.org/)
- **Bundler & Manifest:** [Vite 8](https://vitejs.dev/), [@crxjs/vite-plugin](https://crxjs.dev/vite-plugin), `vite-plugin-zip-pack`
- **State Management:** [Zustand 5](https://github.com/pmndrs/zustand)
- **Packaging & Encoding:** [JSZip](https://stuk.github.io/jszip/), [omggif](https://github.com/deanm/omggif), OffscreenCanvas, client-side PDF 1.4 builder
- **Icons & Styling:** [Lucide React](https://lucide.dev/), Pure CSS (custom properties, responsive grid)
- **Landing Page:** Semantic HTML5, CSS3, Vanilla JavaScript (hosted via GitHub Pages)

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) `>= 20`
- [pnpm](https://pnpm.io/) `>= 9` (or `npm`)

### Extension Setup & Build

1. **Clone the repository:**
   ```bash
   git clone https://github.com/shakibcsw/pixel-image-extractor.git
   cd pixel-image-extractor/chrome-extension
   ```

2. **Install dependencies:**
   ```bash
   pnpm install
   ```

3. **Start development server (HMR):**
   ```bash
   pnpm dev
   ```

4. **Build production bundle & release ZIP:**
   ```bash
   pnpm build
   ```
   Outputs the unpacked extension to `chrome-extension/dist/` and the distributable archive to `chrome-extension/release/`.

5. **Load in Chrome:**
   - Open `chrome://extensions/` and enable **Developer mode**.
   - Click **Load unpacked** and select `chrome-extension/dist` (or drag and drop the `.zip` from `chrome-extension/release/` or [GitHub Releases](https://github.com/shakibcsw/pixel-image-extractor/releases/latest)).

### Showcase Landing Page

Open [index.html](index.html) directly or serve the root directory with any static server:
```bash
npx serve .
```

---

## 🔒 Permissions & Privacy

| Permission     | Purpose                                                                                  |
| :------------- | :--------------------------------------------------------------------------------------- |
| `sidePanel`    | Renders the Pixel workspace inside Chrome's native Side Panel.                           |
| `activeTab`    | Reads the active webpage's DOM when you trigger extraction.                              |
| `scripting`    | Runs DOM extraction and fallback conversions on the active tab.                          |
| `contextMenus` | Adds the **"Pixel — Save Image As"** right-click menu for format conversion.            |
| `downloads`    | Saves extracted images, converted files, CSV/JSON metadata, and ZIP archives locally.    |
| `<all_urls>`   | Allows extracting and converting images across websites you visit.                       |

All extraction, conversion, and packaging run locally inside your browser—no browsing data or images are sent to external servers.

---

## 🤝 Contributing

Contributions are welcome! Please review [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

---

## 📜 Code of Conduct

We are committed to fostering a welcoming and inclusive community. All contributors and participants must adhere to our [Code of Conduct](CODE_OF_CONDUCT.md). Please report any unacceptable behavior to [shakibcsw@gmail.com](mailto:shakibcsw@gmail.com).

---

## 📬 Contact

If you have questions, feedback, feature requests, or need assistance:

- **Maintainer:** Shakib Khan ([@shakibcsw](https://github.com/shakibcsw))
- **Email:** [shakibcsw@gmail.com](mailto:shakibcsw@gmail.com)
- **GitHub Repository:** [github.com/shakibcsw/pixel-image-extractor](https://github.com/shakibcsw/pixel-image-extractor)
- **Issue Tracker:** [github.com/shakibcsw/pixel-image-extractor/issues](https://github.com/shakibcsw/pixel-image-extractor/issues)

---

## ⚖️ License

This project is licensed under the [MIT License](LICENSE).
