# 🎵 Moises AI at Home

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-2.x-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Gradio](https://img.shields.io/badge/Gradio-4.x-FF7C00?style=flat-square&logo=gradio&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-Free%20GPU-F9AB00?style=flat-square&logo=googlecolab&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-22c55e?style=flat-square)
![Status](https://img.shields.io/badge/Status-MVP-6366f1?style=flat-square)

> An AI-powered music practice assistant that runs entirely inside Google Colab — no paid subscriptions, no local setup required.

Inspired by [Moises AI](https://moises.ai), this project brings stem separation, BPM detection, and speed-adjusted playback to any musician with a free Google account.

---

## 📸 Screenshots

> **Upload & Controls**

<!-- Add screenshot of input panel here -->
![Input Panel](docs/screenshots/input_panel.png)

> **Playback Dashboard**

<!-- Add screenshot of playback panel here -->
![Playback Dashboard](docs/screenshots/playback_dashboard.png)

---

## ✨ Features

| Feature | Description |
|---|---|
| 🎤 **Vocal Separation** | Isolate vocals from any track using Demucs |
| 🎸 **Instrumental Generation** | Mix drums + bass + other into a clean backing track |
| 🥁 **Drums Separation** | Extract the drum stem independently |
| 🎵 **Bass Separation** | Extract the bass stem independently |
| 🎚️ **Playback Speed Control** | Adjust speed from 0.5× to 1.5× across all stems |
| 🎯 **BPM Detection** | Automatic tempo estimation via librosa |
| 📥 **MP3 Upload** | Process any local MP3 or WAV file |
| ▶️ **YouTube URL Input** | Extract and process audio directly from YouTube |
| 🖥️ **Gradio Interface** | Clean, interactive browser UI with audio players |
| ☁️ **Free Colab Optimised** | Tuned for low RAM / VRAM on free-tier GPUs |

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                     Gradio Frontend                     │
│  Upload / YouTube URL  │  Speed Slider  │  BPM Display  │
└──────────────┬──────────────────────────────────────────┘
               │
               ▼
┌─────────────────────────────┐
│     Pre-processing Layer    │
│  yt-dlp → ffmpeg → librosa  │
│  Trim 90s · Mono · 22050Hz  │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│    Demucs  (htdemucs)       │
│  vocals / drums / bass /    │
│  other                      │
└──────────────┬──────────────┘
               │
       ┌───────┴────────┐
       ▼                ▼
┌─────────────┐  ┌──────────────────────────┐
│ BPM Detect  │  │ ffmpeg Post-processing   │
│  librosa    │  │ amix → instrumental      │
└─────────────┘  │ atempo → speed control   │
                 └──────────────────────────┘
                          │
                          ▼
             ┌────────────────────────┐
             │   5 Audio Players      │
             │  Original · Vocals     │
             │  Instrumental · Drums  │
             │  Bass                  │
             └────────────────────────┘
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| AI Separation | [Demucs](https://github.com/facebookresearch/demucs) — `htdemucs` model |
| BPM Detection | [librosa](https://librosa.org) `beat.beat_track` |
| YouTube Extraction | [yt-dlp](https://github.com/yt-dlp/yt-dlp) |
| Audio Processing | [ffmpeg](https://ffmpeg.org) (atempo, amix) |
| Frontend UI | [Gradio](https://gradio.app) Blocks API |
| Deep Learning | [PyTorch](https://pytorch.org) (CUDA / CPU fallback) |
| Audio I/O | [pydub](https://github.com/jiaaro/pydub), [soundfile](https://python-soundfile.readthedocs.io) |
| Runtime | Google Colab (free T4 GPU tier) |

---

## ⚙️ How It Works

### 1. Input Resolution
The pipeline accepts either a local MP3/WAV upload or a YouTube URL. If a URL is provided, `yt-dlp` downloads the audio as MP3 before processing begins.

### 2. Pre-processing
Audio is loaded with `librosa`, trimmed to a maximum of **90 seconds** to stay within free Colab memory limits, resampled to **22 050 Hz**, and saved as a stereo 16-bit WAV ready for Demucs.

### 3. BPM Detection
`librosa.beat.beat_track` analyses up to 60 seconds of the prepared audio and returns a rounded integer BPM.

### 4. Stem Separation
Demucs `htdemucs` splits the audio into four stems: **vocals**, **drums**, **bass**, and **other**. The process runs via subprocess to keep the notebook process memory clean. CUDA is used automatically when a GPU is available, with a silent CPU fallback.

### 5. Instrumental Generation
`ffmpeg amix` combines the **drums**, **bass**, and **other** stems into a single instrumental track (no vocals).

### 6. Speed Adjustment
`ffmpeg atempo` is applied to all five outputs (original, vocals, instrumental, drums, bass) at the speed chosen by the user (0.5× – 1.5×). If speed is `1.0`, the step is skipped to avoid unnecessary file generation.

### 7. Playback
All stems are served back to the Gradio audio players and displayed simultaneously in the browser.

---

## 🚀 Google Colab Setup

> **Requirements:** A free Google account. No local installation needed.

1. Open the notebook in Google Colab.
2. Set the runtime to **GPU** (free T4):
   - `Runtime` → `Change runtime type` → `T4 GPU` → `Save`
3. Run all cells top to bottom (`Runtime` → `Run all`).
4. Wait for the Gradio public URL to appear in the last cell output.
5. Open the URL and start practising.

---

## 📦 Installation (Local / Manual)

If you want to run outside Colab, install dependencies manually:

```bash
# System dependency
sudo apt-get install -y ffmpeg

# Python dependencies
pip install demucs librosa gradio>=4.0.0 soundfile yt-dlp pydub
```

Then run the notebook cell-by-cell in JupyterLab or VS Code.

---

## 🎮 Usage Instructions

### Using an MP3 / WAV file
1. Click **Upload audio file** and select your file.
2. Adjust the **Playback Speed** slider if needed (default 1.0×).
3. Click **🚀 Separate & Analyse**.
4. Wait for processing to complete (~1–2 minutes on GPU).
5. Use the five audio players to listen to each stem.

### Using a YouTube URL
1. Paste the full YouTube video URL into the **YouTube URL** field.
2. Adjust the speed slider if needed.
3. Click **🚀 Separate & Analyse**.
4. The audio is downloaded and processed automatically.

---

## 🔄 Example Workflow

```
Input:  "Hotel California" MP3  |  Speed: 0.75×

Output:
  ├── 🎵 Original        → hotel_california_original (slowed)
  ├── 🎤 Vocals          → isolated vocal track (slowed)
  ├── 🎸 Instrumental    → drums + bass + guitar (slowed)
  ├── 🥁 Drums           → isolated drum track (slowed)
  └── 🎵 Bass            → isolated bass track (slowed)

BPM Detected:  76 BPM
Processing Time:  ~85 sec  (free T4 GPU)
```

---

## ⚡ Optimisation Notes for Free Colab

| Constraint | Solution |
|---|---|
| Limited VRAM | `htdemucs` is the lightest full-quality Demucs model |
| RAM pressure | Audio resampled to 22 050 Hz + trimmed to 90 s before separation |
| Session crashes | Demucs runs as a subprocess; `torch.cuda.empty_cache()` called after separation |
| Disk usage | Temp directories pruned after each session; only the 2 most recent are kept |
| Speed filter cost | `atempo` is a pure ffmpeg filter — no Python tensors involved |
| CPU fallback | Device detection runs at startup; all paths work on CPU if no GPU is assigned |

---

## 🔮 Future Improvements

- [ ] **Loop practice mode** — define a start/end region and loop it continuously
- [ ] **Key transposition** — shift pitch independently of speed using `rubberband`
- [ ] **Smart metronome overlay** — click track generated from detected BPM
- [ ] **Chord detection** — display chord progression using `madmom` or `basic-pitch`
- [ ] **Sheet music export** — convert bass/lead lines to MIDI via `basic-pitch`
- [ ] **Persistent storage** — save processed stems to Google Drive automatically
- [ ] **Longer track support** — chunked processing for tracks beyond 90 seconds
- [ ] **Mobile-optimised UI** — responsive Gradio layout for tablet/phone practice
- [ ] **Per-stem volume mixer** — real-time gain sliders for each stem

---

## 👥 Authors

| Role | Name |
|---|---|
| Project Lead | *Your Name* |
| Contributors | *Open to contributions — see below* |

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome.

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Commit your changes: `git commit -m 'Add my feature'`
4. Push to the branch: `git push origin feature/my-feature`
5. Open a Pull Request.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgements

- [Demucs](https://github.com/facebookresearch/demucs) by Meta Research for the stem separation model.
- [Moises AI](https://moises.ai) for the product inspiration.
- [librosa](https://librosa.org) for audio analysis utilities.
- [Gradio](https://gradio.app) for making ML demos accessible.

---

<p align="center">Made with ❤️ for musicians who want to practice smarter.</p>
