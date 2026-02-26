# Video Clone Workflows

End-to-end AI video cloning pipelines using HeyGen avatars, WAN 2.2, fal.ai, and Gemini.

## Skills

### [short-form-video-clone-edit](./short-form-video-clone-edit/)
Clone influencer short-form reels (Instagram, TikTok) by replacing their face with a HeyGen avatar. Exhaustive frame-level face detection, 4x avatar zoom cropping, segment compositing, animated fox-style captions — preserves all B-roll and sound design.

**Pipeline:** Download → Whisper transcribe → Face detection (every frame) → HeyGen avatar → Speed-match → Segment cuts → Concat + avatar audio mux

**Tools:** yt-dlp, ffmpeg, OpenCV, Whisper, HeyGen API, fal.ai (split-screen face swap)

---

### [longform-video-clone-edit](./longform-video-clone-edit/)
Clone longform YouTube videos (10-60 min) with mixed content — fullscreen talking head, screen recordings with PIP webcam bubbles, and no-face segments. Precisely detects webcam bubble bounds from source pixels and overlays avatar to exactly cover the original talking head.

**Pipeline:** Download → Whisper transcribe → Chunk transcript (≤4000 chars) → HeyGen submit (multiple jobs) → Poll + download → Stitch + speed-match → Face detection + classify (fullscreen/PIP/noface) → Detect exact webcam bubble bounds → Composite (raw avatar for fullscreen, sized overlay for PIP, passthrough for noface) → Mux avatar audio (lip sync)

**Tools:** yt-dlp, ffmpeg, OpenCV, Whisper, HeyGen API, Python

**Key innovations:**
- Precise pixel-level webcam bubble detection (not estimated)
- Avatar audio muxed at end (not source audio) for perfect lip sync
- Dense 1-second frame sampling with gap merging for clean segment classification
- Raw avatar frames for fullscreen (no crop/scale warp)

## Requirements

- **APIs:** HeyGen, OpenAI Whisper, fal.ai (optional for face-swap)
- **Tools:** ffmpeg, ffprobe, yt-dlp, python3
- **Infra:** PostgreSQL (optional, for job tracking)

## Avatar Configs

| Name | Avatar ID | Voice ID |
|------|-----------|----------|
| Kevin Original | `bffc0e8dc3e44800be321cbf8f5c0bde` | `f67cfcb304934863ad20346f5d181962` |
| Kev's Assistant | `00b41c3ba64448e7821ad15d44d508c7` | `9594aa79b145452f9bae0420403d9dea` |

See each skill's `SKILL.md` for detailed setup and usage.
