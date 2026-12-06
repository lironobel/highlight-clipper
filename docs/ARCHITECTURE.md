# Architecture

## Overview

```mermaid
flowchart TB
    subgraph Detect
        M[monitor<br/>polls watch list] --> V{stream ended<br/>and VOD ready?}
    end
    V -->|yes| R[runner<br/>one job per stream]

    subgraph Pipeline [Pipeline - each stage skips if its output exists]
        R --> DL[audio download]
        DL --> T[transcribe<br/>faster-whisper, GPU lock]
        T --> A1[analysis stage 1<br/>cheap model scans all windows]
        A1 --> A2[analysis stage 2<br/>strong model on survivors only]
        A2 --> SC[score computed in code]
        SC --> CU[curate<br/>dedupe, overlap, cap]
        CU --> CUT[cut<br/>range download, align, trim silence]
        CUT --> PK[package<br/>thumbnail, description, Shorts]
    end

    PK --> AP[Telegram approval<br/>video preview + buttons]
    AP -->|approved| UQ[upload queue<br/>spread over day, quota aware]
    UQ --> YT[(YouTube)]
    YT --> AN[analytics<br/>views, CTR, subscribers]

    subgraph Ops [Operations]
        WD[watchdog] -.-> M
        HC[healthchecks.io heartbeat] -.-> M
        BG[per-job cost tracking<br/>monthly budget] -.-> A2
    end
```

## Modules

The production code is being migrated module by module. Each row is filled in as the module arrives,
including how it behaves when it fails.

| Module | What it does | Depends on | On failure |
|---|---|---|---|
| monitor | Loop that detects live streams, waits for the stream to end and for the VOD, then starts a job | Platform APIs, yt-dlp | Keeps polling; heartbeat stops so the external monitor alerts |
| runner | Runs all stages for one stream in order | All stages | Stage outputs stay on disk; a re-run resumes from the last missing output |
| transcribe | Chunked speech-to-text with word timestamps | faster-whisper, GPU | Falls back to a smaller batch on GPU out-of-memory |
| analyze | Two-stage moment detection; code computes the final score | Claude API | Retries; cached results are reused on re-run |
| curate | Removes duplicates and overlaps, applies threshold and cap | analyze output | - |
| cut | Downloads ranges, aligns them against the full audio, trims silence, burns captions | ffmpeg, yt-dlp | Misaligned or mismatched clips are blocked from approval |
| package | Thumbnail, title, description, credits, vertical Shorts | OpenCV, Claude, Gemini | - |
| approve | Sends previews to Telegram with decision buttons | Telegram Bot API | Clip waits in pending state |
| upload queue | Schedules uploads and manages API quota | YouTube Data API | Stays queued and retries in the next slot |
| analytics | Views, CTR, subscribers, weekly summary | YouTube Analytics API | - |

## Configuration

- In the showcase repository all secrets come from environment variables (`.env`, see `.env.example`).
- The production repository still reads some settings (Telegram, heartbeat URL) from git-ignored JSON files;
  moving them to environment variables is part of the migration.

## Constraints

- Transcription needs an NVIDIA GPU. The first Docker setup will cover the CPU-only stages (analysis on a
  saved transcript, cutting, packaging) so the project can run anywhere.
- The production system runs on Windows. Paths and start scripts are being made cross-platform as modules move.
