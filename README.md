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

## Building

Requirements: Flutter SDK `^3.11.0`, and for Windows builds a C++ desktop
toolchain (Visual Studio Build Tools) plus CMake for the FFI plugins.

```bash
flutter pub get
flutter run -d windows          # debug
flutter run -d windows --release
```

The native FFI plugins (`unrar_ffi`, `seven_zip_ffi`, `tesseract_ffi`,
`paddleocr_ffi`, `ctranslate2_ffi`) ship prebuilt binaries; to rebuild them:

```powershell
scripts/build_ffi_dlls.ps1
scripts/build_paddleocr_dll.ps1
```

Two published plugins are vendored under `vendor/` because upstream is
patched (wired via `dependency_overrides` in `pubspec.yaml` — no manual
steps needed on a fresh clone):

- `vendor/flutter_avif_android` — 3.1.0 ships a duplicate
  `FlutterAvifPlugin` (.java + .kt → "Redeclaration"); the vendored copy
  has the .java stub deleted.
- `vendor/flutter_tts` — 4.2.5 + a Windows patch adding
  `getCurrentVoice` to the WinRT and SAPI engine paths (the voice
  picker's checkmark needs it; without the patch it degrades
  gracefully to no checkmark).

### Cloud library OAuth (optional)

Google Drive, Dropbox and OneDrive sources need OAuth app credentials
(they are deliberately not committed), supplied either at runtime or at
build time — a runtime-entered override wins over build-time values:

- **At runtime** — works with zero build-time setup: unconfigured
  providers stay listed in the remote-library picker with a "credentials
  required" hint, and their config screen opens on a form where the user
  pastes their own OAuth app credentials (client ID, optional secret and
  redirect URI), persisted in secure storage and editable afterwards.
- **At build time** (developer convenience) — pass the client IDs with
  `--dart-define`:

  ```bash
  flutter run -d windows \
    --dart-define=GOOGLE_DRIVE_CLIENT_ID=your_id.apps.googleusercontent.com \
    --dart-define=DROPBOX_APP_KEY=your_app_key \
    --dart-define=ONEDRIVE_CLIENT_ID=your_azure_app_id
  ```

Registering your own app: a "Desktop app" OAuth2 client in Google Cloud
Console, a "Scoped" access app in the Dropbox console, or a "Mobile and
desktop" registration in Azure Portal. Desktop auth uses a loopback
redirect on an ephemeral port (`http://127.0.0.1:*/callback`, RFC 8252),
which the app registration must allow. All three providers use PKCE —
no client secret is required or embedded.

### On-demand runtime data

OCR language data (tessdata_best), PaddleOCR models and ML Kit models are
downloaded on demand into the app-support directory — nothing is bundled.

## Testing

```bash
flutter analyze --no-pub        # static analysis
flutter test                    # test suite (~219 files)
```

## Project layout

- `lib/` — app code (`core/` services + data, `features/` UI)
- `unrar_ffi`, `seven_zip_ffi`, `tesseract_ffi`, `paddleocr_ffi`,
  `ctranslate2_ffi` — local FFI plugins (native + Dart)
- `packages/` — vendored/forked Flutter packages
- `vendor/` — published plugins vendored with local patches
  (see Building)
- `assets/` — epub.js reader shell, fonts, bundled 7-Zip binaries
- `scripts/` — native DLL build scripts

## Legal

- License: [GNU AGPL v3.0](LICENSE) — covers BiblioDeckY-authored code.
  Bundled third-party components keep their own licenses (see below).
- Trademarks: the "BiblioDeckY" name, logo and brand assets
  (`assets/brand/`, app icons) are NOT licensed under the AGPL — all
  rights reserved. Forks must distribute under their own name/branding.
- Third-party components and their licenses: [THIRD-PARTY-NOTICES](THIRD-PARTY-NOTICES)
- Metadata scraping features are intended for personal, private use on
  libraries you own; respect the source sites' terms of service.
