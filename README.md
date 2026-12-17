# Thump Forge — Free Offline Bass Amp Sim & Bass Amp Plugin (VST3, AU & Standalone)

<div align="center">

<h3>Shape punchy electric bass tone from any dry DI — parallel compression, Clean DI / Warm Tube / Vintage SVT preamps, 5 bass cabinets, a 5-string BEADG tuner, and 20 free presets in one VST3, macOS AU, and standalone rack.</h3>

![Community Edition Free — No Account](https://img.shields.io/badge/Community%20Edition-Free%20%E2%80%A2%20No%20Account-10b981?style=for-the-badge)
![Native Rust DSP — Offline Desktop](https://img.shields.io/badge/Engine-Native%20Rust%20%E2%80%A2%20Offline-8b5cf6?style=for-the-badge)
![Formats — Standalone / VST3 / macOS AU](https://img.shields.io/badge/Formats-Standalone%20%2F%20VST3%20%2F%20AU-2563eb?style=for-the-badge)
![11 Free Modules / 16 Total Rack](https://img.shields.io/badge/Rack-11%20Free%20%2F%2016%20Total%20Modules-d97706?style=for-the-badge)
![20 Free Presets / 44 Total](https://img.shields.io/badge/Presets-20%20Free%20%2F%2044%20Total-0f766e?style=for-the-badge)
![5-String BEADG Tuner — 30 to 400 Hz](https://img.shields.io/badge/Tuner-5--String%20BEADG%20%E2%80%A2%2030--400%20Hz-475569?style=for-the-badge)

[![Community Edition: Free](https://img.shields.io/badge/Community_Edition-Free-16a34a?style=for-the-badge)](https://hannes-software.com/thump-forge/download/) [![Linux](https://img.shields.io/badge/Linux-Desktop-f59e0b?style=flat-square&logo=linux)](https://hannes-software.com/thump-forge/download/) [![Windows](https://img.shields.io/badge/Windows-Desktop-2563eb?style=flat-square&logo=windows)](https://hannes-software.com/thump-forge/download/) [![macOS](https://img.shields.io/badge/macOS-Desktop-64748b?style=flat-square&logo=apple)](https://hannes-software.com/thump-forge/download/)

**[Download Community Edition](https://hannes-software.com/thump-forge/download/)** · [Watch demo](https://hannes-software.com/watch/thump-forge/) · **[Audio Samples](https://hannes-software.com/thump-forge/#media-samples)** · **[Browser Bass Tuner](https://hannes-software.com/tools/bass-tuner/)**

[Why Thump Forge](#why-thump-forge) · [Compare](#how-thump-forge-compares) · [Signal Flow](#bass-di-signal-flow) · [Recipes](#parallel-bass-di-and-eq-cookbook) · [Modules](#module-and-preset-reference) · [DAW Setup](#daw-and-interface-setup) · [Editions](#community-edition-vs-optional-licensed-editions) · [Downloads](#downloads) · [FAQ](#frequently-asked-questions)

![Thump Forge visual bass amp simulator rack showing reorderable bass modules, Clean DI, Warm Tube, and Vintage SVT preamp routing.](https://images.hannes-software.com/assets/thump-forge/screenshots/thump-modules-rack-01-36b051aa97.webp)

<sub><strong>Thump Forge</strong> native <strong>bass amp sim</strong> rack — drag modules into any signal order, dial parallel bass compression without squashing pick or finger attack, switch between <strong>Clean DI</strong>, <strong>Warm Tube</strong>, and <strong>Vintage SVT</strong> preamps, and monitor input/output headroom cleanly.</sub>

</div>

---

> [!TIP]
> **Hear real bass tone in 5 seconds — no bass guitar plugged in yet:** Open **Thump Forge** standalone, click the top-bar **Demo** riff button, and flip between **Studio DI**, **Motown Round**, **Slap Bright**, and **SVT Crunch**. Pull the compressor **Blend** knob down to `50%` to hear raw string attack jump back in front of thick sustained low end.

---

## Why Thump Forge?

Recording direct electric bass into an interface is easy — making that raw DI sit tight against a kick drum without losing pick snap or turning muddy at `250 Hz` is the hard part. Most bassists hunting for a **free bass amp sim** or **bass amp plugin** run into bloated guitar suites where bass is an afterthought, iLok cloud logins that break offline sessions, or guitar tuners that fail to lock onto a low 5-string `B0`.

**Thump Forge** is purpose-built **bass amp sim VST3 software** designed specifically around electric bass physics:

- **Parallel bass compression with Key Low Cut built right in:** Keep crisp finger plucks, pick clank, and slap pops alive by blending dry DI transient attack back over heavy sustain (`Blend` knob + VU gain-reduction meter), while **Key Low Cut** keeps booming low-B notes from pumping the entire groove.
- **Vintage SVT, Warm Tube, and Clean DI preamps with sub-bass protection:** Add gritty midrange growl that slices through distorted guitars without hollowing out your fundamental `60 Hz` weight — then pair it with five dedicated bass cabinet voicings (`Fifteen`, `Studio DI`, `Vintage 4×10`, `Dark 2×12`, `Bright 1×12`).
- **Four-band bass EQ (`60 Hz` / `250 Hz` / `900 Hz` / `4 kHz`) over a live spectrum:** Sweep out sub-rumble with the `32 Hz` high-pass filter, carve boxy `250 Hz` buildup, and add `900 Hz` pitch clarity while watching the real-time bass spectrum react.
- **Pre-effects 5-string BEADG bass tuner (`30 Hz–400 Hz`):** Taps your dry instrument before effects and locks onto standard `B-E-A-D-G` down to `30 Hz` inside a `3-cent` window.
- **11 modules, 20 factory presets, standalone + VST3 + macOS AU — free in Community Edition:** Runs 100% locally on Windows, macOS (Apple Silicon & Intel), and Linux with zero iLok, zero cloud account, and zero subscription.

---

## How Thump Forge Compares

Choosing an **amp sim for bass** comes down to low-end integrity, plugin format support, offline freedom, and how quickly you can dial a mix-ready tone on a real DI track:

| Tool | Offline No-Account | Standalone App | VST3 + macOS AU | Linux VST3 | Parallel Comp + SVT | 5-String Tuner | Free Community Scope |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Thump Forge** | ✅ 100% Local | ✅ Included | ✅ VST3 + AU | ✅ Native | ✅ Built In | ✅ `30–400 Hz` | ✅ 11 Modules / 20 Presets |
| **Neural DSP Parallax** | ⚠️ iLok Auth | ✅ Included | ✅ VST3 + AU | ❌ No | ✅ 3-Band Split | ✅ Built In | ❌ 14-Day Trial |
| **AmpliTube / Ampeg SVX** | ⚠️ IK Manager | ✅ Included | ✅ VST3 + AU | ❌ No | ⚠️ Via Rack | ✅ Built In | ⚠️ Limited CS |
| **Neural Amp Modeler (NAM)** | ✅ Open Source | ❌ Plugin Only | ✅ VST3 + AU | ✅ Community | ❌ Capture Loader | ❌ External | ✅ Free Captures |
| **Darkglass Ultra** | ⚠️ iLok Auth | ✅ Included | ✅ VST3 + AU | ❌ No | ✅ Dual Blend | ✅ Built In | ❌ 14-Day Trial |
| **TSE BOD / Free SansAmp** | ✅ Local | ❌ Plugin Only | ⚠️ Older VST | ⚠️ Rare | ✅ Blend Only | ❌ None | ✅ Single Pedal |

[Read our full comparison: clean DI vs. preamp vs. bass amp sim on one recording →](https://hannes-software.com/thump-forge/help/compare-offline-bass-amp-sims/)

> [!NOTE]
> **Honest scope boundary:** Thump Forge is a **bass amp simulator and effects rack** built for electric bass DI tracking, reamping, and live practice. It does **not** load third-party neural amp captures or custom guitar IR packs, and it is **not** a synth bass instrument. Need a dedicated **guitar amp sim** with 5 free guitar heads, 7 cabs, and a phrase looper? See **[Practice Rack](https://hannes-software.com/practice-rack/)**. Want to transcribe bass recordings into 4- or 5-string TAB and MIDI? See **[LowEnd Forge](https://hannes-software.com/lowend-forge/)**.

---

## Bass DI Signal Flow

Drag modules into any order in **Thump Forge** and watch active stages update live in the Signal flow bar. Putting **Comp before Drive/Preamp** feeds steady sustain into grit; dragging **Drive before Comp** lets overdrive respond to your right-hand picking dynamics while the compressor levels peaks downstream:

```text
Bass DI / Audio Track
         │
         ▼
 5-String BEADG Tuner
     (30–400 Hz)
         │
         ▼
   Gate · Expander
         │
         ▼
  Parallel Comp (Blend)
   + Key Low Cut Filter
         │
         ▼
  Octave* · Envelope*
         │
         ▼
  Drive · Preamp Head
  (Clean / Tube / SVT)
         │
         ▼
  4-Band EQ + 32Hz HPF
         │
         ▼
  Chorus · 5 Bass Cabs
         │
         ▼
  Delay · Reverb · Lim
         │
         ▼
 Standalone · VST3 · AU
```

<sub><code>*</code> <strong>Octave</strong>, <strong>Envelope</strong>, <strong>Dynamic EQ</strong>, <strong>Acoustic Room</strong>, <strong>Stereo Image</strong>, and the <strong>Modern</strong> preamp voicing are optional licensed modules (Professional / Team). Every other stage above is unlocked free in Community Edition.</sub>

---

## Parallel Bass DI and EQ Cookbook

Always dial bass EQ and compression **with your kick drum playing**. A soloed bass boosted heavily at `60 Hz` can sound massive alone and vanish the moment guitars and cymbals enter.

### Parallel Compression Recipes by Playing Style

Load the matching free preset, enter these **Comp** starting points, lower Threshold until loud notes show `3–5 dB` on the VU gain-reduction meter, and match bypassed loudness with **Makeup**:

| Playing Style | Ratio | Attack | Release | Parallel Blend | Free Starting Preset |
| --- | :---: | :---: | :---: | :---: | --- |
| **Fingerstyle Verse** | `3.5:1` | `18 ms` | `180 ms` | `60%` | `Finger Warmth` |
| **Slap & Pop** | `4:1` | `12 ms` | `95 ms` | `45%` | `Slap Bright` |
| **Picked Eighth Notes** | `3:1` | `25 ms` | `110 ms` | `70%` | `Punk Pick Bite` |

- **Keep slap snap without clipping:** Temporarily set **Blend** to `100%`, shorten **Attack** until sharp pops match thumb hits in level, then dial **Blend** back near `45%` so raw dry transient crack wraps cleanly around the compressed core.
- **Stop a 5-string low B from pumping the groove:** Raise **Key Low Cut** slightly on the compressor sidechain so ultra-low fundamentals still pass through full weight in the audio path without triggering excessive gain reduction.

![Thump Forge Vintage SVT Crunch preamp and cabinet selector shaping gritty rock bass tone.](https://images.hannes-software.com/assets/thump-forge/screenshots/thump-svt-crunch-01-c9747f2fbd.webp)

<sub><strong>Vintage SVT Preamp &amp; Bass Cabinet</strong> — dial Gain, Grit, and Tone with sub-bass crossover protection, then audition <strong>Fifteen</strong>, <strong>Studio DI</strong>, <strong>Vintage 4×10</strong>, <strong>Dark 2×12</strong>, or <strong>Bright 1×12</strong> at matched volume.</sub>

### Four-Band Bass EQ Starting Points (dB Relative to Flat)

| Genre / Tone Target | `60 Hz` (Weight) | `250 Hz` (Body) | `900 Hz` (Note Clank) | `4 kHz` (String Air) | Free Preset |
| --- | :---: | :---: | :---: | :---: | --- |
| **Picked Rock / Punk** | `0 dB` | `−2 dB` | `+3 dB` | `+1 dB` | `Rock Drive` |
| **Slap & Funk** | `+1 dB` | `−2 dB` | `0 dB` | `+2 dB` | `Slap Bright` |
| **Round Fingerstyle / Soul** | `+1 dB` | `+2 dB` | `−1 dB` | `−2 dB` | `Motown Round` |

- **`32 Hz` High-Pass Filter:** Cleans sub-audible rumble that eats headroom without thinning your low E (`41 Hz`) or low B (`31 Hz`).
- **`250 Hz` vs. `900 Hz`:** Cut `250 Hz` slightly when guitars crowd the low mids; boost `900 Hz` before raising the bass fader so bass notes stay audible on laptops and phone speakers.

![Thump Forge four-band bass EQ at 60 Hz, 250 Hz, 900 Hz, and 4 kHz with 32 Hz high-pass filter over live spectrum.](https://images.hannes-software.com/assets/thump-forge/screenshots/thump-eq-spectrum-01-afff4777df.webp)

<sub><strong>Four-Band Bass EQ &amp; Live Spectrum</strong> — carve sub-weight, low-mid mud, and pick definition visually below your parallel compression stage.</sub>

[Read the bass EQ & signal chain guide →](https://hannes-software.com/thump-forge/help/build-a-bass-signal-chain/) · [Parallel bass compression guide →](https://hannes-software.com/thump-forge/help/parallel-compression-and-preamp-voicings/)

---

## Module and Preset Reference

### Complete 16-Module Bass Rack Catalog

| Module | Modes / Key Controls | Edition |
| --- | --- | :---: |
| **Gate** | Cleans pickup hum and cable noise between riffs | Community |
| **Expander** | Gentle dynamic downward expansion without harsh gate chops | Community |
| **Comp** | Parallel `Blend`, interactive knee, VU meter, `Key Low Cut` sidechain | Community |
| **Drive** | 4 voicings (`Warm`, `Tube`, `Grit`, `Fuzz`) | Community |
| **Preamp** | `Clean DI`, `Warm Tube`, `Vintage SVT` (`Modern` preamp in Pro / Team) | Community (`3`) / Pro (`4`) |
| **EQ** | 4 bass bands (`60 Hz`, `250 Hz`, `900 Hz`, `4 kHz`) + `32 Hz` HPF + live spectrum | Community |
| **Chorus** | Adds lush stereo shimmer for fretless and ballad parts | Community |
| **Cab** | 5 voicings (`Fifteen`, `Studio DI`, `Vintage 4×10`, `Dark 2×12`, `Bright 1×12`) | Community |
| **Delay** | Rhythmic dub and ambient bass echoes | Community |
| **Reverb** | Controlled room and space ambience | Community |
| **Limiter** | Movable transient protection for slap pops + master Peak guard | Community |
| **Octave** | Sub-bass synth tracking (`-1 octave`, `-2 octaves`) | Pro / Team |
| **Envelope** | Funk auto-wah filter (`Up`, `Down` sweep modes) | Pro / Team |
| **Dynamic EQ** | Tames resonant room notes that only spike on specific frets | Pro / Team |
| **Acoustic Room** | Realistic studio booth reflections around a DI or mic'd cab | Pro / Team |
| **Stereo Image** | Anchors low bass mono while widening upper harmonics cleanly | Pro / Team |

### All 20 Free Factory Presets (+ 24 Pro / Team Presets = 44 Total)

Community Edition includes **20 factory presets** ready to play out of the box; Professional and Team expand the library to **44 factory presets** plus custom `.tfpreset.json` saving:

| Style Category | 20 Free Community Presets | Examples from the 24 Additional Pro / Team Presets |
| --- | --- | --- |
| **Clean & Articulate** | `Studio DI`, `Broadcast Tight`, `Finger Warmth`, `Jazz Upright`, `Pop Pocket` | `Modern Session`, `Five String Focus`, `Wood Floor DI`, `Upright Booth` |
| **Round & Vintage** | `Motown Round`, `B15 Flip-Top`, `Soul Flatwound`, `Reggae Dub Low` | `Foam Mute Soul`, `Ghost Note Snap`, `Deep Sub-2` |
| **Bright & Percussive** | `Picked Eighties`, `Slap Bright`, `Neo-Soul Silk` | `Funk Filter`, `Marcus Slap`, `Bootsy Quack`, `Downstroke Wah` |
| **Amp Drive & Metal** | `Tweed Blues`, `Rock Drive`, `SVT Crunch`, `Punk Pick Bite`, `Stoner Doom` | `Dark Split Grit`, `Modern Metal`, `Fuzz Sub`, `Pick and Iron` |
| **Octave, Synth & Space** | `Ambient Sub`, `Chorus Fretless`, `Dub Echo Space` | `Disco Octave`, `Moog Sub-Octave`, `Acid Sweep Bass`, `Electro Pulse`, `Chrome Octaves`, `Rubber Square`, `Satellite Bass`, `Dub Dispatch`, `Fretless Horizon` |

[Browse factory presets & custom `.tfpreset.json` rig transfer →](https://hannes-software.com/thump-forge/help/manage-factory-and-custom-voices/)

---

## DAW and Interface Setup

### Track Live or Reamp a Dry Bass DI in Your DAW

**Thump Forge** works identically as a standalone practice rig or as an insert effect (`VST3` on Windows/macOS/Linux and `AU` on macOS) in **REAPER**, **Ableton Live**, **Logic Pro**, **FL Studio**, **Bitwig Studio**, and **Ardour**:

1. **Plug into a Hi-Z / Instrument input:** Connect a passive electric bass to your audio interface’s Instrument (`Hi-Z`) jack (v0.1.10 supports multi-channel interface discovery for inputs 3–4+ with live pre-routing input meters).
2. **Gain stage cleanly:** Dig into your loudest slap pop or low-B pluck and keep your interface preamp below clipping before opening **Studio DI**.
3. **Turn off direct hardware monitoring** on your interface when monitoring through Thump Forge so you hear only the processed amp/cab chain instead of a double-tracked raw DI + wet amp signal.
4. **Pick a responsive tracking buffer:** At `48 kHz`, `256` frames (~`5.3 ms` per buffer) is a rock-solid starting point; drop to `128` frames (~`2.7 ms` per buffer) for tighter live feel if your system stays crackle-free, and raise the buffer during mixdown.
5. **Always keep the raw DI track:** Insert **Thump Forge** on your recorded mono DI channel so you can switch between `Clean DI`, `Warm Tube`, and `Vintage SVT` — or compare Cab bypassed vs. enabled — long after tracking ends.

### Built-In 5-String BEADG Bass Tuner

Tap **Tuner** in the top bar anytime to check 4-string (`E-A-D-G`) or 5-string (`B-E-A-D-G`) tuning directly off your dry pre-effects input down to `30 Hz`:

![Thump Forge built-in 5-string BEADG bass tuner with live needle and B-E-A-D-G indicators.](https://images.hannes-software.com/assets/thump-forge/screenshots/thump-bass-tuner-01-0bea3d8e53.webp)

<sub><strong>Built-in 5-String BEADG Tuner (Free in Community Edition)</strong> — tracks dry instrument pitch from <code>30 Hz</code> to <code>400 Hz</code> within a <code>3-cent</code> window before effects, so distortion or chorus never confuses your low B string.</sub>

[Read the standalone interface & DAW VST3/AU setup guide →](https://hannes-software.com/thump-forge/help/standalone-audio-and-vst3-setup/)

---

## Community Edition vs. Optional Licensed Editions

**Thump Forge Community Edition is free to download and use** on Windows, macOS, and Linux with no trial expiry and no account required:

| Capability | Community Edition (Free) | Professional & Team (Optional Licensed) |
| --- | :---: | :---: |
| **Standalone App + VST3 (Win/macOS/Linux) + AU (macOS)** | ✅ Included | ✅ Included |
| **Bass Rack Modules** | ✅ **11 modules** (`Gate`, `Expander`, `Comp`, `Drive`, `Preamp`, `EQ`, `Chorus`, `Cab`, `Delay`, `Reverb`, `Limiter`) | ✅ **All 16 modules** (adds `Octave`, `Envelope`, `Dynamic EQ`, `Acoustic Room`, `Stereo Image`) |
| **Bass Preamp Voicings** | ✅ **3 preamps** (`Clean DI`, `Warm Tube`, `Vintage SVT`) | ✅ **4 preamps** (adds **`Modern`** preamp) |
| **Factory Bass Presets** | ✅ **20 factory presets** | ✅ **44 factory presets** |
| **5-String BEADG Tuner & Built-In Demo Riff** | ✅ Included | ✅ Included |
| **Independent DAW Project State Recall** | ✅ Included | ✅ Included |
| **Custom Rig Save, Load, Import & Export (`.tfpreset.json`)** | — | ✅ Included |
| **Offline Local Execution (Zero iLok, Zero Subscription)** | ✅ 100% Local | ✅ 100% Local |

[Compare desktop licensing details on hannes-software.com →](https://hannes-software.com/thump-forge/license/)

---

<div id="downloads"></div>

## Download Thump Forge 0.1.11

Thump Forge Community Edition is free to download and use.

- **Linux x64 (AppImage)** [thump-forge-0.1.11-linux-x64.AppImage](https://github.com/hannes-wan/thump-forge-official/releases/download/v0.1.11/thump-forge-0.1.11-linux-x64.AppImage) · 38.4 MiB
- **macOS universal** [thump-forge-0.1.11-macos-universal.dmg](https://github.com/hannes-wan/thump-forge-official/releases/download/v0.1.11/thump-forge-0.1.11-macos-universal.dmg) · 79.3 MiB
- **Windows x64** [thump-forge-0.1.11-windows-x64-setup.exe](https://github.com/hannes-wan/thump-forge-official/releases/download/v0.1.11/thump-forge-0.1.11-windows-x64-setup.exe) · 45.5 MiB

[SHA-256 checksums](SHA256SUMS) · [Installation help](https://hannes-software.com/thump-forge/download/)

<details>
<summary><strong>Platform Install Paths (VST3 / AU) &amp; SHA-256 Checksum Verification (Click to Expand)</strong></summary>

<br>

Every official release includes a verified [`SHA256SUMS`](SHA256SUMS) manifest:

- **Windows (`x64` `.exe`):** Direct NSIS installer (`Windows 10` / `Windows 11`). Also listed on the Microsoft Store. Installs the standalone app and places `ThumpForge.vst3` in `%LOCALAPPDATA%\Programs\Common\VST3` (add that path to your DAW VST3 scanner and rescan if needed). Verify via PowerShell:
  `Get-FileHash .\thump-forge-*-windows-x64-setup.exe -Algorithm SHA256`
- **macOS (`Universal` `.dmg` — Apple Silicon & Intel):** Developer ID signed, notarized, and stapled for `macOS 13.0+`. Drag **Thump Forge** to **Applications**, `ThumpForge.vst3` to **VST3** (`/Library/Audio/Plug-Ins/VST3` or `~/Library/Audio/Plug-Ins/VST3`), and `ThumpForge.component` to **Components** (`/Library/Audio/Plug-Ins/Components` or `~/Library/Audio/Plug-Ins/Components`) for Logic Pro / GarageBand AU hosts. Verify via Terminal:
  `shasum -a 256 -c SHA256SUMS --ignore-missing`
- **Linux (`x64` `.AppImage`):** Portable bundle for mainstream `x64` distros (`glibc 2.35+`, PipeWire / PulseAudio / ALSA) with native Linux VST3 support. Verify and launch via Terminal:
  `sha256sum -c SHA256SUMS --ignore-missing && chmod +x thump-forge-*.AppImage && ./thump-forge-*.AppImage`

</details>

---

## Troubleshooting & Architecture

<details>
<summary><strong>Troubleshooting Matrix — Input Routing, Low-B Tracking, Double Sound &amp; DAW Scan (Click to Expand)</strong></summary>

<br>

| Symptom | What to Check First | Exact Fix |
| --- | --- | --- |
| **Demo riff plays loudly, but my plugged-in bass makes no sound** | Interface input channel, OS mic permission, Gate | Select your audio interface for both Input and Output, choose the exact Hi-Z channel matching your cable, and temporarily bypass **Gate** and **Expander** in case a hot threshold silences a passive pickup. |
| **I hear clean dry bass and gritty amp sound stacked together** | Hardware direct monitoring | Turn direct monitoring down/off on your USB audio interface so you only monitor the processed Thump Forge output. |
| **Overdrive or Vintage SVT makes the bottom end feel thin** | Preamp vs. Drive balance & `60 Hz` EQ | Use the **Warm Tube** or **Vintage SVT** preamp (which keeps sub-bass fundamentals intact via crossover protection), or lower **Drive** mix and check **Comp** `Blend`. |
| **Low B string on a 5-string bass makes the whole line duck** | **Comp** `Key Low Cut` | Raise **Key Low Cut** slightly in **Comp** so the detector ignores extreme sub-bass peaks while the full low B stays untouched in the audio output. |
| **Slap pops clip the DAW channel meter** | Movable **Limiter** & **Peak guard** | Enable master **Peak guard** or drag the **Limiter** module ahead of Delay/Reverb to catch fast slap transients transparently. |
| **DAW does not find Thump Forge VST3 or AU** | Scan folder & rescan | On Windows, check `%LOCALAPPDATA%\Programs\Common\VST3` for `ThumpForge.vst3` and rescan in your DAW. On macOS, confirm `ThumpForge.component` (AU) or `ThumpForge.vst3` is installed and relaunch your host. |
| **Linux AppImage does not launch on double-click** | Execute permission or FUSE 2 | Run `chmod +x thump-forge-*.AppImage && ./thump-forge-*.AppImage` (or pass `--appimage-extract-and-run`). |

</details>

<details>
<summary><strong>Under the Hood — Shared Native Rust DSP Core &amp; Project State Isolation (Click to Expand)</strong></summary>

<br>

- **One native DSP engine across standalone, VST3, and AU:** Every preamp voicing, cabinet filter, parallel compressor curve, and EQ band runs identical native Rust DSP in both standalone and DAW plugin builds — zero Electron or WebView overhead.
- **Project-embedded DAW recall:** Changing bass amp settings inside a mix session saves inside that DAW project file and never overwrites your personal standalone Voices.
- **100% local & privacy-first:** No account sign-in, no iLok dongle, no cloud preset sync, and no subscription check. Your bass tracks and `.tfpreset.json` rigs stay strictly on your own workstation.

</details>

---

## Frequently Asked Questions

<details open>
<summary><strong>1. What is included in the free Community Edition of Thump Forge?</strong></summary>

<br>

**Thump Forge Community Edition** is free to download and use on Windows, macOS, and Linux — both standalone and as a **VST3** / macOS **AU** plugin. It includes **11 bass modules** (`Gate`, `Expander`, `Comp` with parallel `Blend` and `Key Low Cut`, `Drive`, `Preamp`, `EQ` with live spectrum, `Chorus`, `Cab` with 5 bass cabinets, `Delay`, `Reverb`, and `Limiter`), **3 preamp voicings** (`Clean DI`, `Warm Tube`, `Vintage SVT`), **20 factory presets**, the **5-string BEADG tuner**, and the built-in **Demo riff**.

</details>

<details open>
<summary><strong>2. Is Thump Forge a good free bass amp VST for reamping a recorded DI track?</strong></summary>

<br>

Yes. Insert the **Thump Forge VST3** (Windows, macOS, Linux) or **AU** (macOS) directly on a clean mono bass DI track in REAPER, Ableton Live, Logic Pro, FL Studio, Bitwig, or Ardour. You can compare bypassed dry DI vs. `Warm Tube` preamp vs. `Vintage SVT` + `Vintage 4×10` cabinet at matched loudness without altering your original recording.

</details>

<details open>
<summary><strong>3. How does Thump Forge compare to an Ampeg SVT or Neural DSP Parallax bass amp simulator?</strong></summary>

<br>

**Thump Forge** focuses on fast, zero-dongle, cross-platform bass tone shaping in one compact rack: **Vintage SVT** and **Warm Tube** preamps preserve sub-bass clarity while adding midrange growl, and the built-in parallel compressor (`Blend` + `Key Low Cut`) delivers tight punch without splitting your signal across complex multi-track DAW buses. Unlike iLok-protected suites, Community Edition starts free with **20 factory presets** and runs natively on Linux as well as Windows and macOS.

</details>

<details>
<summary><strong>4. What does Professional / Team unlock on top of Community Edition?</strong></summary>

<br>

Optional **Professional** (1 device) and **Team** (up to 3 devices) licenses expand the rack from 11 to **16 modules** (adding **Octave**, **Envelope** filter, **Dynamic EQ**, **Acoustic Room**, and **Stereo Image**), unlock the 4th **Modern** preamp voicing, grow the preset bank from **20 factory presets** to **44 factory presets**, and add custom preset saving, loading, importing, and exporting (`.tfpreset.json`).

</details>

<details>
<summary><strong>5. Can I test bass amp presets before plugging in my bass guitar?</strong></summary>

<br>

Yes. Click the built-in **Demo** riff button in the top bar of the standalone app to loop a clean bass phrase straight through your active signal chain. Flip between presets, drag modules, and hear parallel compression and cabinet changes immediately — then stop the demo riff when you plug in your bass.

</details>

<details>
<summary><strong>6. Does the built-in tuner reliably track a 5-string bass low B string?</strong></summary>

<br>

Yes. Unlike standard guitar tuners that glitch below `E1`, Thump Forge’s pre-effects tuner tracks from **`30 Hz` to `400 Hz`** within a **`3-cent`** window with dedicated **`B-E-A-D-G`** indicators — covering both 4-string `EADG` and 5-string `BEADG` basses accurately. Need a quick check in your browser? Try our free **[Online Bass Tuner](https://hannes-software.com/tools/bass-tuner/)**.

</details>

<details>
<summary><strong>7. How do I keep pick and finger attack when compressing bass heavily?</strong></summary>

<br>

Use the **Comp** module’s **Blend** knob for instant parallel bass compression. Dial firm `3–5 dB` gain reduction on the VU meter so quiet notes sustain evenly, then pull **Blend** back between `45%` and `70%` so raw dry string transient punch sits cleanly right on top of the compressed low end.

</details>

<details>
<summary><strong>8. Will editing the Thump Forge plugin inside a DAW overwrite my standalone presets?</strong></summary>

<br>

No. Each VST3 or AU plugin instance saves its full rack configuration directly inside your DAW project file, keeping every song’s bass tone isolated without touching your standalone preset library.

</details>

<details>
<summary><strong>9. Which bass cabinet voicings are built into Thump Forge?</strong></summary>

<br>

The free **Cab** module includes five bass-voiced cabinets: **`Fifteen`** (warm 1×15 bottom), **`Studio DI`** (focused direct sheen), **`Vintage 4×10`** (classic rock punch), **`Dark 2×12`** (thick midrange growl), and **`Bright 1×12`** (modern articulation).

</details>

<details>
<summary><strong>10. Does Thump Forge work on Apple Silicon Macs and Linux without iLok?</strong></summary>

<br>

Yes. Direct downloads include a signed and notarized **macOS Universal DMG** (Apple Silicon & Intel, `VST3` + `AU`), a **Windows x64 installer** (`VST3` + standalone), and a **Linux x64 AppImage** (`VST3` + standalone) — 100% offline with zero iLok or cloud login.

</details>

---

## Explore More Offline Music Apps & Free Web Tools

Every app in the Hannes Software desktop suite runs **100% locally** on Windows, macOS, and Linux:

| Tool | What It Does | Link |
| --- | --- | --- |
| **LowEnd Forge** | Offline AI bass audio-to-4/5-string TAB, notation & MIDI transcription | [hannes-software.com/lowend-forge/](https://hannes-software.com/lowend-forge/) |
| **Bass Weave** | Chord-driven bassline accompaniment generator & DAW plugin | [hannes-software.com/bass-weave/](https://hannes-software.com/bass-weave/) |
| **Practice Rack** | Offline guitar amp sim, 5 free amp heads, cabinet IRs & phrase looper | [hannes-software.com/practice-rack/](https://hannes-software.com/practice-rack/) |
| **Vocal Forge** | Offline 21-module vocal chain rack, de-esser, opto comp & reverb (VST3/AU) | [hannes-software.com/vocal-forge/](https://hannes-software.com/vocal-forge/) |
| **Bus Forge** | Offline mix-bus & mastering rack with LUFS & true-peak meters (VST3/AU) | [hannes-software.com/bus-forge/](https://hannes-software.com/bus-forge/) |
| **Session Craft** | Local 6-stem audio splitter, speed/pitch slowdowner & A-B looper | [hannes-software.com/session-craft/](https://hannes-software.com/session-craft/) |
| **Free Browser Tools** | [Bass Tuner](https://hannes-software.com/tools/bass-tuner/) · [Bassline Generator](https://hannes-software.com/tools/bassline-generator/) · [Online Metronome](https://hannes-software.com/tools/online-metronome/) · [BPM to ms](https://hannes-software.com/tools/bpm-to-ms/) | [All Web Tools](https://hannes-software.com/tools/) |

---

## System requirements

- **Windows:** Windows 10 or Windows 11 on x64.
- **Linux:** a mainstream x64 distribution with glibc 2.35 or newer, such as Ubuntu 22.04+, Debian 12+, Fedora, or openSUSE. New releases ship as AppImage.
- **macOS:** a current 64-bit macOS release.

## Community, Support & Legal

[Thump Forge help](https://hannes-software.com/thump-forge/help/) · [Report a bug](https://github.com/hannes-wan/thump-forge-official/issues/new?template=bug_report.yml) · [Private support](mailto:support@hannes-software.com) · [Security reports](SECURITY.md)

Hannes Software publishes Thump Forge installers here. The [software license](LICENSE.md) covers use and redistribution.
