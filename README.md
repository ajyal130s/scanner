**English** | [العربية](./README.ar.md)

# 📄 Ajyal Scanner — Smart Desktop Document Scanner for Windows

A native Windows desktop application that turns scanner pages, phone photos and PDFs into clean, straightened, print-ready documents. Version **2.3.0**(soon) runs on a rebuilt Tauri shell with a dedicated scanner engine and a local processing service — fast, offline by default, and fully bilingual.

🌐 **Official Website:** [ajyalscanner.netlify.app](https://ajyalscanner.netlify.app)

<a href="https://t.me/ajyal_s">
  <img src="https://upload.wikimedia.org/wikipedia/commons/8/82/Telegram_logo.svg" width="24" height="24" alt="Telegram"> Join our Community on Telegram
</a>

---

## ✨ Key Features

### 🧱 A Rebuilt Native Workspace (New in 2.3)
- Native **Tauri 2** window instead of a Python toolkit shell — the window paints immediately while the local engine starts in the background.
- Frameless custom title bar, edge resizing, and a dual-canvas workspace that remembers its size and position.
- Dedicated local service (`127.0.0.1`) — images are processed on this computer by default.
- **Dark / Light** themes and **Small / Medium / Large** text scaling.
- Full **English** and **العربية** interfaces with proper RTL layout.

### 🖨️ Direct Scanner Integration (Rebuilt in 2.3)
Connect straight to the scanner — no third-party utility in between.
- **WIA 2.0** and **TWAIN** drivers on Windows, plus **eSCL / AirScan** for network scanners.
- **Capability-aware dialog** — DPI, paper, colour, feeder and duplex choices come from what the device actually reports.
- **Flatbed, ADF and Duplex** sources; multi-page batches are captured in one job, with duplex pages arriving front/back in order.
- **Auto / A4 / A5 / A6 / B5 / Letter / Legal / Executive** paper sizes, portrait or landscape.
- **75 – 1200 DPI**; **Color**, **Grayscale** and **Black & White** capture; JPEG or PNG output.
- **Exact page geometry** — an A5 page at 300 DPI arrives as **1,748 × 2,480 px**, clamped to the scan area, never upscaled and never padded with a strip of the desk. Choosing a paper size also skips the second auto-crop pass.
- **Real error messages** — empty feeder, paper jam, cover open, warming up, busy and offline are reported instead of being retried into a timeout. If the driver rejects feeder/duplex *settings*, the app retries once on the flatbed and tells you.
- **Cancel a running scan** without closing the window.
- **Scrollable multi-page preview** before adding pages to the document.
- Scanner choice and last-used settings are remembered between sessions.
- **Diagnostics log** at `%LOCALAPPDATA%\AjyalScanner\scanner-diagnostics.log` for driver-level support.

### 📱 Wireless Intake (New in 2.3)
Get pages into the document without a cable — and without the internet.
- **Phone intake over local Wi-Fi:** two QR codes — one joins the phone to the network, one opens a small upload page. Works on a normal LAN or on the PC's own hotspot.
- Photos sent from the phone land in the workspace already imported as pages.
- Multiple network addresses are offered (hotspot first), uploads use a secret per-session path, and file sizes are limited.
- **Bluetooth intake:** the Windows receive-file wizard plus a folder watcher; received images are imported automatically. Choose your own receive folder or use the Windows default.
- **Nothing leaves your local network.**

### 🖨️ Printing with Preview (New in 2.3)
- **Live print preview** of every sheet as it will come out — a scrollable page stack.
- Choose **printer, copies, orientation** (driver / auto / portrait / landscape), **colour**, **paper size**, **scale** (50–200%), **pages per sheet** (1, 2, 4, 6, 9, 16) and **two-sided** printing (off / long edge / short edge).
- Print the **current page**, **all pages**, or only a **selection** from Organize Pages.
- Pages always print in document order.

### 📑 Advanced Document Organization (Organize Pages)
A dedicated full-grid page manager for large documents.
- **Rearrange** pages with drag-and-drop and a live insertion indicator.
- **Multi-select** with Ctrl+Click and Shift+Click.
- **Rotate**, **delete**, and **export** selected pages only.
- **Export** a selection to images or one multi-page PDF.
- Send selected pages straight to **print**.
- **Zoom slider** for thumbnail density — remembers your preference.
- Double-click any page to open it in the main editor.

### ☁️ Premium Cloud AI Processing (Optional)
Cloud enhancement for genuinely difficult documents — off by default.
- Supported providers: **Replicate**, **Hugging Face** and **ClipDrop**.
- Configure your own **model** and **API key**.
- Send **full-resolution** images when quality matters more than bandwidth.
- **One-time privacy consent**, revoked automatically if you change provider or key.
- **Automatic local fallback** if the cloud request fails.

### 🖼️ Universal Image Format Support
Import without conversion — **HEIC / HEIF / AVIF** from modern phones, plus **JPG, JPEG, PNG, WebP, BMP, TIFF, TIF, GIF, ICO, JP2, J2K, PPM, PGM, PBM, PNM, TGA, DIB**, and full **multi-page PDF**.
- Automatic EXIF photo-orientation correction.
- PDF pages are rasterised for editing and can be re-exported as a new PDF.

### 🔍 Precise Edge Detection
Multi-pass boundary detection with adaptive thresholding and morphological gradients — reliable on noisy, cluttered or low-contrast surfaces. When an explicit paper size is used, the exact page is kept instead.

### 🧲 Magnetic Snap Crop & Auto-Deskew
- **Smart corner snapping** locks onto document edges while dragging.
- **Full 90° rotations** with corner coordinates carried along.
- **Fixed aspect-ratio templates** — A4, US Letter, ID / Business Card, Square — with an independent **Flip / Unflip** toggle.
- Apply an aspect ratio to the **current page** or **all pages**.
- **Perspective correction** for angled captures.

### ☀️ Automatic Shadow Removal
Top-hat and black-hat morphology lift finger, hand and camera shadows without halos or bleached text.

### 🎨 Seven Enhancement Modes
| Mode | Best for |
|------|----------|
| **Magic Color** | Everyday documents — natural colour with balanced contrast |
| **Preserve Colors** | Geometry fixed while the original tone is kept |
| **Original** | Crop and deskew only, with no colour changes |
| **B&W Adaptive** | Crisp black-and-white text |
| **Sauvola Adaptive** | Faded prints, aged paper and low-contrast text |
| **Ultra White Pro** | Clean white backgrounds with subtle colour retention |
| **Ultra Magic White** | Aggressive scan look — pure white paper, deep black ink |

Fine-tune **contrast, brightness, text sharpening, denoise, block size and threshold**, or save the whole combination as an **unlimited preset** and reapply it to any batch.

### 🚀 High-Speed PDF Export
- Import PDF pages and export a collection as one crystal-clear PDF.
- Lossless PNG or high-quality JPEG inside the PDF, with compact file sizes.
- Export only the pages selected in Organize Pages.
- Save individual pages as PNG or JPEG at full resolution.

### 📋 Easy Import Workflow
- **Drag & drop** images and PDFs directly into the workspace.
- **"Open with" support** — files passed from Windows Explorer are ingested on launch.
- **Single-instance hand-off** — opening another file adds it to the running app instead of launching a second window.
- Imported pages can be **auto-cropped** on arrival, or left untouched from Settings.

### ⚙️ Custom Configuration & Presets
- Save processing combinations as reusable presets.
- Set your favourite settings as the defaults for every new page.
- **One-click factory reset** to restore original settings.

### 👤 Account Management
- **Sign in with Google**.
- **Device-bound licensing**; manage and unlink linked devices.
- Redeem activation keys directly inside Settings.
- Live licence status — expiry date, days remaining, active/expired.
- Clean **log out** that removes activation data from this device.
- Keeps working offline with a securely cached licence.

### 🔄 Built-in Auto-Updater
- Checks GitHub Releases on demand.
- Shows **release notes** before downloading.
- **Background download** with progress, then **silent installation** and relaunch.

### 🔐 Security & Integrity
- **Cryptographically signed licences** — forged or tampered tokens are rejected at startup.
- **Device-bound activation** — licences are issued by the licensing server, not generated by the client.
- The local service is bound to `127.0.0.1` and requires a **per-launch token** read from a user-private file; other programs and web pages receive `401`.
- Your Wi-Fi password and cloud API key are never returned to the app window.

### ⌨️ Keyboard Shortcuts
| Shortcut | Action |
|----------|--------|
| `←` / `→` | Previous / next page |
| `↑` / `↓` | Move page up / down |
| `R` / `L` | Rotate 90° CW / CCW |
| `Del` | Remove current page |
| `Esc` | Fit view / reset zoom |
| `Enter` | Apply crop & rotation |
| `Ctrl+S` | Save current page |
| `Ctrl+H` / `Ctrl+P` | Print current page |
| `Ctrl+O` | Open Organize Pages |

---

## 🛠️ What's New in 2.3.0

- **Desktop shell rebuilt** on Tauri 2 with a local FastAPI engine; the UI paints while the backend starts.
- **New scanner engine** with WIA 2.0, TWAIN and eSCL backends, capability negotiation, ADF/duplex batches, job cancellation and a diagnostics log.
- **Wireless intake** from phones over local Wi-Fi and from Bluetooth-received files.
- **Print preview** with paper, orientation, scale, N-up, duplex, colour and copies — plus printing a selection.
- **Scanner preview is now a scrollable page stack**, matching the print preview.
- **Paper-bound accuracy fixed** — A5 scans no longer lose edges or carry background; explicit paper sizes are imported exactly.
- **Feeder errors surface immediately**; a failed batch is not silently rescanned from the glass.
- **Legacy scan fallback removed** — the app can no longer fall back to scanning the first Windows device with the wrong settings.
- **Cached preview proxies keep page thumbnails and print previews responsive** on large documents.
- **The scanner list explains itself** when a backend is missing (no TWAIN DSM, no eSCL device, and so on).

---

## 💻 System Requirements

| | |
|---|---|
| **Operating System** | Windows 10 / Windows 11 (64-bit) |
| **Installation** | Standalone setup (`.exe` installer) |
| **Scanner** | Any scanner with a WIA, TWAIN or eSCL driver installed |
| **Internet** | Optional — only for Cloud AI, updates and online licence refresh |
| **Bluetooth intake** | Optional; requires a Bluetooth adapter and Windows' receive-file support |

---

## 🚀 Download

📥 **[Download Latest Release](https://github.com/ajyal130s/scanner/releases/latest)**

---

## 📞 Technical Support / الدعم التقني

📧 **Email:** [ajyalsupport@gmail.com](mailto:ajyalsupport@gmail.com)

💬 **Telegram Support Bot:** [t.me/ajyal_support_bot](https://t.me/ajyal_support_bot)

👥 **Community:** [t.me/ajyal_s](https://t.me/ajyal_s)

---

## 📜 Copyright & License

**© 2024–2026 Ajyal Stationery & Copy Center. All Rights Reserved.**

Ajyal Scanner is proprietary software. Unauthorized copying, modification, distribution, reverse engineering, decompilation, or resale of this software — in whole or in part — is strictly prohibited without prior written permission from the author (Ajyal Stationery & Copy Center).

This software is licensed, not sold. Your use is governed by the terms of the [Ajyal End-User License Agreement.](./EULA.md)

For licensing, commercial use, or partnership inquiries: **ajyalsupport@gmail.com**

---

<p align="center">
  <sub>© Ajyal Stationery & Copy Center — Built with precision for professionals who demand the best from their documents.</sub><br>
  <sub>All Rights Reserved © 2024–2026 Ajyal Stationery & Copy Center.</sub>
</p>
