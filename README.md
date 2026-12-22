# Bus Forge — Offline Mix Bus Plugin & Stereo Bus Compressor with A/B Blend

<div align="center">

<h3>Shape glue, dynamic EQ, saturation, stereo width, and peak limiting in one 6-stage mix bus plugin (VST3, macOS AU, and standalone) — compare A/B chains at matched loudness with zero cloud uploads.</h3>

![Community Edition — Free Core App](https://img.shields.io/badge/Community_Edition-Free_Core_App-10b981?style=for-the-badge)
![Native Rust — Offline DSP](https://img.shields.io/badge/Engine-Native_Rust_%E2%80%A2_Offline_DSP-8b5cf6?style=for-the-badge)
![VST3 + macOS AU + Standalone](https://img.shields.io/badge/Formats-VST3_%2B_macOS_AU_%2B_Standalone-2563eb?style=for-the-badge)
![6-Stage Chain + 24 Free Presets](https://img.shields.io/badge/Chain-6_Stages_%2B_24_Free_Presets-d97706?style=for-the-badge)
![Loudness-Matched A/B Blend + LUFS](https://img.shields.io/badge/Monitor-Match_Level_A%2FB_%2B_LUFS-0f766e?style=for-the-badge)
![Local Mix Assist + 96 Presets (Pro)](https://img.shields.io/badge/Pro_Scope-96_Presets_%2B_Mix_Assist_%2B_WAV-475569?style=for-the-badge)

[![Community Edition: Free](https://img.shields.io/badge/Community_Edition-Free-16a34a?style=for-the-badge)](https://hannes-software.com/bus-forge/download/) [![Linux](https://img.shields.io/badge/Linux-Desktop-f59e0b?style=flat-square&logo=linux)](https://hannes-software.com/bus-forge/download/) [![Windows](https://img.shields.io/badge/Windows-Desktop-2563eb?style=flat-square&logo=windows)](https://hannes-software.com/bus-forge/download/) [![macOS](https://img.shields.io/badge/macOS-Desktop-64748b?style=flat-square&logo=apple)](https://hannes-software.com/bus-forge/download/)

**[Download Community Edition](https://hannes-software.com/bus-forge/download/)** · [Listen to audio examples](https://hannes-software.com/bus-forge/#media-samples) · **[Mix Bus Compression Guide](https://hannes-software.com/bus-forge/help/compare-mix-bus-settings/)** · **[Compare Editions](https://hannes-software.com/bus-forge/license/)**

[Why Bus Forge](#why-bus-forge) · [Comparison](#how-bus-forge-compares) · [Signal Chain](#six-stage-mix-bus-signal-chain) · [Compression Cookbook](#mix-bus-compression--loudness-matched-ab-cookbook) · [Mix Assist](#local-mix-assist--six-stage-walkthrough) · [Editions](#community-edition-vs-optional-licensed-scope) · [Downloads](#downloads) · [FAQ](#frequently-asked-questions)

![Bus Forge blending Silk Radio with Dusty Keys. Match level is on, with the original and processed spectra overlaid.](https://images.hannes-software.com/assets/bus-forge/screenshots/master-bus-840478dcf8.webp)

<sub><strong>Bus Forge master bus overview</strong> — blending <strong>A: Silk Radio</strong> with <strong>B: Dusty Keys</strong> while <strong>Match level</strong> (<code>-6.4 dB</code>) compensates loudness, overlaying Original vs. Processed spectra alongside <strong>Integrated LUFS</strong> (<code>-13.2</code>), <strong>True Peak</strong> (<code>-1.4 dBTP</code>), and stereo <strong>Correlation</strong> (<code>0.92</code>).</sub>

</div>

---

> [!TIP]
> **Hear real mix bus compression without loudness bias in 30 seconds:** Open **Bus Forge** (standalone or VST3/AU), load the **Silk Radio** preset, press <kbd>M</kbd> to lock **Match level** on, and loop a chorus with a crisp snare backbeat. Open **Dynamics** (`2:1` ratio · `28 ms` attack · `145 ms` release) and sweep **Compression mix** from `58%` down to `0%` and back, then tap <kbd>Shift</kbd>+<kbd>B</kbd> to bypass — you will hear the exact snare snap and bass glue instead of getting fooled by a volume jump. Want to hear it first? [Audition the loudness-matched Original vs. Silk Radio clips](https://hannes-software.com/bus-forge/#media-samples) *(recorded on v0.1.0)*.

---

## Why Bus Forge?

Producers and mixing engineers looking for a **mix bus plugin**, **stereo bus compressor**, or offline **master bus compressor** run into the same three traps: louder settings almost always trick the ear into preferring over-compressed mixes, stacking six separate plugins makes switching between two complete sonic directions painful, and online mastering services upload your stereo mix to a black-box cloud server you cannot tweak inside your DAW.

**Bus Forge (`v0.1.4`)** puts all six mix-bus finishing stages, loudness-matched **A/B blending**, and local **Mix Assist** into one native offline rack — available as **VST3**, macOS **Audio Unit (AU)**, and a **standalone desktop app**:

- **Never get fooled by volume jumps again:** Toggle **Match level** (<kbd>M</kbd>) to hold perceived loudness steady while comparing bypassed audio (<kbd>Shift</kbd>+<kbd>B</kbd>), alternating between **A** and **B** chains, or testing **Mix Assist** targets.
- **Blend two entire mix-bus directions with one fader:** Keep a tighter, cleaner chain in slot **A** (like *Silk Radio*) and a warmer, thicker chain in slot **B** (like *Dusty Keys*), then slide smoothly between them until the kick punch and low-end weight sit right — across both quiet verses (<kbd>1</kbd>) and loud choruses (<kbd>2</kbd>).
- **Six purpose-built mix bus stages in one window:** Dial **Tone** (EQ), **Contour** (dynamic EQ), **Dynamics** (parallel-capable stereo bus compressor with sidechain low cut), **Colour** (harmonic saturation), **Image** (stereo width & mono check), and **Limit** (peak limiter) without juggling six floating plugin windows.
- **Standalone file analysis & multi-channel interface routing (`v0.1.4`):** Load any mono or stereo mix file (`Ctrl+Shift+O` / `Cmd+Shift+O`) or process a live hardware stereo pair from your audio interface — `v0.1.4` adds live pre-routing channel meters in **Preferences** (so you can switch directly to active inputs `3–4` when `1–2` sit idle) plus clean recovery after hot-unplugging an interface.
- **All 6 stages, 24 presets & `.bfproject` saves free in Community Edition:** Run the full six-stage processor on your DAW mix bus or standalone mix files with zero account, zero trial timer, and zero cloud uploads. Audition all 72 extra presets and fine-tune local **Mix Assist** suggestions for free; unlock all **96 presets**, custom user presets, applying Mix Assist suggestions, and standalone **16/24/32-bit float WAV** export in **Professional** or **Team**.

---

## How Bus Forge Compares

Choosing between a single bus compressor, a modular mastering suite, or an automatic cloud service depends on how much control you want over your mix bus. Here is how **Bus Forge** compares:

| Tool | VST3 + macOS AU + Standalone | All-In-One 6-Stage Bus Chain | Loudness-Matched A/B Blend Fader | Local Offline Mix Assist | Live Quiet / Loud Jump Keys | Zero Cloud Upload | Account / Subscription |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Bus Forge** | ✅ All 3 (Win / Mac / Linux) | ✅ Tone → Limit | ✅ Continuous A/B Fader | ✅ 3 Local Targets | ✅ Keys `1` / `2` / `3` | ✅ 100% Local | ✅ Free Core + Optional Pro |
| **iZotope Ozone** | ⚠️ Plugin-First (Win / Mac) | ✅ Mastering Suite | ⚠️ A/B Toggle Only | ✅ Master Assistant | ❌ Manual | ✅ Local | ⚠️ Commercial / Sub |
| **FabFilter Pro-C / Pro-L / Pro-Q** | ❌ Separate Plugins | ❌ Multi-Plugin Stack | ⚠️ Per-Plugin A/B | ❌ Manual | ❌ Manual | ✅ Local | ⚠️ Per-Plugin Commercial |
| **Waves SSL G-Master / Bus Comps** | ❌ Plugin Only (Win / Mac) | ❌ Compressor Only | ⚠️ Per-Plugin A/B | ❌ None | ❌ Manual | ✅ Local | ⚠️ Commercial / Sub |
| **Sonible smart:comp / smart:limit** | ❌ Plugin Only | ⚠️ Single-Stage AI | ⚠️ A/B Toggle | ✅ Per-Stage AI | ❌ Manual | ✅ Local | ⚠️ Commercial |
| **Cloud Mastering (LANDR / BandLab)** | ❌ Web Browser | ❌ Black-Box | ❌ Static Preview | ❌ Remote Server | ❌ None | ❌ Uploads Audio | ❌ Account / Sub |

> [!NOTE]
> **Honest scope boundary (`v0.1.4`):** Bus Forge is a **stereo mix bus processor** (accepting mono or stereo input and outputting stereo) for bus compression, tonal balance, dynamic resonance control, saturation, width checking, and final peak control. It does **not** separate stems or replace multitrack mixing — fix buried vocals, harsh cymbals, or colliding kick/bass balances inside your multitrack mix before leaning on the master bus. Need local 6-stem audio separation first? See **[Session Craft](https://hannes-software.com/session-craft/)**.

---

## Six-Stage Mix Bus Signal Chain

Every stage processes locally in real time across standalone, VST3, and macOS Audio Unit builds, feeding dedicated **Integrated LUFS**, **True Peak (`dBTP`)**, stereo **Input/Output**, and **Phase Correlation** meters:

```text
Stereo Mix Bus Input
(File / Live / DAW)
         │
         ▼
┌───────────────────┐
│ 1. Tone (EQ)      │
│ 2. Contour (DynEQ)│
│ 3. Dynamics (Comp)│
│ 4. Colour (Sat)   │
│ 5. Image (Width)  │
│ 6. Limit (Peaks)  │
└─────────┬─────────┘
          ▼
A ◄── Blend ──► B
Match (M) · Bypass
          │
          ▼
LUFS · dBTP · Phase
VST3 / AU / App
```

---

## Mix Bus Compression & Loudness-Matched A/B Cookbook

A **mix bus compressor** should bind drums, bass, and guitars into one cohesive record without crushing snare snap or pumping the chorus whenever the kick hits. Use the settings below as honest starting points inside Bus Forge’s **Dynamics** stage — always with **Match level** (<kbd>M</kbd>) switched on.

### Starting Mix Bus Compression Settings by Genre

| Genre / Bus Goal | Ratio | Attack | Release | Sidechain Low Cut | Compression Mix | Target Gain Reduction | What to Listen For |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | --- |
| **Pop / Modern Radio (*Silk Radio*)** | `2:1` | `28 ms` | `145 ms` | `80–110 Hz` | `58%` (parallel) | `1.5–2.5 dB` | Crisp snare crack survives while bass stays glued between hits |
| **Rock / Indie Full Band** | `2:1`–`4:1` | `20–30 ms` | `100–140 ms` | `90–120 Hz` | `60%–80%` | `2–3 dB` | Guitars lift slightly on snare release without cymbals ducking |
| **Acoustic / Folk / Jazz** | `1.5:1`–`2:1` | `30–40 ms` | `150–200 ms` | `70–90 Hz` | `35%–50%` | `0.5–1.5 dB` | Preserves wooden transient depth and room breathing |
| **Electronic / Hip-Hop / Pop Punch** | `2:1`–`4:1` | `25–35 ms` | `80–120 ms` | `110–140 Hz` | `50%–70%` | `1.5–3 dB` | High sidechain low cut stops 808 subs from dragging down vocals |
| **Gentle Mastering Glue** | `1.5:1` | `30 ms` | `150 ms`+ | `80–100 Hz` | `40%–60%` | `1–1.5 dB` | Barely audible on bypass — check verses (`1`) and chorus (`2`) |

### The 4-Step Loudness-Matched Snare & Chorus Audit

1. **Jump straight to the contrast points:** In standalone file mode (`Ctrl+Shift+O` / `Cmd+Shift+O`), wait for local file analysis to finish, then press <kbd>1</kbd> for the **quietest passage**, <kbd>2</kbd> for the **loudest passage**, and <kbd>3</kbd> for the **full song**. In a DAW, loop two bars leading into the chorus so you hear the arrangement lift on beat 1.
2. **Isolate the compressor on *Silk Radio*:** Keep **Match level** (<kbd>M</kbd>) on, drop **Compression mix** from `58%` to `0%`, then bring it back to `58%` over a clear snare backbeat.
   - **Snare losing its edge?** Lengthen **Attack** (`30 ms+`) so the initial stick crack clears the detector before gain reduction clamps down.
   - **Whole mix dipping on every kick?** Raise **Sidechain low cut** so deep sub-bass energy triggers less gain reduction — note that the audible low end itself stays untouched!
   - **No difference between `0%` and `58%`?** Lower **Threshold** until the meter catches the loudest peaks (`1–3 dB` GR).
3. **Blend two complete directions (`A ↔ B`):** Place a tighter, clear-kick preset on **A** and a warmer, fuller-bass preset on **B**. Alternate **A** and **B** over the same loop, then move the **Blend** fader from **A** toward **B** until the bass gains weight without blurring the kick attack. Tap <kbd>Shift</kbd>+<kbd>B</kbd> to verify against the untreated mix.
4. **Verify true peak & mono translation before bouncing:** Turn **Match level** and any **Mono / Side / Difference** monitoring off, jump to the loudest chorus (`2`), and confirm **True Peak (`dBTP`)** stays safely below clipping (e.g., `-1.0 dBTP` to `-1.4 dBTP` for streaming delivery).

[Read the full mix bus compression & A/B workflow guide →](https://hannes-software.com/bus-forge/help/compare-mix-bus-settings/)

---

## Local Mix Assist & Six-Stage Walkthrough

### Dynamic EQ (`Contour`) & Saturation (`Colour`)

When low-mid mud only swells during a busy chorus, a static EQ cut hollows out the verse. **Contour** dips a problem band dynamically only when notes jump out — as shown at **`330 Hz`** in the *Blue Hour* preset below — while **Colour** adds controllable harmonic warmth (`Saturation mix`) with a real-time waveform and harmonic readout:

![Bus Forge Contour showing three dynamic EQ bands in the Blue Hour preset, with the low mids reacting at 330 Hz.](https://images.hannes-software.com/assets/bus-forge/screenshots/dynamic-eq-cccff2cc0e.webp)

<sub><strong>Contour dynamic EQ</strong> in <strong>Blue Hour</strong> — three reactive bands taming a <code>330 Hz</code> low-mid swell during dense bars without thinning out sparse verses.</sub>

![Bus Forge Colour stage showing waveform and harmonic saturation changes across the mix bus.](https://images.hannes-software.com/assets/bus-forge/screenshots/colour-11573f260d.webp)

<sub><strong>Colour saturation stage</strong> — inspect exact waveform shaping and added harmonic overtones in real time while blending <strong>Saturation mix</strong>.</sub>

### Stereo Field (`Image`) & Final Peak Control (`Limit`)

Guitars or wide synth pads that vanish when summed to mono ruin club and phone playback. Switch **Image** to **Mono**, **Side**, or **Difference** monitoring, watch the goniometer and **Correlation** meter, trim width until guitars stay anchored in mono, and track final peak gain reduction cleanly in **Limit**:

![Bus Forge Stereo field comparing left and right channels with the mono sum and phase correlation.](https://images.hannes-software.com/assets/bus-forge/screenshots/stereo-field-894ee106f2.webp)

<sub><strong>Image stereo stage</strong> — compare left/right stereo spread directly against the mono sum so wide guitars and synths never collapse in mono.</sub>

![Bus Forge Limiter tracking gain reduction across the loudest peaks of the mix.](https://images.hannes-software.com/assets/bus-forge/screenshots/limiter-0afad072f3.webp)

<sub><strong>Limit stage</strong> — follow peak gain reduction across the loudest bars alongside Integrated LUFS and True Peak (<code>dBTP</code>) output metering.</sub>

### Offline Mix Assist (`Balanced` · `Warm` · `Punchy`)

Press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>M</kbd> (<kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>M</kbd> on macOS) to run **Mix Assist** locally on your computer. On a loaded file it analyzes the full track; on a live DAW bus or audio interface, play a few seconds of audio first. Compare **My version** directly against **Balanced**, **Warm**, and **Punchy** — each suggestion keeps its own manual adjustments while you audition separate loudness and true-peak readings for the passage on screen.

![Mix Assist comparing the original settings with Punchy on the loud passage. The two waveforms have separate loudness and true peak readings.](https://images.hannes-software.com/assets/bus-forge/screenshots/assistant-dca843bec1.webp)

<sub><strong>Local Mix Assist</strong> — comparing <strong>My version</strong> against <strong>Punchy</strong> on the loudest passage with independent loudness and true-peak meters and zero cloud audio upload.</sub>

### Essential Keyboard Shortcuts

| Shortcut (Win / Linux · macOS) | Action |
| --- | --- |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>O</kbd> · <kbd>⌘</kbd>+<kbd>Shift</kbd>+<kbd>O</kbd> | Open mono or stereo audio file in standalone mode |
| <kbd>1</kbd> / <kbd>2</kbd> / <kbd>3</kbd> | Jump to **Quietest passage** (`1`), **Loudest passage** (`2`), or **Full track** (`3`) |
| <kbd>M</kbd> | Toggle automatic **Match level** loudness compensation |
| <kbd>Shift</kbd>+<kbd>B</kbd> | Bypass the full six-stage processing chain |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>M</kbd> · <kbd>⌘</kbd>+<kbd>Shift</kbd>+<kbd>M</kbd> | Open local **Mix Assist** (`Balanced`, `Warm`, `Punchy`) |
| <kbd>Ctrl</kbd>+<kbd>S</kbd> · <kbd>⌘</kbd>+<kbd>S</kbd> | Save `.bfproject` (audio, reference, A/B chains, blend, loop & playhead) |
| <kbd>Ctrl</kbd>+<kbd>E</kbd> · <kbd>⌘</kbd>+<kbd>E</kbd> | Export stereo WAV in standalone mode (Pro/Team: 16-bit, 24-bit dithered, or 32-bit float) |

---

## Community Edition vs. Optional Licensed Scope

**Bus Forge Community Edition** is free to download and use across VST3, macOS AU, and standalone with no account and no timer. Every processing stage, 24 factory presets, and `.bfproject` saving are unlocked free — and you can audition the remaining 72 presets and tweak Mix Assist suggestions before deciding whether you need **Professional** or **Team**:

| Capability | Community Edition (Free) | Professional / Team (Optional) |
| --- | :---: | :---: |
| All **6 mix bus stages** (**Tone, Contour, Dynamics, Colour, Image, Limit**) | ✅ Included | ✅ Included |
| **VST3** (Win/Mac/Linux), **macOS AU** & **Standalone** desktop app | ✅ Included | ✅ Included |
| Loudness-matched **A/B blend**, **Quiet/Loud** jumps (`1`/`2`/`3`) & metering | ✅ Included | ✅ Included |
| Save & reopen `.bfproject` sessions (audio, reference, A/B chains & blend) | ✅ Included | ✅ Included |
| **Factory presets** (`96` total) | ✅ **24 presets** (+ audition all 72 extra) | ✅ All **96 presets** + save personal presets |
| Local **Mix Assist** (`Balanced`, `Warm`, `Punchy`) | ✅ Audition & tweak free | ✅ Apply suggestion directly to your mix |
| Standalone stereo **WAV export** (`16-bit`, `24-bit` dithered, `32-bit float`) | ❌ — | ✅ Included |

[Compare desktop editions & licensing →](https://hannes-software.com/bus-forge/license/)

---

<div id="downloads"></div>

<!-- HANNES_STUDIO_HERO_START -->
### A/B your mix bus at matched loudness

[![Mix bus overview](https://images.hannes-software.com/assets/bus-forge/screenshots/master-bus-840478dcf8.webp)](https://hannes-software.com/bus-forge/?utm_source=github&utm_medium=readme&utm_campaign=bus-forge-hero#media-samples)

[Listen to examples](https://hannes-software.com/bus-forge/?utm_source=github&utm_medium=readme&utm_campaign=bus-forge-hero#media-samples)
<!-- HANNES_STUDIO_HERO_END -->

## Download Bus Forge 0.1.5

Bus Forge Community Edition is free to download and use.

- **Linux x64 (AppImage)** [bus-forge-0.1.5-linux-x64.AppImage](https://github.com/hannes-wan/bus-forge-official/releases/download/v0.1.5/bus-forge-0.1.5-linux-x64.AppImage) · 44.0 MiB
- **macOS universal** [bus-forge-0.1.5-macos-universal.dmg](https://github.com/hannes-wan/bus-forge-official/releases/download/v0.1.5/bus-forge-0.1.5-macos-universal.dmg) · 95.0 MiB
- **Windows x64** [bus-forge-0.1.5-windows-x64-setup.exe](https://github.com/hannes-wan/bus-forge-official/releases/download/v0.1.5/bus-forge-0.1.5-windows-x64-setup.exe) · 50.6 MiB

[SHA-256 checksums](SHA256SUMS) · [Installation help](https://hannes-software.com/bus-forge/download/)

<details>
<summary><strong>Platform Install, DAW VST3 / AU Plugin Paths & SHA-256 Verification (Click to Expand)</strong></summary>

<br>

Every official release ships with a complete [`SHA256SUMS`](SHA256SUMS) manifest so you can verify your installer before running it:

- **Windows (`x64` `.exe` — Standalone + VST3):** Direct NSIS installer for `Windows 10` / `Windows 11`. Installs the standalone app under `%LOCALAPPDATA%\Programs\Bus Forge` and the VST3 bundle to `%LOCALAPPDATA%\Programs\Common\VST3\BusForge.vst3` (scanned automatically by Ableton Live, Reaper, Cubase, FL Studio, Studio One, and Bitwig). Verify via PowerShell: `Get-FileHash .\bus-forge-*-windows-x64-setup.exe -Algorithm SHA256`
- **macOS (`Universal` `.dmg` — Standalone + VST3 + AU, macOS 13.0+):** Apple Silicon & Intel universal build shipping **Bus Forge**, `BusForge.vst3` (standard VST3 folder `/Library/Audio/Plug-Ins/VST3/` or `~/Library/Audio/Plug-Ins/VST3/`), and `BusForge.component` Audio Unit (standard AU folder `/Library/Audio/Plug-Ins/Components/` or `~/Library/Audio/Plug-Ins/Components/` for Logic Pro & GarageBand). Verify via Terminal: `shasum -a 256 -c SHA256SUMS --ignore-missing`
- **Linux (`x64` `.AppImage` — Standalone + bundled VST3):** Portable bundle for mainstream `x64` distributions (`glibc 2.35+`, PipeWire / PulseAudio / ALSA; standard user VST3 scan folder `~/.vst3/`). Verify and launch via Terminal: `sha256sum -c SHA256SUMS --ignore-missing && chmod +x bus-forge-*.AppImage && ./bus-forge-*.AppImage` (pass `--appimage-extract-and-run` on systems without FUSE 2).

</details>

---

## Troubleshooting & Architecture

<details>
<summary><strong>Troubleshooting Matrix — Loudness Bias, Mono Dropouts, Interface Routing & Bounces (Click to Expand)</strong></summary>

<br>

| Symptom | What to Check First | Exact Fix |
| --- | --- | --- |
| **Processed chain only sounds better because it is louder** | **Match level** (`M`) button | Press <kbd>M</kbd> to enable loudness matching, then toggle <kbd>Shift</kbd>+<kbd>B</kbd> while focusing on snare snap and kick punch. |
| **Guitars or synths disappear when played on a phone** | **Image** stage & **Mono** monitor | Switch the monitor selector to **Mono**, check the **Correlation** meter, and reduce **Width** until guitars return cleanly to center. |
| **Loudest chorus peaks sound flat or squashed** | **Limit** gain reduction & input drive | Press <kbd>2</kbd> to jump to the loudest passage, back off gain feeding **Limit**, and re-check transient attack with **Match level** enabled. |
| **Live audio interface inputs 1–2 show silence in standalone** | Multi-channel routing in **Preferences** (`v0.1.4`) | Open **Preferences** to inspect live pre-routing meters across all interface channels and switch directly to your active stereo pair (such as inputs `3–4`). |
| **Auditioning a preview preset or Mix Assist before exporting** | Active preview banner & monitor mode | Standalone WAV exports and offline DAW bounces always render your **applied** settings (excluding temporary previews, Match level, and Mono/Side/Difference monitoring). For real-time recording, close the preview first. |
| **DAW does not show Bus Forge right after install** | Plugin folder rescan & DAW restart | Confirm your DAW scans `%LOCALAPPDATA%\Programs\Common\VST3\` (Windows), standard `/Library/Audio/Plug-Ins/{VST3,Components}/` (macOS), or `~/.vst3/` (Linux), then run a fresh plugin rescan. |

</details>

<details>
<summary><strong>Under the Hood — Native Rust DSP Engine, Sample-Rate Retention & Privacy (Click to Expand)</strong></summary>

<br>

- **One shared native Rust DSP core:** Standalone desktop, VST3, and macOS Audio Unit (`aufx / BsFg / HnSw`) run the exact same six-stage engine with zero Electron or WebView shell overhead.
- **Clean standalone WAV rendering:** Retains your source audio’s original sample rate and exact length. Export **16-bit** or **24-bit** PCM WAV (with dither applied automatically) or un-dithered **32-bit float** WAV for downstream mastering chains.
- **Portable `.bfproject` sessions:** Saves source audio, any loaded reference track, both **A** and **B** settings, blend position, loop range, and playhead. Saving during an audition preview intentionally preserves your pre-preview applied settings.
- **100% local & privacy-first:** Audio files, Mix Assist analysis, presets, and bounces stay strictly on your computer — zero cloud uploads and zero subscription lock-in.

</details>

---

## Frequently Asked Questions

<details open>
<summary><strong>1. Can I get free offline mix bus processing and mastering without quality loss?</strong></summary>

<br>

Yes. **Bus Forge Community Edition is free to download and use** locally as a **VST3**, macOS **Audio Unit (AU)**, and standalone desktop app with **all six processing stages** (**Tone**, **Contour**, **Dynamics**, **Colour**, **Image**, **Limit**), **24 factory presets**, loudness-matched **A/B blending**, and `.bfproject` saving — zero cloud compression, zero watermarks, and zero audio upload. Inside a DAW, render full-resolution bounces directly through your host; standalone WAV export (`16-bit`, `24-bit`, `32-bit float`), all **96 presets**, custom presets, and applying Mix Assist suggestions unlock optionally in **Professional** and **Team**.

</details>

<details open>
<summary><strong>2. What are the best starting settings for mix bus compression to achieve a balanced sound?</strong></summary>

<br>

Start conservatively so your drums keep their punch: **`2:1` ratio**, **`20–30 ms` attack** (letting snare crack pass through before compression clamps down), **`100–150 ms` release**, **`1–3 dB`** of gain reduction on the loudest chorus, **`80–120 Hz` Sidechain low cut** so sub-bass kicks do not pump the midrange, and **`50%–60%` Compression mix** (parallel blend). Load Bus Forge’s **Silk Radio** preset (`2:1`, `28 ms`, `145 ms`, `58%` mix) with **Match level** (<kbd>M</kbd>) on to hear this textbook balance immediately. See our [mix bus compression settings guide](https://hannes-software.com/bus-forge/help/compare-mix-bus-settings/).

</details>

<details open>
<summary><strong>3. Can I use Bus Forge strictly as a stereo bus compressor plugin inside my DAW?</strong></summary>

<br>

Yes. Insert **Bus Forge** (`VST3` on Windows, macOS, and Linux, or `Audio Unit` on macOS) on your master bus or drum submix, open **Dynamics**, dial **Threshold**, **Ratio**, **Attack**, **Release**, **Sidechain low cut**, and **Compression mix**, and leave the other stages untouched — or blend two different compressor settings smoothly with the **A/B** fader.

</details>

<details>
<summary><strong>4. Does Bus Forge replace multitrack mixing or automatic stem splitting?</strong></summary>

<br>

No. Bus Forge is a **stereo mix bus processor** (accepting mono or stereo input and outputting stereo) designed to glue, shape, and finish an already balanced mix. If an individual vocal or bass track is way too loud or buried, fix that balance on the multitrack faders first — or use **[Session Craft](https://hannes-software.com/session-craft/)** when you need to split stems from a finished stereo file locally.

</details>

<details>
<summary><strong>5. Does local Mix Assist upload my song to any cloud server?</strong></summary>

<br>

Never. **Mix Assist** analyzes your audio strictly on your own computer — analyzing the whole file in standalone mode or a few seconds of incoming playback on a live DAW bus — and builds three tweakable starting points (**Balanced**, **Warm**, **Punchy**) alongside **My version** completely offline.

</details>

<details>
<summary><strong>6. What is the difference between Bus Forge and mastering suites like iZotope Ozone or FabFilter plugins?</strong></summary>

<br>

Heavyweight suites like **iZotope Ozone** and modular stacks like **FabFilter** excel when you want deep multi-module mastering workstations or single-purpose surgical tools at studio-suite pricing. **Bus Forge** focuses on fast, honest mix-bus decision-making in one lightweight native Rust rack: all six essential finishing stages in one view, a continuous loudness-matched **A/B blend fader** between two full chains, instant **Quiet (`1`) / Loud (`2`)** passage jumps, local **Mix Assist**, and full **Windows + macOS + Linux** native support with a free Community Edition.

</details>

<details>
<summary><strong>7. How do I hear real Bus Forge audio comparisons before downloading?</strong></summary>

<br>

Visit [Bus Forge’s loudness-matched audio examples](https://hannes-software.com/bus-forge/#media-samples) *(recorded on v0.1.0)* to switch seamlessly between **Original mix** and **Silk Radio** at matched loudness — so you hear the genuine tonal, glue, and width shift rather than a volume boost.

</details>

<details>
<summary><strong>8. What gets saved inside a `.bfproject` file?</strong></summary>

<br>

Saving with `Ctrl+S` (`Cmd+S`) stores the source audio, any loaded reference track, both **A** and **B** processing chains, the **Blend** fader position, playhead, and loop markers. If you press Save while auditioning a preview sound, Bus Forge keeps your pre-preview applied settings safely intact.

</details>

<details>
<summary><strong>9. Do Match level, Mono monitoring, or temporary previews affect my rendered WAV or DAW bounce?</strong></summary>

<br>

No. Standalone WAV exports (`16-bit`, `24-bit` dithered, or `32-bit float` at the source sample rate) and offline DAW bounces always render your **applied** processing chain and automatically exclude **Match level**, **Mono / Side / Difference** monitoring, and temporary audition previews. If you print audio in real time through a live bus, close any open preview first.

</details>

<details>
<summary><strong>10. What changed in Bus Forge 0.1.4?</strong></summary>

<br>

Version `0.1.4` improves standalone external audio-interface workflows by displaying live pre-routing input meters across multi-channel hardware interfaces in **Preferences** (making it easy to route inputs `3–4` or higher pairs directly) and recovering cleanly when a USB audio interface is unplugged and reconnected.

</details>

<details>
<summary><strong>11. Does Bus Forge accept mono tracks and work on Linux DAWs?</strong></summary>

<br>

Yes. Standalone mode opens both mono and stereo audio files, and the plugin accepts either mono or stereo input while outputting stereo. On Linux `x64`, Bus Forge ships as a portable AppImage alongside native **VST3** support for Linux hosts like Reaper, Bitwig, and Ardour.

</details>

---

## Explore More Offline Studio Plugins & Free Web Tools

Every app in the Hannes Software suite runs **100% locally** on Windows, macOS, and Linux with zero subscription lock-in:

| Tool | What It Does | Link |
| --- | --- | --- |
| **Vocal Forge** | Offline vocal channel strip, de-esser, opto comp & real-time Pitch Tune (standalone & VST3/AU) | [hannes-software.com/vocal-forge/](https://hannes-software.com/vocal-forge/) |
| **Practice Rack** | Offline guitar amp & cab IR simulator, effects pedalboard, looper & VST3/AU plugin | [hannes-software.com/practice-rack/](https://hannes-software.com/practice-rack/) |
| **Pitch Craft** | Offline note-by-note vocal pitch & vibrato editor for clean lead tracks | [hannes-software.com/pitch-craft/](https://hannes-software.com/pitch-craft/) |
| **Session Craft** | Local 6-stem audio splitter, speed/pitch changer & A-B practice looper (+ VST3) | [hannes-software.com/session-craft/](https://hannes-software.com/session-craft/) |
| **Tone Forge** | Offline modular software synthesizer (standalone & DAW VST3) | [hannes-software.com/tone-forge/](https://hannes-software.com/tone-forge/) |
| **Free Browser Mixing Utilities** | [BPM to ms Delay/Release Calculator](https://hannes-software.com/tools/bpm-to-ms/) · [Note Frequency Chart](https://hannes-software.com/tools/note-frequency-chart/) · [Audio Cutter](https://hannes-software.com/tools/audio-cutter/) · [BPM & Key Finder](https://hannes-software.com/tools/bpm-key-finder/) | [All Web Tools](https://hannes-software.com/tools/) |

---

## System requirements

- **Windows:** Windows 10 or Windows 11 on x64.
- **Linux:** a mainstream x64 distribution with glibc 2.35 or newer, such as Ubuntu 22.04+, Debian 12+, Fedora, or openSUSE. New releases ship as AppImage.
- **macOS:** a current 64-bit macOS release.

## Community, Support & Legal

[Bus Forge help](https://hannes-software.com/bus-forge/help/) · [Report a bug](https://github.com/hannes-wan/bus-forge-official/issues/new?template=bug_report.yml) · [Private support](mailto:support@hannes-software.com) · [Security reports](SECURITY.md)

Hannes Software publishes Bus Forge installers here. The [software license](LICENSE.md) covers use and redistribution.
