# 🎬 Stickman AI Video Production Studio 2.2

[![SHARV Demo](https://img.shields.io/badge/SHARV_Demo_Page-View_Full_Info-F5C64C?style=for-the-badge)](https://sharv-systems.web.app/demos/stickman-ai-video-studio)
[![Format](https://img.shields.io/badge/Format-1080x1920_9%3A16-0878F9?style=for-the-badge)](https://youtube.com)
[![FPS](https://img.shields.io/badge/FPS-30_FPS-27C9F5?style=for-the-badge)](https://youtube.com)
[![Voice](https://img.shields.io/badge/TTS-Sarvam_AI_+_Edge--TTS-F97316?style=for-the-badge)](https://youtube.com)
[![QC](https://img.shields.io/badge/Quality_Control-Automated_Scorecard-22C55E?style=for-the-badge)](#6-%EF%B8%8F-automatic-quality-control-engine-srcquality_controlpy)

> **Flagship Vibe Editing & Automated Video Studio under [SHARV SYSTEMS](https://sharv-systems.web.app).**
>
> **Raj Everyway Study — Stickman AI Video Studio 2.2** is a fully automated, end-to-end AI video studio designed specifically for high-retention Hindi YouTube Shorts (1080×1920, 30 FPS).

Unlike ordinary AI slideshow generators that output random morphed faces or abstract pulsing orbs, this studio guarantees that an **articulated, consistent Stickman character remains the main protagonist in 100% of scenes from Frame 0 to the finish**.

---

## 🌟 Core Pillars & Architectural Highlights

### 1. 🕺 Permanent Stickman Character Engine (`src/stickman_engine.py`)
- **100% Anatomical & Identity Continuity**: Mathematical vector rig with calibrated proportions (head, spine, articulated 2-segment arms and legs).
- **Fluid Micro-Animations**: Breathing bob, periodic 2.8s eye blinks, audio-synced speaking mouth, and expressive eyebrows.
- **11 Expressive Poses**: `EXPLAINING`, `POINTING_RIGHT`, `POINTING_LEFT`, `POINTING_UP`, `THINKING`, `SHOCKED`, `TALKING`, `CELEBRATING`, `WORRIED`, `WALKING`, `INTERACTING_SCREEN`.
- **6 Scene Props & 3 Visual Styles**: `screen`, `laptop`, `lightbulb`, `warning`, `books`, `bell` across *Modern Beanie Zeke*, *Classic Minimalist*, and *Cyber Neon*.

### 2. 📋 5-Stage Storyboard Director (`src/storyboard_director.py`)
1. **Golden Hook (0–5s)** — High-curiosity paradox / shocker.
2. **Disrupt Assumptions (5–12s)** — Shatters popular myths.
3. **Unveil Insider Secrets (12–25s)** — Reveals technical logic.
4. **Ultimate Truth (25–40s)** — Actionable solution.
5. **Elevation & CTA (40–50s)** — Subscribe prompt with visual pacing changes every 2–4 seconds.

### 3. 🎨 Multi-Mode Visual Environments (`src/visual_engine.py`)
- **Full-Motion Cyberpunk**: 3D Neural Tunnel, IDE Terminal Editor, Matrix Rain, Sonar Outro.
- **AI Photorealistic Scenes**: Pollinations.ai artwork with Ken Burns Pan/Zoom.
- **Sketch Notes Mode** & **Hybrid Pro** with dark Cyber HUD telemetry and audio spectrum overlay.

### 4. 🎙️ Dual-Engine Hindi Voiceover (`src/voice_gen.py`)
- **Sarvam AI (Bulbul v3)** with automatic sentence chunking (<400 chars) and seamless WAV stitching.
- **Microsoft Edge-TTS** free neural Hindi voices (`edge_madhur`, `edge_swara`, `edge_neerja`, `edge_prabhat`).

### 5. ✨ MoneyPrinter Bouncy Subtitles (`src/subtitle_gen.py`)
- High-contrast Devanagari Hindi text with Neon Yellow (`#FFE600`) / Cyan (`#00F5FF`) active-word highlights, spring-bounce pop animation, and `.srt` export.

### 6. 🛡️ Automatic Quality Control Engine (`src/quality_control.py`)
- 4-layer audit (Technical 1080×1920/30 FPS, Visual freeze/Stickman check, Audio loudness/clipping, Advertiser-friendly compliance) exporting `quality_report.md` (0–100 score).

### 7. ⚡ Multi-Tool Video Production Toolchain
- **MoviePy** primary compositor + **Remotion (`render/remotion/`)** headless React rendering + **FFmpeg (`src/ffmpeg_manager.py`)** + **Auto-Editor (`src/auto_editor_manager.py`)** + **Unified Diagnostics (`src/media_tool_manager.py`)**.

---

## 📦 The 7 Production Deliverables (`output/{project_title}/`)

1. `final_video.mp4` — Ready-to-publish 1080×1920 30 FPS MP4.
2. `thumbnail.png` — High-CTR portrait thumbnail.
3. `script.txt` — Full Hindi script breakdown.
4. `storyboard.json` — Scene-by-scene cinematography & choreography plan.
5. `subtitles.srt` — Standard YouTube SRT subtitle track.
6. `metadata.json` — YouTube Title, Description, Tags, Hashtags & SEO score.
7. `quality_report.md` — Complete QC audit scorecard.

---

## ⚡ How to Run

### Interactive Web Studio (Recommended)
Double-click `run_ui.bat` or run:
```powershell
.\.venv\Scripts\python.exe web_app.py
```
Open `http://127.0.0.1:8000` in your browser.

### Command Line (CLI) 1-Click Automation
```powershell
.\.venv\Scripts\python.exe main.py --prompt "भारत में AI का भविष्य"
.\.venv\Scripts\python.exe main.py --prompt "Top 3 Student AI Tools" --speaker edge_madhur --style motion --stickman-style modern_beanie
```

---

## 📂 Project Directory Structure

```text
Stickman-AI-Video-Studio/
├── web_app.py                 # FastAPI Web Application & Studio Server
├── main.py                    # Master CLI Pipeline Orchestrator
├── config.py                  # Global Configuration & Settings
├── run_ui.bat / run_cli.bat   # 1-Click Launchers
├── requirements.txt           # Python Dependencies
├── web/                       # Cyberpunk Frontend (index.html, style.css, app.js)
├── src/                       # Stickman rig, storyboard, video/visual/voice/QC engines
├── render/remotion/           # Headless React Remotion renderer
├── output/                    # Production Bundles (MP4, PNG, SRT, JSON, QC)
└── ARCHITECTURE.md · INSTALLATION.md · INTEGRATION_REPORT.md · CHANGELOG.md
```

---

<p align="center">
  Developed with ❤️ for <strong>Raj Everyway Study</strong> · Part of the <a href="https://sharv-systems.web.app">SHARV SYSTEMS</a> Ecosystem · <a href="https://sharv-systems.web.app/demos/stickman-ai-video-studio">Open Demo Page</a>
</p>
