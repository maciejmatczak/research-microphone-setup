# Wave Link

Wave Link 3 is the integrated-stack candidate: one app captures the microphone, hosts effects, shows routing and meters, and exposes virtual mixes that meeting apps can select.

Deep research: [`../../research/research-wave-link-2026-05-23.md`](../../research/research-wave-link-2026-05-23.md).

## Current Status

**Serious first trial.** Wave Link is the easiest candidate to operate daily because the routing, effects, mixes, startup settings, and logs live in one product. It is not yet the default recommendation because Wave Link 3 is a young major line and its Windows virtual endpoints still need local reliability testing.

## Role In The Architecture

Wave Link owns the whole user-mode audio stack.

```text
M-Track Solo / mic -> Wave Link input -> VST effects -> Wave Link virtual mix -> Teams / Zoom / Discord
```

It does not need VB-CABLE. The virtual mix created by Wave Link is the meeting-app microphone.

## Fit For This Use Case

Wave Link fits the "make it understandable before a call" requirement better than most modular stacks. It has a visible mixer, per-input effects, Sound Check, meters, default-device locks, startup controls, logs, and a repair-driver path.

Its weaker fit is plugin certainty. For third-party mics and interfaces, Wave Link is mostly a router/mixer plus plugin host. Elgato hardware gets richer device-specific processing; an M-Track Solo + XM8500 setup should assume that serious voice shaping comes from VST effects.

## Processing Support

Current Wave Link 3 Windows material emphasizes VST3. Older Elgato VST support pages mention VST2 folder scanning, but the current product positioning is VST3-first. Treat Wave Link as a VST3 host until local testing proves the exact VST2 plugins still work.

Practical implication:

- TDR Nova and TDR Kotelnikov should be tested as VST3 (with rnnoise VST3 if available).
- rnnoise must be tested carefully. If the preferred rnnoise build is VST2-only or unstable as VST3, Wave Link becomes less attractive.
- Stay at 48 kHz. Older Elgato guidance warns that some plugins, including RNNoise in some contexts, can fail at 96 kHz.

## Routing Model

Create one clearly named meeting mix and select that Wave Link mix in Teams, Zoom, Discord, and test recorders. Avoid relying on global Windows defaults until the setup is proven.

Wave Link's "Lock default input device" and "Lock default output device" settings may help preserve routing, but they can also surprise other workflows. Enable them only after the normal route works and the side effects are understood.

## Daily Operability

Wave Link has the strongest daily-operation story among the serious candidates:

- start app at login;
- visible matrix routing;
- per-input effect chains;
- Sound Check for testing without going live;
- virtual mixes for different destinations;
- log access and support links;
- repair-driver path when the driver install is incomplete.

The app still needs a burn-in. Test cold boot, sleep/resume, USB disconnect/reconnect, Windows Sound settings changes, and a 30-minute call-like idle session before trusting it.

## Failure Visibility

Failure visibility is medium to good. The app exposes meters, effect state, routing, Sound Check, logs, and driver repair messages. This is much better than hidden APO processing.

The remaining blind spot is outside the app: Windows can hide, disable, or fail to recreate virtual endpoints after updates. If the meeting app no longer sees the chosen Wave Link mix, the failure is visible, but it may still be disruptive right before a call.

## Footprint And Maintenance

Wave Link is vendor-maintained and current. It requires Windows 11, runs a 48 kHz / 24-bit stereo engine, does not support ASIO, and has moderate system requirements. The real CPU cost depends on the VST3 chain, especially denoise and lookahead stages.

Wave Link 3.0.1 fixed several top-reported 3.0 issues, including crashes, routing problems, driver-startup problems, and multiple-process conflicts. That is good maintenance evidence and a reminder that the 3.x line is still proving itself.

## Bench Checklist

- Add the M-Track Solo input.
- Build a minimal 48 kHz VST3 voice chain.
- Create one meeting mix with a clear name.
- Select that mix in Teams, Zoom, Discord, and a local recorder.
- Reboot and confirm the mic, effects, mix, and app selections return.
- Test sleep/resume and USB reconnect.
- Confirm Wave Link virtual endpoints remain visible in `mmsys.cpl`.
- Measure subjective latency and CPU during a 30-minute call-like session.

## Known Risks And Open Questions

- Does Wave Link 3 still host any VST2 plugin needed for this chain?
- Which VST3 denoiser should replace rnnoise if rnnoise is unreliable in Wave Link?
- Do Wave Link virtual endpoints survive Windows 11 24H2/25H2 updates on this machine?
- Does default-device locking help meetings or interfere with normal headphone/speaker behavior?

## See Also

- [`software-landscape.md`](./software-landscape.md) - architecture comparison.
- [`vst-host-vb-cable.md`](./vst-host-vb-cable.md) - more flexible but less integrated alternative.
