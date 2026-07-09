# Backend API

The Python sidecar (`backend/spectralayers/server.py`) is a FastAPI app served
by uvicorn on **`http://127.0.0.1:8765`** (override the port with
`SPECTRALAYERS_PORT`). It is bound to localhost and reached only by the Electron
renderer; CORS is open for that reason.

All request/response bodies are JSON unless noted.

---

## `GET /health`

Liveness probe used by the Electron main process before showing the window.

```json
{ "status": "ok", "version": "0.1.0" }
```

## `GET /models/status`

Reports the active compute device and per-model readiness (whether the weight
files exist on disk). Polled by the renderer's title bar.

```json
{
  "device": "cuda",
  "cuda": true,
  "models": [
    { "name": "Demucs htdemucs_6s", "ready": true, "size_mb": 350.0 },
    { "name": "DrumSep MDX23C (aufr33 + jarredou, 6-stem)", "ready": true, "size_mb": 420.0 },
    { "name": "AudioSep separator", "ready": true, "size_mb": 920.0 },
    { "name": "AudioSep query encoder (CLAP)", "ready": true, "size_mb": 2400.0 }
  ]
}
```

## `POST /separate`

Starts a separation job and returns immediately with a job id. The heavy work
runs in a background thread; track progress via the SSE endpoint.

**Request**

```json
{
  "file_path": "/absolute/path/to/track.wav",
  "options": {
    "enableDrumSplit": true,
    "enableStrings": true,
    "stringsPrompt": "string section, violin, viola, cello, orchestral strings",
    "shifts": 1,
    "device": "auto"
  }
}
```

| Option | Type | Default | Notes |
|--------|------|---------|-------|
| `enableDrumSplit` | bool | `true` | run DrumSep on the Demucs drums stem |
| `enableStrings` | bool | `true` | run AudioSep for a strings stem |
| `stringsPrompt` | string | see above | text query for AudioSep |
| `shifts` | int | `1` | Demucs shifts, 1–10 (quality vs. speed) |
| `device` | string | `"auto"` | `auto` \| `cuda` \| `cpu` |

`options` is optional; omitted fields fall back to the defaults above.

**Response**

```json
{ "job_id": "a1b2c3d4e5f6" }
```

**Errors** — `400` if `file_path` does not exist.

## `GET /jobs/{job_id}/events`

A **Server-Sent Events** stream of job snapshots. Each message is an unnamed SSE
event whose `data` is a JSON `JobStatus`. The stream closes once `state` reaches
`done` or `error`.

```json
{
  "job_id": "a1b2c3d4e5f6",
  "state": "demucs",
  "message": "Demucs (6-stem) separating…",
  "progress": 0.34,
  "error": null,
  "duration_sec": null,
  "stems": []
}
```

States: `queued`, `loading_models`, `demucs`, `drumsep`, `audiosep`,
`encoding`, `done`, `error`. On `done`, `stems` is populated:

```json
"stems": [
  { "id": "vocals", "label": "Vocals", "url": "/jobs/a1b2c3d4e5f6/stems/vocals" },
  { "id": "bass",   "label": "Bass",   "url": "/jobs/a1b2c3d4e5f6/stems/bass" }
]
```

**Errors** — `404` if the job id is unknown.

## `GET /jobs/{job_id}/stems/{stem}`

Streams a single stem as `audio/wav` (24-bit PCM), cached privately for one
hour. The renderer feeds these URLs straight into the Web Audio mixer and
wavesurfer.

**Errors** — `404` if the job or stem id is unknown.

## `POST /jobs/{job_id}/export`

Copies all of a finished job's stem WAVs into a destination folder (chosen via
the native folder dialog on the Electron side).

**Request**

```json
{ "destination": "/path/to/export/folder", "format": "wav" }
```

> Note: stems are stored and exported as WAV; the `format` field is accepted for
> forward compatibility.

**Response**

```json
{ "written": ["vocals.wav", "bass.wav", "..."], "destination": "/path/to/export/folder" }
```

**Errors** — `404` if the job id is unknown.

## `DELETE /jobs/{job_id}`

Cancels a running job. The pipeline checks the cancel flag between stages and
aborts; the job transitions to `error` with message `Cancelled`.

```json
{ "ok": true }
```

**Errors** — `404` if the job id is unknown.

---

## Job lifecycle

```
POST /separate ──► job created (queued)
      │
      └─ background thread: loading_models → demucs → [drumsep] → [audiosep] → encoding → done
                                   │
GET /jobs/{id}/events  ◄───────────┘ (SSE snapshots pushed on every state/progress change)

GET /jobs/{id}/stems/{stem}   (after done)
POST /jobs/{id}/export        (after done)
DELETE /jobs/{id}             (any time, to cancel)
```

Jobs are held **in memory** (`JobRegistry` in `jobs.py`) and garbage-collected
after 6 hours. Restarting the sidecar clears all job state; the stem WAVs remain
on disk under the data dir's `jobs/` folder until cleaned up.
