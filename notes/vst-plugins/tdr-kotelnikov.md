# TDR Kotelnikov

## What it is

Tokyo Dawn Records **Kotelnikov** — free transparent **wideband compressor** (peak + RMS paths, dual release).

- **Vendor:** Tokyo Dawn Records  
- **License:** Free (GE)  
- **Download:** https://www.tokyodawn.net/tdr-kotelnikov/

## Stage in the chain

**Last plugin** — after rnnoise and Nova. Provides compression and **peak discipline**; we do not use a separate limiter.

See [`../audio/signal-chain.md`](../audio/signal-chain.md).

## What each control does

| Control | Meaning |
|---------|---------|
| **Threshold** | RMS level where compression begins; lower = more GR |
| **Ratio** | Compression strength above threshold (1.1:1–7:1) |
| **Attack** | Time to reach full GR (mostly peak path; label is approximate) |
| **Release Peak** | Fast recovery after transients |
| **Release RMS** | Slower recovery for sustained level |
| **Peak Crest** | Balance peak vs RMS detection (3–8 dB typical sweet spot) |
| **Makeup gain** | Output boost after GR — sets final loudness and peaks |

## Starting settings (XM8500 voice, conservative)

| Control | Value |
|---------|-------|
| Ratio | **2.5:1** to **3:1** |
| Attack | **15 ms** (try 10–20 ms) |
| Release Peak | **100 ms** (80–150 ms) |
| Peak Crest | **~4 dB** |
| Threshold | Tune for **~4–6 dB GR** on loud phrases, **~2–4 dB** on normal speech |
| Makeup | Until peaks sit **~−6 to −3 dBFS** |

## How to tune by ear

1. Set ratio and timing first; **makeup at 0**.  
2. Lower threshold until loud sentences show visible GR (~4–6 dB max on peaks).  
3. Add makeup to match perceived loudness vs bypass; watch peak meter.  
4. Read, laugh, plosive test — if harsh digital clip, reduce makeup or interface gain, not ratio alone.  
5. If pumping between words → longer release or less makeup.

## Common mistakes

| Symptom | Likely cause |
|---------|----------------|
| Fatiguing “radio” sound | Ratio >4:1 or constant heavy GR |
| Dull consonants | Attack too fast |
| Level pumping | Release too fast; rumble hitting detector (check Nova HPF) |
| Peaks clip downstream | Makeup too high; no headroom — we have no limiter |
| “Need a limiter” always | Threshold too low; fix gain staging at interface first |

## Why this over Nova broadband dynamics

Nova is for **frequency-specific** work. Kotelnikov is built for **full-band** level ride with cleaner timing for speech.

## References

- Research: [`../../research/research-tdr-kotelnikov-2026-05-24.md`](../../research/research-tdr-kotelnikov-2026-05-24.md)  
- Manual: https://docs.tokyodawn.net/kotelnikov-manual/
