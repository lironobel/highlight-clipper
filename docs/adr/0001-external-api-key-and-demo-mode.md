# ADR-1: External API key and demo mode

- **Status:** Accepted
- **Date:** 2026-12-03

## Context
Part of the system calls a paid external AI model. Someone running the project to evaluate it should not have to pay or obtain a key.

## Options considered
1. Every user brings their own key.
2. Demo mode with saved results.
3. Combination of both.

## Decision
Combination. With a key in `.env`, the system runs for real. Without a key, it runs in demo mode on a short sample clip using saved results.

## Why
Anyone can run and test it at no cost, and a real run is still possible.

## Trade-offs
The demo data has to be maintained and kept in sync with the real output format.
