# REEL INTELLIGENCE

Platform-independent, local-first multimodal intelligence workbench.

## Implemented increments

- **RI-001 — Canonical Contract Validator**
- **RI-002 — Safe Local File Intake**
- **RI-003 — FFprobe Metadata Inspection**
- **RI-004 — Local SQLite Asset Catalog**
- **RI-005 — Bounded Temporal Extraction**
- **RI-006 — Local Modality Processors and Analysis CLI**
- **RI-007 — Canonical Evidence and Timeline Construction Foundation**
- **RI-WEB — Offline Browser Workbench**
- **GitHub Actions — CI, manual operator, artifact packaging, and Pages publisher**

## Install

From this directory:

```bash
python -m pip install -e ".[dev]"
```

## RI-001 — Canonical contracts

Strict validation for Asset, Analysis Manifest, Timeline Event, Evidence, and Claim records, including timezone-aware timestamps, SHA-256 validation, non-negative media offsets, interval ordering, and cross-record references.

```bash
ri-validate path/to/asset.json
ri-validate path/to/bundle.json
cat bundle.json | ri-validate -
```

Exit codes: `0` valid; `2` invalid or unreadable input.

## RI-002 — Local file intake

Supports MP4, MP3, WAV, JPEG, PNG, and PDF. Uses streaming SHA-256 hashing, extension/signature checks, content-addressed IDs, safe path handling, deterministic directory intake, and duplicate elimination. It does not copy, move, upload, decode, or modify source files.

```bash
ri-intake path/to/sample.mp4
ri-intake /path/to/media
ri-intake /path/to/media --no-recursive
```

## RI-003 — FFprobe metadata

Optional FFprobe integration extracts container and stream metadata such as duration, size, bitrate, codec, dimensions, sample rate, and channels. FFprobe must be installed separately. Calls use argument arrays, no shell, bounded timeouts, and sanitized output. This stage does not decode or semantically understand media.

```bash
ri-probe path/to/sample.mp4
ri-probe path/to/sample.mp4 --ffprobe /usr/bin/ffprobe --timeout 15
```

## RI-004 — SQLite catalog

Local SQLite persistence for canonical Asset records and normalized probe metadata. Supports idempotent insertion, hash uniqueness, media-type filtering, pagination, lookup, versioned schema, and transactions.

```bash
ri-catalog init --db .reel-intelligence/catalog.sqlite3
ri-catalog add path/to/sample.mp4 --db .reel-intelligence/catalog.sqlite3
ri-catalog add path/to/sample.mp4 --db .reel-intelligence/catalog.sqlite3 --probe
ri-catalog list --db .reel-intelligence/catalog.sqlite3 --media-type video
ri-catalog show asset-id --db .reel-intelligence/catalog.sqlite3
```

Keep local catalog databases out of the public repository.

## RI-005 — Bounded temporal extraction

Optional FFmpeg integration for local MP4, MP3, and WAV files:

- Samples video frames as JPEG at a configurable interval, with a hard frame-count cap.
- Extracts the first audio stream as mono 16 kHz PCM WAV, with a maximum processing duration.
- Uses argument-array subprocess execution, no shell, and bounded timeouts.
- Requires a new output directory. On failure, only the destination created by that attempt is removed.
- Source media is never modified. The returned manifest contains relative paths and approximate frame timestamps.
- FFmpeg and FFprobe are external optional executables.

```bash
ri-extract input.mp4 --output ./derived/clip-001 --interval 5 --max-frames 120
```

Native FFmpeg integration with real media remains NOT RUN; automated tests use fake executables to verify command behavior and failure handling.

## RI-WEB — Offline browser workbench

A dependency-free, responsive RTL static web app is available in `web/`.

### Open and install

- Open `web/index.html` from a local static HTTP server, or publish the folder with GitHub Pages.
- For PWA installation and service-worker caching, use an HTTPS origin (GitHub Pages provides HTTPS).
- After the first successful load, the service worker caches the app shell for later offline use.
- On Android, open the HTTPS deployment in the browser and use **Add to Home screen**.

### Local Engine

1. Switch **LOCAL ENGINE** on.
2. Select or drop MP4, MP3, WAV, JPEG, PNG, or PDF files.
3. The browser checks extension and file signature, computes SHA-256, and reads browser-exposed image/audio/video metadata.
4. Export a JSON report.

The file inspection flow does not upload media, call a remote API, or persist selected file bytes. Browser SHA-256 is incremental: the app reads 4 MiB chunks and maintains a bounded-memory hash state, so it does not load the entire media file into RAM.

The browser workbench is a local intake/inspection surface, not the complete semantic engine. It does not perform ASR, OCR, scene understanding, or evidence/claim generation. Browser-generated Asset records use `source.kind=browser_local_file`; they are reports and are not silently inserted into the Python SQLite catalog.

## GitHub Actions operator

The manual operator workflow is `.github/workflows/ri-workbench.yml`.

- `self_check`: installs the project, compiles Python, runs tests, verifies CLIs, and checks static web files.
- `validate_project`: performs the same checks and packages the static workbench as a downloadable ZIP artifact (14-day retention).

The dashboard links to the current PR Checks page for the feature branch. Once a check run completes, a repository writer can use GitHub's **Re-run jobs** control. The manual `workflow_dispatch` operator becomes available after its workflow definition is present on the default branch; GitHub requires that for manually dispatched workflows.

No token is embedded in the web app. The workflow uses read-only repository permissions and does not receive personal media files. Jobs run on temporary GitHub-hosted runners, which are decommissioned after completion.

The CI workflow also packages the static workbench and uploads it as an artifact after the Python matrix passes.

