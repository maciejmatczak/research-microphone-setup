# Apps — Host & Routing Software

Per-app notes and the architecture comparison for Windows voice processing.

| File | Purpose |
|---|---|
| [`software-landscape.md`](./software-landscape.md) | Architecture-first overview: integrated stack, host+cable, virtual mixer, APO, emerging tools |
| [`wave-link.md`](./wave-link.md) | Wave Link 3 — integrated app, VST3 effects, virtual mixes, startup and endpoint risks |
| [`vst-host-vb-cable.md`](./vst-host-vb-cable.md) | Shared host + VB-CABLE architecture — sample rate, latency, startup, failure checks |
| [`cantabile.md`](./cantabile.md) | Cantabile Lite — active host; ASIO routing caveat; runbook in [`../implementation-plans/cantabile-vb-cable.md`](../implementation-plans/cantabile-vb-cable.md) |
| [`element.md`](./element.md) | Element — second VST host to bench, flexible graph host, Windows endpoint caveats |
| [`voicemeeter.md`](./voicemeeter.md) | VoiceMeeter Potato — virtual mixer stack with built-in DSP and optional Insert bridge |
| [`equalizer-apo.md`](./equalizer-apo.md) | Equalizer APO — kernel APO fallback, VST2 chain, low latency, weak failure visibility |
| [`directpipe.md`](./directpipe.md) | DirectPipe — emerging mic-specific VST host, promising workflow, low public proof |
| [`pedalboard3.md`](./pedalboard3.md) | Pedalboard3 — conditional VST3-only visual host, lab-only for now |

## Reading Order

Start with [`software-landscape.md`](./software-landscape.md). Then read the note for the architecture being tested:

1. [`wave-link.md`](./wave-link.md) for the one-app integrated trial.
2. [`implementation-plans/cantabile-vb-cable.md`](../implementation-plans/cantabile-vb-cable.md) for the active plugin-host build; background in [`vst-host-vb-cable.md`](./vst-host-vb-cable.md) and [`cantabile.md`](./cantabile.md). [`element.md`](./element.md) remains a secondary host candidate.
3. [`voicemeeter.md`](./voicemeeter.md) if multi-source routing or built-in mixer DSP matters.
4. [`equalizer-apo.md`](./equalizer-apo.md) if a low-latency fallback is needed.
5. [`directpipe.md`](./directpipe.md) and [`pedalboard3.md`](./pedalboard3.md) only for emerging or lab experiments.
