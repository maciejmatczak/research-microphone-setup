# xiph/rnnoise (werman VST)

## What it is

Real-time **ML noise suppression** for voice (Xiph RNNoise), packaged as a VST by **werman/noise-suppression-for-voice**.

- **Origin:** https://github.com/xiph/rnnoise  
- **VST wrapper:** https://github.com/werman/noise-suppression-for-voice  
- **License:** BSD (rnnoise library); **GPL-3.0** (werman wrapper)
- **Recommended build:** [v1.10](https://github.com/werman/noise-suppression-for-voice/releases/tag/v1.10) (2024-05-18, rnnoise v0.2) — VST2 and VST3 in Windows zip

## Stage in the chain

**First plugin after the interface** — denoise / smarter gate replacement. No separate gate in our stack.

See [`../audio/signal-chain.md`](../audio/signal-chain.md).

## What each control does

| Control | Meaning |
|---------|---------|
| **VAD Threshold (%)** | If estimated probability that audio is voice is below this, output is silenced. Higher = more aggressive muting between words. |
| **VAD Grace Period (ms)** | How long to keep audio after voice drops below threshold (protects word endings). |
| **Retroactive VAD Grace (ms)** | Extends grace *before* detected voice starts. **Adds latency** — use 0 for live calls. |

RNNoise itself runs continuously; VAD only gates silence.

Link: voice vs noise — [`../audio/fundamentals.md`](../audio/fundamentals.md) (if present); 48 kHz — required below.

## Starting settings (XM8500 @ 48 kHz)

| Control | Value |
|---------|-------|
| VAD Threshold | **90%** (try 85–95%) |
| VAD Grace Period | **200 ms** |
| Retroactive VAD Grace | **0 ms** |

**Prerequisite:** Windows + M-Track recording format **48000 Hz**, 16- or 24-bit (plugin path is 16-bit 48 kHz per wrapper docs).

## How to tune by ear

1. With downstream plugins bypassed, speak at normal level — noise between sentences should drop, words should not clip at starts/ends.  
2. If **word endings cut off** → lower VAD threshold 5% or increase grace to 250 ms.  
3. If **fan still audible between phrases** → raise threshold slightly (e.g. 92–95%).  
4. If voice sounds **underwater** with Discord/Teams on → turn off app noise suppression for that client (double denoise).

## Common mistakes

| Symptom | Likely cause |
|---------|----------------|
| Chopped syllables | VAD too high / grace too short |
| No improvement | Wrong device; not 48 kHz; plugin after compressor |
| Worse than raw | Bad mic position; clipping; double app + rnnoise denoise |
| Keyboard still loud while talking | Expected — rnnoise reduces but does not remove loud impulsive noise during speech |

## References

- Research: [`../../research/research-rnnoise-2026-05-24.md`](../../research/research-rnnoise-2026-05-24.md)  
- werman README: https://github.com/werman/noise-suppression-for-voice
