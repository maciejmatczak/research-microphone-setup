# TDR Nova

## What it is

Tokyo Dawn Records **Nova** — free parallel **dynamic equalizer** (VST2/VST3). One instance in our chain covers HPF, corrective EQ, and de-essing.

- **Vendor:** Tokyo Dawn Records  
- **License:** Free (GE)  
- **Download:** https://www.tokyodawn.net/tdr-nova/

## Stage in the chain

**After rnnoise, before TDR Kotelnikov** — single instance:

- HPF + static subtractive EQ  
- Dynamic de-esser (pre-compression — see tradeoff in [`../audio/signal-chain.md`](../audio/signal-chain.md))

## What each control does

| Control | Meaning |
|---------|---------|
| **Frequency / Gain / Q** | Standard parametric EQ band |
| **HPF / LPF** | High/low cut filters (6–24 dB/oct) |
| **Threshold (button)** | Enables dynamics on selected band(s) |
| **Threshold (knob)** | Level where band compression/expansion begins |
| **Split** | Band uses its **own** detector on that bandwidth (required for de-esser) |
| **Ratio / Attack / Release** | Dynamics depth and timing (per band when Split on) |

Without **Split**, the band follows the global W-Band detector — wrong for a dedicated de-esser band.

## Starting settings (XM8500 voice)

| Element | Setting |
|---------|---------|
| HPF | **24 dB/oct @ 90 Hz** |
| Band 1 (mud) | **−3 dB @ 280 Hz**, Q ~1.0, static |
| Band 2 (nasal, optional) | **−2 dB @ 900 Hz**, narrow, static |
| Band 3 (harsh, optional) | **−1.5 dB @ 3.2 kHz**, narrow, static |
| De-esser band | **~7 kHz**, Q ~4, dynamics ON, **Split ON**, downward comp, ~3–5 dB GR on “s” |
| Air (optional) | **+2 dB** shelf @ **11 kHz**, static |

Disable optional bands if the mic/room does not need them.

## How to tune by ear

1. **HPF:** Raise cutoff until rumble gone; stop before voice thins (stay ≤ ~120 Hz).  
2. **Static cuts:** A/B bypass; cut mud/harshness in 1–2 dB steps.  
3. **De-esser:** Read sibilance-heavy sentences; lower threshold until “s” dips, then back off until natural.  
4. **With Kotelnikov:** Tune Nova first, then compressor — do not chase sibilance only with makeup gain.

## Common mistakes

| Symptom | Likely cause |
|---------|----------------|
| Thin voice | HPF too high; too much 200–400 Hz cut |
| Lisp / dull “s” | De-esser too deep or too wide Q |
| Pumping in highs | De-esser threshold too low |
| Sibilance still loud in calls | De-esser is pre-compression by design; lower de-esser threshold slightly or ease Kotelnikov ratio — see research for de-esser order debate |
| Split off on de-esser | Band not listening to 7 kHz band only |

**De-esser order:** This stack de-esses **before** Kotelnikov (one Nova). That matches several current guides; broadcast chains often de-ess **after** comp. A/B if needed — [`../../research/research-tdr-nova-2026-05-24.md`](../../research/research-tdr-nova-2026-05-24.md).

## References

- Research: [`../../research/research-tdr-nova-2026-05-24.md`](../../research/research-tdr-nova-2026-05-24.md)  
- Manual: https://docs.tokyodawn.net/nova-manual/
