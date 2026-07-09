# Architecture

SpectraLayers runs as **three cooperating processes**:

```
┌─────────────────────────────────────────────────────────────────┐
│ Electron main process  (electron/main.ts)                        │
│  • creates the BrowserWindow                                      │
│  • spawns the Python sidecar and health-checks GET /health        │
│  • IPC: api:url, dialog:open-audio, dialog:save-stems             │
│  • kills the sidecar on quit                                      │
└───────────────┬───────────────────────────────┬─────────────────┘
                │ contextBridge (preload.ts)     │ spawn + HTTP
                │ window.spectra.*               │
       ┌────────▼─────────┐            ┌─────────▼──────────────────┐
       │ Renderer (React) │  HTTP/SSE  │ Python sidecar (FastAPI)   │
       │  Vite :5173      │◄──────────►│  uvicorn 127.0.0.1:8765    │
       │  Web Audio mixer │            │  Demucs→DrumSep→AudioSep   │
       └──────────────────┘            └────────────────────────────┘
```

In development, `npm run start` launches the Vite dev server (`:5173`) and
Electron concurrently; the Electron **main process** then spawns the Python
sidecar itself (`python -m uvicorn spectralayers.server:app` on
`127.0.0.1:8765`) and waits for `GET /health` to return `200` (up to 60 s)
before showing the window.

The renderer never talks to Electron's filesystem directly — it goes through
the preload bridge for native dialogs and asks the main process for the backend
URL, then communicates with the Python sidecar over plain HTTP/SSE.

---

## 1. Electron main process — `electron/main.ts`

Responsibilities:

- **Window lifecycle.** Creates a 1440×900 `BrowserWindow` with
  `contextIsolation: true`, `nodeIntegration: false`, `sandbox: true`. Loads
  the Vite dev URL in development, or `dist/index.html` when packaged.
- **Backend supervision.** `spawnBackend()` launches uvicorn with the Python
  interpreter from `SPECTRALAYERS_PYTHON` (default `python3`, or `python` on
  Windows), in the `backend/` working directory. `waitForBackend()` polls
  `GET /health`. If it never comes up, an error dialog points the user at
  `npm run backend:install` / `npm run backend:download-models`. The sidecar is
  killed on `before-quit`.
- **IPC handlers:**
  - `api:url` → returns `http://127.0.0.1:8765` (configurable via
    `SPECTRALAYERS_PORT`).
  - `dialog:open-audio` → native open dialog filtered to audio extensions;
    returns `{ path, size, name }`.
  - `dialog:save-stems` → native "choose folder" dialog for export.
- **External links** open in the system browser, never in-app.

### Preload bridge — `electron/preload.ts`

Exposes a minimal, typed `window.spectra` API via `contextBridge`:

```ts
window.spectra = {
  getApiUrl(): Promise<string>,
  openAudioFile(): Promise<PickedFile | null>,
  chooseExportFolder(suggested: string): Promise<string | null>,
};
```

This is the **only** surface the renderer has into Node/Electron.

---

## 2. Renderer (React UI) — `renderer/`

A standard Vite + React + Tailwind app. State is held in a small Zustand store.

### State — `lib/store.ts`

```ts
{
  source: SourceFile | null,        // picked file { path, name, size }
  options: SeparationOptions,       // drum split, strings, prompt, shifts, device
  jobId: string | null,
  job: JobStatus | null,            // latest SSE snapshot
  stems: Stem[],                    // resolved stem URLs once a job is done
}
```

### Components

