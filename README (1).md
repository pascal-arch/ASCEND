# ASCEND — Reverse Reverb Riser

ASCEND is an original JUCE/C++17 audio effect designed to create rising reverse-reverb transitions from audio material. It is built for music producers who want to shape tension, build-ups, transitions, and atmospheric effects directly inside a DAW.

The plugin buffers recent input audio and uses that material to render a reverse-reverb riser. Users can choose from four presets, adjust the rise envelope, audition the rendered result, and export the generated riser as a WAV file. ASCEND is available as a VST3 effect and as a standalone application when built successfully.

> **Project status:** The source code is provided for building the plugin. A successful build depends on your local Windows/C++ toolchain and access to JUCE 9.0.7. No prebuilt binary or successful FL Studio host test is guaranteed by this repository alone.

## Features

- **Buffered reverse-reverb risers** generated from recently captured audio.
- **Four presets** for different tonal and rhythmic character: CLASSIC, PHONE, CHORUS, and TREMOLO.
- **Editable rise envelope** for shaping how the effect builds over time.
- **Live input capture** while the plugin is inserted on a track.
- **LISTEN preview** to render and audition a riser from the most recently captured audio.
- **LOAD AUDIO** for loading an audio file for preview in the standalone app and supported workflows.
- **RAW mode** for exact dry passthrough while preview output is suppressed.
- **WAV export** in 16-bit PCM, 24-bit PCM, or 32-bit floating-point format, in mono or stereo at the current plugin sample rate.
- **Host tempo support**, using the host BPM when available and a manual BPM parameter as a fallback.
- **VST3 and Standalone build targets** powered by JUCE.

## Preset behaviour

- **CLASSIC** — A balanced reverse-reverb build with a smooth rise.
- **PHONE** — More aggressive band-limiting and light saturation when FX is enabled.
- **CHORUS** — Modulated delay and controlled stereo-width processing when FX is enabled.
- **TREMOLO** — Rhythm-division-synchronised amplitude modulation when FX is enabled.

## Requirements

To build ASCEND on Windows, install:

1. **Visual Studio 2022** with the **Desktop development with C++** workload and a Windows 10/11 SDK.
2. **CMake 3.22 or newer**.
3. **Git for Windows**.
4. **JUCE 9.0.7**. By default, CMake fetches the pinned JUCE version from GitHub, so the first configuration needs internet access. You can also use a local JUCE checkout.

Official resources:

