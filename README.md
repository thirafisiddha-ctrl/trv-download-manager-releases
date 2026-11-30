<p align="center">
  <img src="assets/readme/icon.webp" alt="TRV Download Manager" width="88" />
</p>

<h1 align="center">TRV Download Manager</h1>

<p align="center">
  Fast. Smart. Reliable. — Multi-Connection Downloads, Video &amp; Stream Extractor, Torrent Client &amp; Browser Extension<br />
  <sub>by <b>Thirafi Siddha</b></sub>
</p>

<p align="center">
  <img src="assets/readme/status-pills.svg" alt="v1.1.2 • Windows x64 • Auto-Update • Chrome / Edge / Brave • Self-Contained" />
</p>

<p align="center">
  <a href="https://github.com/thirafisiddha-ctrl/trv-download-manager-releases/releases">
    <img src="assets/readme/download-btn.svg" alt="Download Installer Windows (.exe)" width="420" />
  </a>
</p>

<p align="center">
  <sub>
    <a href="https://github.com/thirafisiddha-ctrl/trv-download-manager-releases/releases/latest">Changelog &amp; All Releases</a>
    &nbsp;&nbsp;·&nbsp;&nbsp;
    <a href="https://thirafisiddha.netlify.app/#app/download-manager">Website &amp; Gallery</a>
    &nbsp;&nbsp;·&nbsp;&nbsp;
    <a href="https://github.com/thirafisiddha-ctrl/trv-download-manager-releases/issues">Report a Bug</a>
  </sub>
</p>

---

<p align="center">
  <img src="assets/readme/youtube-button.webp" alt="TRV Download Manager — One-click Download Video button on browser player" width="680" />
</p>

<p align="center">
  <sub>🚀 <b>Zero-Friction Capture:</b> A floating <b>"Download video"</b> button appears directly on YouTube, Instagram, Facebook, TikTok &amp; 1000+ sites.</sub>
</p>

---

## ✨ Feature Overview

- **Multi-Connection Accelerated Downloads:** Splits large files into parallel HTTP segments with full pause, resume, and retry support.
- **One-Click Browser Extension (MV3):** Automatically detects video, audio, and HLS/DASH streams while you browse, filters out ad segments, and injects a floating download button right on the media player.
- **YouTube & Social Media Extractor:** Downloads up to **4K 2160p** with smart codec selection (**H.264 + AAC** for instant playback and video-editor compatibility), Shorts support, and automatic `yt-dlp` fallback.
- **HLS / DASH Stream Repair & Remuxing:** Captures live or segmented streams and automatically repairs/remuxes them via bundled **FFmpeg** into MP4, MKV, MOV, WebM, AVI, or MP3/M4A.
- **Built-In Torrent & Magnet Client:** Open `.torrent` files or `magnet:` links directly in the app, pick specific files inside a torrent, and control seeding and bandwidth limits.
- **Drag-and-Drop to Video Editors:** Drag any completed download straight out of the list into **Adobe Premiere Pro, DaVinci Resolve, After Effects**, or Windows Explorer.
- **Smart Organisation & Privacy:** Auto-sorts downloads into colour-coded categories, routes each category to its own folder/drive, and locks the **Private** category behind a **4-digit PIN**.
- **Auto-Update:** Silently checks for new releases in the background and updates with one click — no manual re-downloading needed.

---

## 📸 Screenshots

<p align="center">
  <img src="assets/readme/main.webp" alt="Main Window — Downloads, Categories & Bandwidth Modes" width="680" />
  <br />
  <sub><b>Main Window</b> — Fluent UI with Windows 11 Mica backdrop, category sidebar, search, and Snail / Medium / Turbo bandwidth modes.</sub>
</p>

<br />

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/readme/download-info.webp" alt="Download File Info Dialog" width="100%" />
      <br />
      <sub><b>Download Prompt</b> — Rename, pick quality, convert format &amp; choose destination folder (with Always Save option).</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/readme/progress.webp" alt="Live Download Progress Window" width="100%" />
      <br />
      <sub><b>Live Progress Window</b> — Real-time transfer speed, ETA, downloaded size &amp; quick pause/resume controls.</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/readme/quality.webp" alt="Quality & Format Picker" width="100%" />
      <br />
      <sub><b>Quality Picker</b> — Choose resolution and audio tracks from 90p up to 2160p 4K.</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/readme/convert.webp" alt="Format Converter" width="100%" />
      <br />
      <sub><b>Built-in Converter</b> — Convert and remux media into MP4, MKV, MOV, WebM, or AVI automatically.</sub>
    </td>
  </tr>
</table>

---

## 🚀 Detailed Features

### 🌐 Browser Integration — Zero Friction
- **Native Messaging API** (Chrome, Edge, Brave, Chromium): communicates over a secure local pipe with **no open network ports** and no cloud relay.
- **Auto-Capture Rules:** Take over every browser download or only specific file extensions.
- **Site Exclusions:** Keep domains like `*.update.microsoft.com` bypassing the manager automatically.

### 🎬 Video & Audio Extraction
- Powered by **YoutubeExplode**, bundled **yt-dlp**, and bundled **FFmpeg**.
- Supports **YouTube (including Shorts), Instagram, Facebook, TikTok, Twitch, Vimeo, Reddit**, and 1000+ sites.
- Automatic English & Indonesian subtitle track fetching when available.
- Prefers **H.264 + AAC** so exported files never suffer from silent audio in Windows Media Player or video editors.

### ⚡ Fast Transfers & Queue Scheduling
- **Bandwidth Modes:** Toggle **Snail / Medium / Turbo** from the bottom bar, or set an exact KB/s speed limit in Settings.
- **Off-Peak Scheduler:** Set daily **Start** and **Pause** times for the queue, with optional **Shutdown** or **Sleep** when all downloads complete.
- **Refresh Download Address:** Re-link an expired URL without losing already-downloaded progress.

### 🔒 Security & Privacy
- **Private Category 4-Digit PIN Lock:** Keep sensitive downloads hidden and locked whenever the app closes.
- **Executable & Double-Extension Warnings:** Prominent safety prompt before downloading `.exe`, `.bat`, `.ps1`, or deceptive filenames.
- **Windows Defender / SmartScreen Tagging:** Applies `Zone.Identifier` (Mark of the Web) so Windows scans downloaded files before execution.

---

## 📦 Installation

1. Download **`TRVDownloadManager-1.1.2-Setup.exe`** from the [**Releases page**](https://github.com/thirafisiddha-ctrl/trv-download-manager-releases/releases/latest).
2. Run the installer — **no administrator rights required** (per-user install).
3. On first launch, follow the **First-Time Setup** wizard and click **Install Extension**.
4. Done! The **Download video** overlay will appear automatically on supported media pages.

> **Self-contained:** The `.NET 10` desktop runtime, `yt-dlp`, and `FFmpeg` are bundled — nothing extra to install.

---

## 📋 Requirements

- **OS:** Windows 10 (1903+) or Windows 11 (recommended for Mica backdrop)
- **Architecture:** x64
- **Browser:** Google Chrome, Microsoft Edge, Brave, or Chromium

---

## 📄 License

Personal / non-commercial use. All rights reserved © **Thirafi Siddha**.

---

<p align="center">
  Made with ❤️ by <a href="https://thirafisiddha.netlify.app"><b>Thirafi Siddha</b></a>
</p>
