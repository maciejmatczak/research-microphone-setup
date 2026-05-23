# Element

Element is the second VST host to bench inside the VST host + VB-CABLE architecture. It is modern and flexible, with broad plugin-format support, but its Windows daily reliability must be proven.

Deep research: [`../../research/research-element-2026-05-23.md`](../../research/research-element-2026-05-23.md).

## Current Status

**Second-line host candidate.** Element is worth testing after Cantabile, especially if graph editing, CLAP support, or a modular patching workflow becomes valuable. Do not pick it as the first daily stack without a local burn-in.

## Role In The Architecture

Element is the graph host. VB-CABLE still exposes the result to meeting apps.

```text
M-Track Solo mic -> Element graph -> CABLE Input -> CABLE Output -> Teams / Zoom / Discord
```

Element does not create a virtual microphone by itself.

## Fit For This Use Case

Element fits the processing side well. It can build reusable graphs, host modern plugin formats, show plugin UIs, and save sessions. It is a better fit than old minimal hosts when a visual graph is useful.

Its weaker fit is daily Windows appliance behavior. Element v1.0.0 is recent, and current reports include plugin-scanner fragility and Windows audio/VB-CABLE endpoint issues in nearby versions. Those reports do not prove Element fails here, but they target exactly the integration points this stack needs.

## Processing Support

Element's Windows support covers:

- VST / VST2;
- VST3;
- LV2;
- CLAP.

This makes it flexible for the target chain:

```text
rnnoise VST3 or VST2 -> TDR Nova VST3 -> TDR Kotelnikov VST3 -> TDR Nova VST3 -> TDR Limiter 6 GE VST3
```

Disable plugin scanning at startup for daily use after the chain is built. Startup scanning is useful during setup, but it adds delay and exposes the daily path to scanner failures.

## Routing Model

Build a simple linear graph:

```text
Audio Input -> rnnoise -> Nova -> Kotelnikov -> Nova -> Limiter -> Audio Output
```

Set the audio input to the M-Track Solo and the output to `CABLE Input`. Meeting apps select `CABLE Output`.

Element's graph model can do much more than this, but extra branches, parallel paths, and monitoring routes should wait until the basic path survives reboot and sleep/wake.

## Daily Operability

Element has useful preferences:

- open last used session;
- default new session;
- show system tray;
- ask to save sessions on exit;
- scan plugins at startup;
- update channel settings.

The missing piece is a clearly documented Windows command-line startup recipe for opening a named session/graph. For a single fixed mic graph, "Open last used Session" may be enough. For a daily stack, that needs proof across reboots and device changes.

## Failure Visibility

Element is visibly better than APO-style hidden processing. The graph can show loaded nodes and routing, plugin UIs can be opened, and v1.0.0 added meter-bridge work for audio-interface signal levels.

It is not meeting-specific. If Element fails to open an input, routes output to the wrong endpoint, or the meeting app selects the physical mic, the failure still needs an external check. Record from `CABLE Output` before trusting a call.

## Footprint And Maintenance

Element is compact and actively maintained, with a 2026 v1.0.0 release and public issue flow. It is not abandonware. It is also not as battle-tested for this exact daily Windows meeting path as Cantabile or broader tools.

Expect plugin cost to dominate CPU. Keep plugin UIs closed during calls if UI rendering causes spikes.

## Bench Checklist

- Install Element 1.x.
- Scan only the needed plugin folders.
- Confirm rnnoise and TDR plugins scan and reload.
- Disable plugin scanning at startup after setup.
- Build and save the linear mic graph.
- Set input to M-Track Solo and output to `CABLE Input`.
- Reboot with "Open last used Session" enabled.
- Confirm Element input meter, graph output, Windows `CABLE Output`, and meeting-app input.
- Test sleep/wake, USB reconnect, and a 30-minute call-like session.

## Known Risks And Open Questions

- Does Element reliably open M-Track Solo input and VB-CABLE output on this Windows build?
- Can a named session/graph be launched directly, or is "last used session" the only practical startup path?
- Do the exact plugins scan cleanly and stay out of quarantine/failed validation?
- Is Element's meter/tray visibility enough to catch a dead chain before a call?
- Does graph editing or plugin UI embedding add CPU spikes during calls?

## See Also

- [`vst-host-vb-cable.md`](./vst-host-vb-cable.md) - shared architecture.
- [`cantabile.md`](./cantabile.md) - first host candidate.
- [`pedalboard3.md`](./pedalboard3.md) - conditional visual host.
