<h1 align="center">Output String Tones - String Tone Synthesis Tool for Windows 10/11</h1>

<p align="center"><i>Output String Tones is a Windows application for generating and shaping synthesized string tones, with harmonic control, per-string tuning, and preset libraries. It is used by guitarists sketching out arrangements, sound designers building sampled textures, and producers who need string sounds that can be tuned and shaped without a full orchestral library.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat&labelColor=555" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-23a5d5?style=flat&labelColor=555" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Output String Tones on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://monteirodedi5505.github.io/output-string-tones/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Output String Tones

Output String Tones is a string tone synthesis program for Windows, built around the idea that a string instrument is not one sound but a set of individually tunable strings, each with its own harmonic content and decay behavior. Where most synth plugins treat a string patch as a single layer, this tool exposes each string as its own voice, so a guitarist can retune or rebalance individual strings and a sound designer can push a single harmonic partial without touching the rest of the tone. It runs as a standalone Windows desktop application rather than a plugin, so it does not depend on a specific DAW or VST host.

The program was designed around the way string parts actually get written and auditioned: you load or build a tone, tune it to a chord or alternate tuning, shape how the note attacks and decays, and save the result as a preset for reuse. It works with the usual Windows file conventions, writing preset and tone data to a local folder that can be backed up or copied between machines. Because it is standalone, it sits comfortably next to a DAW, a notation program, or a sampler without competing for the same host environment, and exported audio can be dropped into whatever session is already open.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit, version 1809 or later) | Windows 11 (64-bit, current release) |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| Audio | Any Windows audio output device | Low-latency ASIO or WASAPI output device |
| Storage | 500 MB free space | 2 GB free space on an SSD |
| Tone library | Built-in starter presets | Additional preset libraries loaded from disk |

## What It Does

* Synthesizes string tones from harmonic partials with per-partial level and phase controls.
* Tunes each string of a simulated instrument independently, including alternate and drop tunings.
* Shapes the attack and decay envelope of each string separately from the overall tone envelope.
* Saves complete tone setups, including tuning and envelope values, as named presets.
* Loads and organizes preset tone libraries stored in a local folder on the machine.
* Auditions tones through the selected Windows audio device without needing a host application.
* Exports rendered tones to audio files for use in other software.

## Why It's Useful

If you have ever tried to write a string part with a sampled library, you know the problem: you find a patch that is close, but one string rings too long and another sits slightly out of tune with the chord you want. With a sampler you either accept it or go hunting through the library for a better fit. Output String Tones lets you go directly at the string that is wrong, shorten its decay or nudge its tuning, and hear the change immediately.

Sound designers run into a related issue when they want a string sound that is not quite a real instrument. Maybe only the upper partials matter, or the attack needs to be sharper than any physical string would allow. Because the harmonic content is exposed rather than baked into a sample, those adjustments are a few sliders away instead of a resampling session.

There is also a plain convenience argument. A standalone tone tool means you can sketch an idea before opening the DAW, save it as a preset, and bring it back later. Presets are ordinary files in a folder, so they can be copied to a laptop, shared with a collaborator, or kept in version control alongside a project.

## Getting Started

1. Run the Output String Tones installer and complete setup, then launch the program from the Start menu.
2. Open Settings > Audio and select your output device, choosing an ASIO or WASAPI device if you have one.
3. Open Settings > Libraries and point the preset folder at a location on your drive where you want tones saved.
4. Pick a starter preset from the tone browser, then play a note to confirm audio is reaching your output device.
5. Adjust the per-string tuning controls for one string, then save the result with File > Save Preset to confirm that changes persist.

## Common Tasks

**Build a drop-D tuning from a standard preset.** Load a six-string preset, open the Tuning panel, and lower the lowest string by two semitones. Play a chord across all strings to check that the new tuning holds and then save it under a new preset name.

**Shorten the decay on a single string.** Select the string in the per-string editor and pull its decay control down while the tone loops. The other strings keep their original envelope, so the overall tone changes without a full rebuild.

**Export a tone for use in a DAW session.** Open File > Export, choose a sample rate and bit depth, and render the current tone to WAV. The exported file can then be dragged into the DAW track you are already working in.

**Load a shared preset library.** Copy the preset folder into your libraries path, then press Refresh in the tone browser. The new presets appear in the list and can be auditioned without restarting the program.

## FAQ

### Can I use Output String Tones without a DAW?

Yes. It is a standalone Windows application and plays audio through your system output device directly, so no host or plugin wrapper is required.

### Does it support alternate tunings beyond standard guitar tuning?

Yes. Each string has its own tuning control, so drop tunings, open tunings, and non-guitar string configurations can all be set string by string.

### Where are my presets stored on disk?

Presets are written to the folder you choose under Settings > Libraries. That folder can be backed up, copied to another machine, or placed in a synced directory.

### Can I export the tones as audio files?

Yes. File > Export renders the current tone to a WAV file at the sample rate and bit depth you select, ready to import into other software.

## Notes

Output String Tones is a Windows desktop product; Windows is a trademark of Microsoft Corporation. Guitar and instrument names mentioned in presets are used descriptively, and all other trademarks belong to their respective owners.