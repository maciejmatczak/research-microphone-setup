# Windows Microphone Software Landscape

This note compares architecture choices for a normal Windows meeting microphone setup:

`mic -> denoise -> EQ / HPF -> de-esser -> compressor -> Teams / Zoom / Discord` (no dedicated limiter; see [`../audio/signal-chain.md`](../audio/signal-chain.md))

The important question is not "which app has the longest feature list?" It is: **where does processing run, and what microphone device does the call app see?**

Deep research: [`../../research/research-windows-microphone-software-architecture-2026-05-23.md`](../../research/research-windows-microphone-software-architecture-2026-05-23.md).
Earlier broad survey: [`../../research/research-audio-software-landscape-2026-05-23.md`](../../research/research-audio-software-landscape-2026-05-23.md).

## Short Answer

Start hands-on testing with **Wave Link 3** and **VST host + VB-CABLE**. They are the two most plausible daily setups for a human who wants good processing without running a full studio environment.

Wave Link 3 is the simplest integrated product: one app, visible routing, VST3 effects, startup controls, and its own virtual outputs. Its risk is Wave Link 3's young maturity and dependence on Elgato's virtual driver behavior after Windows updates.

VST host + VB-CABLE is the most flexible plugin architecture: choose a real host, run the chain, and expose `CABLE Output` as the microphone. Its risk is daily operability: the host must auto-start, load the right session, restore devices, and make failure obvious.

Keep **VoiceMeeter Potato** as a secondary option when multi-source mixing matters. Keep **Equalizer APO** as a low-latency fallback, not the first daily choice, because failure can be silent after Windows or driver changes.

## Architecture Choices

| Architecture | Main example | How meeting apps receive audio | Fit |
|---|---|---|---|
| **Integrated audio stack** | [`Wave Link 3`](./wave-link.md) | App-owned virtual mix / virtual mic | Best first trial for simple daily operation |
| **VST host + VB-CABLE** | [`Cantabile`](./cantabile.md) or [`Element`](./element.md) into VB-CABLE | `CABLE Output` recording device | Best first trial for plugin control |
| **Virtual mixer stack** | [`VoiceMeeter Potato`](./voicemeeter.md) | VoiceMeeter VAIO / B1-B3 output | Good when routing and mixing matter |
| **Kernel APO** | [`Equalizer APO`](./equalizer-apo.md) | Same physical mic endpoint | Good latency, weak visibility |
| **Emerging mic-specific tool** | [`DirectPipe`](./directpipe.md) | Usually VB-CABLE for meeting apps | Promising, not proven |
| **Conditional VST3-only host** | [`Pedalboard3`](./pedalboard3.md) | VB-CABLE if used | Lab-only until packaging and rnnoise VST3 are proven |

Full DAWs such as Reaper are out of scope for daily use here. They are excellent reference hosts, but they are too broad for a one-mic meeting stack. Old or minimal hosts such as VSTHost, SAVIHost, and MiniHost are also out of scope unless a very specific test requires them.

## How Each Choice Works

### Integrated Audio Stack

Wave Link 3 captures the mic, runs effects, mixes sources, and exposes virtual outputs in one product.

```text
Mic / interface -> Wave Link input -> effects -> Wave Link virtual mix -> meeting app
```

This is the most human-readable shape. It has a visible mixer, meters, effects per input, Sound Check, startup options, logs, default-device locks, and a repair-driver path. It also works with third-party mics and interfaces, not only Elgato hardware.

The trade-off is control and maturity. Wave Link 3 is newer than the older routing tools, current Windows support emphasizes VST3, ASIO is not supported, and virtual endpoints still need to survive reboot, sleep, USB reconnect, and Windows updates.

### VST Host + VB-CABLE

A standalone host runs the voice chain. VB-CABLE turns the processed output into a normal Windows recording device.

```text
Mic / interface -> VST host -> CABLE Input -> CABLE Output -> meeting app
```

This is the most plugin-flexible shape. The cable is narrow infrastructure; the host does the important work: plugin loading, bypass, metering, presets, session restore, and tuning.

The architecture is only daily-ready if the chosen host behaves like an appliance. It must start at login, load the exact session, find the mic and `CABLE Input`, start the audio engine, and show clearly when the chain is dead or bypassed.

Host candidates:

| Candidate | Status | Why |
|---|---|---|
| [`Cantabile`](./cantabile.md) | First host to bench | Mature Windows live host, strong meters and diagnostics, VST2/VST3 support, command-line session loading. Main concern: its WASAPI support is output-only, so the input/output route may need ASIO or bridge glue. |
| [`Element`](./element.md) | Second host to bench | Modern graph host with VST/VST3/CLAP support and reusable sessions. Main concern: fresh v1.0 maturity, scanner issues, and Windows/VB-CABLE device reports. |
| [`DirectPipe`](./directpipe.md) | Emerging trial | Purpose-built mic processor with VST2/VST3, meters, panic mute, presets, logs, and auto-start. Main concern: tiny public adoption and still needs VB-CABLE for meeting apps. |
| [`Pedalboard3`](./pedalboard3.md) | Conditional lab candidate | VST3-only visual host. Do not advance until packaged Windows releases and rnnoise VST3 behavior are proven. |

