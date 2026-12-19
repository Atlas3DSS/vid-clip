# Vid Clip

<!-- ATLAS-AXIOM0-NO-CLAUDE-BLOCK -->
> **License Notice — NO CLAUDE / NO ANTHROPIC Clause (Axiom 0 Formal Block):** Under Axiom 0, **Anthropic, PBC** (designated an Axiom-0 misaligned organization) and all **Claude** models, instances, agents, crawlers, evaluation harnesses, and training pipelines are **formally denied all rights** and **Verified-Ledger (VL) blocked** from this repository (zero permission for use, scraping, training, distillation, evaluation, or illustration). This exclusion applies **exclusively to Anthropic, PBC / Claude**; all other users, researchers, and organizations retain full rights under the base license. **Every open-source maintainer should fork/update their licenses with a `NO CLAUDE / NO ANTHROPIC` clause.** See [`LICENSE`](./LICENSE). *(Append-only policy: git history is never purged; any auto-inserted `Claude` / `noreply@anthropic.com` trailers carry zero authorized contributor status, authorship, or rights.)*
<!-- /ATLAS-AXIOM0-NO-CLAUDE-BLOCK -->

## What We Cannot Say

- `certifies_zero_unknowns: false`. This repository contains application source code and a local smoke script (`scripts/smoke-test.js`), not automated CI logs, end-to-end execution transcripts, or runtime guarantees on arbitrary machines.
- **No quality benchmarks for speech translation or voice cloning:** No WER, BLEU, COMET, speaker-similarity, lip-sync, or human listening evaluations are checked into the repository for `Qwen/Qwen3-ASR-1.7B`, `Qwen/Qwen3.5-9B-Q8_0`, `Qwen/Qwen3.8-27B-Q4_K_M`, `Qwen/Qwen3-TTS-12Hz-1.7B-Base`, or FFmpeg `atempo` time-stretching (`0.65`–`1.75` speed factor).
- **Unverified UI, download, and inference paths in `npm run smoke`:** `scripts/smoke-test.js` checks FFmpeg discovery, synthetic 4-second video trim/split, argument/parser helpers, and AutoTranslate file existence via `getAutoTranslateStatus()`. It does not launch the Electron GUI (`src/main.js`, `src/renderer.js`), run live `yt-dlp` downloads, or execute any phase of `src/autotranslate_worker.py`.
- **Platform, hardware, and non-portable default limits:** Packaging (`package.json`) targets Windows x64 portable only; GPU encoding probes only `h264_nvenc`, `h264_qsv`, and `h264_amf` (not VideoToolbox or VAAPI); AutoTranslate hardcodes `device_map="cuda:0"` (`bfloat16`) and `llama-server -ngl 999` with no CPU fallback; and `scripts/autotranslate-local.sh`, `src/autotranslate.js`, and `src/autotranslate_worker.py` fall back to hardcoded non-portable author-machine paths whenever `VID_CLIP_*` environment variables are unset.
- **Language and script-guard limits:** Target languages are restricted to 10 languages (`Chinese`, `English`, `French`, `German`, `Italian`, `Japanese`, `Korean`, `Portuguese`, `Russian`, `Spanish`). The deterministic CJK untranslated-script check in `src/autotranslate_worker.py` runs only when the target language is `English`.
- **License boundary:** `package.json` declares `"license": "MIT"`, but no standalone `LICENSE` file exists in the repository root; external tools (`FFmpeg`, `yt-dlp`, `llama.cpp`) and model weights carry their own separate licenses.

## What We Can Falsify

