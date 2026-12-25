# Bus Forge

[![Community Edition: Free](https://img.shields.io/badge/Community_Edition-Free-16a34a?style=for-the-badge)](https://hannes-software.com/bus-forge/download/)
[![Linux](https://img.shields.io/badge/Linux-Desktop-f59e0b?style=flat-square&logo=linux)](https://hannes-software.com/bus-forge/download/) [![Windows](https://img.shields.io/badge/Windows-Desktop-2563eb?style=flat-square&logo=windows)](https://hannes-software.com/bus-forge/download/) [![macOS](https://img.shields.io/badge/macOS-Desktop-64748b?style=flat-square&logo=apple)](https://hannes-software.com/bus-forge/download/) [![Local first](https://img.shields.io/badge/Workflow-Local--first-7c3aed?style=flat-square)](https://hannes-software.com/bus-forge/)

> Compare two mix bus settings at the same loudness, then blend them.

Offline mix bus plugin and stereo bus compressor (VST3, AU & standalone). Loudness-matched A/B blending, all 6 stages, and 24 presets free in Community Edition.

Compare the quietest and loudest parts of your track. Blend two settings or audition three Mix Assist suggestions on your own computer.

**Bus Forge Community Edition is free to download and use.** Work on a mix and reopen it later.

[Download Community Edition](https://hannes-software.com/bus-forge/download/) · [Watch demo](https://hannes-software.com/watch/bus-forge/) · [Product guide](https://hannes-software.com/bus-forge/) · [Help](https://hannes-software.com/bus-forge/help/) · [Report a bug](https://github.com/hannes-wan/bus-forge-official/issues/new?template=bug_report.yml)

## Download Bus Forge 0.1.8

| Platform | Package | Use it when |
| --- | --- | --- |
| Linux x64 (APPIMAGE) | [bus-forge-0.1.8-linux-x64.AppImage](https://github.com/hannes-wan/bus-forge-official/releases/download/v0.1.8/bus-forge-0.1.8-linux-x64.AppImage) | Portable Linux desktop package |
| macOS universal | [bus-forge-0.1.8-macos-universal.dmg](https://github.com/hannes-wan/bus-forge-official/releases/download/v0.1.8/bus-forge-0.1.8-macos-universal.dmg) | macOS disk image |
| Windows x64 | [bus-forge-0.1.8-windows-x64-setup.exe](https://github.com/hannes-wan/bus-forge-official/releases/download/v0.1.8/bus-forge-0.1.8-windows-x64-setup.exe) | Guided Windows installer |

Checksums, installation notes, and the complete platform matrix live on the [official download page](https://hannes-software.com/bus-forge/download/).

## System requirements

- **Windows:** Windows 10 or Windows 11 on x64.
- **Linux:** a mainstream x64 distribution with glibc 2.35 or newer, such as Ubuntu 22.04+, Debian 12+, Fedora, or openSUSE. New releases ship as AppImage.
- **macOS:** a current 64-bit macOS release.
- **Disk space:** a few hundred megabytes free for the application and its bundled resources.

## Why Bus Forge exists

Hear the quietest and loudest bars of a mix and blend two sounds.

> **Edition boundary:** The technical sections below describe the complete product surface and can include optional licensed workflows. The exact free Community Edition scope is listed separately below.

### Which setting works for the whole song?

Keep both versions of a mix. Check them where the arrangement is sparse and where every instrument is playing.

### Mix Assist

Compare loudness and true peak on the same section of both waveforms.

### Stereo field

Compare the left and right channels with the mono sum.

### Colour

See how saturation changes the waveform and the harmonics.

### Quiet verse, loud chorus

- In file mode, press 1 for the quietest part and 2 for the loudest. Press 3 to return to the full song.
- Press M to match loudness. Bypass the chain with Shift+B to hear whether the snare still cuts through.

### Two settings, one fader

- Keep the tighter low end on A and the warmer setting on B. Switch between the two over the same loop.
- Slide between A and B as the bass comes in. Save the project to keep both versions and the blend.

### Three starting points for this track

- Mix Assist analyses your file locally. On a live bus, play a few seconds of music first.
- Switch between the two waveforms to compare your sound and the suggestion. Each suggestion keeps its own adjustments while you audition.

## Community Edition is genuinely useful

- 24 factory presets
- Six processing stages and A/B blend
- Save and open projects
- Preview another 72 presets and fine-tune Mix Assist suggestions

Optional licensed workflows are available for people who need the expanded feature set. Licensing details belong on the website; the Community Edition remains the free way to evaluate and use the core product.

## See the real desktop workflow

### Mix bus overview

![Mix bus overview — Bus Forge](https://images.hannes-software.com/assets/bus-forge/screenshots/master-bus-93651aad7a.webp)

Watch the spectrum change as you adjust the processing chain.

### Mix Assist

![Mix Assist — Bus Forge](https://images.hannes-software.com/assets/bus-forge/screenshots/assistant-6267c17be5.webp)

Compare loudness and true peak on the same section of both waveforms.

### Stereo field

![Stereo field — Bus Forge](https://images.hannes-software.com/assets/bus-forge/screenshots/stereo-field-1f6fe554e6.webp)

Compare the left and right channels with the mono sum.

### Dynamic EQ

![Dynamic EQ — Bus Forge](https://images.hannes-software.com/assets/bus-forge/screenshots/dynamic-eq-ed6c8c6f89.webp)

See which bands dip when a note jumps out.

### Colour

![Colour — Bus Forge](https://images.hannes-software.com/assets/bus-forge/screenshots/colour-245613bd5f.webp)

See how saturation changes the waveform and the harmonics.

### Limiter

![Limiter — Bus Forge](https://images.hannes-software.com/assets/bus-forge/screenshots/limiter-ec2d014808.webp)

Follow gain reduction across the loudest peaks.

## Local-first by design

Bus Forge is a desktop workflow. Your working files stay on the machine unless you deliberately export or share them. The product page documents the exact capability boundary so the focused workflow can be evaluated on real evidence.

## Documentation

- [Mix bus compression that keeps the snare attack](https://hannes-software.com/bus-forge/help/compare-mix-bus-settings/)

## Frequently asked questions

> **Community scope:** Community includes 24 factory presets, six processing stages and project saves. Preview the other 72 presets and adjust Mix Assist suggestions for free. Professional and Team include all 96 presets, saving your own presets, applying suggestions and exporting WAV from the standalone app.

<details>
<summary><strong>Can I use Bus Forge as a bus compressor plugin?</strong></summary>

Yes. In Dynamics, set Threshold and Ratio, then raise Compression mix to blend in the compressed signal. The standalone app and VST3 run on Windows, macOS and Linux. Mac also includes AU.

</details>

<details>
<summary><strong>Does Mix Assist upload my music?</strong></summary>

No. It analyses the sound on your computer. A file is analysed in full. For a live source, play some music through the bus before starting the analysis.

</details>

<details>
<summary><strong>What does a saved project contain?</strong></summary>

A .bfproject file keeps the source audio, any loaded reference track, both A/B settings, the blend, play position and loop. Saving during a preview keeps the settings you had before the preview.

</details>

<details>
<summary><strong>Which controls affect the exported file?</strong></summary>

Export uses the settings you applied. Temporary previews, loudness matching and mono, side and difference monitoring stay out of the render. Standalone export supports 16-bit, 24-bit and 32-bit float WAV at the original sample rate.

</details>

<details>
<summary><strong>Can I use a mono source?</strong></summary>

Yes. The app opens mono and stereo files. The plug-in accepts a mono or stereo input and sends a stereo output.

</details>

<details>
<summary><strong>Why does my whole mix dip when the kick hits?</strong></summary>

The kick may be driving the mix bus compressor. In Bus Forge, load Silk Radio and match the loudness. Loop the same bars and compare Compression mix at 0% and 58%. If the dip returns at 58%, raise Sidechain low cut a little. The compressor reacts less to the kick’s low end while the bass stays in the mix.

</details>

## Community, support, and security

- Bugs: [open a structured bug report](https://github.com/hannes-wan/bus-forge-official/issues/new?template=bug_report.yml)
- Ideas: [request a focused workflow improvement](https://github.com/hannes-wan/bus-forge-official/issues/new?template=feature_request.yml)
- Product help: [documentation and troubleshooting](https://hannes-software.com/bus-forge/help/)
- Private support: [support@hannes-software.com](mailto:support@hannes-software.com)
- Security reports: follow [SECURITY.md](SECURITY.md); do not post sensitive files, credentials, patient data, or private captures in public issues.

## Official repository

This is the official public distribution and community repository for Bus Forge: verified release links, current screenshots, documentation routes, issue intake, and security guidance. Product development happens in a private workspace; public issues here are the right place to report reproducible product behavior and request focused improvements.
