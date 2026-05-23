# Equalizer APO on Win11 25H2 for Mic Capture VST Chain - 2026-05-23

Research for: M-Audio M-Track Solo USB interface with a Behringer XM8500 on Windows 11 25H2, target chain `rnnoise -> TDR Nova -> TDR Kotelnikov -> TDR Nova -> TDR Limiter 6 GE` for Discord, Teams, Zoom, and recording.

This is a Phase 1 status refresh for the Kernel APO architecture. The question is not "can Equalizer APO work?" It can. The question is whether current evidence changes the lower-priority assessment for daily microphone processing.

## TL;DR

- **Assessment updated:** Equalizer APO remains a valid low-latency fallback, but current evidence supports keeping it **lower priority** than a visible user-mode VST host or integrated virtual-mic stack for daily calls.
- **What changed:** there is now a current SourceForge report for Equalizer APO `1.4.2` failing after a Windows 11 `25H2` cumulative update, `KB5078127 / build 26200.7628`, with normal repair attempts not restoring it at the time of the report. That is stronger evidence than the earlier "no 25H2-specific blocker" assessment.
- **What did not change:** upstream still has no native VST3 host. SourceForge ticket `#275` remains open, updated 2026-04-23, with no implementation announced. Use VST2 builds inside APO.
- **Practical conclusion:** use Equalizer APO only if the trade is acceptable: lowest footprint and near-zero routing latency in exchange for silent failure risk after Windows/audio-driver updates and weaker failure visibility before meetings.

## Current evidence

### Facts

- Equalizer APO is still distributed as a system-wide equalizer for Windows 7 through Windows 11. Current SourceForge file listings show `1.4.2` as the latest upstream release line: https://sourceforge.net/projects/equalizerapo/files/1.4.2/
- The `1.4.x` release line includes the important mic-chain features: Device Selector support for capture devices, VST plugin support through Configuration Editor, and a fix for heavy distortion when a stereo microphone input is opened as mono by an application. These features make the architecture technically suitable for a capture-device voice chain: https://sourceforge.net/projects/equalizerapo/files/1.4/
- Equalizer APO's native plugin host remains VST2-oriented for this use case. The upstream VST3 request is still open as ticket `#275`, now updated 2026-04-23, owner `nobody`: https://sourceforge.net/p/equalizerapo/tickets/275/
- The Peace Equalizer FAQ, which is not upstream Equalizer APO but is closely tied to its user support ecosystem, documents that after a Windows update Equalizer APO may stop working and recommends starting Configuration Editor for automatic repair, reselecting the device, trying `SFX/EFX`, `SFX/MFX`, or `LFX/GFX`, and rebooting: https://sourceforge.net/p/peace-equalizer-apo-extension/wiki/Installation%20FAQ/
- werman's RNNoise plugin still explicitly documents `Windows + Equalizer APO (VST2)` and ships VST2/VST3 builds. The README says the plugin works with one or more channels at 16-bit, 48 kHz input and is enabled in APO through `Plugins -> VST Plugin`: https://github.com/werman/noise-suppression-for-voice
- Tokyo Dawn Labs still lists Windows VST2 and VST3 formats for TDR Nova, TDR Kotelnikov, and TDR Limiter 6 GE. That keeps a VST2-only APO chain possible without wrappers: https://www.tokyodawn.net/tdr-nova/ , https://www.tokyodawn.net/tdr-kotelnikov/ , https://www.tokyodawn.net/tdr-limiter6-ge/

### User and forum reports

- SourceForge ticket `#341` reports Equalizer APO `1.4.2` stopped working after Windows 11 update `KB5078127` on build `26200.7628`. The reporter says troubleshooting, pre/post remix options, reinstalling, restarting, and disabling audio enhancements did not restore it. Status was open in the indexed result: https://sourceforge.net/p/equalizerapo/tickets/341/
- A SourceForge discussion reports Equalizer APO and Peace no longer working after updating Windows 11 to `24H2` in late 2025: https://sourceforge.net/p/equalizerapo/discussion/general/thread/7df05ab8b2/
- SourceForge ticket `#297` reports a Windows 11 `24H2` case where Equalizer APO worked in some apps but not Microsoft Teams, with later comments also mentioning WhatsApp calling. The support hypothesis was app exclusive-mode behavior, which would bypass APO: https://sourceforge.net/p/equalizerapo/tickets/297/
- werman issue `#207` contains reports of RNNoise not obviously working in Equalizer APO on Windows 11, with workarounds including enabling signal enhancements, granting `NT SERVICE\Audiosrv` read/execute access to the plugin DLL, and removing conflicting audio drivers: https://github.com/werman/noise-suppression-for-voice/issues/207

