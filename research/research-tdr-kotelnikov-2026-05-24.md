# TDR Kotelnikov — Voice Compressor Research

*Date: 2026-05-24*  
*Scope: Final dynamics stage; conservative meeting levels; no dedicated limiter after.*

---

## TL;DR

- **Last plugin** in chain: after rnnoise and Nova.  
- **Conservative voice:** ratio **2.5:1–3:1**, **~4–6 dB** gain reduction on loud phrases, peaks **−6 to −3 dBFS** after makeup.  
- **Peak Crest** ~3–6 dB for natural speech (smooth peak/RMS blend).  
- **Attack** ~10–20 ms, **Release Peak** ~80–150 ms (auto-release acceptable).  
- Replaces brick-wall limiter for our use case — VoIP apps add their own peak/AGC handling.

---

## What it is

TDR Kotelnikov (free GE) is a transparent **wideband compressor** with separate peak and RMS paths, dual release, and low distortion.

- Product: https://www.tokyodawn.net/tdr-kotelnikov/  
- Manual: https://docs.tokyodawn.net/kotelnikov-manual/ , PDF https://www.tokyodawn.net/labs/Kotelnikov/Manual.pdf

---

## Role in our chain

| Job | Detail |
|-----|--------|
| Even dynamics | Quiet syllables up, loud syllables down (via threshold + ratio) |
| Peak discipline | No separate limiter — makeup gain set so occasional peaks stay ≤ ~−3 dBFS |
| Not for | De-essing, HPF, noise removal (upstream stages) |

---

## Key controls

| Control | Voice use |
|---------|-----------|
| **Threshold** | RMS-based; lower = more compression. Tune for **4–6 dB GR** on loudest speech |
| **Ratio** | 2.5:1–3:1 for meetings; >4:1 sounds “radio” and fatiguing |
| **Attack** | 10–20 ms — lets consonants through; too fast = dull/thin |
| **Release Peak** | 80–150 ms — avoids pumping between words |
| **Release RMS** | Often >150 ms or auto; balances sustained level |
| **Peak Crest** | 3–8 dB sweet spot per manual; higher = smoother, lower = grabby |
| **Makeup gain** | Restore level after GR; watch peak meter → **−6 to −3 dBFS** peaks |

Threshold responds to **RMS** — peaks can be several dB above RMS; tune by ear and meter, not theory alone.

---

## Why Kotelnikov instead of Nova dynamics

Nova excels at frequency-specific work. Kotelnikov is a dedicated broadband compressor with proven peak/RMS timing — cleaner for “whole voice” level ride.

---

## No limiter after

Research (2026-05-23) recommended optional TDR Limiter 6 GE as insurance. **Phase 4 decision:** omit limiter; if Kotelnikov shows constant heavy GR, fix threshold/ratio/makeup or interface gain instead of adding a limiter.

Stress events (laugh, cough): occasional hotter peaks acceptable for VoIP; reduce makeup if encoders distort.

---

## Tuning procedure

1. Disable makeup; set ratio ~2.5:1, attack ~15 ms, release ~100 ms, peak crest ~4 dB.  
2. Lower threshold until normal speech shows **2–4 dB GR**; loud phrases **4–6 dB**.  
3. Add makeup until perceived loudness matches bypass-at-same-fader; confirm peaks on meter.  
4. Read a paragraph, laugh once — peaks should not sit at 0 dBFS.

---

## Common mistakes

| Symptom | Fix |
|---------|-----|
| Pumping between words | Slower release; less makeup; check Nova HPF |
| Dull / no punch | Slower attack or higher peak crest |
| Constant 8+ dB GR | Threshold too low; ratio too high |
| Distortion | Interface clipping upstream; attack too fast + heavy GR |
| Limiter “needed” every word | Over-makeup or threshold too low |

---

## Web verification (2026-05-24)

No new voice-specific presets found beyond Tokyo Dawn docs. Reconfirmed:

- **Peak Crest** sweet spot **3–8 dB** for smooth vs aggressive balance ([manual](https://docs.tokyodawn.net/kotelnikov-manual/), [Advanced Trickery](https://docs.tokyodawn.net/advanced-trickery-with-tdr-kotelnikov/)).  
- **Ratio** continuous **1.1:1–7:1**; our 2.5:1–3:1 meeting range remains conservative.  
- Product line at **1.6.x** maintenance (VST3, Apple Silicon) — no feature change affecting our chain ([product page](https://www.tokyodawn.net/tdr-kotelnikov/)).  
- **GE-only** extras (FDR, sidechain HPF, GR limit) — optional; free GE is enough for broadband voice compression.

---

## Sources

1. Kotelnikov manual — https://docs.tokyodawn.net/kotelnikov-manual/  
2. Advanced Trickery (Peak Crest) — https://docs.tokyodawn.net/advanced-trickery-with-tdr-kotelnikov/  
3. TDR Kotelnikov product/changelog — https://www.tokyodawn.net/tdr-kotelnikov/  
4. Voice chain / loudness — `research/research-voice-signal-chain-2026-05-23.md`
