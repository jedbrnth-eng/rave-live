# Contributing to RAVE LIVE

Thanks for taking a look. RAVE LIVE is a native macOS app in Swift and Metal with no Swift package dependencies.

Everyone taking part is expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Build
```
swift build -c release           # all targets
scripts/make_app.sh              # creates build/RAVE LIVE.app (needs full Xcode for actool)
open "build/RAVE LIVE.app" --args --demo
```
Requires macOS 14 or later.

## Test
```
swift test                                  # unit tests (tempo tracking, referee gate and startup)
.build/release/rave-probe synth             # tracker vs deterministic drum patterns
swift scripts/shadercheck.swift             # compile-check the Classic Visuals shaders
```
Shader errors only show up at runtime, so after any shader edit also run the app once (`--demo --snap 5`) and look at the frame.

For visual changes, attach before/after frames rendered at fixed times. `--offscreen` renders with no window on a
fixed clock (each frame moves it exactly 1/fps and the demo track is fed up to it first), so nothing pops up while you
work, and two runs with the same `--seed` give the same frames:
```
"build/RAVE LIVE.app/Contents/MacOS/RaveLive" --offscreen --demo --visuals --preset 24 --seed 7 \
  --seconds 45 --snap 20,41 --snapdir /tmp/rave-snaps --metrics /tmp/rave-snaps/metrics.json
```
Add `--frames DIR --frame-step 2` to write every second frame as a PNG sequence for a 30 fps video. Next to
`metrics.json`, `offscreen.json` holds what each frame really cost (CPU encode, and CPU + GPU until it was done).

## Guidelines
- **Safety first.** Keep the photosensitivity warning and the default 3-flashes-per-second strobe limit. Any change that adds flashing must respect the limiter.
- **After any tempo or beat change,** run `swift test` and `rave-probe synth`, and report lock times before and after.
- Keep the privacy promise: no analytics, no telemetry, no network requests from the app.
- **Never commit audio or personal paths.** Benchmarks store BPM and beat times only, with paths relative to `~` (CI rejects `/Users/...`).
- Open an issue before a large change so we can agree on the approach.

## Pull requests
Branch from `main`, keep each PR to one concern, make sure CI passes, and fill in the PR template.

## License of your contribution
RAVE LIVE is free software under the [GNU GPL v3.0](LICENSE). By opening a pull request you agree to two things:

1. Your contribution is licensed under GPL-3.0, the same terms everyone gets.
2. The maintainer (Jed Brown) may also offer RAVE LIVE, including your contribution, under other terms, such as a paid App Store version.

You keep the copyright in what you wrote. Nothing is signed over.

Why the second point: Apple's App Store terms don't fit the GPL, so without it your change could never ship in the App Store build, and every past contributor would have to be found and asked first.

How to agree: add a sign-off line to each commit with `git commit -s`, which says you wrote the change or have the right to submit it, as in the [Developer Certificate of Origin](https://developercertificate.org), and that you agree to the two points above.

If you want something changed, send it here instead of starting a separate copy. Forks are allowed, but under the GPL a fork has to stay GPL-3.0, keep the original copyright and credit, publish its full source and say what it changed. It also needs its own name and icon, because the RAVE LIVE name and icon are not covered by the license.

## File headers
Every source file starts with this header, so credit survives if a single file is copied. Add it to new files:
```
// Copyright (c) 2026 Jed Brown
// SPDX-License-Identifier: GPL-3.0-only
// Part of RAVE LIVE: https://github.com/jedbrnth-eng/rave-live
```
