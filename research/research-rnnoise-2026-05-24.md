# xiph/rnnoise (werman VST) — Denoise Stage Research

*Date: 2026-05-24*  
*Scope: ML denoise as first plugin in voice chain; XM8500 + M-Track Solo @ 48 kHz; gate replacement.*

---

## TL;DR

- Use **werman/noise-suppression-for-voice** VST wrapper of Xiph rnnoise — first stage after the interface.
- **48 kHz, 16-bit** is the supported path; set Windows and interface to 48000 Hz.
- **No separate noise gate** in our stack; rnnoise + optional VAD replaces it.
- **VAD Threshold** ~85–95%, **Grace Period** ~200 ms; retroactive grace adds latency — leave at 0 for calls.
- Disable **double denoise** only if artifacts appear (app Krisp/Teams + rnnoise); default policy: app suppression may stay on.
- Place **before** Nova and Kotelnikov; never after compression.

---

## What it is

RNNoise is a recurrent-neural-network speech enhancer (Xiph.Org). The **werman** project wraps it as VST2/LV2/LADSPA for real-time use. It estimates per-band gains (~22 Bark bands, 10 ms frames) to suppress noise while speech is present and attenuate between phrases.

- Origin: https://github.com/xiph/rnnoise  
- Wrapper: https://github.com/werman/noise-suppression-for-voice  
- Paper: Valin, hybrid DSP/deep learning full-band speech enhancement (2018)

---

## Role in our chain

| Position | First VST after interface |
| Replaces | Traditional noise gate for meeting use |
| Does not fix | Bad mic, clipping ADC, room reverb (can worsen if misclassified) |

---

## Controls (werman VST)

| Control | Meaning | Starting point |
|---------|---------|----------------|
| **VAD Threshold (%)** | Below this voice probability, output is silenced | 90% (range 85–95% typical) |
| **VAD Grace Period (ms)** | Hold audio after last voice detection | 200 ms |
| **Retroactive VAD Grace (ms)** | Extends grace before detected voice starts | **0** (adds latency) |

Without VAD, some loud non-voice sounds remain audible between phrases. With VAD too high, word onsets/ends get cut.

---

## 48 kHz requirement

README: plugin expects **16-bit, 48000 Hz**. Other rates may work unreliably. Align:

1. M-Track Solo / Windows Recording device → Advanced → **48000 Hz**  
2. Host processing at same rate  
3. VoIP codecs often native 48 kHz — avoids resampling

---

## Placement rationale

**Before HPF, EQ, and compressor** because:

1. Model trained on raw mic-like input; EQ/compression change spectra and hurt detection.  
2. Compressor makeup gain **amplifies** noise if denoise is downstream.  
3. Hard gate **after** rnnoise often chops tails rnnoise was smoothly attenuating.

---

## Gate vs rnnoise

| Tool | Behavior |
|------|----------|
| Noise gate | Amplitude threshold; mutes between words; does nothing during speech |
| rnnoise | ML suppression during and between speech; smoother |

**Our decision:** rnnoise only, no gate plugin.

---

## Common mistakes

| Symptom | Likely cause |
|---------|----------------|
| Chopped word starts/ends | VAD threshold too high or grace too short |
| Underwater / thin voice | Double denoise (rnnoise + Discord/Teams Krisp) |
| No effect | Wrong mic device; 44.1 kHz; chain order after comp |
| Worse with good mic | Over-aggressive; model confuses timbre with noise |

---

## CPU and format

- CPU: low (suitable for real-time meetings).  
- **Latest wrapper release:** [v1.10](https://github.com/werman/noise-suppression-for-voice/releases/tag/v1.10) (2024-05-18) — bundles **rnnoise v0.2** (improved denoising vs older builds). No newer tagged release as of 2026-05-24 web check.  
- Formats in v1.10: **VST2, VST3**, LV2, LADSPA, AU, AUv3 (Windows zip includes multiple folders — use the format your host loads).  
- **License:** wrapper is **GPL-3.0** (not BSD; rnnoise library remains BSD).

---

## Web verification (2026-05-24)

| Topic | Finding |
|-------|---------|
| Chain order | Bossett wiki still recommends **noise reduction first**, then gate/comp — aligns with rnnoise → EQ → compressor ([Bossett wiki](https://wiki.bossett.io/books/general/page/getting-professional-sounding-microphone-processing-across-your-whole-system)). |
| Discord + APO | GitHub #201 (Nov 2025): disable **“Bypass System Audio Input Processing”** in Discord so the processed mic/APO path is used — separate from Krisp on/off ([issue #201](https://github.com/werman/noise-suppression-for-voice/issues/201)). |
| APO quirks | #207: some Win11 setups need driver/audio-enhancement troubleshooting; Equalizer APO 1.4+ mentioned — treat as install debug, not chain design. |
| Upcoming | Open PR #236 (Feb 2026, not merged): **dry/wet mix**, README VAD default **85%** — watch release notes if you upgrade. |

---

## Sources

1. werman/noise-suppression-for-voice README — https://github.com/werman/noise-suppression-for-voice  
2. werman **v1.10** release — https://github.com/werman/noise-suppression-for-voice/releases/tag/v1.10  
3. Bossett wiki — rnnoise first in APO chain — https://wiki.bossett.io/books/general/page/getting-professional-sounding-microphone-processing-across-your-whole-system  
4. werman #201 (Discord bypass) — https://github.com/werman/noise-suppression-for-voice/issues/201  
5. NoiseReducerAI rnnoise guide — https://noisereducerai.com/rnnoise/  
6. Prior synthesis: `research/research-voice-signal-chain-2026-05-23.md`