### Assumptions

- The M-Track Solo is treated as a standard USB audio capture endpoint. I did not find device-specific Equalizer APO reports for M-Track Solo, so the risk assessment is based on generic USB capture behavior plus Windows APO update fragility.
- The target machine is assumed to run ordinary shared-mode meeting apps, not exclusive-mode capture. If Teams, Zoom, Discord, or another app opens the device in exclusive mode, APO processing may be bypassed.
- TDR VST2 builds are assumed to have the same DSP quality as their VST3 builds for this chain. The practical limitation is host format, not plugin quality.

## Selection criteria

- **Stability and maintainability:** medium-low. Upstream is still available and has a current `1.4.2` release line, but unresolved Windows 11 and VST3 tickets remain open, and user support often depends on forum workarounds.
- **Daily operability:** medium. Once attached, apps can keep using the same physical microphone, which is simple. The weak point is that Windows/audio-driver updates can detach or disable the APO, requiring Configurator repair and reboot.
- **Failure visibility:** low. This is the biggest daily-use problem. If APO stops processing, meeting apps still see a normal microphone. There is no obvious "processed mic is live" device or host meter unless you open APO tools or run a before-call recording test.
- **Low footprint:** high. No extra virtual device, mixer, or visible host process is required beyond the audio engine path.
- **Community proof:** medium. Equalizer APO and Peace have a large long-running user base, but current Windows 11 support evidence is mostly troubleshooting threads rather than official compatibility guarantees.
- **Call latency:** high. Kernel APO processing should add much less latency than host plus virtual cable routing, assuming plugins themselves do not add lookahead.
- **Tuning workflow:** medium-low. Configuration Editor can open VST GUIs and save plugin state into `config.txt`, but it is less observable than a normal VST host with meters, bypass buttons, scene/session management, and easy A/B monitoring.
- **Device behavior:** mixed. Apps use the real microphone endpoint, which is elegant when it works. The downside is that a bypassed or detached APO is indistinguishable from the same real microphone without processing.
- **Processing quality:** high if the VST2 chain loads correctly. RNNoise plus TDR VST2 builds are credible for the desired voice chain.
- **Plugin flexibility:** low-medium. VST2 is workable for this exact chain, but the lack of native VST3 support is a strategic disadvantage versus Cantabile, Element, Wave Link, and similar user-mode hosts.

## Installation notes if evaluated anyway

Use upstream `EqualizerAPO-x64-1.4.2.exe` unless a specific fork is being tested. Install against the **Capture Devices** tab, not playback. Select the M-Track Solo input endpoint, click the device name itself in Device Selector/Configurator, enable troubleshooting options, and start with `SFX/EFX`. If the test or real processing fails, cycle `SFX/MFX` and then `LFX/GFX`, rebooting after each change.

Disable application exclusive access on the microphone. In meeting apps, select the same M-Track input endpoint that APO is attached to, then disable app-level AGC/noise suppression while testing so it does not mask whether APO is active.

Keep plugin DLLs somewhere readable by the Windows Audio service, for example:

```text
C:\Program Files\EqualizerAPO\VSTPlugins\rnnoise\librnnoise_vst.dll
C:\Program Files\EqualizerAPO\VSTPlugins\TDR\TDR Nova.dll
C:\Program Files\EqualizerAPO\VSTPlugins\TDR\TDR Kotelnikov.dll
C:\Program Files\EqualizerAPO\VSTPlugins\TDR\TDR Limiter 6 GE.dll
```

Minimal capture-chain skeleton:

```text
# Replace the Device line with the one generated by Configuration Editor.
Device: Microphone (2- M-Track Solo) {REPLACE-WITH-REAL-GUID}
Channel: L
Preamp: -3 dB

VSTPlugin: Library "C:\Program Files\EqualizerAPO\VSTPlugins\rnnoise\librnnoise_vst.dll"
VSTPlugin: Library "C:\Program Files\EqualizerAPO\VSTPlugins\TDR\TDR Nova.dll"
VSTPlugin: Library "C:\Program Files\EqualizerAPO\VSTPlugins\TDR\TDR Kotelnikov.dll"
VSTPlugin: Library "C:\Program Files\EqualizerAPO\VSTPlugins\TDR\TDR Nova.dll"
VSTPlugin: Library "C:\Program Files\EqualizerAPO\VSTPlugins\TDR\TDR Limiter 6 GE.dll"
```

