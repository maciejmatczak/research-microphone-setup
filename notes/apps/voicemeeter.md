# VoiceMeeter Potato

VoiceMeeter Potato is the virtual-mixer candidate. It can create a processed virtual microphone with its built-in DSP, but it is not a native VST host.

Deep research: [`../../research/research-voicemeeter-potato-2026-05-23.md`](../../research/research-voicemeeter-potato-2026-05-23.md).

## Current Status

**Secondary candidate.** Keep Potato for cases where routing and mixing matter. Do not choose it as the first daily mic-processing stack if the main goal is a simple rnnoise/TDR VST chain.

## Role In The Architecture

Potato is a complete mixer stack with virtual outputs.

```text
Mic -> VoiceMeeter strip DSP / routing -> B1 / B2 / B3 virtual output -> Teams / Zoom / Discord
```

If an external VST host is added, the architecture changes:

```text
Mic -> VoiceMeeter Insert ASIO -> VST host -> Insert return -> VoiceMeeter bus -> meeting app
```

That second path is powerful, but it turns the setup into a two-app bridge stack with more startup and sync risks.

## Fit For This Use Case

Potato fits if the microphone is only one part of a broader routing problem: game audio, browser audio, music, chat, monitoring, and multiple virtual outputs. It is mature, widely used, and actively maintained.

It is less attractive for a single meeting microphone because the desired processing chain depends on VSTs. Potato alone cannot load rnnoise, TDR Nova, TDR Kotelnikov, or TDR Limiter directly.

## Processing Support

Potato's built-in voice tools are useful but coarse:

- gate;
- compressor with detailed controls;
- denoiser;
- 6-band parametric EQ on hardware inputs;
- 6-cell bus EQ;
- C5 multiband compressor/limiter;
- strip and bus limiting.

This can produce a workable meeting voice. It is not equivalent to a tuned rnnoise plus TDR chain, and C5 routing is not as straightforward as a normal serial plugin rack.

For VST processing, use another ASIO application through VoiceMeeter Insert. That host, not Potato, determines VST2/VST3 support.

## Routing Model

For a Potato-only mic path:

1. Select the M-Track Solo on a hardware input strip.
2. Apply strip processing and EQ.
3. Route the strip to B1, B2, or B3.
4. Select the corresponding VoiceMeeter virtual output in the meeting app.

Keep the whole path at 48 kHz where possible. A1 is the clocking anchor; choose a stable A1 device and avoid selecting the same physical device twice in conflicting places.

## Daily Operability

Potato can run at startup, live in the tray, restore settings, load preset scenes, and restart its audio engine from the command line. This is workable if the user treats it like always-on audio infrastructure.

The cost is that Windows audio may now depend on VoiceMeeter. If Windows default playback or recording devices point to VoiceMeeter and the app is closed or misconfigured, the system may lose audio in surprising ways.

## Failure Visibility

Potato has better visibility than Equalizer APO: live meters, routing buttons, insert indicators, system settings, VAIO control-panel statistics, and an integrated recorder. It can show "no meter" states when a stream stops.

The risky failures are routing failures:

- the wrong bus is selected in the meeting app;
- Insert return replaces the strip with silence;
- the audio engine auto-restarts without making the root cause obvious;
- sample-rate or buffer mismatch creates crackle, stutter, or robotic audio.

## Footprint And Maintenance

Potato is mature and maintained. Current release material shows Windows 11 support and a Dec 2025 maintenance line. Built-in DSP should be light on a modern PC; denoiser and low-buffer tuning add latency or dropout risk.

Keep builds current. A 2026 local denial-of-service driver CVE affected older Potato versions, so stale installs are not acceptable.

## Bench Checklist

- Install the current Potato package.
- Set devices to 48 kHz.
- Choose a stable A1 device.
- Build a simple mic strip: gate, denoise, EQ, compression, bus limiter.
- Route to B1 and select `Voicemeeter Out B1` in meeting apps.
- Record with Potato's integrated recorder and with a meeting-app test.
- Test reboot, sleep/wake, USB reconnect, and a 30-minute call-like session.
- Try C5 only if the simple strip processing is not enough.

## Known Risks And Open Questions

- Is Potato's built-in denoiser good enough on the XM8500, or is rnnoise still required?
- Does the M-Track Solo work best as A1 or only as a hardware input?
- Do B1/B2/B3 persist in Teams, Zoom, Discord, and Windows Sound settings?
- Does VAIO hard sync in the current release eliminate stutter on this PC?
- If external VSTs are required, why keep Potato instead of using a simpler host + VB-CABLE path?

## See Also

- [`software-landscape.md`](./software-landscape.md) - architecture comparison.
- [`vst-host-vb-cable.md`](./vst-host-vb-cable.md) - simpler VST-first virtual mic path.
- [`cantabile.md`](./cantabile.md) - likely external host if Insert ASIO is tested.
