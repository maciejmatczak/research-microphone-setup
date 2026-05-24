# VST Host + VB-CABLE

VST host + VB-CABLE is the flexible user-mode architecture: a standalone host runs the voice chain, and VB-CABLE exposes the processed output as a normal Windows recording device.

Deep research: [`../../research/research-vst-host-vb-cable-2026-05-23.md`](../../research/research-vst-host-vb-cable-2026-05-23.md).

## Current Status

**Serious first trial.** This is the best architecture when exact plugin choice matters more than one-app simplicity. Its success depends on the host behaving like an appliance after Windows login.

## Role In The Architecture

The host and the cable have separate jobs.

```text
M-Track Solo mic -> VST host -> CABLE Input -> CABLE Output -> Teams / Zoom / Discord
```

The host handles plugin loading, meters, bypass, session restore, and tuning. VB-CABLE only turns the host's processed output into a Windows recording endpoint.

## Fit For This Use Case

This architecture maps well to the desired chain:

```text
rnnoise -> TDR Nova -> TDR Kotelnikov
```

Active install runbook: [`../implementation-plans/cantabile-vb-cable.md`](../implementation-plans/cantabile-vb-cable.md).

It avoids Equalizer APO's hidden kernel-path failure mode and gives better plugin control than most integrated apps. The daily weakness is operational: both the host and cable must be ready before a call.

## Processing Support

Plugin support depends on the host:

- Cantabile supports VST2 and VST3.
- Element supports VST, VST3, LV2, and CLAP on Windows.
- DirectPipe supports VST2 and VST3 and adds mic-specific controls.
- Pedalboard3 is VST3-only and remains conditional.

This is the most future-proof path for mixed plugin formats. It can try rnnoise as VST3 first, then fall back to VST2 in hosts that support both.

## Routing Model

VB-CABLE creates two Windows endpoints:

- `CABLE Input` is the playback endpoint the host sends audio into.
- `CABLE Output` is the recording endpoint meeting apps select as the microphone.

The naming is easy to invert. In the VST host, output to `CABLE Input`. In Teams, Zoom, Discord, and recorders, select `CABLE Output`.

Use one sample rate end to end:

- M-Track Solo capture format;
- host engine;
- `CABLE Input` Windows format;
- `CABLE Output` Windows format;
- VB-CABLE `Internal SR`;
- meeting-app format where exposed.

Start with 48 kHz everywhere.

## Daily Operability

VB-CABLE persists as a Windows device, but it does not make the stack daily-ready by itself. The host must:

- start at login;
- load the exact saved session;
- restore the physical mic input and `CABLE Input` output;
- start the audio engine automatically;
- avoid plugin-scan, missing-device, crash-recovery, and unsaved-session prompts;
- show input meter, output meter, engine state, and bypass state;
- provide a fast dry/bypass path if processing misbehaves.

Use a Startup-folder shortcut, Task Scheduler, or the host's own startup feature. Delay startup if the host opens before USB audio devices are ready.

## Failure Visibility

Failure visibility is medium. A good host can show meters and plugin state, and VB-CABLE's control panel shows stream and level information. The meeting app, however, only sees `CABLE Output`.

Common failure patterns:

- host not running;
- host started before the M-Track Solo or VB-CABLE was ready;
- host restored the wrong device;
- `CABLE Input` and `CABLE Output` formats differ;
- VB-CABLE latency is too low for the host/app buffers;
- meeting app captured the physical mic instead of `CABLE Output`;
- plugin is bypassed or failed but audio still passes.

Add a pre-call recording from `CABLE Output`; do not rely only on host meters.

## Footprint And Maintenance

VB-CABLE is a narrow driver and control panel, not a mixer suite. The host and plugins dominate CPU and memory. This can be lighter than a DAW and more visible than APO.

Use the current VB-CABLE package, reboot after install, and keep settings conservative. The default `Max Latency` of 7168 samples is chosen for compatibility. If crackle or stutter appears, raise cable latency before chasing lower delay.

## Baseline Configuration

- Windows defaults: leave normal speakers/headphones and real mic as defaults; configure meeting apps explicitly.
- Sample rate: 48 kHz everywhere.
- Cable latency: start at 7168 samples; try 12288 if there are dropouts or stutter.
- Host buffer: start around 256 or 512 samples at 48 kHz.
- Exclusive mode: avoid on `CABLE Output`; test physical-mic exclusive mode only if a host requires it.
- Meeting apps: select `CABLE Output`, then disable app noise suppression and AGC while testing.
- Verification: record 30 seconds from `CABLE Output`, then run a 30-minute call-like idle test.

## Known Risks And Open Questions

- Which host restores the M-Track Solo input and `CABLE Input` output most reliably?
- Does the final chain run cleanly at 48 kHz with acceptable latency?
- Does Teams preserve `CABLE Output` selection and avoid unwanted AGC/noise suppression?
- Does VB-CABLE survive sleep/wake and USB reconnects without a startup retry?
- Is paid Virtual Audio Cable worth testing only if VB-CABLE remains unstable after correct tuning?

## See Also

- [`cantabile.md`](./cantabile.md) - first host to bench.
- [`element.md`](./element.md) - second host to bench.
- [`directpipe.md`](./directpipe.md) - mic-specific emerging host.
- [`pedalboard3.md`](./pedalboard3.md) - conditional VST3-only host.