For mono capture, prefer `Channel: L` or `Channel: 1`. If the M-Track Solo exposes mic plus instrument as a stereo pair, use `Channel: 1` for the mic side only. Confirm this at install time.

## Risk register

- **Silent bypass after Windows update:** high impact, medium likelihood. Current 24H2/25H2 reports show this is not theoretical.
- **App-specific bypass:** medium impact, medium likelihood. Exclusive-mode capture or app-specific audio paths can bypass APO even when other apps process correctly.
- **VST host crash inside audio path:** high impact, low-medium likelihood. A bad VST2 DLL can crash or stall `audiodg.exe`.
- **VST3 dead end:** medium impact, high likelihood. This exact chain has VST2 builds, but the architecture is weaker for future plugins.
- **Troubleshooting burden:** medium impact, high likelihood. Repair steps are known, but they are manual and often require rebooting.

## Sources

- Equalizer APO downloads and changelog: https://sourceforge.net/projects/equalizerapo/files/1.4.2/
- Equalizer APO `1.4` changelog with capture-device and VST support: https://sourceforge.net/projects/equalizerapo/files/1.4/
- Equalizer APO ticket `#275`, VST3 support request: https://sourceforge.net/p/equalizerapo/tickets/275/
- Equalizer APO ticket `#341`, Windows 11 `KB5078127 / 26200.7628` breakage report: https://sourceforge.net/p/equalizerapo/tickets/341/
- Equalizer APO discussion, no longer working after Windows 11 `24H2`: https://sourceforge.net/p/equalizerapo/discussion/general/thread/7df05ab8b2/
- Equalizer APO ticket `#297`, Teams / app-specific bypass report: https://sourceforge.net/p/equalizerapo/tickets/297/
- Peace Equalizer installation FAQ with Windows update and install-mode troubleshooting: https://sourceforge.net/p/peace-equalizer-apo-extension/wiki/Installation%20FAQ/
- DeepWiki Equalizer APO troubleshooting: https://deepwiki.com/mirror/equalizerapo/8-troubleshooting
- DeepWiki Windows Audio Integration: https://deepwiki.com/mirror/equalizerapo/6.1-windows-audio-integration
- werman RNNoise plugin: https://github.com/werman/noise-suppression-for-voice
- werman issue `#207`, RNNoise not working in Equalizer APO: https://github.com/werman/noise-suppression-for-voice/issues/207
- TDR Nova: https://www.tokyodawn.net/tdr-nova/
- TDR Kotelnikov: https://www.tokyodawn.net/tdr-kotelnikov/
- TDR Limiter 6 GE: https://www.tokyodawn.net/tdr-limiter6-ge/
- TheFireKahuna Equalizer APO fork release `1.4.2_5`: https://github.com/TheFireKahuna/equalizerAPO64/releases/tag/1.4.2_5
- TheFireKahuna issue `#14`, VST lookahead / VST3 discussion: https://github.com/TheFireKahuna/equalizerAPO64/issues/14

## Fit for our use case

Equalizer APO fits the signal path technically: it can process the M-Track Solo capture endpoint directly, run the target RNNoise plus TDR VST2 chain, and expose the result to meeting apps through the same normal Windows microphone device. It is excellent on footprint, call latency, and avoiding virtual routing.

It is **not** the preferred daily stack after this refresh. The current evidence strengthens the lower-priority assessment because failure visibility is poor and Windows 11 updates can detach or break the APO without creating a distinct failed device. For a daily meeting microphone, a visible VST host plus VB-CABLE or an integrated virtual-mic app should be evaluated first, even if it costs a little more latency.

Use Equalizer APO as a benchmark/fallback when near-zero latency and minimal background footprint matter more than observability. If it is tested, the pass criterion should include surviving reboot, a Windows update cycle if possible, and a pre-call verification recording that proves processing is active.

## Open questions

- Does the M-Track Solo expose the mic as a mono endpoint or as channel 1 of a stereo mic/instrument pair on this Windows install?
- Does Equalizer APO `1.4.2` on the target Windows 11 25H2 build survive reboot, sleep/wake, USB reconnect, and at least one cumulative update without re-running Device Selector?
- Do TDR Limiter 6 GE lookahead and any plugin latency reporting behave correctly in APO's VST2 host, or does the chain need a user-mode host with better plugin delay compensation?
- Can a simple before-call verification workflow make APO failure visible enough for daily use, or is the lack of a dedicated processed-mic meter/device a hard blocker?
