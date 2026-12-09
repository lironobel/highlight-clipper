# CLAUDE.md

Automatic Highlight Clipping System: detects the end of a live stream, transcribes it, analyzes it with an AI model, cuts highlight clips and packages them (thumbnail, vertical shorts, description) for review and upload.

This repo contains only the core pipeline, with a demo mode. No customer, pricing or business-layer code.

## Session start protocol
At the start of every conversation, read:
1. `_workspace/CLAUDE_PERSONAL.md`
2. the top of `_workspace/TASKS.md`
3. `_workspace/LEARNING.md`
4. the latest entry in `_workspace/SESSION_LOG.md`

Then summarize where we are in three lines and ask what to do today.
`_workspace/` is local only (gitignored). If it is missing, say so and ask.

## Session end protocol
When the session ends (or the user says "close"): update `TASKS.md`, `LEARNING.md`, `SESSION_LOG.md`, add an ADR under `docs/adr/` if a decision was made, and write a "start here next time" line.

## Working rules
- Language: conversation in Hebrew. Code, README and technical docs in English.
- Step by step, with approval before each step. Do not run anything on the machine without the user's go-ahead.
- Edit existing files; do not rewrite whole files.
- Say when something did not work and why. Say when a new conversation would help.

## Project layout (target)
```
README.md
CLAUDE.md
docs/ARCHITECTURE.md      architecture diagram and module table
docs/adr/                 architecture decision records (one file per decision)
src/                      core pipeline: transcribe, analyze, cut, package
tests/                    unit/ and integration/
.env.example              the only env file that is committed
```
Layout will be confirmed against the code when modules are migrated.

## Testing
- pytest. Unit tests in `tests/unit/`, integration tests in `tests/integration/`.
- Coverage is measured with `pytest-cov` and reported in CI.
- Tests must not need Windows paths, a GPU, network access or real API keys. Anything that does is marked and skipped by default.

## Security
- Never put a secret (API key, token, password) in code, a Dockerfile, an image or Git.
- Secrets come from `.env` (gitignored) locally and from GitHub Secrets in CI. Only `.env.example` is committed.
- Before every commit, scan staged changes for secrets (`sk-ant-`, `AIza`, Telegram bot tokens, `ya29.`, `GOCSPX-`).
- No customer data, pricing or internal business data in this repo.
- Without an API key the system runs in demo mode (see `docs/adr/0001-external-api-key-and-demo-mode.md`).

## Git
- Work on `feature/<topic>` branches. Do not push to `main` without explicit approval.
- Small commits with clear messages.
- Before every commit run `git status` and confirm `_workspace/` and `.env` are not staged.