## GitHub Pages deployment

A dedicated publisher is provided at `.github/workflows/ri-pages.yml`. After merging to the default branch:

1. Open repository **Settings → Pages**.
2. Set **Build and deployment → Source** to **GitHub Actions**.
3. Run the Pages workflow manually or push a relevant change to `main`.

Only `projects/reel-intelligence/web/` is published. No always-on server, API service, or database is required. The deployment URL is reported by the workflow.

## Run tests

```bash
python -m pytest -q
```

GitHub Actions tests Python 3.10, 3.12, and 3.13, compiles the package, checks all five CLI entry points, and runs Node-based SHA-256 test vectors.

## Current status and limitations

- RI-001 through RI-007 foundation: implemented; the current `main` commit `84a256fab0e68ed7ea511117af3efb539c8b789d` passed [CI run #48150827649](https://github.com/metsam-mastem/VINT/actions/runs/48150827649), including Python 3.10/3.12/3.13, native OCR/PDF/FFmpeg/FFprobe fixture integration, and workbench packaging.
- RI-WEB: static PWA shell and local file-inspection surface implemented; browser runtime/E2E verification NOT RUN.
- ZIP/archive inspection and safe extraction: not implemented.
- Local OCR, selectable/scanned-PDF text extraction, ASR, scene detection, bounded video-frame extraction/OCR, and canonical evidence/timeline generation: implemented as local adapters. Semantic claim generation, semantic reasoning, search/index, and human review UI: not implemented.
- Native processor integration: PASS on generated synthetic image/PDF/video fixtures in CI; validation against representative user media remains NOT RUN.
- Android/Windows packaging and Redmi/Lenovo device benchmarks: NOT RUN.
- GitHub Pages publishing: workflow is present; deployment requires Pages configuration and the workflow on the default branch.
- GitHub Actions remote operator: workflow is present on this feature branch; manual dispatch requires it to be merged to the default branch.

Do not infer full semantic understanding or product completion from the implemented foundations.

## Local-first and privacy

The Python intake reads only paths supplied by the operator and does not transmit data. Asset records avoid absolute source paths. FFprobe output is normalized and omits arbitrary metadata tags. Do not commit source media, transcripts, personal data, credentials, or local caches to this public repository.


## RI-006 — Local modality processors and RI-007 foundation

The local processing layer now includes optional adapters:

| Processor | Local executable | Input | Output |
|---|---|---|---|
| OCR | Tesseract | JPEG/PNG | Text, word confidence, bounding boxes |
| PDF text | Poppler pdftotext | PDF | UTF-8 page text with page boundaries |
| ASR | whisper.cpp whisper-cli + supplied model | MP3/WAV or extracted WAV | Millisecond transcript segments |
| Scene detection | FFmpeg | MP4 | Timestamp-only scene-change markers |

No model or executable is downloaded automatically. No external model is mandatory. The processor adapters run locally, use argument-array subprocess calls with shell disabled, enforce timeouts and output limits, and normalize their results.

### One-command analysis

The new ri-analyze CLI chooses processors based on the input file type, builds canonical Evidence and Timeline records, validates cross-record references, and writes a new output directory.

Image OCR:

    ri-analyze slide.png --output ./runs/slide-001 --tesseract tesseract --ocr-languages eng+fas

PDF text:

    ri-analyze report.pdf --output ./runs/report-001 --pdftotext pdftotext

Local ASR:

    ri-analyze interview.wav --output ./runs/interview-001 --whisper-model ./models/ggml-tiny.bin --whisper-cli whisper-cli

Video analysis with resource limits:

    ri-analyze clip.mp4 --output ./runs/clip-001 --ffmpeg ffmpeg --ffprobe ffprobe --tesseract tesseract --whisper-model ./models/ggml-tiny.bin --whisper-cli whisper-cli --frame-interval 10 --max-frames 24 --max-duration 300

Add --strict to fail the run instead of returning a partial manifest when an optional processor fails. Without strict mode, unavailable processors become explicit warnings and the manifest status is partial.

### Analysis output

A successful run creates:

    runs/clip-001/
    ├── analysis.json
    ├── run_manifest.json
    ├── pdf-pages/              # only when scanned-PDF rendering is used
    └── derivatives/
        ├── frames/
        └── audio.wav

The report includes the original Asset, Analysis Manifest, Evidence, Timeline Events, processor statuses, warnings, relative derivative paths, and an intentionally empty claims array. Evidence IDs are deterministic for the same asset, locator, processor and observation. Timeline events link to their evidence records. The engine does not fabricate semantic claims from text extraction.

The output directory must not already exist. Existing data is never overwritten. Reports avoid absolute source paths; warnings redact known source and output paths.

### Local bootstrap scripts

From the repository root:

    bash scripts/bootstrap-local.sh
    bash scripts/check-local-tools.sh

On Windows PowerShell:

    .\scripts\bootstrap-local.ps1

These scripts create a Python virtual environment, install the project and development tests, and report which optional local executables are available. They do not install external model weights or silently change system packages.

### Explicit capability boundary

The browser PWA still cannot launch native FFmpeg, Tesseract, Poppler, or whisper.cpp programs. Use the browser engine for local intake, hash and metadata inspection; use ri-analyze from a local terminal for modality processing and evidence/timeline generation. GitHub Actions checks and packages code only; it does not receive personal media.

RI-007 here is the canonical evidence/timeline construction foundation, not a finished semantic reasoning product. Search/index, a human review interface, semantic claim generation, and device/runtime qualification remain future work. Scanned-PDF rasterization and OCR fallback are implemented with a configurable page cap.
