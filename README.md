# Microphone Setup — Research & Knowledge Base

Curated research and notes for setting up a dynamic-mic voice chain on Windows for daily PC use (meetings, calls, occasional recording).

## Hardware

- **Audio interface:** M-Audio M-Track Solo
- **Microphone:** Behringer XM8500 (dynamic, cardioid)
- **OS:** Windows 11 25H2

## Software (current plan)

- **First architecture trials:** Wave Link 3 and VST host + VB-CABLE
- **Host candidates:** Cantabile first, Element second; DirectPipe as an emerging trial; Pedalboard3 as a lab-only conditional candidate
- **Fallback:** Equalizer APO for low-latency, low-footprint testing when weak failure visibility is acceptable
- **Target chain:** rnnoise -> TDR Nova -> TDR Kotelnikov -> TDR Nova -> TDR Limiter 6 GE

## Repository layout

| Path | Purpose |
|---|---|
| [`TODO.md`](./TODO.md) | Phased research & implementation plan |
| [`AGENTS.md`](./AGENTS.md) | Repo conventions for AI agents |
| [`research/`](./research/) | Deep research reports (web/forum sourced, dated) |
| [`notes/`](./notes/) | Curated reference notes synthesized from research |

## Start here

1. Read [`TODO.md`](./TODO.md) for the current phase.
2. Browse [`notes/README.md`](./notes/README.md) for the knowledge index.
3. When ready to set up, follow [`notes/implementation-plan.md`](./notes/implementation-plan.md).

## Status

**Phase:** Phase 3 app synthesis complete. Start with [`notes/apps/software-landscape.md`](./notes/apps/software-landscape.md), then read the app note for the architecture being tested.
