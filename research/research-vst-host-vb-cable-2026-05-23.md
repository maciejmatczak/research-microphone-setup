# VST Host + VB-CABLE Architecture — 2026-05-23

Research for a daily Windows microphone stack that can run a voice chain and expose the processed result to meeting apps.

Target architecture:

`physical mic/interface -> standalone VST host -> VB-CABLE playback endpoint -> VB-CABLE recording endpoint -> Teams/Zoom/Discord/etc.`

This report covers the shared architecture, not individual host selection. Candidate hosts such as Cantabile, Element, Pedalboard3, and DirectPipe still need their own reports.

## TL;DR

- **Best case:** this is the most flexible user-mode architecture. It can run a real VST2/VST3 chain, avoids kernel APO fragility, and presents meeting apps with a normal Windows recording device.
- **Main risk:** it has two moving parts that must both be alive before a call: the VST host and the virtual cable. VB-CABLE is stable for many users, but stutter/crackle reports cluster around format mismatch, too-small buffers, Windows updates, and complex routing.
- **Default operating shape:** use **48 kHz everywhere** if the physical interface and meeting apps tolerate it; otherwise use one consistent rate, set VB-CABLE `Internal SR` to match, and match Windows Advanced-tab formats on both `CABLE Input` and `CABLE Output`.
- **Latency posture:** meeting use does not need ultra-low latency. Favor conservative buffers over minimal delay. VB-CABLE's default max latency is 7168 samples; forum guidance for 4096-sample clients suggests at least `3 x max client buffer`, commonly 12288 samples or more for safety.
- **Daily readiness requirement:** the chosen host must auto-start, auto-load the saved chain, restore the correct input/output devices, start its audio engine, and expose meters/status clearly. The cable alone does not solve operability.

## Architecture facts