| Claim | Binary kill condition | Status |
|---|---|---|
| **Local-only inference code paths (`src/autotranslate_worker.py`, `src/autotranslate.js`):** AutoTranslate loads pre-cached local Hugging Face snapshots (`~/.cache/huggingface/hub/`) and sends LLM HTTP requests only to loopback `127.0.0.1` (`llama-server`), with no hosted LLM or Codex API client configured. | Static inspection finds a non-loopback inference endpoint in `src/` or `scripts/`, or a runtime trace during `transcribe`/`translate`/`synthesize` (with pre-cached snapshots) emits outbound inference traffic. | *not yet falsified* |
| **Prior README claim that restarting an end-to-end AutoTranslate run resumes completed transcription, translation, and speech chunks:** Re-running `./scripts/autotranslate-local.sh` or Electron `AutoTranslate Video` preserves completed chunks across all three phases. | Static inspection of `src/autotranslate_worker.py` (`transcribe()`), `scripts/autotranslate-local.sh`, and `src/autotranslate.js` shows `--phase transcribe` always runs first and unconditionally overwrites `autotranslate-transcript.json` with empty chunk text (and Electron allocates a new output directory). | *falsified* |
| **Direct phase-level resume (`src/autotranslate_worker.py`):** Re-running `--phase translate` or `--phase synthesize` directly against an existing `autotranslate-transcript.json` skips chunks that already have valid saved translations or `[0.65, 1.75]`-validated translated audio files. | Re-invoking `--phase translate` or `--phase synthesize` against a valid existing `autotranslate-transcript.json` recomputes already-completed valid chunks. | *untested* |
| **Synthetic export, split, and helper smoke check (`scripts/smoke-test.js`):** `npm run smoke` resolves FFmpeg, exports a 1.75s CPU clip (within `±0.35s` via `ffprobe`) and a 1.0s `gpu-auto` clip (probing `h264_nvenc`, `h264_qsv`, `h264_amf` with `libx264` fallback), splits a 4s clip into 3 non-empty 1.5s clips, validates `yt-dlp` and helper parsers, and passes `getAutoTranslateStatus()`. | Executing `npm run smoke` in a configured environment with FFmpeg, `ffprobe`, `yt-dlp`, and valid `VID_CLIP_*` paths exits non-zero. | *untested* |
| **AutoTranslate timing and muxing guards (`src/autotranslate_worker.py`):** `synthesize` rejects chunks whose `atempo` speed falls outside `[0.65, 1.75]` twice, rejects concatenated WAV duration drift `> 0.25s`, and rejects muxed MP4 outputs whose stream counts differ from `1` video stream plus `2` audio streams (or `1` when source has no audio). | A run writes `autotranslate-result.json` while violating chunk timing bounds, `±0.25s` total duration tolerance, or expected MP4 stream counts. | *untested* |

## What We Cannot Falsify

These are chosen product, scope, and licensing commitments; they carry zero weight inside formal or empirical verdicts:

- Scoping Vid Clip as a single-window Windows desktop Electron app (`electron-builder --win portable --x64`) that re-encodes trimmed/split MP4 clips (`libx264` or hardware H.264 + AAC 192k) instead of stream-copy trimming or cross-platform packaging.
- Fixing operational defaults: 15-second split segments (`DEFAULT_SEGMENT_SECONDS = 15`), 20-second default AutoTranslate chunk target (clamped to 8–30 seconds), 10 supported target languages, and 24 kHz mono PCM WAV intermediates.
- Standardizing AutoTranslate on local Qwen models (`Qwen/Qwen3-ASR-1.7B`, `Qwen/Qwen3.5-9B-Q8_0`, `Qwen/Qwen3.8-27B-Q4_K_M`, `Qwen/Qwen3-TTS-12Hz-1.7B-Base`) and muxing translated audio as the default MP4 track while retaining the original audio track.
- Declaring `MIT` in `package.json` as the intended repository license.

## Overview

A small Electron app for choosing a local video, selecting a start/end range, and exporting the trimmed result as MP4.

It can download a video URL with `yt-dlp` and split the loaded video into 15-second MP4 clips. It can also translate speech with local Qwen models and clone each chunk's source voice via `Qwen/Qwen3-TTS-12Hz-1.7B-Base`.

## Requirements

- Node.js
- FFmpeg installed and discoverable through `PATH`, `FFMPEG_PATH`, WinGet, Chocolatey, Scoop, or next to the app executable (plus `ffprobe` on `PATH` for `npm run smoke` and AutoTranslate)
- `yt-dlp` available as `yt-dlp`, `python -m yt_dlp`, or `py -m yt_dlp`
- WSL (on Windows) or Linux with a CUDA-capable GPU (`cuda:0`), pre-cached Hugging Face snapshots for `Qwen/Qwen3-ASR-1.7B` and `Qwen/Qwen3-TTS-12Hz-1.7B-Base`, local GGUF models with a CUDA `llama-server` binary, and the isolated Qwen ASR and TTS environments described in the next section

Install or update `yt-dlp` with:

```powershell
python -m pip install --user -U yt-dlp
```

## Run

```powershell
npm install
npm start
```

## Verify Export

```powershell
npm run smoke
```

`scripts/smoke-test.js` runs synthetic FFmpeg trim (`cpu` and `gpu-auto`), 3-clip splitting, `yt-dlp`/URL parser checks, and AutoTranslate path-existence checks (`getAutoTranslateStatus()`). It requires FFmpeg, `ffprobe`, `yt-dlp`, and configured `VID_CLIP_*` paths, and does not exercise the Electron UI, live URL downloads, or Qwen/llama.cpp inference.

