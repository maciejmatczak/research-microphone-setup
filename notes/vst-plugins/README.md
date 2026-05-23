# VST Plugins — Methodology Notes

Per-plugin tutorial-style notes. Each note follows the same shape so you can re-read quickly while tuning.

## Note template (each plugin file)

1. **What it is** — type, vendor, license, download
2. **Stage in the chain** — where it sits (link to [`../audio/signal-chain.md`](../audio/signal-chain.md))
3. **What each control does** — physical meaning, link to [`../audio/fundamentals.md`](../audio/fundamentals.md) for shared concepts
4. **Starting settings** — concrete numbers for the XM8500 voice chain
5. **How to tune by ear** — what to listen for, what to adjust, in what order
6. **Common mistakes** — symptom → likely cause
7. **References** — research report citation, source links

## Plugins

| File | Plugin | Role |
|---|---|---|
| [`tdr-nova.md`](./tdr-nova.md) | TDR Nova | HPF + static EQ + dynamic de-essing |
| [`tdr-kotelnikov.md`](./tdr-kotelnikov.md) | TDR Kotelnikov | Broadband compressor |
| [`rnnoise.md`](./rnnoise.md) | xiph/rnnoise (VST wrapper) | ML-based denoise / gate replacement |
| [`tdr-limiter-6-ge.md`](./tdr-limiter-6-ge.md) | TDR Limiter 6 GE | Brick-wall limiter *(tentative — confirmed/dropped by Phase 1b)* |

## Chain order

See [`../audio/signal-chain.md`](../audio/signal-chain.md) for the authoritative order (resolved in Phase 1b research).
