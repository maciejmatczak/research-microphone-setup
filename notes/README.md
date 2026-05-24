# Notes — Index

Curated reference knowledge synthesized from `research/` reports. Reader-friendly, tutorial-style. Each plugin/topic note explains *what*, *why*, *how to tune*, and *common mistakes* — not just settings.

Specialized notes (hardware, fundamentals, apps, plugins) hold depth. **Implementation plans** hold the full runbook to build and verify the active stack in one place.

## Top-level

| File / folder | Purpose |
|---|---|
| [`hardware.md`](./hardware.md) | M-Track Solo + XM8500: setup, gain staging, mic placement |
| [`implementation-plans/`](./implementation-plans/) | Install runbooks — **active:** [Cantabile + VB-CABLE](./implementation-plans/cantabile-vb-cable.md) |

## Folders

| Folder | Purpose |
|---|---|
| [`audio/`](./audio/) | Audio theory: fundamentals, signal chain |
| [`apps/`](./apps/) | Host and routing software (APO, Wave Link, VST hosts, …) |
| [`vst-plugins/`](./vst-plugins/) | Per-plugin methodology notes |
| [`implementation-plans/`](./implementation-plans/) | Step-by-step build + verification for the active architecture |

## Reading order for first-time setup

1. [`audio/fundamentals.md`](./audio/fundamentals.md) — concepts you need before touching anything
2. [`audio/signal-chain.md`](./audio/signal-chain.md) — the whole picture (why each stage exists)
3. [`hardware.md`](./hardware.md) — get the analog side right *before* software
4. [`apps/software-landscape.md`](./apps/software-landscape.md) — compare architecture choices; then the matching app note in [`apps/`](./apps/) if needed
5. [`implementation-plans/cantabile-vb-cable.md`](./implementation-plans/cantabile-vb-cable.md) — install, route, tune, verify (active track)
6. [`vst-plugins/`](./vst-plugins/) — per-plugin tuning (chain order in `audio/signal-chain.md`)

## Status

Phase 5 synthesis complete for the **Cantabile Lite + VB-CABLE** active track. Other architectures remain in [`apps/software-landscape.md`](./apps/software-landscape.md) for comparison. See [`../TODO.md`](../TODO.md).
