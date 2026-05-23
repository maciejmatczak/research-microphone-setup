# Hardware — M-Audio M-Track Solo + Behringer XM8500

> **Status:** placeholder. Populated by Phase 1d research + Phase 3 synthesis. See [`../TODO.md`](../TODO.md).

## Equipment

- **Audio interface:** M-Audio M-Track Solo (USB, 2-channel, 1× XLR/combo, phantom 48V toggle)
- **Microphone:** Behringer XM8500 (dynamic, cardioid, ~150 Ω, ~-70 dBV sensitivity)
- **Cable:** XLR (TBD: length / brand)

## To be documented

- [ ] M-Track Solo: driver install, sample rate / buffer settings, where the Windows capture device appears
- [ ] M-Track Solo: gain knob staging — target input level on speech peaks (-12 dBFS rule of thumb)
- [ ] M-Track Solo: monitor mix knob (direct vs USB) and why it matters for latency
- [ ] M-Track Solo: phantom power — *not needed* for XM8500 (dynamic mic), confirm and document
- [ ] XM8500: polar pattern, off-axis rejection, recommended distance (~5-15 cm)
- [ ] XM8500: proximity effect (bass boost when close) — usable as feature or fight with HPF
- [ ] XM8500: plosive handling (pop filter, angled positioning)
- [ ] XM8500: handling noise, mounting (desk arm, shock mount worth it?)

## Why hardware comes first

Gain staging at the interface determines the noise floor and headroom for every downstream plugin. Get this wrong and no amount of plugin tuning recovers the signal cleanly.

Link: [`audio/fundamentals.md`](./audio/fundamentals.md) for gain staging theory.
