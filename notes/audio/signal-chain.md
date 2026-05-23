# Voice Signal Chain

> **Status:** placeholder. Populated by Phase 1b research. See [`../../TODO.md`](../../TODO.md).

The voice chain is a *sequence of single-purpose stages*. Order matters: each stage assumes the previous stages have done their job.

## Canonical chain (to be confirmed by research)

```
mic → interface → [HPF] → [denoise] → [gate] → [compressor] → [EQ shaping]
    → [de-esser] → [limiter] → output
```

## Tentative mapping to our plugins

| Stage | Purpose | Plugin (tentative) |
|---|---|---|
| HPF | Remove rumble, AC hum, handling noise below ~80 Hz | TDR Nova (HPF) |
| Denoise / gate | Suppress hiss, fans, keyboard, room tone | xiph/rnnoise *(replaces gate? TBD)* |
| Compressor | Even out loud/quiet syllables, add body | TDR Kotelnikov |
| EQ shaping | Cut mud (~200-400 Hz), add presence (~3-5 kHz), open up air (~10 kHz+) | TDR Nova (static bands) |
| De-esser | Tame sibilance (~5-8 kHz) only when it spikes | TDR Nova (dynamic band) |
| Limiter | Brick-wall ceiling at -1 dBFS to prevent any peak from clipping downstream | TDR Limiter 6 GE *(if confirmed)* |

## Open questions for Phase 1b research

- [ ] Where exactly does rnnoise belong? Before or after compression? Does it replace a traditional gate?
- [ ] Is a final brick-wall limiter actually needed for system-wide APO output, or does Windows / Discord / Teams already protect against it?
- [ ] Can a single TDR Nova instance do HPF + static EQ + dynamic de-essing, or do we need two Nova instances?
- [ ] Order: denoise before or after HPF? Conventional wisdom vs rnnoise specifics?

## Why order matters

> *To be elaborated.* Brief: each stage assumes the input has been pre-conditioned by earlier stages (e.g., compressor expects rumble already removed; limiter expects normal levels, not wild peaks).
