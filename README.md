# AnimRender Studio

A fast, hardware-accelerated Android app for rendering **HTML5 (`.html`)** and **Python (`.py`)** animation files into **MP4** and **MKV** videos directly on your phone—complete with audio mixing, visual asset overlays (`.png`, `.jpg`, `.webp`, `.mp4`, `.json`), live preview, and one-tap device downloads.

[[https://img.shields.io/badge/Download-Latest%20APK-38BDF8?style=for-the-badge&logo=android&logoColor=white]](https://github.com/shaniram/AnimRenderStudio/releases/latest)

## Features

- **HTML5 & Python Animation Engines:** Render HTML5 Canvas/CSS/SVG/JS animations (with deterministic virtual-clock stepping) or Python 3.11 scripts powered by embedded NumPy, Pillow, and Matplotlib (Chaquopy).
- **Hardware-Accelerated Fast Rendering:** Uses Android's native `MediaCodec` (`Surface` input) + `MediaMuxer` for fast H.264 hardware encoding and instant FFmpeg stream-copy muxing.
- **MP4 & MKV Export:** Supports Shorts (`1080×1920`, `720×1280`), Landscape (`1920×1080`, `1280×720`), and Square (`1080×1080`) at 24, 30, or 60 FPS for up to **10 minutes**.
- **Visual Files & Overlays:** Attach PNG, JPG, WebP, MP4, or JSON (Lottie/scene data) files as script assets or direct on-canvas overlays.
- **Audio Track Mixing:** Add MP3, WAV, AAC, or M4A audio with volume control, fade-out, and loop-to-fit.
- **Live Preview & Built-in Player:** Preview HTML animations live or scrub Python frames before rendering, then watch, share, or download finished videos directly to `Downloads/AnimRenderStudio`.
- **Smooth Material 3 Dark UI:** Background Foreground Service rendering keeps the UI responsive and prevents OS interruptions.

## Screenshots

<p align="center">
  <img src="screenshots/studio.jpg" width="240" alt="Studio Screen" />
  <img src="screenshots/preview.jpg" width="240" alt="Live Preview" />
  <img src="screenshots/renders.jpg" width="240" alt="Renders Library" />
</p>

## Download & Install

1. Open the **[Latest Release](https://github.com/shaniram/AnimRenderStudio/releases/latest)** page.
2. Download the **`.apk`** file under **Assets**.
3. Tap the downloaded APK on your Android device (Android 8.0 / API 26+) and allow **Install unknown apps** if prompted.

## Tech Stack

- **UI:** Kotlin, Jetpack Compose, Material 3
- **Python Runtime:** Chaquopy 17.2.0 (Python 3.11 + NumPy, Pillow, Matplotlib)
- **Video & Audio:** Android `MediaCodec` / `MediaMuxer`, FFmpeg-Kit (16KB-compliant), Media3 ExoPlayer