| Component | Role |
|-----------|------|
| `TitleBar` | App title + device chip (CUDA/CPU), polled from `/models/status` every 8 s |
| `FileDropZone` | Drag-and-drop or pick an audio file (reads Electron's real file path) |
| `SourcePanel` | Shows the loaded file; **Separate** button; subscribes to the job SSE stream and renders live progress |
| `OptionsPanel` | Toggles for drum split / strings, editable strings prompt, Demucs `shifts` slider, device select |
| `StemMixer` | The mixing console: per-stem waveform, mute/solo/volume, transport, export |
| `WaveformView` | wavesurfer.js waveform for one stem |

### Backend client — `lib/api.ts`

Thin wrappers over the FastAPI endpoints:

- `startSeparation(filePath, options)` → `POST /separate`, returns `job_id`
- `streamJob(jobId, onUpdate)` → opens an `EventSource` on
  `/jobs/{id}/events`, parses each frame as a `JobStatus`, closes on
  `done`/`error`; returns an unsubscribe function
- `stemUrl(jobId, stem)` → URL for `/jobs/{id}/stems/{stem}`
- `exportStems(jobId, destination, format)` → `POST /jobs/{id}/export`
- `cancelJob(jobId)` → `DELETE /jobs/{id}`
- `fetchModelStatus()` → `GET /models/status`

The backend base URL is fetched once from `window.spectra.getApiUrl()` and
cached.

### Audio mixer — `lib/audioEngine.ts`

`StemMixerEngine` is a Web Audio graph that plays all stems in sync:

- One `HTMLAudioElement` → `MediaElementAudioSourceNode` → per-track `GainNode`
  → master `GainNode` → `destination`, per stem.
- **Mute / solo / volume** are applied through the per-track gain using
  `setTargetAtTime` for click-free changes. If any track is soloed, only soloed
  (non-muted) tracks are audible.
- **Synchronization:** one track acts as the anchor; a 100 ms timer corrects any
  track that drifts more than 60 ms from the anchor's `currentTime`. Play/pause/
  seek are broadcast to every track.

---

## 3. Python sidecar — `backend/spectralayers/`

A FastAPI app served by uvicorn on `127.0.0.1:8765`, with CORS open (it is only
ever bound to localhost and reached by the renderer).

| Module | Responsibility |
|--------|----------------|
| `server.py` | HTTP + SSE endpoints; runs jobs in a thread executor |
| `separator.py` | `SeparationPipeline` — orchestrates the three engines |
| `jobs.py` | `JobRegistry` / `Job` — in-memory job state + async SSE fan-out |
| `audio_io.py` | load / save / peak-normalize (44.1 kHz, stereo, 24-bit WAV) |
| `config.py` | data directories, model specs + URLs, default options |
| `runners/demucs_runner.py` | Demucs `htdemucs_6s` via the demucs Python API |
| `runners/drumsep_runner.py` | DrumSep MDX23C via `audio-separator` |
| `runners/audiosep_runner.py` | AudioSep (cloned source) for text-prompted strings |

### Job model — `jobs.py`

- `JobRegistry` keeps jobs in memory keyed by a 12-char hex id. `cleanup()`
  drops jobs older than 6 hours.
- A `Job` carries `state`, `message`, `progress`, optional `error`, and the
  resolved `stems`. States:
  `queued → loading_models → demucs → drumsep → audiosep → encoding → done`
  (or `error`).
- `Job.update(...)` pushes a JSON `snapshot()` to every subscriber's
  `asyncio.Queue`. `Job.subscribe()` is an async generator the SSE endpoint
  iterates; it terminates the stream once state reaches `done`/`error`.

### Request handling — `server.py`

- `POST /separate` validates the file path, creates a job, and runs `_run_job`
  in a thread executor (the heavy ML work is synchronous), then returns the
  `job_id` immediately.
- `_run_job` reuses a single `SeparationPipeline` instance across jobs (so
  models stay resident) and maps pipeline stages onto job states, forwarding
  progress to subscribers. Exceptions are caught and surfaced as the `error`
  state.

See [separation-pipeline.md](separation-pipeline.md) for the pipeline stages and
[backend-api.md](backend-api.md) for the full endpoint contract.

---

## Process & data summary

| Concern | Where |
|---------|-------|
| Window, native dialogs, sidecar supervision | Electron main (`main.ts`) |
| UI, playback, mixing | Renderer (React + Web Audio) |
| Separation, job state, file output | Python sidecar (FastAPI) |
| Model weights, job WAVs, scratch | Platform data dir (`SPECTRALAYERS_DATA_DIR`) |
| Renderer ↔ sidecar transport | HTTP + Server-Sent Events on `127.0.0.1:8765` |
| Renderer ↔ Electron transport | `contextBridge` (`window.spectra`) |
