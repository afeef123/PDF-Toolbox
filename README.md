<div align="center">

# PDF Toolbox

**Create, edit, and share PDFs offline on Android.**

Flutter · Offline PDF tools

[![Download ARM64 APK](https://img.shields.io/badge/Download_APK-ARM64-087D83?style=for-the-badge&logo=android&logoColor=white)](https://github.com/afeef123/PDF-Toolbox/releases/latest/download/app-arm64-v8a-release.apk)

[Release notes](https://github.com/afeef123/PDF-Toolbox/releases/latest) · [Report a bug](https://github.com/afeef123/PDF-Toolbox/issues/new)

</div>

Create, edit, and share PDFs offline on Android. Convert photos or text into a PDF, combine documents, extract selected pages, or reduce a file's size before sharing.

## Screenshots

| Home | About PDF Toolbox |
| :---: | :---: |
| <img src="./pdf-toolbox-home.webp" width="280" alt="PDF Toolbox home screen with seven document tools"> | <img src="./pdf-toolbox-about.webp" width="280" alt="About screen with supported file formats"> |

## Document tools

### Core tools
- Convert JPG, PNG and HEIC images to PDF
- Batch convert TXT, MD, CSV, JSON and LOG files to PDF
- Protect PDFs with a password, or unlock a PDF with its password
- Merge multiple PDF files & split by page range
- Compress PDF files with size estimates
- Share or save finished PDFs from your device

### Advanced tools (16)
- **Built-in PDF Reader** — fast local rendering, **Auto Scroll** (adjustable `0.5x–3x` speed, battery-safe pause), **Read Aloud** (offline Android TTS Audio Mode with speed control & auto-advance), **4 reading themes** (`Light`, `Sepia`, `Eye Comfort`, `Dark`), **Vertical & Horizontal** scrolling, pinch-to-zoom, **page thumbnails**, **table of contents (TOC)**, **Smart Search** with highlights, **bookmarks & last-read page memory**, encrypted PDF unlock prompt, **Save unlocked copy**, and reflowable Text Mode
- **Edit Text & Fill PDF** — auto-detects existing text blocks with dashed blue outlines (split cleanly per field/cell), tap any block to **replace or delete old text** with auto-matched font (`Sans` / `Serif` / `Mono`), size, Bold/Italic, ink color, and **auto-sampled background erase**; optional **Permanently remove old text** flattens only edited pages so replaced text cannot be copied or searched (untouched pages stay lossless vector); **Add text** anywhere (English vector + **Malayalam / Unicode**), Undo/Redo, Duplicate/Restore, and compatibility mode via native Android `PdfRenderer`
- **Export PDF to Images** (PNG / JPG, custom page range, rendered offline)
- **Scan PDF** with **Magic Enhance**, **Grayscale**, **Crisp B&W** filters, and safe auto-trim for dark margins
- Highlight & redact text, search text across PDFs
- Rotate, crop, organize pages, add page numbers & watermarks
- Clean or edit PDF metadata
- Sign with handwritten draw or local `.pfx` / `.p12` digital certificate
- **Encrypted local vault** (AES-256), optional PIN / Fingerprint app lock, favourites, search & sort
- **Responsive layout** optimized for Android phones, tablets, foldables, and Chromebooks

## Install

1. Download the APK on your Android device.
2. Open `app-arm64-v8a-release.apk` and follow Android’s install prompt.

## Build from source

Extract [`pdf_toolbox_flutter_github.zip`](./pdf_toolbox_flutter_github.zip) to open the Flutter project. The [Android build workflow](https://github.com/afeef123/PDF-Toolbox/actions/workflows/build-apk.yml) documents the JDK 21 and Flutter stable setup, platform configuration, launcher icon generation, and ARM64 packaging.

## Privacy

PDF processing is performed locally on your device. The app does not request internet access.

---

[More apps by Muhammed Afeef](https://github.com/afeef123) · [Report an issue](https://github.com/afeef123/PDF-Toolbox/issues)
