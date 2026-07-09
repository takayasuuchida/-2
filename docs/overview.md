# SpectraLayers — Overview

SpectraLayers is a **local-first desktop application for stem separation**. It
takes a single mixed audio file and decomposes it into individual instrument
tracks ("stems") that you can listen to in isolation, mix, and export — all
without uploading anything to a cloud service.

It is built as an **Electron desktop app** with a **Python machine-learning
sidecar**. The Electron/React front end handles the UI and audio playback; the
Python FastAPI backend runs the separation models and streams progress back to
the UI.

## What it produces

A single track is separated into up to **12 simultaneous stems**, drawn from
three engines:

```
Input mixture
   │
   ├─ Demucs htdemucs_6s ──► vocals · drums · bass · piano · guitar · other
   │                              │
   │                              └─ DrumSep MDX23C ──► kick · snare · hi-hat · toms · cymbals
   │                                 (replaces the combined "drums" stem)
   │
   └─ AudioSep (text prompt) ──► strings   (subtracted from "other" for a cleaner remainder)
```

- With drum splitting **on**: `vocals, bass, piano, guitar, strings, other` +
  `kick, snare, hihat, toms, ride, crash` (the DrumSep model emits six drum
  parts; the UI presents them as five groups, with *cymbals* = ride + crash).
- With drum splitting **off**: the six Demucs stems + `strings`.

Each stem is written to a 24-bit WAV and played back through a synchronized
Web Audio mixer with independent **mute / solo / volume** per stem.

## End-to-end flow

1. **Drop a file** — the user drags or picks an audio file (WAV, MP3, FLAC,
   M4A, OGG, AAC) in the Electron window.
2. **Configure** — toggle drum splitting, toggle strings extraction (and edit
   its text prompt), set Demucs `shifts` (quality/speed), pick the device.
3. **Separate** — the renderer `POST`s the absolute file path plus options to
   the Python sidecar, which starts a background job and returns a `job_id`.
4. **Stream progress** — the renderer subscribes to the job's Server-Sent
   Events stream and shows live stage/progress updates
   (`loading_models → demucs → drumsep → audiosep → encoding → done`).
5. **Mix** — when the job finishes, the UI loads each stem WAV into a
   sample-accurate Web Audio mixer with per-stem mute/solo/volume and a
   wavesurfer.js waveform.
6. **Export** — all stems are copied into a user-chosen folder.

## Why three engines?

No single open-source model produces all of these stems at high quality:

- **Demucs `htdemucs_6s`** is the strongest open 6-stem separator (vocals,
  drums, bass, piano, guitar, other).
- **DrumSep MDX23C** specializes in cracking a drum bus into kit pieces, which
  Demucs does not do.
- **AudioSep** is a *text-prompted* (zero-shot) separator — the only practical
  local way to pull "strings" out of a mixture, since there is no high-quality
  supervised open model dedicated to strings.

SpectraLayers chains them so each model handles the stems it is best at. See
[separation-pipeline.md](separation-pipeline.md) for the details.

## Repository layout

```
electron/                 Electron main process + sandboxed preload bridge (TypeScript)
  main.ts                   window lifecycle, spawns/health-checks the Python sidecar, IPC
  preload.ts                exposes window.spectra to the renderer

renderer/                 React UI (Vite + Tailwind)
  src/
    App.tsx                 layout; loads stems into the store when a job finishes
    components/             FileDropZone, SourcePanel, OptionsPanel, StemMixer, WaveformView, TitleBar
    lib/
      api.ts                HTTP + SSE client for the backend
      audioEngine.ts        Web Audio synchronized multi-stem mixer
      store.ts              Zustand app state
      stemMeta.ts           per-stem labels, colors, grouping
      types.ts              shared TypeScript types

backend/                  Python FastAPI separation service
  spectralayers/
    server.py               HTTP API + SSE endpoints
    separator.py            Demucs → DrumSep → AudioSep orchestration
    jobs.py                 in-memory job registry + SSE fan-out
    audio_io.py             load/save/normalize helpers (44.1 kHz, stereo, 24-bit WAV)
    config.py               data dirs, model specs/URLs, defaults
    runners/                one runner per engine (demucs, drumsep, audiosep)
  requirements.txt

scripts/
  setup.sh                  one-shot bootstrap (Node deps, venv, PyTorch, models)
  download_models.py        fetches DrumSep + AudioSep weights and AudioSep source

assets/                   app icons / packaging artwork (electron-builder)
```

## Where data lives

Models and per-job output are stored outside the repo, under a platform data
directory (override with `SPECTRALAYERS_DATA_DIR`):

- **Windows:** `%LOCALAPPDATA%\SpectraLayers`
- **macOS:** `~/Library/Application Support/SpectraLayers`
- **Linux:** `$XDG_DATA_HOME/SpectraLayers` (or `~/.local/share/SpectraLayers`)

with `models/`, `jobs/`, and `tmp/` subdirectories.

## Next

- [architecture.md](architecture.md) — the three-process design in detail
- [separation-pipeline.md](separation-pipeline.md) — models and pipeline stages
- [backend-api.md](backend-api.md) — HTTP/SSE reference
- [development.md](development.md) — setup, run, build, package
