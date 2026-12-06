# Automatic Highlight Clipping System

An automated pipeline that turns long livestreams into ready-to-publish YouTube clips and Shorts.
It watches channels on Kick, Twitch and YouTube, waits for a stream to end, transcribes it on a local GPU,
uses LLMs to find the moments worth watching, cuts and edits them, packages each clip
(thumbnail, title, description, Shorts) and sends it to a human for approval on Telegram before it is uploaded.

The system runs in production on a live YouTube channel. Content is in Hebrew.

> **Status:** this repository is the public, cleaned-up home of the project.
> The core modules are being migrated here step by step from the private production repository,
> together with tests, Docker and CI. See [Roadmap](#roadmap).

---

## Why I built this

Turning a long video into short clips is slow, repetitive manual work: someone has to watch hours of footage,
find the moments that matter and cut them. I noticed that almost any repetitive task like this can be automated.
Instead of a person doing the editing, an agent can listen to the content the way a person would,
recognize the moments worth keeping, and cut them.

I started with livestreams, but the idea was never limited to them. The same approach works for podcasts and
for anything that needs editing from long to short.

## How it works

```mermaid
flowchart LR
    A[Stream monitor<br/>Kick / Twitch / YouTube] -->|stream ended, VOD ready| B[Pipeline runner]
    B --> C[Audio download<br/>yt-dlp]
    C --> D[Transcription<br/>faster-whisper on GPU]
    D --> E[Moment detection<br/>2-stage LLM analysis]
    E --> F[Curation<br/>dedupe, filter, cap]
    F --> G[Cut and edit<br/>ffmpeg]
    G --> H[Packaging<br/>thumbnail, description, Shorts]
    H --> I[Human approval<br/>Telegram bot]
    I -->|approved| J[Upload queue<br/>YouTube Data API]
    J --> K[Analytics<br/>views, CTR, subscribers]
    K -.->|feedback| E
```

| Stage | What it does |
|---|---|
| **Monitor** | A loop checks a watch list every few minutes, detects when a stream ends and waits for the recording (VOD) to become available. |
| **Runner** | Orchestrates the stages for one stream. Every stage skips work whose output already exists, so a crashed run resumes where it stopped. |
| **Transcription** | faster-whisper on a local GPU. Long audio is split into chunks so memory stays flat, with a fallback to a smaller batch if GPU memory runs out. A GPU lock keeps jobs from colliding. |
| **Moment detection** | Two stages: a cheap model scans every window and keeps only promising regions; a stronger model analyses only those. The final score is computed in code from factual fields the model returns, not taken from the model directly. |
| **Curation** | Removes duplicates across streams and overlapping moments, filters by threshold and caps how many clips reach approval. |
| **Cut and edit** | Downloads only the needed ranges, aligns the cut against the full audio, starts on speech instead of silence, trims dead air and burns in captions. |
| **Packaging** | Thumbnail with face detection (OpenCV) and vision checks, YouTube title, description and credits, and vertical 9:16 Shorts. |
| **Approval** | Every clip is sent to Telegram as a video preview with decision buttons. Nothing is published without a human yes. |
| **Upload queue** | Spreads uploads over the day and manages the YouTube API quota. |
| **Analytics** | Pulls views, CTR and subscribers from the YouTube Analytics API and sends a weekly summary. |

More detail per module: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Engineering highlights

- **Idempotent, resumable stages.** Each stage checks for its own output first, so a power cut or crash costs minutes, not a full re-run.
- **Reliability.** Retries and fallbacks between providers, automatic restart after power loss, a local watchdog, and an external heartbeat to healthchecks.io that alerts when the machine itself is down.
- **Cost control.** API cost is tracked per job against a monthly budget; the two-stage analysis sends only filtered text to the expensive model; results are cached so a re-run does not pay twice.
- **Human in the loop.** The model proposes, a person approves. Approval happens from a phone in seconds.
- **Real-world edge cases.** Discontinuous HLS playlists that silently return the wrong segment, truncated model output, misaligned downloads, and GPU driver issues, each handled with a dedicated check.

## Tech stack

**Language:** Python
**Speech and vision:** faster-whisper (GPU), OpenCV, onnxruntime
**LLMs:** Anthropic Claude API, Google Gemini API
**Media:** ffmpeg, yt-dlp, Pillow
**Integrations:** YouTube Data and Analytics APIs, Telegram Bot API, healthchecks.io
**Testing:** pytest

## Configuration and secrets

Secrets are never stored in code or in git. Copy `.env.example` to `.env` and fill in your keys.
The YouTube OAuth files (`client_secret.json`, `youtube_token.json`) are git-ignored as well.

## Roadmap

- [x] README, architecture diagram, `.env.example`
- [ ] Core modules migrated (transcription, analysis, cutting, packaging)
- [ ] `requirements.txt`, one-command install
- [ ] Demo mode: runs on a short sample clip with cached results, no API keys needed
- [ ] Unit and integration tests with pytest, code coverage
- [ ] Docker and Docker Compose for local runs (CPU path first)
- [ ] GitHub Actions running tests on every push
- [ ] Architecture decision records (`docs/adr/`)
- [ ] Real usage, performance and cost metrics
- [ ] 2-3 minute demo video

## How it was built

I designed this system and built it with agentic AI coding tools (Claude Code), and I review, debug and
operate it myself every day. This repository is also where I document how each part works, so that every
module can be explained, tested and changed without relying on AI.

## Author

**Liron Nobel** - Software Practical Engineer
[LinkedIn](https://linkedin.com/in/liron-nobel) · [GitHub](https://github.com/lironobel)
