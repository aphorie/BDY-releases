# BiblioDeckY (BDY)

A comic, manga and book reader with library management — built with Flutter.

Reads CBZ, CBR, CB7, CBT, PDF and EPUB; plays M4B and split-MP3
audiobooks; manages multiple local and remote libraries; and layers on
OCR, machine translation and text-to-speech.

## Features

- **Library management** — comic, EPUB, audiobook and mixed libraries on
  local folders, WebDAV, SFTP, Google Drive, Dropbox and OneDrive;
  watching, incremental scanning, exclusion lists, covers and metadata.
- **Archive & PDF reader** — CBZ / CBR / CB7 / CBT / PDF with per-tier
  predecode, zoom-aware re-decode, magnifier, spreads, RTL and Flip3D modes.
- **EPUB reader** — epub.js (WebView2 on Windows) with generated locations,
  chapter resume, TOC drawer, TTS narration and translation overlay.
- **Audiobook player** — DRM-free audio (M4B, MP3, M4A, AAC, Ogg, Opus,
  FLAC, WAV, WMA). Single-file books use embedded chapter marks; a folder
  of audio files plays as one book with a chapter per file. Embedded tags
  and cover art are read via FFprobe at scan time; the player offers
  chapter navigation, playback speed, ±15 s skip, sleep timer and
  position resume.
- **Metadata** — ComicInfo.xml / OPF / CoMet / Dublin Core parsing,
  ComicInfo editing, embedded audio tags.
- **Metadata scraping** — multi-source, multi-language online scraping
  (Bedetheque & BDfugue for French, comics.org/GCD for English,
  comicguide.de for German, manhuagui.com for Chinese) by title/series
  search or pasted URL, with cover comparison, batch queues and a
  standalone mode for files outside any library. Results save as
  ComicInfo metadata and can be embedded directly into CBZ/ZIP archives.
- **CBZ converter** — repacks CBR / CB7 / CBT / ZIP / RAR / 7Z / TAR, PDFs,
  image folders and loose images into CBZ (desktop only): streamed,
  lossless (no image re-encoding), natural page ordering, optional
  ComicInfo.xml embedding; batch mode with progress, cancellation and
  delete-originals policies.
- **OCR** — PaddleOCR, Tesseract (desktop) and Google ML Kit (mobile);
  language/model data downloaded on demand, never bundled.
- **Translation** — ML Kit on-device models and CTranslate2 engines.
- **TTS** — flutter_tts narration with position sync and progress
  persistence; EPUB / PDF / FB2 / TXT can also play as TTS-narrated books
  in the audiobook player.
- **Multilingual UI** — 10 locales: English, French, German, Spanish,
  Italian, Portuguese (Brazil), Japanese, Korean, and Simplified +
  Traditional Chinese.
- **Cross-platform** — Windows (primary), with Android, iOS, macOS and Linux
  scaffolds.

### Cloud library OAuth (optional)

Google Drive, Dropbox and OneDrive sources need OAuth app credentials
(they are deliberately not committed), supplied either at runtime or at
build time — a runtime-entered override wins over build-time values:

- **At runtime** — works with zero build-time setup: unconfigured
  providers stay listed in the remote-library picker with a "credentials
  required" hint, and their config screen opens on a form where the user
  pastes their own OAuth app credentials (client ID, optional secret and
  redirect URI), persisted in secure storage and editable afterwards.

### On-demand runtime data

OCR language data (tessdata_best), PaddleOCR models and ML Kit models are
downloaded on demand into the app-support directory — nothing is bundled.

## Legal

- License: [GNU AGPL v3.0](LICENSE) — covers BiblioDeckY-authored code.
  Bundled third-party components keep their own licenses (see below).
- Trademarks: the "BiblioDeckY" name, logo and brand assets
  (`assets/brand/`, app icons) are NOT licensed under the AGPL — all
  rights reserved. Forks must distribute under their own name/branding.
- Third-party components and their licenses: [THIRD-PARTY-NOTICES](THIRD-PARTY-NOTICES)
- Metadata scraping features are intended for personal, private use on
  libraries you own; respect the source sites' terms of service.
