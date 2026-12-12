# Audio Fingerprint Lab

A small MATLAB DSP lab: clean up WAV audio with FIR filters, then identify which of 9 songs a query clip came from using spectrogram fingerprints.

**The hard problem:** two recordings of the same song never match sample for sample, so audio cannot be identified by comparing waveforms. This lab reduces each clip to pairs of spectrogram peaks, which by construction do not depend on where in the song the clip starts, and compares clips by the overlap of those pairs.

## Highlights

- **FIR filter design and analysis.** Three Hamming-window filters built with `fir1` at a 3 kHz cutoff (64-order low-pass, 32-order low-pass, 64-order high-pass), with magnitude and phase response plots. The 32-order filter shows the wider transition band that comes from a shorter filter.
- **Peak-pair fingerprints.** Local maxima in the magnitude spectrogram (window 4096, overlap 2048) are linked into `[f1, f2, deltaT]` hashes.
- **Jaccard matching.** A query clip is scored against each song in a 9-song local database by Jaccard similarity over unique hashes, and the highest score wins.
- **Three independent scripts, 442 lines of MATLAB.** Ingest, filter, and match run as separate entry points.

```mermaid
flowchart LR
    wav["Local WAV files"] --> ingest["ingest_audio_examples.m<br/>metadata, mono waveform plots"]
    ingest --> filt["run_filter_pipeline.m<br/>FIR low-pass and high-pass, response plots"]
    wav --> match["run_fingerprint_matcher.m<br/>spectrogram peak pairs, Jaccard score"]
    match --> out["Best match among 9 songs"]
```

## Quick start

Requires MATLAB (developed on R2025b) with the Signal Processing Toolbox. Audio is not included in the repo, so add your own WAV files first (see [Local Audio Layout](#local-audio-layout)). Then, in MATLAB from the repository root:

```matlab
cd src
ingest_audio_examples       % metadata and waveform plots
run_filter_pipeline         % FIR filtering and response plots
run_fingerprint_matcher     % build the 9-song database and match data/queries/query.wav
```

## Status

Finished coursework-scale lab. All three stages are implemented. No match accuracy has been measured or recorded, and the audio files and generated figures are kept out of the repo, so results are not reproducible without supplying your own audio.

## Features
| Area | Status | Engineering Signal |
|---|---:|---|
| WAV ingestion | Implemented | Uses MATLAB audio I/O with file validation and metadata extraction |
| Waveform analysis | Implemented | Converts stereo inputs to mono and exports time-domain plots |
| FIR filtering | Implemented | Applies 64-order low-pass, 32-order low-pass, and 64-order high-pass filters at 3 kHz |
| Response analysis | Implemented | Exports magnitude and phase response plots versus rad/sample and Hz |
| Fingerprint generation | Implemented | Builds spectrogram peak-pair hashes from local WAV clips |
| Fingerprint matching | Implemented | Scores query clips against a 9-song database with Jaccard similarity |

## Pipeline
```text
WAV files
  -> ingest_audio_examples.m
  -> run_filter_pipeline.m
  -> run_fingerprint_matcher.m
```

The scripts are intentionally separate entry points so each processing stage can be run, validated, and extended independently.

## Repository Structure
```text
audio-fingerprint-lab/
|
├── data/
|   ├── examples/          local ingestion/filtering WAV inputs
|   └── recordings/        optional local recordings
|
├── src/
|   ├── ingest_audio_examples.m
|   ├── run_filter_pipeline.m
|   └── run_fingerprint_matcher.m
|
├── figures/               generated plots, ignored by Git
├── docs/
└── portfolio/
```

Additional local-only folders are created when running the full pipeline:
```text
data/processed/
data/source_audio/
data/fingerprint_db/
data/queries/
```

## Running From A Shell
The same stages can be run in batch mode from the repository root. The path below is the macOS default for R2025b; use `matlab -batch` if MATLAB is on your `PATH`.

Ingestion and waveform export:
```bash
/Applications/MATLAB_R2025b.app/bin/matlab -batch "cd src; ingest_audio_examples"
```

FIR filtering and response plots:
```bash
/Applications/MATLAB_R2025b.app/bin/matlab -batch "assert(~isempty(which('fir1')), 'fir1 unavailable'); cd src; run_filter_pipeline"
```

Fingerprint matching:
```bash
/Applications/MATLAB_R2025b.app/bin/matlab -batch "assert(~isempty(which('spectrogram')), 'spectrogram unavailable'); cd src; run_fingerprint_matcher"
```

## Local Audio Layout
The ingestion and filtering scripts expect:
```text
data/examples/pirates.wav
data/examples/papas megalitriti.wav
```

The fingerprint matcher expects:
```text
data/fingerprint_db/song01.wav
data/fingerprint_db/song02.wav
data/fingerprint_db/song03.wav
data/fingerprint_db/song04.wav
data/fingerprint_db/song05.wav
data/fingerprint_db/song06.wav
data/fingerprint_db/song07.wav
data/fingerprint_db/song08.wav
data/fingerprint_db/song09.wav
data/queries/query.wav
```

Local WAV files and generated artifacts are intentionally ignored by Git.

## Implementation Notes
- FIR filters are designed with `fir1` and Hamming windows.
- The 32-order low-pass filter demonstrates the wider transition band that comes from reducing filter order.
- Fingerprints are generated from local maxima in the magnitude spectrogram.
- Each fingerprint row stores `[f1, f2, deltaT]`, linking two nearby spectral peaks.
- Query matching uses Jaccard similarity over unique fingerprint hashes.

## Technical Stack
- MATLAB R2025b
- Signal Processing Toolbox
- WAV audio I/O
- FIR filter design
- Spectrogram analysis
- Local peak detection
- Hash-based similarity scoring

## Local Data Policy
This repository is designed to be public without redistributing audio assets. Source audio, processed WAV files, generated figures, and private notes remain local-only.

---

Built by Moustafa Nasr · [github.com/div0rce](https://github.com/div0rce) · [linkedin.com/in/mn801](https://www.linkedin.com/in/mn801)
