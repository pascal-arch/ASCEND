# ASCEND — Reverse Reverb Riser

**ASCEND** is a JUCE/C++17 audio effect for creating reverse-reverb risers, atmospheric transitions, and cinematic build-ups directly inside your DAW.

> Capture audio. Shape the rise. Preview it. Export your transition.

- **Website:** https://aesthetic-churros-426291.netlify.app/
- **Repository:** https://github.com/pascal-arch/ASCEND
- **Plugin format:** VST3
- **Also available as:** Standalone application

## Overview

ASCEND turns captured audio into an evolving riser using a dedicated workflow and custom DSP. Choose a preset, adjust the duration and rise envelope, preview the result, and export it as a WAV file.

The project includes source code, build guidance, testing information, installation instructions, and notes about current limitations.

## Features

- Four built-in sound-design presets: **CLASSIC**, **PHONE**, **CHORUS**, and **TREMOLO**
- Adjustable riser duration, up to 8 seconds
- Host-tempo support for tempo-aware modulation
- Real-time input capture and audio-file loading in Standalone
- Preview generated risers before exporting
- WAV export in mono or stereo
- VST3 integration for compatible DAWs
- Dependency-free DSP tests for core rendering and WAV output

## Presets

| Preset | Character |
| --- | --- |
| **CLASSIC** | Balanced reverse-reverb build with a smooth rise |
| **PHONE** | More aggressive band limiting and light saturation when FX is enabled |
| **CHORUS** | Modulated delay and controlled stereo-width processing when FX is enabled |
| **TREMOLO** | Rhythm-division-synchronised amplitude modulation when FX is enabled |

## Install in FL Studio

1. Copy the complete `ASCEND.vst3` bundle folder to `C:\\Program Files\\Common Files\\VST3\\`, or to another VST3 directory that FL Studio scans.
2. Open **Options → Manage plugins**.
3. Confirm that the VST3 directory is included, then run **Find installed plugins** or a full rescan.
4. Search for **ASCEND** and load it as an effect on an audio or mixer insert.
5. Play audio briefly so ASCEND has input history. Choose a preset and duration, then press **LISTEN**. The most recently captured segment is rendered and played as a riser.
6. Press **EXPORT WAV** to save the generated riser. The exported file contains the generated effect, not the live input.

### Standalone workflow

Open the standalone application, select an audio input or use **LOAD AUDIO**, configure the riser, preview it, and press **EXPORT WAV** to save the result.

### If ASCEND does not appear in FL Studio

- Remove duplicate or outdated copies of `ASCEND.vst3`.
- Make sure the full bundle folder is intact.
- Confirm that you built the 64-bit version.
- Run another plugin scan.
- If the plugin fails to load, rebuild with the same JUCE source and Visual Studio toolchain used during configuration.

## Build and tests

The repository includes dependency-free DSP tests that can be built without JUCE, a DAW, or network access.

The tests cover:

- Rising-envelope behaviour
- Sample rates of 44.1, 48, 88.2, and 96 kHz
- Multiple audio block sizes
- Mono and stereo buffers
- Silence and impulse inputs
- Rendering across all four presets
- Finite, bounded output
- Direct file-import-to-render flow
- WAV headers, channel layouts, sample rates, and PCM16, PCM24 mono, and float32 stereo output

**Build status note:** In the environment documented for this project, the standalone DSP tests were compiled and run, but the JUCE plugin and Standalone targets could not be configured or built. No Windows, VST3-host, or FL Studio load result is claimed.

## Known limitations

- ASCEND is a buffered riser tool, not an automatic transient detector or full arrangement generator.
- The selected riser duration is capped at 8 seconds. If the audio history contains less audio than requested, the available segment is used.
- Preview playback is triggered by **LISTEN** or **LOAD AUDIO** and is mixed into the plugin output. When inserted on a live track, preview audio can overlap the live signal. Use **RAW** for exact dry passthrough or disable FX for uncoloured live pass-through.
- The audio-file resampler uses lightweight linear interpolation for preview and sample-rate conversion; it is not a mastering-grade offline resampler.
- JUCE licensing is not bundled or changed by this project. Review JUCE's licence terms before distributing builds.

## Project notes

ASCEND uses original DSP implementations and UI assets. No TEMPL8 code, artwork, or logo is included.

## Feedback

Found a bug or have an idea for a feature? Open an issue in the [GitHub repository](https://github.com/pascal-arch/ASCEND/issues).

---

*ASCEND — shape the rise.*
