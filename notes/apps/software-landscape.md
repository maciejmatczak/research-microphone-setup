# Audio Software Landscape (Windows)

Compares **how** to run a multi-stage voice VST chain on Win11 25H2 and expose the result to meeting apps (Teams, Zoom, Discord). It does not pick plugins — stage order and plugin choices live in [`../audio/signal-chain.md`](../audio/signal-chain.md).

**Typical processing stages** (what any stack must be able to host in series):

`mic → denoise → EQ (HPF, tonal shaping) → compressor → de-esser → limiter → output → app`

Hosts differ in *where* that chain runs and *how* apps see the result, not in what each stage is for.

Deeper tool-by-tool survey: [`../../research/research-audio-software-landscape-2026-05-23.md`](../../research/research-audio-software-landscape-2026-05-23.md).

---

## Architecture families

Every approach must answer: where does the VST chain run, and how does the meeting app receive the result?

| Family | How it works | Virtual mic? | Typical latency |
|---|---|---|---|
| **Kernel APO** | DSP hooks the capture device inside the Windows audio engine | No — apps use the same physical mic device; APO processes before user-mode | Lowest (&lt;5 ms typical) |
| **Integrated mixer + host** | One app captures the mic, runs VSTs, exposes its own virtual recording device | Yes — app-owned driver (e.g. Wave Link mix) | Low–moderate |
| **VST host + virtual cable** | Standalone host runs the chain; output goes to a virtual playback endpoint whose paired recording endpoint is the “mic” | Yes — VB-CABLE (or similar) | Moderate |
| **VST host + virtual mixer** | Host feeds a mixer strip; mixer’s virtual output is the mic (Insert ASIO or hardware input routing) | Yes — VoiceMeeter VAIO | Moderate; more moving parts |
| **DAW + virtual cable** | Same as host + cable, with a full DAW as the host | Yes | Moderate; heaviest UX |

```text
Kernel APO:
  Mic → [Windows capture + VST chain] → apps (same device name)

Integrated (e.g. Wave Link 3):
  Mic → [app: VST chain] → virtual mix → apps

Host + VB-CABLE:
  Mic → [VST host] → CABLE Input ══ CABLE Output → apps
```

Meeting apps cannot load VSTs themselves — they only pick a **recording device**. Architectures that are not kernel APO therefore need a virtual recording endpoint (or an app-specific integration like OBS + DirectPipe Receiver).

---

## Stacks at a glance

| Stack | Architecture | VST host | Virtual output | VST2 | VST3 |
|---|---|---|---|---|---|
| [Equalizer APO](./equalizer-apo.md) | Kernel APO | APO built-in loader | None (same capture device) | Yes | No native VST3 in 1.4 |
| **Wave Link 3** | Integrated | Built-in | Wave Link virtual mix | Yes | Yes |
| **Cantabile Lite + VB-CABLE** | Host + cable | Cantabile | CABLE Output | Yes | Yes |
| **Element + VB-CABLE** | Host + cable | Element 1.0+ | CABLE Output | Yes | Yes (+ CLAP) |
| **Pedalboard3 + VB-CABLE** | Host + cable | Pedalboard3 | CABLE Output | No | Yes |
| **DirectPipe + VB-CABLE** | Host + cable | DirectPipe | CABLE Output (+ Receiver for OBS/DAW only) | Yes | Yes |
| **VoiceMeeter + Cantabile (Insert)** | Host + mixer | Cantabile via Insert ASIO | VoiceMeeter Out (VAIO) | Yes | Yes |
| **Reaper + VB-CABLE** | DAW + cable | Reaper | CABLE Output | Yes | Yes (+ CLAP) |

**Not in scope:** SteelSeries Sonar (no user VSTs), SAVIHost (one plugin per process).

**Format note:** A stack that only supports VST3 cannot host VST2-only plugins; mixed VST2+VST3 chains need a host that loads both (or an all-VST3 plugin set). See [`../audio/signal-chain.md`](../audio/signal-chain.md) for which formats our chosen plugins use.

---

## Virtual audio (VB-CABLE and VoiceMeeter VAIO)

VB-CABLE and VoiceMeeter’s VAIO ports use the same **VB-Audio virtual driver** technology. They share the same tuning concerns (sample rate alignment — often 48 kHz for voice — `VBCABLE_ControlPanel` latency, exclusive mode, Win11 driver-store quirks after feature updates).

| Endpoint | Role |
|---|---|
| **CABLE Input** (playback) | Where the VST host sends processed audio |
| **CABLE Output** (recording) | What meeting apps select as the microphone |
| **VoiceMeeter Out / B1** | Mixer-owned virtual mic; no separate VB-CABLE package required |

Avoid chaining multiple virtual devices in series (e.g. host → VB-CABLE → VoiceMeeter → another cable) unless you need the extra routing — each hop adds buffer and clock-mismatch risk.

---

## Host + VB-CABLE candidates

Standalone hosts compared for the `host → CABLE Input → CABLE Output` pattern:

| Host | VST2 | VST3 | Notes |
|---|---|---|---|
| Cantabile Lite | Yes | Yes | Linear live rack |
| Element | Yes | Yes | Modular graph; v1.0.0 (Feb 2026) |
| Pedalboard3 | No | Yes | VST3-only |
| DirectPipe | Yes | Yes | Mic-focused UI; newer project |
| Reaper | Yes | Yes | Reference reliability; heavy for meetings-only |

---

## See also

- [`../audio/signal-chain.md`](../audio/signal-chain.md) — stage order and plugin mapping
- [`equalizer-apo.md`](./equalizer-apo.md) — Equalizer APO install and `config.txt`
- [`../../research/research-audio-software-landscape-2026-05-23.md`](../../research/research-audio-software-landscape-2026-05-23.md) — full comparison, sources, bench notes
- [`../../TODO.md`](../../TODO.md) — phased plan
