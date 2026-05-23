# Equalizer APO

Equalizer APO is the kernel-APO option: it processes the selected Windows capture endpoint directly, so meeting apps keep using the normal physical microphone. It is the cleanest routing model and the hardest one to observe when it fails.

Deep research: [`../../research/research-equalizer-apo-2026-05-23.md`](../../research/research-equalizer-apo-2026-05-23.md).

## Current Status

**Lower-priority fallback.** Keep Equalizer APO available for low-latency, low-footprint testing, but do not treat it as the first daily meeting stack. The current Windows 11 evidence includes 24H2/25H2 breakage reports, app-specific bypass reports, and unresolved native VST3 support.

Use it when the trade is acceptable: very little added routing and near-zero visible app overhead in exchange for weak failure visibility.

## Role In The Architecture

Equalizer APO hooks the Windows audio engine on the selected capture device.

```text
M-Track Solo mic endpoint -> Equalizer APO -> same mic endpoint -> Teams / Zoom / Discord
```

This means there is no virtual microphone to select. Teams, Zoom, Discord, and recorders still choose the M-Track Solo input. If the APO chain works, they receive processed audio. If it breaks or is bypassed, they may still receive audio from the same device, just unprocessed.

## Fit For This Use Case

The technical fit is real. Equalizer APO can attach to capture devices, run VST plugins, and process the intended style of chain:

```text
rnnoise -> TDR Nova -> TDR Kotelnikov -> TDR Nova -> TDR Limiter 6 GE
```

The daily fit is weaker. A meeting microphone stack should make the processed path obvious before a call. Equalizer APO does not provide a dedicated processed endpoint, live rack, or always-visible health indicator. A Windows update, driver change, exclusive-mode app path, or plugin load problem can remove processing without making the meeting app look broken.

## Processing Support

Equalizer APO is strongest with VST2 in this project. Upstream native VST3 support remains unresolved, so use VST2 builds where possible:

- werman `noise-suppression-for-voice` has a documented Windows + Equalizer APO VST2 path.
- TDR Nova, TDR Kotelnikov, and TDR Limiter 6 GE still provide Windows VST2 builds.
- Future VST3-only plugins are a poor fit unless a wrapper or fork is tested.

Store plugin DLLs somewhere the Windows Audio service can read, such as `C:\Program Files\EqualizerAPO\VSTPlugins\`.

Minimal shape:

```text
Device: Microphone (M-Track Solo) {REAL-GUID}
Channel: L
Preamp: -3 dB
VSTPlugin: Library "C:\Program Files\EqualizerAPO\VSTPlugins\rnnoise\librnnoise_vst.dll"
VSTPlugin: Library "C:\Program Files\EqualizerAPO\VSTPlugins\TDR\TDR Nova.dll"
VSTPlugin: Library "C:\Program Files\EqualizerAPO\VSTPlugins\TDR\TDR Kotelnikov.dll"
VSTPlugin: Library "C:\Program Files\EqualizerAPO\VSTPlugins\TDR\TDR Nova.dll"
VSTPlugin: Library "C:\Program Files\EqualizerAPO\VSTPlugins\TDR\TDR Limiter 6 GE.dll"
```

If the M-Track Solo exposes mic and instrument as a stereo pair, process only the mic side with `Channel: L` or `Channel: 1`.

## Routing Model

Install Equalizer APO against the **capture** endpoint, not the playback endpoint. This is the common first-time mistake: selecting playback processes what you hear, not what you send.

Meeting apps should explicitly select the same physical microphone endpoint that APO is attached to. Disable app-level noise suppression, AGC, and exclusive capture during testing so they do not hide whether APO is active.

## Daily Operability

Once attached, Equalizer APO has very little day-to-day UI. That is convenient but dangerous. The daily workflow needs an external verification step:

- open Configuration Editor after install and after Windows/audio-driver updates;
- confirm the selected capture device is still attached;
- record 20-30 seconds from the meeting-app microphone path before important calls;
- keep `config.txt` under version control once the chain is tuned.

APO repair often means re-running Configurator, trying `SFX/EFX`, `SFX/MFX`, or `LFX/GFX`, and rebooting.

## Failure Visibility

Failure visibility is the main reason this is not the preferred stack. A broken APO often looks like a working microphone. The meeting app may show level from the raw physical mic, not silence.

Watch for:

- Windows updates detaching or breaking the APO;
- app-specific bypass, especially if an app uses exclusive-mode capture or a nonstandard audio path;
- VST DLL permission problems, especially with plugins loaded by the audio service;
- plugin crashes or stalls inside `audiodg.exe`;
- no audible change when bypassing or exaggerating one obvious plugin stage.

## Footprint And Maintenance

Equalizer APO has the best footprint of the candidate set: no visible host, no virtual cable, and low routing latency. It is free and long-lived, but current support evidence is mostly forum and ticket driven. The project is usable, not appliance-like.

Maintenance risk is Windows-dependent. Current reports around Windows 11 24H2/25H2 make it a fallback, not a first daily choice.

## Bench Checklist

- Attach to the M-Track Solo capture device.
- Confirm 48 kHz operation and mono channel selection.
- Load rnnoise and TDR VST2 builds.
- Make an obvious test EQ cut/boost and prove it reaches a recorder.
- Reboot and confirm processing still applies.
- Test sleep/resume and USB reconnect.
- Test Teams, Zoom, Discord, and a local recorder.
- Decide whether a pre-call recording ritual makes the failure risk acceptable.

## Known Risks And Open Questions

- Does this Windows 11 25H2 build survive cumulative updates without APO repair?
- Does any meeting app bypass APO on the target machine?
- Does TDR Limiter 6 GE lookahead behave correctly in APO's VST2 host?
- Is the lack of a visible processed-mic endpoint a hard blocker for daily use?

## See Also

- [`software-landscape.md`](./software-landscape.md) - architecture comparison.
- [`vst-host-vb-cable.md`](./vst-host-vb-cable.md) - visible user-mode alternative.
