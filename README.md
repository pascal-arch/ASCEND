OUR OFFICIAL WEBSITE (not updatet yet)
https://aesthetic-churros-426291.netlify.app/
# ASCEND — Reverse Reverb Riser

ASCEND is an original JUCE/C++17 audio effect designed to help music producers create powerful reverse-reverb risers, atmospheric transitions, and cinematic build-ups directly inside their DAW.

Featuring four distinct presets, an editable rise envelope, buffered audio capture, real-time input processing, and high-quality WAV export options, ASCEND gives producers a flexible way to transform audio material into evolving transitions. Its VST3 and standalone targets make it suitable for different production workflows.

Built with C++17 and JUCE, ASCEND combines custom digital signal processing with a dedicated interface designed around a straightforward workflow: capture audio, shape the rise, preview the result, and export the generated riser.

**Key features:** CLASSIC, PHONE, CHORUS, and TREMOLO presets; adjustable riser duration; host-tempo support; mono and stereo WAV export; and VST3 integration for compatible DAWs.

ASCEND is an original audio-plugin project developed for creative sound design and music production. The repository includes the source code, build instructions, testing information, installation guidance, and documentation of current limitations.
Install in FL Studio

1. Copy the complete ASCEND.vst3 bundle folder to `C:\Program Files\Common Files\VST3\` (administrator permissions may be required), or use a custom VST3 directory you already scan.
2. Open FL Studio and go to **Options → Manage plugins**.
3. Verify that the VST3 directory is included, then run **Find installed plugins** / a full rescan.
4. Search the plugin list for **ASCEND** and load it as an effect on an audio or mixer insert.
5. Play the track for a moment so ASCEND has input history, choose the riser duration/preset, then press **LISTEN**. The most recent captured segment is rendered and played as a riser. In Standalone, choose an audio input or use **LOAD AUDIO**.
6. Press **EXPORT WAV** to save the generated render. The exported WAV contains the generated riser rather than the live input.

If FL Studio does not see the plugin, remove duplicate old copies of ASCEND.vst3, verify that the bundle folder is intact, confirm that you built x64, and run another plugin scan. If the VST3 fails to load, first rebuild with the same JUCE source and Visual Studio toolchain used for configuration.

## Build only the dependency-free DSP tests

This does not need JUCE, a DAW, or network access:


The tests cover the rising envelope, 44.1/48/88.2/96 kHz, several block sizes, mono and stereo buffers, silence, an impulse, four different preset renders, bounded finite output, direct file-import-to-render flow, and WAV headers/channel layout/sample rate for PCM16, PCM24 mono, and float32 stereo.

## Preset behaviour

- **CLASSIC:** balanced reverse-reverb build with a smooth rise.
- **PHONE:** more aggressive band limiting and light saturation when FX is enabled.
- **CHORUS:** modulated delay and controlled stereo-width processing when FX is enabled.
- **TREMOLO:** rhythm-division-synchronised amplitude modulation when FX is enabled.

These are original DSP implementations and UI assets; no TEMPL8 code, artwork, or logo is included.

## Known limitations

- This is a buffered riser tool, not a fully automatic transient detector or a tempo-locked arrangement generator. The selected riser duration is capped at 8 seconds; if the history contains less audio than requested, the available segment is used.
- The preview is triggered by LISTEN or LOAD AUDIO and is mixed into the plugin output. Since the plugin is inserted on a live track, preview playback can overlap the live signal; use RAW for exact dry passthrough or disable FX for uncoloured live pass-through.
- The audio-file resampler is a lightweight linear interpolator intended for preview/sample conversion, not a mastering-grade offline sample-rate converter.
- The supplied environment had no network access to GitHub. The standalone DSP tests were compiled and run here, but the JUCE plugin/Standalone targets could not be configured or built in that environment. No Windows, VST3-host, or FL Studio load result is claimed.
- JUCE licensing is not bundled or relicensed by this project. Check JUCE's licence terms before distributing binaries.
