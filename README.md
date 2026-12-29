# VOLTA

**Valve Edition · Version 3.3.0 · Free guitar amp & multi-effects processor**

Windows x64 | VST3 & Standalone | No activation required

Volta by **VoltaAudio** is a guitar amplifier simulator and multi-effects processor. Build your own rig from amplifiers, cabinets and stompboxes, blend parallel signal paths, or bring your own Neural Amp Modeler (NAM) captures and impulse responses into the same workspace.

[Releases](https://github.com/NikitaFurkado/Volta/releases) · [Quick start](#quick-start) · [Support](https://github.com/NikitaFurkado/Volta/issues)

> **Released:** Volta 3.3.0 Valve Beta 1 is now available for Windows x64.

### Download Volta for free

- **[Windows installer (.exe)](https://github.com/NikitaFurkado/Volta/releases/download/v3.3.0-beta.1/VOLTA-3.3.0-Setup-Win64.exe)** — recommended, with optional Standalone shortcuts.
- [Windows ZIP](https://github.com/NikitaFurkado/Volta/releases/download/v3.3.0-beta.1/Volta-3.3.0-Win64.zip) — manual installation.
- [SHA-256 checksums](https://github.com/NikitaFurkado/Volta/releases/download/v3.3.0-beta.1/SHA256SUMS.txt) · [Release notes](https://github.com/NikitaFurkado/Volta/releases/tag/v3.3.0-beta.1).

The automatically generated "Source code" archives on GitHub contain only this public documentation repository, not the proprietary plug-in code.

## Using the 3.3 amp engine

New instances and factory presets use the current engine automatically. This beta refines how the four built-in amps respond to picking strength and recover after sustained drive. The version selectors and MATCH LEVEL control have been removed.

**Older sessions and presets** recall their saved processing and level offset. To try the new sound, open **AMP → USE CURRENT**. This button appears only for an older sound. It enables the current response stages and clears the previous level offset. Adjust **Output** to compare at equal volume, then save a separate preset or project copy. Existing automation can override individual stage settings.

The developer tested this beta on guitar. Automated tests covered VST3 state recall and all 211 host parameters. Back up your sessions before updating and check older projects in your DAW.

## Updates

If you use 3.0.2 or earlier, install 3.3.0 manually. In Standalone 3.0.3 or later, open **Updates** under the VOLTA logo, enable **Include public beta releases**, then select **Check for updates**. You can opt in to startup and daily checks while the app is open. Turn off beta releases to check for stable versions only.

Automatic downloads are optional. Volta verifies the [signed update manifest](https://github.com/NikitaFurkado/Volta/releases/download/v3.3.0-beta.1/VOLTA-Win64.json), installer size and SHA-256. The installer itself is unsigned.

**Installation is manual.** Select **Show installer**, save your work, close Volta and your DAW, then run Setup and keep your existing components. VST3 does not check for updates. For a plug-in-only installation, download the installer above and select VST3 only.

## A look inside Volta

![Volta amplifier interface](amp.png)

| Pedalboard | Cabinet & microphones |
| --- | --- |
| ![Volta pedalboard](pedalboard.png) | ![Volta cabinets and microphones](cabinets.png) |

![Volta parallel routing interface](routing.png)

## Build your guitar rig

| Section | Features |
| --- | --- |
| Amplifiers | Volta, Aurora, Crown and Forge; Glass (clean), Crunch and Lead channels |
| Cabinets | 12 built-in cabinet variations, dual cabinet mixing and adjustable microphone profiles |
| Pedalboard | 15 reorderable effects: drives, distortion, fuzz, modulation, delay, reverb, pitch, EQ and more |
| Signal routing | Serial or parallel processing with two stereo signal paths |
| NAM & IR | Local .nam captures; two independent external IR slots (WAV, AIF/AIFF, FLAC) |
| Presets | 50 factory presets, user presets, favourites and A/B comparison |
| Guitar tools | Chromatic tuner for 6-, 7- and 8-string tunings; Fast and Poly transposition up to ±12 semitones |
| Quality | Live 2×, Studio 4× and Ultra 8× oversampling; MIDI Learn |

## Quick start

1. Download the Windows installer above. It includes the VST3 effect and optional Standalone application. Standalone adds a Start menu shortcut and an optional desktop shortcut.
2. Connect a guitar to an audio interface and start with a low output level.
3. In a DAW, add Volta as an audio effect on your guitar track and enable input monitoring. In Standalone, choose the appropriate device and input/output in the audio settings.
4. Choose an amp or preset, adjust gain, cabinet and microphone settings, then add effects. Watch levels to avoid clipping.
5. Save your custom rig as a user preset. Back up your sessions and presets before updating.

## Compatibility

- Windows x64, VST3 and Standalone. No macOS, Linux, AU, AAX or VST2 release is currently available.
- An audio interface is recommended for live guitar input. Standalone ASIO is not enabled in the prepared build.
- The current Windows build is unsigned. Installation and operation have been confirmed on a second Windows PC; broader Windows and DAW compatibility remains under testing.
- Third-party NAM captures and external IRs are not included. You can load your own compatible files.

## Licence

Volta is proprietary freeware. You can use it for personal and commercial music production, recordings and performances at no cost, without royalties or mandatory credit to VoltaAudio. Volta's proprietary source code is not distributed. Redistribution, resale, bundling or modification requires the rights holder's separate written permission, except as allowed by applicable law. Third-party components retain their own licences. Read the [full freeware terms](VOLTA-FREEWARE-LICENSE.txt). Third-party notices will accompany the release package.

## Feedback & support

Report issues or suggestions in [GitHub Issues](https://github.com/NikitaFurkado/Volta/issues). Please include your Volta version, Windows version, DAW or Standalone mode, sample rate, buffer size and steps to reproduce the issue. Do not include private recordings or personal information.

Volta is an independent, AI-assisted development project; the developer is responsible for testing and maintaining the software.

---

**VoltaAudio** · Official product documentation and release repository. This repository does not contain the proprietary plug-in source code.
