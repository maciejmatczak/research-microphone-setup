# Audio Fundamentals

Shared reference for concepts that recur across the microphone stack. Plugin notes link here instead of re-explaining basics.

For hardware-specific targets (M-Track Solo, XM8500), see [`../hardware.md`](../hardware.md). For chain order, see [`signal-chain.md`](./signal-chain.md).

---

## dB scales

**dB** is always a ratio. What changes is the reference.

| Scale | Reference | Typical use |
|-------|-----------|-------------|
| **dBFS** | Full scale in digital audio (0 dBFS = maximum sample value) | Meters in DAWs, Cantabile, Windows when shown in dBFS |
| **dBu** | 0.775 V RMS | Pro analog gear specs |
| **dBV** | 1 V RMS | Some mic sensitivity specs |

In this project, **think in dBFS** at the interface and in plugins. There is no “extra headroom” above 0 dBFS in fixed-point digital: samples clip.

**Practical targets for voice into the chain**

- Peaks on loud speech: about **−12 dBFS** (up to −10 dBFS on a deliberate shout test).
- Average level: about **−18 dBFS**.
- After compression (Kotelnikov): peaks about **−6 to −3 dBFS** — see [`signal-chain.md`](./signal-chain.md).

---

## Gain staging

**Goal:** one healthy level at the interface, then gentle moves in plugins.

1. **Analog (M-Track gain knob):** set so the loudest speech you use in calls peaks around −12 dBFS **before** plugins. Too quiet → you crank digital gain and raise noise; too hot → clipping or harsh plugin behavior.
2. **Between plugins:** avoid slamming one stage so the next always sees red meters. Subtractive EQ and denoise usually **reduce** level; compression **raises** quiet parts — that is why interface headroom matters.
3. **Makeup gain:** add only what you need after compression. If peaks hit 0 dBFS after makeup, lower makeup or interface gain — do not “fix” with a limiter unless you revisit the chain design.

**Clipping** sounds crackly or harsh and is not recoverable after the fact in the same take. If you clipped at the interface, no plugin fixes it.

---

## Frequency ranges of voice

Rough guides for EQ and de-essing (not rigid rules):

| Region | Approx. range | Role |
|--------|----------------|------|
| Fundamentals (body) | ~85–180 Hz (male), ~165–255 Hz (female) | Pitch of the voice |
| Low mud / rumble | Below ~80–100 Hz | Room rumble, proximity boost — often high-passed |
| Warmth / chest | ~100–250 Hz | Can be boomy if too loud close to mic |
| Mud / boxiness | ~200–400 Hz | Cut if cloudy |
| Nasal | ~800 Hz–1.5 kHz | Cut if honky |
| Presence / intelligibility | ~2–5 kHz | Helps clarity; XM8500 often needs a small cut ~3–5 kHz |
| Sibilance | ~5–10 kHz | “S” and “sh” — dynamic de-ess territory |
| Air | ~10 kHz+ | Breath and brightness — small boosts if needed |

Cardioid dynamics like the XM8500 add **proximity effect** (more bass when very close). See [`../hardware.md`](../hardware.md).

---

## Attack and release

Used by compressors, gates, and dynamic EQ bands.

- **Attack:** how fast the processor reacts when level crosses the threshold. **Fast** attack catches transients (consonants, plosives); **slow** attack lets punch through.
- **Release:** how fast gain returns after level drops. **Fast** release can sound pumping or edgy on voice; **slow** release sounds smoother but may not recover between words.

For meeting voice, Kotelnikov is usually set **transparently** — enough control to even level without obvious pumping. Details: [`../vst-plugins/tdr-kotelnikov.md`](../vst-plugins/tdr-kotelnikov.md).

---

## Ratio, threshold, knee

**Threshold:** level where compression starts. Set so gain reduction happens on **loud** syllables, not all the time.

**Ratio:** how much extra input dB above threshold becomes output dB. 2:1 is gentle; 4:1+ is obvious on voice.

**Knee:** transition around threshold. **Soft knee** = gradual; **hard knee** = abrupt.

Target for this stack: **~2.5:1–3:1**, **~4–6 dB** gain reduction on loud phrases — see [`signal-chain.md`](./signal-chain.md).

---

## Static EQ vs dynamic EQ

**Static EQ:** fixed cut or boost at a frequency. Use for tone that is always wrong (mud, nasal honk, steady harshness).

**Dynamic EQ / de-esser:** boost or cut **only when** energy in a band crosses a threshold — ideal for sibilance that would sound dull if you permanently cut 7 kHz.

In this stack, **TDR Nova** holds static HPF/EQ plus a **dynamic de-esser** before the compressor. See [`../vst-plugins/tdr-nova.md`](../vst-plugins/tdr-nova.md).

---

## Sample peak vs true peak

**Sample peak:** highest absolute sample value in the buffer. Meters in many hosts show this.

**True peak (intersample peaks):** reconstructs between samples; can exceed sample peak after DAC or lossy encoding. Matters for broadcast mastering; less critical for VoIP if you keep **ample headroom** (−6 dBFS or lower peaks after compression).

We do **not** use a brick-wall limiter in the current chain; conservative compression and interface gain are the peak control. See [`signal-chain.md`](./signal-chain.md).

---

## LUFS and broadcast loudness

**LUFS** (Loudness Units relative to Full Scale) measures perceived loudness over time (integrated, short-term, momentary).

- **−16 LUFS** integrated is a common podcast/streaming target.
- **Meeting apps** apply their own processing; do not chase LUFS inside the chain for Teams/Zoom — chase **stable, non-clipping speech** and comfortable listening.

Offline check: record `CABLE Output` and measure integrated loudness in a tool (e.g. Youlean, REAPER, ffmpeg `ebur128`) if you want a sanity check after tuning.

---

## Latency

Total delay = sum of interface buffers, host buffer, plugin delay, cable buffering, and app capture.

| Piece | What to know |
|-------|----------------|
| **Buffer size (samples)** | Smaller = lower latency, higher dropout risk. At 48 kHz, 256 samples ≈ 5.3 ms one way. |
| **VB-CABLE** | Default max latency is conservative (~7168 samples at 48 kHz is ~149 ms cable buffer if fully used). Match formats; do not chase minimal cable latency for meetings. |
| **Cantabile** | Often 256-sample buffers for stability; WASAPI is **output-only** — ASIO routing is required (see implementation plan). |
| **Meetings** | Subjective “OK” is usually tens of ms one-way; crackle and dropouts matter more than shaving 5 ms. |

For tuning, monitor through **USB** on the Solo or Cantabile’s meters — not through a second round-trip path unless you accept the delay.

---

## See also

- [`../hardware.md`](../hardware.md) — interface gain and placement
- [`signal-chain.md`](./signal-chain.md) — stage order and peak policy
- [`../implementation-plans/cantabile-vb-cable.md`](../implementation-plans/cantabile-vb-cable.md) — active install runbook