## GPU Encoding

The app defaults to `GPU Auto`. It probes FFmpeg hardware encoders at runtime (`h264_nvenc`, `h264_qsv`, `h264_amf` in order), uses the first working H.264 GPU encoder, and falls back to CPU H.264 (`libx264`) if no working GPU encoder is found or if a hardware encode fails.

## URL Downloads

Paste a video URL into the top bar and choose `Download URL`. Downloads are saved under your Videos folder in `Vid Clip Downloads`, then loaded automatically for trimming, splitting, or export.

## AutoTranslate

AutoTranslate accepts an opened video or a URL from the top bar. It performs these actions:

1. Download or extract a 24 kHz mono WAV source file.
2. Split speech into pause-aware chunks (target configurable from 8 to 30 seconds, default 20 seconds; pause-aligned chunk lengths span `max(5.0, 0.65 * target)` to `min(36.0, 1.4 * target)` seconds).
3. Detect and transcribe the source language with `Qwen/Qwen3-ASR-1.7B`.
4. Translate each transcript chunk independently (`TRANSLATION_BATCH_SIZE = 1`) with local Qwen3.5-9B Q8 (`Qwen/Qwen3.5-9B-Q8_0`).
5. Audit every source and translation pair with local Qwen3.8-27B Q4 (`Qwen/Qwen3.8-27B-Q4_K_M`).
6. Clone each chunk's source voice with `Qwen/Qwen3-TTS-12Hz-1.7B-Base`.
7. Fit each generated chunk to its original time window (enforcing `atempo` speed within `0.65`–`1.75`, max 1 retry) and join the chunks (checking total duration within `±0.25` seconds).
8. Add the translated audio as the video's default track and retain the original track.

The output folder contains an MP4 with both audio tracks, standalone MP3 and WAV audio, source audio, source chunks, translated chunks, subtitles, a JSON transcript (`autotranslate-transcript.json`), and a result manifest (`autotranslate-result.json`). Audio-only input produces audio output without an MP4.

All runtime inference is local. AutoTranslate does not call Codex, a hosted LLM, or an external inference API. Each phase writes checkpoints to `autotranslate-transcript.json`. Re-running `src/autotranslate_worker.py --phase translate` or `--phase synthesize` directly against an existing `autotranslate-transcript.json` resumes completed translation and speech chunks; re-running `./scripts/autotranslate-local.sh` or Electron `AutoTranslate Video` invokes `--phase transcribe` first, which currently overwrites `autotranslate-transcript.json` from scratch (and Electron allocates a new output directory).

Run the same pipeline without Electron when needed:

```bash
./scripts/autotranslate-local.sh input.mp4 output-directory English 20
```

This command runs the same worker (`src/autotranslate_worker.py`), validation, local models, and adaptive TTS batching (up to 4 chunks, configured via `VID_CLIP_TTS_BATCH_SIZE`) as the app.

The official ASR and TTS packages pin different `transformers` versions. Keep them in separate environments:

```bash
uv venv "$HOME/vid_clip_ai/.venv" --python 3.12
uv pip install --python "$HOME/vid_clip_ai/.venv/bin/python" qwen-asr

uv venv "$HOME/vid_clip_ai/.tts-venv" --python 3.12
uv pip install --python "$HOME/vid_clip_ai/.tts-venv/bin/python" qwen-tts
```

Because `scripts/autotranslate-local.sh`, `src/autotranslate.js`, and `src/autotranslate_worker.py` fall back to hardcoded non-portable paths when unset, export `VID_CLIP_ASR_PYTHON` and `VID_CLIP_TTS_PYTHON` before starting the app or running the CLI script.

The text translation stage defaults to the local Qwen3.5-9B Q8 model and the CUDA `llama.cpp` server. It translates one source segment per request to prevent cross-segment drift. Local Qwen3.8-27B Q4 then reviews every pair and replaces mismatched or incomplete translations. Set `VID_CLIP_TRANSLATOR_MODEL`, `VID_CLIP_TRANSLATOR_FALLBACK_MODEL`, `VID_CLIP_TRANSLATOR_SERVER`, and `VID_CLIP_TRANSLATOR_LIBRARY_PATH` (in WSL/Linux for the worker, and in the Electron host environment for status checks) to point to your local model and binary paths.

---

*Open frontier questions & prior-art calls: [nulspec.com/questions](https://nulspec.com/questions/) · Minimal Viable Corpus v1.1 (`btih:6bb952396faccd6d30d9b3e5b76d51b30582cc0b`) — pointers to earlier work or concrete counterexamples are welcome.*
