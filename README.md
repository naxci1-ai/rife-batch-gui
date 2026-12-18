# RIFE Batch (v1.4 — by naxci1)

Batch **AI frame interpolation** (15–240 fps output) for Windows, powered by
[FrameGUI](https://github.com/DaGooseYT/FrameGUI)'s VapourSynth + **RIFE v4.6**
engine, with NVIDIA NVENC hardware encoding. Installed with a standard Windows
installer into `C:\Program Files\Rife Batch`.

![screenshot](docs/screenshot.png)

## Features

- **Folder Manager — unlimited batch folders** — queue as many folders as you
  want, reorder them, remove them, and Start: they are processed one by one in
  the listed order. Each folder disappears from the queue as soon as its batch
  finishes, so a new Start only renders what is left. The queue persists
  between launches. Drag & drop adds a folder straight to the queue (works in
  the manager window too).
- **Finish alarm** — toggle the 🔔 **Audio: ON** button next to Folder
  Manager: when the whole queue has finished, a sound alarm plays.
- **Automatic output naming** — no output field to fill: every folder gets a
  `<fps>fps_done` subfolder next to it (e.g. `30fps_done`) and all rendered
  files go there
- **Folder batch or single file** — pick a folder, pick one video, or just
  **drag & drop** a file/folder onto the window
- **RIFE v4.6 interpolation** (same engine and settings as FrameGUI:
  Lanczos resize, scene-change detection threshold 0.13)
- **GPU encoding** — H.264, H.265 or **AV1** via NVENC, quality fixed at
  **CQ 15**. AV1 (RTX 40 and newer) gives the smallest files with the best
  quality-per-bit, with Spatial-AQ and full-resolution multipass enabled;
  H.265 produces smaller files with the hvc1 tag for Apple compatibility;
  H.264 is the maximum-compatibility fallback.
- **Defaults on launch** — 30 fps and **H.265 (GPU)** are pre-selected;
  AV1 (GPU) can be selected for RTX 40+ cards
- **Auto RIFE tuning** — 2K+ sources automatically use UHD mode + 8 GPU
  threads (measured **+34 %** throughput on RTX 5070 Ti at 2560×1440);
  smaller sources use 4 threads
- **Never renders blind** — resolution and frame count are read from
  VapourSynth before rendering; if they can't be read the file is skipped
  instead of producing garbage
- **Safe writes** — every file is encoded to a short temp path, validated
  (frame count, audio) and only then moved to the output folder
- **Resume** — already-rendered files are skipped automatically; files with
  broken/short outputs are detected and re-rendered; failed files can be
  retried by pressing Start again
- **Pause / Resume** (suspends the running processes) and **Stop**
- **Live stats** — total / done / remaining, average speed (fps),
  ETA and estimated finish clock time
- **Two time-based progress bars** — overall and current file, driven by the
  encoder's own `time=` progress (always accurate, no guesswork)
- **Live log** with scrollbar; scroll position is kept while new lines arrive
- **`batch_list.txt`** written into the output folder — `DONE` / `TO PROCESS`
  / `FAILED` sections, updated after every file
- **FFmpeg included** — the installer bundles a NVENC-enabled `ffmpeg.exe`,
  no separate download needed
- **Portable paths** — FrameGUI location is auto-detected for any Windows
  username and can be changed in the UI

## Requirements

- Windows 10/11
- **NVIDIA GPU** with NVENC (H.264/HEVC) — e.g. RTX series
- **[FrameGUI](https://github.com/DaGooseYT/FrameGUI) must be installed on
  the system** — it provides `vspipe.exe`, the RIFE v4.6 models and the
  VapourSynth plugins that do the actual interpolation. The app
  auto-detects FrameGUI in its standard install locations (`%LOCALAPPDATA%
  \Programs\FrameGUI`, `C:\Program Files\FrameGUI`, etc.) and the path can
  be changed in the app's UI if needed.
- FFmpeg: **bundled with the installer** — nothing to install.

> Without FrameGUI the app cannot render — install it first from
> [github.com/DaGooseYT/FrameGUI](https://github.com/DaGooseYT/FrameGUI).

## Download & Install

1. Download `RifeBatch_Setup_v1.4.exe` from the
   [Releases](https://github.com/naxci1-ai/rife-batch-gui/releases) page.
2. (Optional) verify integrity — SHA-256:
   ```
   b5b6e5cb853ee1afcd6dc7aa095c9d6217cf2179414e1120a0538b04b2491497
   ```
3. Run the installer. Windows SmartScreen may show a warning for unsigned
   installers — click **More info → Run anyway**.
4. Follow the wizard: it installs to `C:\Program Files\Rife Batch`,
   creates a Start-menu shortcut and an optional desktop icon.
5. Uninstall anytime from Windows Settings → Apps (everything is removed
   cleanly, including the bundled FFmpeg).

## Usage

1. Start the app from the Start menu ("Rife Batch") or the desktop icon.
2. **FrameGUI row** — the detected FrameGUI path is shown; change it with
   Browse if FrameGUI is somewhere else.
3. **Folders — Folder Manager…** — add every folder you want to render
   (Add button, or just drag & drop folders onto the main window). In the
   manager you can **Add / Remove / Clear**, and reorder with **Up / Down**;
   Start processes the folders **in the listed order**, top to bottom. The
   queue is remembered between launches. For a one-off run you can instead
   just pick a **Source** folder or a single video file (or drop a file).
4. **Settings**
   - *Output FPS* — 15–240 (integer standard rates, default **30**)
   - *Video codec* — H.264 (GPU), H.265 (GPU) or AV1 (GPU), default
     **H.265 (GPU)**
5. Press **Start**.
   - Every queued folder automatically gets a **`<fps>fps_done`** subfolder
     (e.g. `30fps_done` for 30 fps) and all outputs are placed there.
   - **Pause** suspends the running encode; **Stop** cancels the current
     file (finished files are kept).
   - If anything fails, press **Start** again — finished files are skipped,
     broken ones are re-rendered.

Every output is named `<source name>-<fps>.mp4` inside its folder's
`<fps>fps_done` subfolder.

### batch_list.txt

Written into the output folder at batch start and updated after every file:

```
RIFE Batch v1.2 (by naxci1) — 2026-09-22 19:17:17
Source  : F:\video\...\Rhea edildi
Output  : F:\video\...\30fps_done
Settings: 30 fps | H.265 (GPU) (CQ 15)

=== DONE (66) ===
...
=== TO PROCESS (37) ===
...
=== FAILED (2) ===
...
```

## How it works

```
source.mp4 → vspipe (VapourSynth: LWLibavSource → Lanczos RGBS → SCDetect
             0.13 → RIFE v4.6 ×fps, scene-aware) → raw frames →
             ffmpeg NVENC (CQ 15, audio stream-copied) → validate → move
```

- Per-file resolution and frame count are read with `vspipe -i` before
  rendering — the render never runs with a guessed geometry.
- Output frame count is verified after encoding; short/failed files are
  deleted and marked for retry.
- Scene-change detection stops RIFE from interpolating across cuts
  (same as FrameGUI).

## Measured performance (RTX 5070 Ti)

| Source | Speed |
|---|---|
| 2556×1924 (2.5K) | ~30–34 fps output |
| 2560×1440 (2K, UHD mode + 8 threads) | ~41 fps output |

## License

- **RIFE Batch** is distributed under the **MIT license**.
- The bundled **FFmpeg** is licensed under **GPLv3** — see
  [installer/FFMPEG-NOTICE.txt](installer/FFMPEG-NOTICE.txt).
- **FrameGUI** is a separate application by DaGoose — install and use it
  under its own license.
- RIFE v4.6 is executed through FrameGUI's engine; this tool is not
  affiliated with the RIFE or FrameGUI authors.