- [Visual Studio Community](https://visualstudio.microsoft.com/vs/community/)
- [CMake downloads](https://cmake.org/download/)
- [Git for Windows](https://git-scm.com/download/win)
- [JUCE repository](https://github.com/juce-framework/JUCE)
- [JUCE 9.0.7 releases](https://github.com/juce-framework/JUCE/releases)
- [JUCE CMake API](https://github.com/juce-framework/JUCE/blob/master/docs/CMake%20API.md)

## Build on Windows

Run the following commands from **x64 Native Tools Command Prompt for VS 2022** or from a PowerShell session where the Visual Studio C++ build tools are available.

### 1. Open the project directory

Change to the directory containing `CMakeLists.txt`. Replace the example path with your actual project path:

```powershell
cd "C:\AudioDev\ASCEND"
```

### 2. Configure the project

```powershell
cmake -S . -B build -G "Visual Studio 17 2022" -A x64 -DASCEND_BUILD_TESTS=ON
```

CMake fetches JUCE 9.0.7 if no local JUCE path is provided. If the download fails, verify your internet connection or follow the local-JUCE instructions below.

### 3. Build the VST3 plugin

```powershell
cmake --build build --config Release --target Ascend_VST3 --parallel
```

### 4. Build the standalone application (optional)

```powershell
cmake --build build --config Release --target Ascend_Standalone --parallel
```

### Use a local JUCE checkout

If JUCE 9.0.7 is already present on your computer, pass its directory through `JUCE_PATH`. For example, if it is stored in `C:\SDK\JUCE`:

```powershell
cmake -S . -B build -G "Visual Studio 17 2022" -A x64 -DJUCE_PATH="C:/SDK/JUCE" -DASCEND_BUILD_TESTS=ON
cmake --build build --config Release --target Ascend_VST3 --parallel
```

Make sure the local JUCE directory contains JUCE's own `CMakeLists.txt` and is the correct JUCE version for this project.

### Expected build output

The VST3 bundle is expected at:

```text
build\ASCEND_artefacts\Release\VST3\ASCEND.vst3
```

The standalone application is expected somewhere under:

```text
build\ASCEND_artefacts\Release\Standalone\
```

The exact standalone path can vary with the build generator and configuration.

## Install in FL Studio

1. Copy the complete `ASCEND.vst3` bundle folder to `C:\Program Files\Common Files\VST3\`. Administrator permissions may be required. Alternatively, use a custom VST3 directory that FL Studio already scans.
2. Open FL Studio and go to **Options → Manage plugins**.
3. Verify that the VST3 directory is included, then run **Find installed plugins** or a full rescan.
4. Search the plugin list for **ASCEND** and load it as an effect on an audio or mixer insert.
5. Play the track for a moment so ASCEND has input history, choose the riser duration and preset, then press **LISTEN**. The most recently captured segment is rendered and played as a riser. In the standalone app, choose an audio input or use **LOAD AUDIO**.
6. Press **EXPORT WAV** to save the generated render. The exported WAV contains the generated riser rather than the live input.

### If FL Studio does not detect ASCEND

- Remove duplicate or older copies of `ASCEND.vst3` from plugin directories.
- Confirm that the complete `.vst3` bundle folder was copied, not just a file from inside it.
- Verify that you built the **x64** target.
- Confirm that FL Studio scans the directory where you installed the plugin, then run another full plugin scan.
- If the VST3 fails to load, rebuild it with the same JUCE source and Visual Studio toolchain used during configuration.

## Build and run tests

The current `CMakeLists.txt` defines an `AscendTests` target that uses the project's JUCE modules. As a result, this test target is **not dependency-free** in the current configuration: JUCE must be available, either through CMake's download step or via `JUCE_PATH`.

Configure the project with tests enabled (this is the default, but the option is included explicitly here):

```powershell
cmake -S . -B build -G "Visual Studio 17 2022" -A x64 -DASCEND_BUILD_TESTS=ON
```

Build the test executable:

```powershell
cmake --build build --config Release --target AscendTests --parallel
```

Run the registered tests:

```powershell
ctest --test-dir build -C Release --output-on-failure
```

The project's documented test coverage includes the rising envelope, sample rates of 44.1/48/88.2/96 kHz, several block sizes, mono and stereo buffers, silence, an impulse, different preset renders, bounded finite output, file-import-to-render flow, and WAV headers/channel layout/sample rate for PCM16, PCM24 mono, and 32-bit-float stereo. Actual test results depend on the exact source revision and build environment; run the commands above to verify your local checkout.

## How ASCEND works

ASCEND is a **buffered riser tool**, not a zero-latency reverse processor. It captures recent audio because a reverse effect needs previously available material. The render is prepared asynchronously while the live track remains available. Pressing **LISTEN** triggers the riser render from the most recently captured segment; **EXPORT WAV** writes the generated riser to a file.

## Known limitations

- ASCEND is a buffered riser tool, not a fully automatic transient detector or a tempo-locked arrangement generator.
- The selected riser duration is capped at **8 seconds**. If the buffer contains less audio than requested, the available segment is used.
- The preview is triggered by **LISTEN** or **LOAD AUDIO** and is mixed into the plugin output. When inserted on a live track, preview playback can overlap the live signal. Use **RAW** for exact dry passthrough or disable FX for uncoloured live pass-through.
- The audio-file resampler is a lightweight linear interpolator intended for preview/sample conversion, not a mastering-grade offline sample-rate converter.
- A successful build and a successful DAW-host load are separate checks. Test the compiled plugin in your own Windows and FL Studio environment.

## Project structure

```text
ASCEND/
├── CMakeLists.txt
├── README.md
├── Source/
│   ├── DSP/
│   ├── UI/
│   ├── AudioFileIO.cpp
│   ├── PluginProcessor.cpp
│   └── PluginEditor.cpp
└── Tests/
```

The exact source files may change as the project develops.

## Technology

- C++17
- JUCE 9.0.7
- CMake
- VST3 / Standalone
- Digital signal processing (DSP)

## Licensing

Check the licence files and dependency terms included with the exact source revision before redistributing source code or binaries. JUCE is offered under AGPL-3.0 or a commercial licence; the licensing choice is separate from the project's own source licence. This repository does not include or relicense JUCE.

## Credits and originality

ASCEND's DSP implementation and interface assets are original project work. No TEMPL8 code, artwork, or logo is included.

## Contributing and bug reports

Issues and improvement suggestions are welcome. When reporting a build issue, include:

- Your Windows version.
- Your Visual Studio and CMake versions.
- The exact CMake configure/build command you ran.
- The final 15–30 lines of the error output.
- Whether the issue occurs during compilation, plugin scanning, or loading in the DAW.

This information helps make build problems reproducible.
