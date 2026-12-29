# AnimRender Studio (Android)

Fast, smooth, hardware-accelerated Android app to render **HTML5** (`.html`) and **Python** (`.py` via Chaquopy with NumPy, Pillow, Matplotlib) animations into **MP4** and **MKV** videos—with optional **audio tracks**, **visual files** (script assets or direct video overlays), and one-tap **Download to Device**.

## Why It Renders Very Fast
1. **Zero-Disk-I/O Raw Frame Piping**: Streams raw RGBA frames directly over a local Unix named pipe (`FastFramePipe`) into FFmpeg—eliminating thousands of slow PNG disk writes.
2. **Hardware MediaCodec Encoding**: Uses `h264_mediacodec` on your phone's hardware video encoder by default (with an instant `libx264 -preset ultrafast` fallback).
3. **Deterministic HTML5 Fast-Forward Clock**: Overrides `requestAnimationFrame`, `performance.now()`, `Date.now()`, and CSS animations so WebView steps frames as fast as the GPU renders them instead of waiting for real-time playback.
4. **Parallel Multi-Core Python Rendering**: Prefetches Python frames across CPU cores with `ThreadPoolExecutor` while the hardware encoder encodes simultaneously.
5. **Glitch-Free Background Service**: Heavy rendering runs off the UI thread inside `RenderForegroundService` with a `WakeLock`, keeping the Material 3 Compose UI locked at 60/120 FPS.

## How to Build the APK

### Option A: Build an APK Directly from Your Phone (No PC Needed — GitHub Actions)
1. Create a free GitHub repository and upload the contents of this `AnimRenderStudio` folder.
2. Open the **Actions** tab on GitHub and run **Build Android APK** (already configured in `.github/workflows/build-apk.yml`).
3. Wait ~4 minutes, then download the **`AnimRenderStudio-debug-apk`** artifact and install `app-debug.apk` on your Android device.

### Option B: Build Locally in Android Studio
1. Open the `AnimRenderStudio` folder in **Android Studio Ladybug (2024.2+)** with **JDK 17** and **Python 3.11** installed.
2. Let Gradle sync (downloads Compose, Media3, Chaquopy 17.2.0 wheels, and 16KB-compliant FFmpeg-Kit 6.1.5).
3. Connect your Android device (API 26+) and click **Run** or **Build → Build APK(s)**.

## Writing Fast Python Animation Scripts
Define a `render_frame` function returning a NumPy RGB/RGBA array or `PIL.Image` (standard Matplotlib `FuncAnimation` is also supported):

```python
import numpy as np

def render_frame(frame_idx, total_frames, width, height, assets):
    # `assets` maps any uploaded visual filename -> absolute path
    t = frame_idx / max(1, total_frames)
    frame = np.zeros((height, width, 4), dtype=np.uint8)
    frame[..., 0] = int(255 * t)
    frame[..., 2] = 200
    frame[..., 3] = 255
    return frame
```
