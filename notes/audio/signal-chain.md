# Voice Signal Chain

The voice chain is a **sequence of single-purpose stages**. Order matters: each stage assumes earlier stages have already done their job. This note defines **generic stages** and maps them to **our plugin stack**. Host choice (Equalizer APO, Cantabile, Wave Link, etc.) is out of scope here — see [`../apps/`](../apps/).

**Prerequisites:** interface gain staging per [`../hardware.md`](../hardware.md); **48 kHz** sample rate end-to-end (required for rnnoise).

---

## Generic stages (conceptual)

Broadcast and voice-over chains often look like this:

```
denoise → EQ / HPF / tonal shaping → compression → (optional de-esser) → (optional limiter) → output
```

Each stage has a job:

| Stage | Job |
|-------|-----|
| **Denoise** | Reduce steady background noise (fans, HVAC, room tone) without chopping speech |
| **EQ / HPF / tonal shaping** | Remove rumble and resonances; shape tone before dynamics react to junk |
| **De-essing** | Tame sibilance (5–10 kHz) only when it spikes, not on every sound in that band |
| **Compression** | Even out loud/quiet syllables; set perceived loudness and peak headroom |
| **Limiting** *(optional)* | Brick-wall ceiling on isolated peaks |

**Our stack** uses the first four jobs; we **omit a dedicated limiter** and rely on conservative compression plus good interface gain.

---

## Our plugin chain (authoritative)

```
mic (XM8500)
  → interface (M-Track Solo: analog gain, 48 kHz)
  → rnnoise                         [denoise]
  → TDR Nova (one instance)         [HPF + EQ + de-esser]
  → TDR Kotelnikov                  [compression + peak discipline]
  → output (apps / encoder)
```

```
[Behringer XM8500]
   │ analog
   ▼
[M-Track Solo — peaks ~−12 to −6 dBFS into the chain, 48 kHz]
   │ USB
   ▼
[rnnoise]
   ▼
[TDR Nova — HPF, static EQ, dynamic de-esser]
   ▼
[TDR Kotelnikov — broadband compressor]
   ▼
[Discord / Teams / Zoom / recorder]
```

**No** separate noise gate. **No** TDR Limiter 6 GE.

Plugin tuning: [`../vst-plugins/`](../vst-plugins/) in chain order above.

---

## Stage → plugin mapping

| Generic stage | Plugin | Notes |
|---------------|--------|--------|
| Denoise | [rnnoise](../vst-plugins/rnnoise.md) | ML denoiser; replaces a traditional gate for this use case |
| EQ / HPF / tonal shaping | [TDR Nova](../vst-plugins/tdr-nova.md) | HPF ~80–100 Hz; subtractive cuts (mud, nasal, harshness); optional presence/air |
| De-essing | TDR Nova (same instance) | Dynamic band ~6–8 kHz, split mode — see Nova note |
| Compression | [TDR Kotelnikov](../vst-plugins/tdr-kotelnikov.md) | Last plugin; conservative GR and peak targets |

---

## Deliberate tradeoffs (vs “textbook” broadcast order)

**One Nova before the compressor.** HPF, corrective EQ, and de-essing all run **before** Kotelnikov. That keeps the chain simple (one EQ plugin, one preset).

Classic broadcast order often puts **de-essing after compression**, because compression can make “s” sounds louder relative to vowels. We accept **pre-compression de-essing** in exchange for fewer plugins and easier tuning. Kotelnikov is set **transparently** (moderate ratio, ~4–6 dB gain reduction on loud phrases) so sibilance does not drive heavy pumping.

**No brick-wall limiter.** VoIP clients apply their own level management. Peaks are controlled by:

- Interface gain (~−12 to −6 dBFS peaks **into** the chain)
- Conservative Kotelnikov (peaks ~−6 to −3 dBFS **after** makeup)

Laughs, coughs, or plosives may spike hotter occasionally; that is acceptable for meetings. If clipping or harsh peaks appear in recordings, lower makeup gain or interface gain — do not add a limiter without re-evaluating this decision.

**rnnoise first.** Trained on raw mic input; compressors amplify noise if denoise runs later. See [`../../research/research-voice-signal-chain-2026-05-23.md`](../../research/research-voice-signal-chain-2026-05-23.md) for the full order debate.

**No separate gate with rnnoise.** A hard gate after rnnoise often chops word endings; rnnoise already attenuates between phrases.

---

## Peak and loudness policy (no limiter)

| Target | Value |
|--------|--------|
| Gain reduction on loud speech (Kotelnikov) | ~4–6 dB on peaks |
| Ratio | ~2.5:1–3:1 |
| Peaks after makeup | ~−6 to −3 dBFS |
| Short-term perceived level (meetings) | Roughly −19 to −16 LUFS territory if you meter offline |

Tune threshold for **occasional** gain reduction on loud phrases, not constant squashing.

---

## App noise suppression

Default: leave Discord / Teams / Zoom noise suppression **on** if you prefer. If the voice sounds thin, underwater, or choppy, turn app suppression **off** for that client (double denoise with rnnoise is a common cause).

**Processed mic must reach the app:** pick the correct input device. On **Discord**, disable **“Bypass System Audio Input Processing”** so system/APO/host processing is not skipped ([werman #201](https://github.com/werman/noise-suppression-for-voice/issues/201)). That setting is independent of Krisp on/off.

Install and verification: [`../implementation-plans/cantabile-vb-cable.md`](../implementation-plans/cantabile-vb-cable.md).

---

## Why order matters (short)

1. **rnnoise** expects raw-ish mic spectra; keep it first.
2. **HPF and subtractive EQ** remove energy the compressor would otherwise treat as “loud.”
3. **De-esser** (in Nova) reduces sibilant peaks before the compressor sees them.
4. **Kotelnikov** evens level on a cleaned, shaped signal — and is the **last** dynamics stage.

---

## References

- Chain research (two-Nova / limiter variants superseded for this stack): [`../../research/research-voice-signal-chain-2026-05-23.md`](../../research/research-voice-signal-chain-2026-05-23.md)
- Phase 4 plugin research: [`../../research/research-rnnoise-2026-05-24.md`](../../research/research-rnnoise-2026-05-24.md), [`../../research/research-tdr-nova-2026-05-24.md`](../../research/research-tdr-nova-2026-05-24.md), [`../../research/research-tdr-kotelnikov-2026-05-24.md`](../../research/research-tdr-kotelnikov-2026-05-24.md)
