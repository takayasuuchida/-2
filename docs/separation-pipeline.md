# Separation pipeline

The separation logic lives in `backend/spectralayers/separator.py`
(`SeparationPipeline`) and the three engine wrappers in
`backend/spectralayers/runners/`. The pipeline chains three models so each
handles the stems it is best at.

## Stages

```
file → load_audio
     → Demucs htdemucs_6s   (vocals / drums / bass / piano / guitar / other)
     → DrumSep MDX23C       (kick / snare / hi-hat / toms / cymbals, from the drums stem)
     → AudioSep             (strings, from the full mixture, via text prompt)
     → peak-normalize + write 24-bit WAV per stem
```

`SeparationPipeline` is instantiated once and reused across jobs so the model
runners keep their weights resident in memory between separations.

### Progress budget

Each stage reports progress into a shared 0–1 range so the UI shows one smooth
bar:

| Stage | Range | Notes |
|-------|-------|-------|
| `load` | 0.02–0.05 | decode + resample to 44.1 kHz stereo |
| `demucs` | 0.05–0.60 | 6-stem separation |
| `drumsep` | 0.62–0.80 | only if drum split enabled and a drums stem exists |
| `audiosep` | 0.82–0.95 | only if strings enabled |
| `encoding` | 0.96–0.99 | normalize + write WAVs |

DrumSep and AudioSep are wrapped in `try/except`: if either fails, the pipeline
logs the error, emits a message, and **continues** — DrumSep failure keeps the
combined `drums` stem; AudioSep failure simply omits `strings`.

### Strings post-processing

After AudioSep produces the `strings` stem, the pipeline subtracts it from the
Demucs `other` stem (when shapes match) so the remainder is cleaner. The
strings output is also trimmed to the mixture length, since chunked inference
can pad the tail.

---

## Audio I/O conventions — `audio_io.py`

- **Internal format:** float32, **channels-first** `[channels, samples]`,
  **44.1 kHz**, stereo. Mono inputs are duplicated to stereo; other sample rates
  are resampled with `scipy.signal.resample_poly`.
- **Output:** 24-bit PCM WAV (`PCM_24`).
- **Normalization:** `peak_normalize` applies 1 dB of headroom only if the stem
  would otherwise clip.

---

## Engine 1 — Demucs (`runners/demucs_runner.py`)

- Model: `htdemucs_6s` (hybrid-transformer Demucs, 6 sources).
- Stems: `drums, bass, other, vocals, piano, guitar`.
- Uses the demucs **Python API** (`demucs.pretrained.get_model` +
  `demucs.apply.apply_model`) rather than the CLI, so models stay in memory and
  progress can be reported. Inference runs with `split=True`, `overlap=0.25`,
  and a configurable `shifts` count (1–10) — higher `shifts` improves quality at
  a roughly linear time cost.
- Weights are fetched automatically by the `demucs` package on first use
  (nothing to pre-download).
- Device is resolved as `cuda` if available, else `cpu` (or forced via the
  `device` option).

## Engine 2 — DrumSep (`runners/drumsep_runner.py`)

- Model: **DrumSep MDX23C** (aufr33 + jarredou, 6-stem variant), run through the
  `audio-separator` package, which already implements MDX23C inference and reads
  the checkpoint's matching YAML config.
- Input: the **Demucs `drums` stem** (not the original mixture).
- Output stems: `kick, snare, toms, hihat, ride, crash`. The UI labels these as
  five groups — *Kick / Snare / Hi-Hat / Toms / Cymbals* — where **cymbals**
  covers `ride` + `crash`.
- The checkpoint + YAML are downloaded by `scripts/download_models.py` into the
  data dir (~420 MB). A missing checkpoint raises a clear error pointing to
  `npm run backend:download-models`.
- `audio-separator` imports onnxruntime at load; `requirements.txt` pins
  `onnxruntime-gpu` (swap for CPU-only `onnxruntime` on machines without an
  NVIDIA GPU).

## Engine 3 — AudioSep (`runners/audiosep_runner.py`)

- Model: **AudioSep** (Audio-AGI) — a CLAP-conditioned ResUNet30 that performs
  *text-prompted, zero-shot* source separation.
- Input: the **full mixture** + a text `prompt` (default
  `string section, violin, viola, cello, orchestral strings`).
- AudioSep's inference code is not on PyPI, so `download_models.py` **clones the
  upstream repo** into `MODELS_DIR/AudioSep_src` and the runner adds it to
  `sys.path`, building the model via the upstream `pipeline.build_audiosep`.
  (The CLAP encoder resolves its checkpoint via a relative path, so the runner
  briefly `chdir`s into the source root during import.)
- **Processing:** AudioSep works in **mono at 32 kHz**, so the runner downmixes
  and resamples, runs **chunked inference** (30 s windows, 1 s overlap with a
  linear cross-fade to avoid edge artifacts), then resamples back to the project
  rate and duplicates the mono result to stereo.
- Two weight files are downloaded (~920 MB U-Net + ~2.4 GB CLAP query encoder).

### A note on strings quality

There is no high-quality supervised open model dedicated to strings, so AudioSep
is the most practical local option. It delivers solid isolation on most
material but can leave residual horns/pads in dense mixes. Because the query is
just text, you can tune it per job (e.g. `cello solo`, `violin pizzicato`).

---

## Model summary

| Model | Source | Approx. size | Downloaded by |
|-------|--------|--------------|---------------|
| Demucs `htdemucs_6s` | `demucs` package (torch hub) | ~350 MB | automatic, on first use |
| DrumSep MDX23C (+ YAML) | jarredou GitHub release | ~420 MB | `download_models.py` |
| AudioSep U-Net | Audio-AGI HF Space | ~920 MB | `download_models.py` |
| AudioSep CLAP query encoder | Audio-AGI HF Space | ~2.4 GB | `download_models.py` |
| AudioSep source tree | Audio-AGI GitHub | — (git clone) | `download_models.py` |

Model file locations, URLs, and the default option values are declared in
`backend/spectralayers/config.py`.
