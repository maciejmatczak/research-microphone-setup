# Notes — Index

Curated reference knowledge synthesized from `research/` reports. Reader-friendly, tutorial-style. Each plugin/topic note explains *what*, *why*, *how to tune*, and *common mistakes* — not just settings.

## Top-level

| File | Purpose |
|---|---|
| [`hardware.md`](./hardware.md) | M-Track Solo + XM8500: setup, gain staging, mic placement |
| [`implementation-plan.md`](./implementation-plan.md) | Step-by-step install + 2-level checklist + elaborated notes |

## Folders

| Folder | Purpose |
|---|---|
| [`audio/`](./audio/) | Audio theory: fundamentals, signal chain |
| [`apps/`](./apps/) | Host and routing software (APO, Wave Link, VST hosts, …) |
| [`vst-plugins/`](./vst-plugins/) | Per-plugin methodology notes |

## Reading order for first-time setup

1. [`audio/fundamentals.md`](./audio/fundamentals.md) — concepts you need before touching anything
2. [`audio/signal-chain.md`](./audio/signal-chain.md) — the whole picture (why each stage exists)
3. [`hardware.md`](./hardware.md) — get the analog side right *before* software
4. [`apps/software-landscape.md`](./apps/software-landscape.md) — compare architecture choices before installing apps; then read the matching app note when Phase 3 adds it
5. [`vst-plugins/`](./vst-plugins/) — per-plugin tuning (read in chain order, see `audio/signal-chain.md`)
6. [`implementation-plan.md`](./implementation-plan.md) — execute the checklist

## Status

Phase 2 architecture synthesis is complete. The software landscape now reflects the refreshed app research; app-specific notes are still pending Phase 3. See [`../TODO.md`](../TODO.md).
