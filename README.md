# AutoClip Pro

AutoClip Pro shaves off the peaks so your track gets louder and the kick still hits. Soft, Hard, Tape and Tube clipping, low protect and true peak.

Product page: https://99hertz.com/autoclip-pro

AutoClip Pro is an audio plugin (VST3 and AU on macOS, VST3 on Windows) built with [JUCE](https://juce.com) 8.

Copyright (c) 2026 99 Hertz Limited

## 1.1: gentler by default

AutoClip 1.0 pushed too hard: every instance raised the loudest peak up to the ceiling (6-9 dB louder on a channel),
started at AMOUNT 1.5 dB on everything (audibly distorting a kick, an 808 or an already-loud master), and raised its
boost over the first 16 seconds. 1.1:

- **MAXIMISE** (new switch, off by default): off, the output peaks where the input did and is louder only by what the
  clipping adds. On, it pushes the peaks up to the ceiling like 1.0.
- **Auto LEARN**: a new instance listens to the first 6 seconds of sound and puts the clean AMOUNT for that material on
  the dial (AMOUNT starts at 0). LEARN aims cleaner (predicted error 45 dB under the signal, at most 2 dB). Turning
  AMOUNT by hand before or during that listen keeps your setting.
- **SOFT** knee tightens at the clean amounts (nothing under the threshold is bent), and is 1.0's curve again past 2.5 dB.
- **LOW PROTECT** (SOFT/HARD) only acts on the peaks, backs off when the lows fill the ceiling, and never takes more
  off than plain clipping would.
- The dial shows where clean ends (notch); past it the arc and value turn orange. The CLIP meter reads AUDIBLE from
  -35 dB and HOT from -25 dB (was -30 / -20).

**Old sessions**: a session saved by 1.0 has no engine number. It loads as engine 1 with MAXIMISE on and its saved
AMOUNT, and renders bit-identical to 1.0. Pressing LEARN in it moves it to the gentle engine (MAXIMISE stays as it was).
New instances and every LEARN use the gentle engine.

## Licence

AutoClip Pro is free software: you can redistribute it and/or modify it under the terms of the GNU Affero General Public License version 3 (AGPLv3). See [LICENSE](LICENSE).

Third-party parts:

- **JUCE** 8.0.13, used under its AGPLv3 open-source licence. Not included in this repo; CMake downloads it at build time.
- **TweetNaCl** (`Source/Licence/tweetnacl.c`, `tweetnacl.h`), public domain.
- **Barlow Condensed** and **Share Tech Mono** fonts (`Resources/Fonts/`), SIL Open Font License 1.1. The licence texts are included next to the fonts (`OFL-*.txt`).

## Building

You need CMake 3.22 or newer. JUCE 8.0.13 is fetched automatically on the first configure (or put a JUCE checkout at `./JUCE` to use that instead).

### macOS (Xcode command line tools)

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DAUTOCLIPPRO_COPY_PLUGIN_AFTER_BUILD=OFF
cmake --build build --config Release --target AutoClipPro_VST3 AutoClipPro_AU
```

The plugins end up in `build/AutoClipPro_artefacts/Release/`.

### Windows (Visual Studio 2022)

```bat
cmake -S . -B build -G "Visual Studio 17 2022" -A x64 -DAUTOCLIPPRO_COPY_PLUGIN_AFTER_BUILD=OFF
cmake --build build --config Release --target AutoClipPro_VST3
```

Copy `build\AutoClipPro_artefacts\Release\VST3\AutoClip Pro.vst3` to `C:\Program Files\Common Files\VST3\`.

The GitHub Actions workflow in `.github/workflows/windows.yml` builds the same VST3 and wraps it in an NSIS installer (`scripts/installer.nsi`).