**VB-CABLE device model.** VB-Audio describes VB-CABLE as a Windows virtual audio driver: audio sent to `CABLE Input` (a playback device) is forwarded to `CABLE Output` (a recording device). Meeting apps should select `CABLE Output` as their microphone. Source: [VB-Audio Virtual Apps](https://vb-audio.com/Cable/).

**Current Windows support.** VB-Audio's current Windows package is `VBCABLE_Driver_Pack45.zip`, dated October 2024, listed for XP through Windows 11 32/64-bit and Arm64. The official instructions say to extract the ZIP, run setup as administrator, and reboot after install or uninstall. Source: [VB-Audio Virtual Apps](https://vb-audio.com/Cable/) and [VB-CABLE Reference Manual](https://vb-audio.com/Cable/VBCABLE_ReferenceManual.pdf).

**Control panel knobs.** The VB-CABLE Control Panel exposes `Internal SR`, `Max Latency`, and current latency. The manual says `Internal SR` is the cable's working sample rate; the cable can accept independent input/output rates and convert, but sound quality is best when input, output, and internal sample rate match. The manual also says latency can be changed live, while persistent internal sample-rate changes require running the control panel as administrator. Source: [VB-CABLE Reference Manual](https://vb-audio.com/Cable/VBCABLE_ReferenceManual.pdf).

**Default buffer.** The manual shows default `Max Latency: 7168` samples and says that value is chosen to work with most client applications and buffers up to 2048 samples. It also gives the practical rule: `Max Latency = 3 x Max Buffer Size`, because the cable needs input, internal, and output buffering. Source: [VB-CABLE Reference Manual](https://vb-audio.com/Cable/VBCABLE_ReferenceManual.pdf).

**Windows default-device behavior.** The manual warns that on Windows 10 and higher, the last installed audio driver may become the default device. If that happens, system audio can be routed into `CABLE Input`, and the default microphone can become `CABLE Output`. This is useful only if intentional; for this use case, meeting apps should be configured explicitly rather than relying on global defaults. Source: [VB-CABLE Reference Manual](https://vb-audio.com/Cable/VBCABLE_ReferenceManual.pdf).

## Setup model

1. Install VB-CABLE from the official package, run setup as administrator, and reboot.
2. In Windows Sound settings, set `CABLE Input` and `CABLE Output` to the same format in the Advanced tab. Start with 48 kHz, 16- or 24-bit. Use 44.1 kHz only if the host/plugin chain or interface is already standardized there.
3. Open `C:\Program Files\VB\CABLE\VBCABLE_ControlPanel.exe` as administrator. Set `Internal SR` to the same rate and leave `Max Latency` at 7168 initially.
4. In the VST host, select the physical mic/interface as input and `CABLE Input` as output. Some apps label this endpoint confusingly; the host renders into the playback side of the cable.
5. In Teams/Zoom/Discord/recording apps, select `CABLE Output` as the microphone.
6. Create a startup path for the host: either a Windows Startup-folder shortcut or a Task Scheduler task. Microsoft documents `shell:startup` and `shell:common startup` for apps that are not registered in Windows Startup settings. Source: [Microsoft Support: configure startup applications](https://support.microsoft.com/en-us/windows/add-apps-to-the-startup-page-in-settings-3d219555-bc76-449d-ab89-0d2dd6307164).
7. Verify after reboot: host running, audio engine active, saved chain loaded, input meter moving, output meter moving, `CABLE Output` meter moving in Windows, and meeting app seeing level.

## Selection criteria

### Stability and maintainability

**Facts:** VB-CABLE has a current Windows 11 package from October 2024 and official Win11/Arm64 support. It is a mature, single-purpose virtual driver. User-mode VST hosting also avoids installing processing directly into Windows' capture APO path.

**User reports:** VB-Audio forum threads show recurring stutter/dropout cases, often resolved by matching sample rates, increasing internal latency, reinstalling after Windows updates, or updating to the latest package. One Windows 11 24H2 report described "horrible distortion" after update; the vendor advised installing latest Voicemeeter and VB-CABLE Pack45, and the user reported that worked. Source: [VB-Audio forum, Win11 24H2 dysfunction](https://forum.vb-audio.com/viewtopic.php?t=2004).

**Assessment:** medium-high if kept simple; medium if chained through multiple virtual devices or pushed to low buffers. Maintainability depends more on the host and saved session than on VB-CABLE.

### Daily operability

**Facts:** VB-CABLE persists as a Windows audio endpoint. Windows can start classic desktop apps by placing shortcuts in `shell:startup`. Some hosts also expose useful startup features; for example, Cantabile supports opening a song file from the command line plus `/minimized`, `/headless`, `/livemode`, `/config`, and delayed engine start switches. Source: [Cantabile command-line options](https://www.cantabilesoftware.com/guides/commandLineOptions).

**Assumption:** the chosen daily host must support, or at least tolerate, unattended startup. If it opens plugin-scan dialogs, missing-device prompts, crash-recovery prompts, or unsaved-session prompts, it fails this architecture for daily calls even if audio quality is good.

**Assessment:** good only with a host that auto-loads cleanly. Without that, this stack becomes "remember to start the rack before every call," which is too fragile.

### Failure visibility

**Facts:** VB-CABLE's control panel shows driver status, stream counts, and input levels. Hosts usually show input/output meters, plugin bypass states, and audio-engine state, but this varies by host.

**Risk:** the meeting app only sees `CABLE Output`. If the host is not running, or its output route is wrong, the app may show silence without explaining why. If a plugin is bypassed, the app may still see audio, making the failure subtle.

**Assessment:** medium. Require a host with clear meters and a visible engine/bypass state. Add a pre-call check recording through `CABLE Output`.

### Low footprint

**Facts:** VB-CABLE is a driver plus control panel, not a mixer suite. The host and plugins dominate CPU and memory. A minimal host plus rnnoise/TDR chain should be lighter than a full DAW or broad vendor suite.

**Assumption:** the final footprint will depend on plugin oversampling, lookahead, UI rendering, and whether the host keeps plugin editors open.

**Assessment:** likely good, but measure with the real chain after candidate host selection.

### Community proof

**Facts:** VB-CABLE is widely referenced in streaming, OBS, Teams, and routing guides. The official forum has active vendor replies. Community guides use the same pattern: send audio into VB-CABLE and select `CABLE Output` in Teams or other apps. Sources: [Pait Group Teams guide](https://www.paitgroup.com/blog/how-to-play-system-audio-through-a-microsoft-teams-live-event), [Sysadmin Central Teams workaround](https://sysadmin-central.com/2020/08/05/microsoft-teams-fix-auto-adjusting-microphone-audio/).

**User reports:** community proof includes both success and pain. Teams/virtual-cable reports include cases where Teams still changed levels, stopped hearing VB-CABLE after updates, or required privacy/settings fixes. Source: [VB-Audio forum: VB Cable and MS Teams](https://forum.vb-audio.com/viewtopic.php?t=1361).

**Assessment:** high for "this pattern is real"; medium for "it is effortless daily."

### Call latency

**Facts:** VB-CABLE's default 7168-sample latency is intentionally conservative. At 48 kHz, 7168 samples is about 149 ms of cable buffer if fully occupied; real perceived delay also includes host buffers, interface buffers, plugin latency, and app capture buffering. The manual's rule of thumb prioritizes continuous streaming over minimal delay. Source: [VB-CABLE Reference Manual](https://vb-audio.com/Cable/VBCABLE_ReferenceManual.pdf).

**Windows fact:** WASAPI exclusive mode can reduce latency by bypassing the shared audio engine, but an exclusive-mode endpoint cannot be used by other apps at the same time. Microsoft documents that exclusive mode gives one app exclusive access to the endpoint; shared mode is the normal multi-app path. Source: [Microsoft: exclusive-mode streams](https://learn.microsoft.com/en-us/windows/win32/coreaudio/exclusive-mode-streams) and [Microsoft: low latency audio](https://learn.microsoft.com/en-us/windows-hardware/drivers/audio/low-latency-audio).

**Assessment:** acceptable for meetings if the host buffer is moderate and no lookahead-heavy settings are used. Do not optimize this architecture for live monitoring through the cable. Monitor through the interface direct monitor or host only during tuning.

### Tuning workflow

**Facts:** this architecture is strong for tuning because the host can expose plugin GUIs, per-plugin bypass, meters, snapshots/presets, and recordings depending on host. VB-CABLE lets any recorder capture the final processed signal by selecting `CABLE Output`.

**Risk:** tuning while in a call can break routing or reveal plugin UI latency spikes. Keep tuning as an offline/pre-call workflow.

**Assessment:** high, assuming the host has useful meters, per-stage bypass, and session save/restore.

### Device behavior

**Facts:** `CABLE Output` behaves like a normal Windows recording endpoint to meeting apps. This is the main value of the architecture.

**Risk:** Windows or apps may set VB-CABLE as the default device after install, and Teams/Zoom may apply their own noise suppression, automatic gain, or format handling to the virtual mic. Teams reports are especially mixed. Sources: [VB-CABLE Reference Manual](https://vb-audio.com/Cable/VBCABLE_ReferenceManual.pdf), [VB-Audio forum: no sound in Microsoft Teams](https://forum.vb-audio.com/viewtopic.php?t=1319).

**Assessment:** good if selected per app, not as global default. Disable meeting-app processing when possible.

### Processing quality

**Facts:** when input, output, and `Internal SR` match, VB-Audio says audio passes through the cable without sample-rate conversion for best quality. If formats differ, VB-CABLE or Windows audio components may convert. Source: [VB-CABLE Reference Manual](https://vb-audio.com/Cable/VBCABLE_ReferenceManual.pdf).

**User reports:** in a high-frequency-loss forum thread, VB-Audio support said that with no sample-rate conversion in VB-CABLE the response should be flat, and the issue was likely in the player/capture process or mismatched application format. Source: [VB-Audio forum: higher frequencies filtered out](https://forum.vb-audio.com/viewtopic.php?t=1958).

**Assessment:** high for voice if formats are matched and buffers are stable. Voice-chain quality is determined mostly by plugins and gain staging.

### Plugin flexibility

**Facts:** this architecture lets host choice determine plugin format support. Cantabile documents VST2 and VST3 support on Windows; Element documents VST, VST3, LV2, and CLAP on Windows. Sources: [Cantabile edition comparison](https://www.cantabilesoftware.com/compare), [Kushview Element product page](https://kushview.net/product/element/).

**Assessment:** high. This is the strongest reason to prefer this architecture over integrated apps with limited DSP or APO paths with VST2-only constraints.

## VB-CABLE tuning details

### Sample rate

Use one rate end to end:

- physical interface capture format;
- host audio engine rate;
- `CABLE Input` Windows playback format;
- `CABLE Output` Windows recording format;
- VB-CABLE `Internal SR`;
- meeting app/device setting where exposed.

For this project, **48 kHz** is the default assumption because conferencing apps and many USB interfaces commonly operate at 48 kHz. If a specific interface or plugin chain is already fixed at 44.1 kHz, use 44.1 kHz everywhere instead. The important property is consistency, not the number itself.

### Latency

Start with default `Max Latency` 7168 samples. If there are dropouts, stutter, or red latency indicators in the control panel, increase it rather than chasing minimum delay.

Forum evidence supports this. In a dropout thread, VB-Audio support identified 0.1-second dropouts as roughly one 4096-sample buffer and suggested that if player and recorder both use 4096-sample buffers, internal cable latency must be at least `3 x 4096 = 12288` samples, with `4x` or `5x` for safety. The user reported fewer dropouts after increasing latency. Source: [VB-Audio forum: dropouts when recording through VB-Cable](https://forum.vb-audio.com/viewtopic.php?t=1430).

### Exclusive mode

For daily meetings, prefer **shared mode** unless a host-specific test proves exclusive mode is needed and safe. Exclusive mode can reduce latency, but Microsoft documents that other apps cannot use the endpoint while one app has exclusive access. That is a poor default for a virtual microphone that meeting apps must also open. Source: [Microsoft: low latency audio](https://learn.microsoft.com/en-us/windows-hardware/drivers/audio/low-latency-audio).

Practical rule:

- physical mic/interface: exclusive mode may be useful in the host if the host owns the real mic and meeting apps never need direct access to it;
- `CABLE Input` / `CABLE Output`: keep shared-mode friendly unless testing shows a specific host/cable combination needs otherwise;
- Windows "Allow applications to take exclusive control" should not be relied on as a Teams gain-control fix; user reports say Teams behavior can still vary.

## Stutter, crackle, and silence causes

**Fact-backed causes:**

- `Internal SR`, Windows endpoint format, host rate, and app rate do not match.
- VB-CABLE latency is too small for the client buffer sizes.
- A Windows update or driver update leaves VB-Audio components outdated or misregistered.
- The host starts before the physical interface or cable endpoint is ready.
- The host restores the wrong device after USB reorder/name changes.
- A meeting app captures the wrong endpoint or applies aggressive voice processing.

**Forum/user reports:**

- Static/stutter threads often recommend setting `Internal SR`, `Max Latency`, and both cable endpoints to matching formats. Source: [VB-Audio forum: static/stuttering on Virtual Cable](https://forum.vb-audio.com/viewtopic.php?t=1551).
- A Windows 10 update thread reported virtual-cable stutter that improved only at much larger WDM buffers, with unacceptable delay for the user. Source: [VB-Audio forum: audio stuttering after Windows 10 update](https://forum.vb-audio.com/viewtopic.php?t=1175).
- A recent OBS issue described Windows 11 virtual-cable microphone output no longer reaching Zoom/Webex/Teams after an OBS update; discussion pointed to unsupported audio format and support triage rather than a proven VB-CABLE driver bug. Source: [OBS issue #12571](https://github.com/obsproject/obs-studio/issues/12571).

**Assumptions to test locally:**

- M-Track Solo plus VB-CABLE at 48 kHz will be stable with 256-512 sample host buffers and default or slightly raised VB-CABLE latency.
- The rnnoise/TDR chain will add acceptable plugin latency for calls if limiter/lookahead settings are conservative.
- The chosen host will survive Windows startup without prompts after plugin scanning is complete.

## Auto-start requirements shared by all hosts

This architecture is daily-use ready only if the host meets all of these:

- starts at login through Windows Startup folder, Task Scheduler, or native setting;
- loads the exact saved session/graph/song;
- restores the physical mic input and `CABLE Input` output;
- starts the audio engine automatically;
- starts minimized or to tray without stealing attention;
- suppresses plugin-scan, missing-device, crash-recovery, and unsaved-session prompts during normal boot;
- exposes a clear running/failed/bypassed signal before calls;
- gives a quick way to bypass the full chain and route dry mic if processing misbehaves.

Cantabile has strong evidence here because it documents command-line file loading and `/minimized` / `/headless` switches. Element has preferences for opening the last used session, a default new session, and system tray display, but the searched docs did not show equivalent Windows command-line startup flags. Sources: [Cantabile command-line options](https://www.cantabilesoftware.com/guides/commandLineOptions), [Element preferences](https://element.readthedocs.io/en/latest/chapters/preferences.html).

## Recommended baseline configuration

- **Windows default devices:** leave normal speakers/headphones and real microphone as defaults, unless there is a deliberate reason to make `CABLE Output` default. Configure meeting apps explicitly.
- **Sample rate:** 48 kHz everywhere.
- **Bit depth:** 24-bit where exposed, but do not mix endpoint formats. If an app only behaves at 16-bit, use 16-bit consistently on the cable endpoints.
- **VB-CABLE latency:** start at 7168 samples. If any crackle/stutter appears, try 12288 samples before changing architecture.
- **Host buffer:** start around 256 or 512 samples at 48 kHz. Lower only if monitoring latency matters; raise if CPU spikes or crackle appear.
- **Exclusive mode:** avoid on `CABLE Output`; test carefully on the physical mic only.
- **Meeting apps:** choose `CABLE Output` as mic, disable app noise suppression/AGC where possible, and use headphones to avoid acoustic feedback.
- **Verification:** after reboot, record 30 seconds from `CABLE Output`, then run a 30-minute idle/call simulation while watching for stutter and CPU spikes.

## Evidence quality

- **Strong facts:** VB-CABLE driver model, current Win11 package, install/reboot requirement, control panel parameters, sample-rate/latency behavior, Windows exclusive-mode semantics.
- **Moderate evidence:** stutter/dropout causes and fixes, based on vendor forum diagnostics and user confirmations.
- **Weak/needs local proof:** exact latency with the final plugin chain, host startup reliability, Teams/Zoom processing behavior on the user's Windows 11 build, and M-Track Solo-specific behavior.

## Fit for our use case

**Fit: good, with operational caveats.** VST host + VB-CABLE is the most plugin-flexible user-mode architecture and maps well to the desired chain: `rnnoise -> TDR Nova -> TDR Kotelnikov -> TDR Nova -> TDR Limiter 6 GE`. It lets the host do what hosts are good at: plugin loading, bypass, metering, preset/session management, and A/B tuning. VB-CABLE does the narrow job of exposing the processed signal as a Windows microphone.

The architecture should be treated as a serious first-line option if the selected host can make startup and failure visibility boring. It is less attractive if the daily workflow requires manual launching, manual device repair, or checking three windows before every call.

For this repo's decision process, keep VB-CABLE as the default virtual cable and test paid VAC only if local bench testing finds repeatable VB-CABLE stutter or driver trouble after matched sample rates, conservative buffers, and Pack45 reinstall.

## Open questions

- Which host gives the best unattended startup: Cantabile, Element, Pedalboard3, or DirectPipe?
- Does the final rnnoise/TDR chain run cleanly at 48 kHz with acceptable CPU and no audible artifacts on the target machine?
- What is the lowest stable host buffer with the M-Track Solo and VB-CABLE before calls become fragile?
- Does Teams on the target Windows 11 build preserve `CABLE Output` levels and avoid unwanted AGC/noise suppression when configured manually?
- After a full reboot, does the chosen host restore the same physical input and `CABLE Input` output every time?
- Is VB-CABLE Pack45 stable through sleep/wake and USB reconnects, or does the stack need a startup delay/retry?
