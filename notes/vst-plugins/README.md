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

## Plugins (chain order)

| File | Plugin | Role |
|---|---|---|
| [`rnnoise.md`](./rnnoise.md) | xiph/rnnoise (werman VST) | ML denoise / gate replacement |
| [`tdr-nova.md`](./tdr-nova.md) | TDR Nova | HPF + static EQ + de-esser (one instance, pre-compressor) |
| [`tdr-kotelnikov.md`](./tdr-kotelnikov.md) | TDR Kotelnikov | Broadband compressor; final dynamics stage |

## Chain order

**`rnnoise → TDR Nova → TDR Kotelnikov`** @ **48 kHz**. No brick-wall limiter in this stack.

Authoritative rationale: [`../audio/signal-chain.md`](../audio/signal-chain.md).

## Plugin formats (host-dependent)

VST2 vs VST3 depends on the host (Equalizer APO, Cantabile, Pedalboard3, etc.). This folder documents **processing order and tuning**, not host install paths. See [`../apps/`](../apps/) for host-specific notes.
