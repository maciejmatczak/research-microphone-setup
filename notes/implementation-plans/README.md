# Implementation Plans

Step-by-step runbooks for building and validating a daily microphone stack on this PC.

**Active track:** [Cantabile Lite + VB-CABLE](./cantabile-vb-cable.md) — VST host architecture with the rnnoise → TDR Nova → TDR Kotelnikov chain @ 48 kHz.

Other architectures remain documented for comparison in [`../apps/software-landscape.md`](../apps/software-landscape.md). Additional plans (e.g. Wave Link) may be added here if another track becomes active.

## Before you install

| Read first | Why |
|------------|-----|
| [`../audio/fundamentals.md`](../audio/fundamentals.md) | dB, gain staging, compression basics, latency |
| [`../hardware.md`](../hardware.md) | M-Track Solo + XM8500 setup and gain targets |
| [`../apps/software-landscape.md`](../apps/software-landscape.md) | Why VST host + cable vs integrated apps |
| [`../audio/signal-chain.md`](../audio/signal-chain.md) | Plugin order and peak policy |
| [`../apps/cantabile.md`](../apps/cantabile.md) | Host-specific risks and routing context |

## Reading order

1. Fundamentals + hardware (analog and concepts).
2. Software landscape (architecture choice — still comparative).
3. This folder — execute [`cantabile-vb-cable.md`](./cantabile-vb-cable.md).
4. [`../vst-plugins/`](../vst-plugins/) — tune each plugin after the chain loads.

## Status

| Plan | Status |
|------|--------|
| [cantabile-vb-cable.md](./cantabile-vb-cable.md) | Active — complete runbook including routing bench matrix, daily operability, and verification |

Hands-on work is executing that runbook on the machine. Deviations go back into [`../../research/`](../../research/) and the relevant [`../apps/`](../apps/) or plugin notes.
