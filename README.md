# yamaha-ym2610

The Yamaha YM2610 (OPNB), the SNK Neo Geo's sound chip, as a Rust crate you
can use on its own.

| Crate | Registry |
|---|---|
| [`emu198x-yamaha-ym2610`](https://github.com/emu198x/yamaha-ym2610/tree/main/crates/emu198x-yamaha-ym2610) | [crates.io](https://crates.io/crates/emu198x-yamaha-ym2610) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The SNK Neo Geo uses it, and Play198x's VGM
playback is a planned consumer.

## What it models

The chip has four blocks, and the crate models all of them:

- **FM:** four channels of four-operator FM. The block is the OPN2's pipeline
  with channels 1 and 4 left unconnected, so the crate composes
  [`emu198x-yamaha-ym2612`](https://crates.io/crates/emu198x-yamaha-ym2612)
  in its YM3438 form rather than carrying a second FM core. Writes that would
  key the missing channels on, or enable a DAC the YM2610 lacks, never reach
  it.
- **SSG:** three square-wave channels, noise and an envelope, from
  [`emu198x-gi-ay-3-8910`](https://crates.io/crates/emu198x-gi-ay-3-8910),
  clocked at a quarter of the input clock.
- **ADPCM-A:** six channels of fixed-rate ADPCM.
- **ADPCM-B:** one channel of variable-rate ADPCM.

It also models the OPN family's two timers and their IRQ.

The ADPCM units are re-expressed from ymfm by Aaron Giles. They run once per
FM sample: ADPCM-B on every sample, ADPCM-A on every third. They read sample
ROM through a borrowed slice passed to each tick. Each sample carries the
16-bit FM and ADPCM mix the chip sends to its YM3016 DAC, and the SSG's
analogue level, which the board mixes in.

The source does not distinguish silicon revisions of the YM2610, and I have
not checked whether any revision behaves differently.

## Using it

```rust
use emu198x_yamaha_ym2610::Ym2610;

let rom = vec![0u8; 0x10000]; // the V-ROM
let mut chip = Ym2610::new();
chip.write(0, 0x10); // port 0: register address
chip.write(1, 0x80); // port 1: data
chip.tick(&rom, &rom); // one input clock: 8 MHz on the Neo Geo
let samples = chip.take_samples(); // one per 144 input clocks
```

The [API documentation](https://docs.rs/emu198x-yamaha-ym2610) is on docs.rs.

## How it is checked

Each row is a group of tests in
[`tests/`](https://github.com/emu198x/yamaha-ym2610/tree/main/crates/emu198x-yamaha-ym2610/tests)
or in
[`src/tests.rs`](https://github.com/emu198x/yamaha-ym2610/blob/main/crates/emu198x-yamaha-ym2610/src/tests.rs).
ymfm and Nuked-OPN2 are implementations, not measurements of hardware.

| Area | Checked against |
|---|---|
| ADPCM-A and ADPCM-B: single and overlapping ADPCM-A channels, level and pan arithmetic, the 20-bit end compare, ADPCM-B rates, levels, repeat, stop and reset | ymfm's own engines at commit `81aec25c`, sample for sample |
| Register routing, status ports and end-of-sample flags | ymfm's `ym2610` class, per the crate documentation |
| The FM block | The YM2612 crate's Nuked-OPN2 comparison, not run here |
| Routing, the missing channels and DAC, the status ports and the clocks | Unit tests that name no outside source |

No test here compares the crate with a recording from a real chip.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Ayamaha-ym2610),
where this chip's issues carry the `chip:yamaha-ym2610` label. This list was
last checked against it on 10 December 2026.

No accuracy bugs are open against this chip.

## Uncertainties

These are places where I don't know that the crate is right.

- **Anything ymfm gets wrong.** The ADPCM units and the register routing
  follow ymfm, and the tests demand ymfm's output. I have no recording from
  a real YM2610 to check ymfm against.
- **The FM block rests on the YM2612 crate.** This crate's tests do not
  exercise it against an oracle. It relies on the YM2612 crate's comparison
  with Nuked-OPN2.

## Not modelled

- **A pin-level request on the V-ROM bus.** The sample ROM is a borrowed
  slice, so a read is answered at once with the byte the slice gives. The
  source says the YM2610 alone owns that bus, so this gives the same byte a
  pin-level request would.

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the board or machine, include the register
sequence, and say what real hardware does and how you know: a datasheet
page, a recording, or a test.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/yamaha-ym2610/blob/main/crates/emu198x-yamaha-ym2610/CHANGELOG.md).
Releases go through release-plz: merging its release pull request tags the
crate and publishes it.

Licensed GPL-2.0-or-later. The ADPCM units follow ymfm, Copyright (c) 2021
Aaron Giles, BSD-3-Clause.
