# Development

## Prerequisites

- **Node.js 20+**
- **Python 3.10+**
- **NVIDIA GPU with CUDA** strongly recommended (CPU works but is ~10× slower)
- **~5 GB** free disk for model weights
- macOS, Linux, or Windows

## Setup

### macOS / Linux

```bash
./scripts/setup.sh
```

`setup.sh` performs a full bootstrap:

1. `npm install` (Electron, React, Vite, Tailwind, …)
2. creates a Python venv at `backend/.venv`
3. installs **PyTorch** — CUDA 12.1 build if `nvidia-smi` is present, otherwise
   the CPU build
4. installs `backend/requirements.txt`
5. runs `scripts/download_models.py` to fetch model weights

### Windows (manual)

```powershell
npm install
python -m venv backend\.venv
backend\.venv\Scripts\activate

# CUDA-enabled PyTorch (one-time):
pip install --index-url https://download.pytorch.org/whl/cu121 torch==2.4.1+cu121 torchaudio==2.4.1+cu121

pip install -r backend\requirements.txt
python scripts\download_models.py
```

> **No NVIDIA GPU?** Install CPU PyTorch (`pip install torch==2.4.1
> torchaudio==2.4.1`) and replace `onnxruntime-gpu` with `onnxruntime` so
> `audio-separator` loads.

### What `download_models.py` fetches

Into the platform data dir (`SPECTRALAYERS_DATA_DIR`, see below):

- DrumSep MDX23C checkpoint + YAML (~420 MB)
- AudioSep separator U-Net (~920 MB)
- AudioSep CLAP query encoder (~2.4 GB)
- AudioSep source tree (`git clone` of the upstream repo, used at runtime)

Demucs weights are downloaded automatically by the `demucs` package on first
separation — nothing to pre-fetch.

It is safe to re-run: existing, complete files are skipped (and checksum-
verified when a checksum is known).

## Running

```bash
npm run start
```

This boots, via `concurrently`:

- the **Vite** dev server on `http://localhost:5173`
- **Electron** (after `wait-on` confirms Vite is up), which compiles the
  TypeScript main process and then spawns the **Python sidecar** on
  `127.0.0.1:8765`

To iterate on the backend alone, with hot reload:

```bash
npm run backend:dev   # uvicorn ... --reload --app-dir backend
```

### Useful npm scripts

| Script | Does |
|--------|------|
| `npm run start` | Vite + Electron + sidecar (full app) |
| `npm run dev` | Vite dev server only |
| `npm run dev:electron` | compile + launch Electron only |
| `npm run backend:dev` | uvicorn with `--reload` |
| `npm run backend:install` | `pip install -r backend/requirements.txt` |
| `npm run backend:download-models` | run `scripts/download_models.py` |
| `npm run typecheck` | TypeScript checks for renderer + electron |
| `npm run build` | build renderer (`dist/`) + electron (`dist-electron/`) |
| `npm run package` | build, then `electron-builder` → `release/` |

## Environment variables

| Variable | Purpose | Default |
|----------|---------|---------|
| `SPECTRALAYERS_DATA_DIR` | where models, jobs, and tmp live | platform data dir (below) |
| `SPECTRALAYERS_PORT` | sidecar port | `8765` |
| `SPECTRALAYERS_PYTHON` | Python interpreter Electron spawns | `python3` (`python` on Windows) |
| `VITE_DEV_SERVER_URL` | dev URL Electron loads | `http://localhost:5173` |

### Data directory

Unless overridden by `SPECTRALAYERS_DATA_DIR`:

- **Windows:** `%LOCALAPPDATA%\SpectraLayers`
- **macOS:** `~/Library/Application Support/SpectraLayers`
- **Linux:** `$XDG_DATA_HOME/SpectraLayers` (or `~/.local/share/SpectraLayers`)

with `models/` (weights + AudioSep source), `jobs/` (per-job stem WAVs), and
`tmp/` (scratch) subdirectories.

## Building & packaging

```bash
npm run build      # renderer → dist/, electron main → dist-electron/
npm run package    # + electron-builder → release/ (AppImage / nsis / mac app)
```

`electron-builder` config lives in `package.json` (`appId
com.spectralayers.app`). The packaged app bundles `backend/` (excluding
`__pycache__` and `.venv`) into resources; at runtime the main process resolves
the sidecar's working directory from `process.resourcesPath`. The end user still
needs a working Python environment with the dependencies installed, and the
model weights present in the data dir.

## Performance

- **CUDA:** a 3-minute song separates in roughly 30 s – 1 min.
- **CPU:** roughly 5–10 min for the same track.

`shifts` (Demucs) trades time for quality roughly linearly; AudioSep and DrumSep
dominate runtime when enabled.

## Troubleshooting

| Symptom | Likely cause / fix |
|---------|--------------------|
| "Backend failed to start" dialog | Python deps not installed — run `npm run backend:install` and `npm run backend:download-models`; check `SPECTRALAYERS_PYTHON` |
| DrumSep checkpoint missing error | run `npm run backend:download-models` |
| AudioSep "sources not found" error | the AudioSep repo wasn't cloned — re-run the model downloader |
| `audio-separator` import / onnxruntime error | install the right onnxruntime build (`onnxruntime-gpu` with CUDA, else `onnxruntime`) |
| Device chip shows CPU on a GPU machine | CUDA PyTorch not installed (you got the CPU wheel) — reinstall the `cu121` build |
| Strings stem is weak / bleeds | edit the strings prompt per job (e.g. `cello solo`); this is an inherent limit of zero-shot extraction |

## Code structure

See [overview.md](overview.md#repository-layout) for the repository layout and
[architecture.md](architecture.md) for how the three processes fit together.