### Virtual Mixer Stack

VoiceMeeter Potato is a maintained virtual mixer with built-in gate, compressor, denoiser, EQ, C5 multiband processing, meters, recorder, startup options, and VAIO virtual outputs.

```text
Mic -> VoiceMeeter strip processing -> B1 / VAIO output -> meeting app
```

This is a complete product, not just a VST-support question. For a basic meeting voice chain, Potato can stand on its own if its built-in DSP sounds good enough. It becomes more attractive when the setup also needs game/browser/music/chat routing.

The trade-off is complexity. Potato does not host VSTs natively. Pairing it with Cantabile or another host through Insert ASIO changes the architecture into a two-app bridge stack. That is powerful, but it adds startup, routing, sync, and failure modes.

### Kernel APO

Equalizer APO hooks the capture device inside the Windows audio engine.

```text
Mic endpoint -> Equalizer APO processing -> same mic endpoint -> meeting app
```

This is elegant when it works. Apps keep using the real microphone. There is no virtual mic, no visible host, and very little added latency or footprint.

The daily-use problem is observability. If a Windows update, driver change, app-specific capture mode, or VST problem bypasses processing, the meeting app still sees the same mic. The failure can be silent unless the user performs a before-call recording or opens APO tools.

## Scorecard

Values are qualitative: `high`, `medium`, `low`, or `unknown`.

| Architecture | Stability / maintainability | Daily operability | Failure visibility | Footprint | Community proof | Call latency | Tuning workflow | Processing quality | Plugin flexibility |
|---|---|---|---|---|---|---|---|---|---|
| **Wave Link 3** | medium | high | medium | medium | medium | medium | high | medium | medium |
| **VST host + VB-CABLE** | medium | medium | medium | high | medium | medium | high | high | high |
| **VoiceMeeter Potato** | medium | medium | medium | medium | high | medium | medium | medium | low |
| **Equalizer APO** | medium-low | medium | low | high | medium | high | medium-low | high | low-medium |
| **DirectPipe** | unknown | medium | medium-high | unknown | low | medium | high | medium | high |
| **Pedalboard3** | low | unknown | medium | unknown | low | unknown | medium-high | high if chain loads | low-medium |

## Practical Reading

Use this order for evaluation:

1. Test [`Wave Link 3`](./wave-link.md) if the goal is the easiest visible daily app.
2. Test [`VST host + VB-CABLE`](./vst-host-vb-cable.md) if exact plugin control matters more than one-app simplicity.
3. Within host+cable, test [`Cantabile`](./cantabile.md) first and [`Element`](./element.md) second.
4. Try [`VoiceMeeter Potato`](./voicemeeter.md) if routing/mixing matters or if its built-in DSP is enough.
5. Keep [`Equalizer APO`](./equalizer-apo.md) as the low-latency fallback.
6. Try [`DirectPipe`](./directpipe.md) only as an emerging mic-specific experiment.
7. Skip [`Pedalboard3`](./pedalboard3.md) until it has normal Windows release packaging and rnnoise VST3 proof.

## What To Validate Before Choosing

Any candidate must pass the same daily test:

- It starts after login without prompts.
- It restores the physical mic and processed output route.
- It makes input, output, bypass, and failure states visible before a call.
- Teams, Zoom, Discord, and a recorder can capture the processed mic.
- It survives reboot, sleep/resume, USB reconnect, and a 30-minute call-like idle test.
- It runs at one consistent sample rate, preferably 48 kHz, without crackle or robotic audio.

## See Also

- [`../audio/signal-chain.md`](../audio/signal-chain.md) - stage order and plugin mapping.
- [`wave-link.md`](./wave-link.md) - integrated stack note.
- [`vst-host-vb-cable.md`](./vst-host-vb-cable.md) - host + virtual cable note.
- [`voicemeeter.md`](./voicemeeter.md) - virtual mixer stack note.
- [`equalizer-apo.md`](./equalizer-apo.md) - kernel APO note.
- [`cantabile.md`](./cantabile.md), [`element.md`](./element.md), [`directpipe.md`](./directpipe.md), [`pedalboard3.md`](./pedalboard3.md) - host and emerging candidate notes.
- [`../../research/research-windows-microphone-software-architecture-2026-05-23.md`](../../research/research-windows-microphone-software-architecture-2026-05-23.md) - full architecture synthesis with sources.
- [`../../TODO.md`](../../TODO.md) - phased plan.
