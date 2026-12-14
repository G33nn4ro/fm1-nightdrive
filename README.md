<h1 align="center">NIGHT DRIVE</h1>
<p align="center"><b>A retrowave instrument for the M-VAVE FM-1. Play the music that builds the road.</b></p>
<p align="center">
  <img src="https://img.shields.io/badge/Night_Drive-1.5-fa527b" alt="Night Drive 1.5">
  <a href="https://github.com/Santein/emuwave"><img src="https://img.shields.io/badge/Emuwave-FM--1-714ad6" alt="Emuwave FM-1"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0--only-2479af" alt="GPL-3.0-only"></a>
</p>
<p align="center">
  <a href="https://raw.githubusercontent.com/G33nn4ro/fm1-nightdrive/main/fuganotturna.dock"><b>↓ Download the cartridge</b></a> ·
  <a href="#play-in-emuwave"><b>Play in Emuwave</b></a> ·
  <a href="#panel-guide">Panel guide</a> ·
  <a href="#midi">MIDI</a>
</p>

![Emuwave panel running Night Drive with Sub Bass selected and the groove playing](docs/media/hero.png)

Hold a bass note and watch the tunnel close over the car. Switch to a pad and the coast opens up. Play a lead line to raise the skyline, then hit the drums to send gantries across the road. Look closely at the license plate and you'll see **NC 86**.

Made by [G33nn4ro](https://github.com/G33nn4ro) for the Advent calendar of [Santein’s Emuwave](https://github.com/Santein/emuwave). Night Drive brings **16 instruments**, **4 Ensemble layouts**, **20 synthesis engines** and a **two-bar recorder** to one cartridge.

## Play in Emuwave

Open [Emuwave in Chrome or Edge](https://santein.github.io/emuwave/?play=fuganotturna). If **Night Drive** appears, press **POWER**. If the library opens on another instrument, use the [Night Drive contribution](https://github.com/Santein/emuwave/pull/3) locally with Git and Python 3.

```sh
git clone https://github.com/G33nn4ro/emuwave.git emuwave-nightdrive
cd emuwave-nightdrive
git checkout 2f5dc722bf63419da9fcde60aa76710019821d84
python3 -m http.server 8765 --bind 127.0.0.1 --directory app
```

Open [Night Drive on localhost](http://127.0.0.1:8765/?play=fuganotturna) and press **POWER**. The prebuilt browser version includes the cartridge. Use the on-screen keys, a computer keyboard or a MIDI controller.

### Your first two bars

1. Turn **PRESETS** to **02 · Wet Asphalt**. This loads Stack at 112 BPM in E minor.
2. Press **PLAY**. Hold E, G and B together. Move just the top note from B to D and listen for the lead to follow it while the bass stays on E.
3. Press **REC**. At the start of the first bar, play E–G–B. Switch to C–E–G for the second bar. Release the keys when the phrase repeats.
4. Tap **EDIT** to see your settings. Try **PRESETS** again while the phrase loops, then press **SAVE** to keep your favorite version.

<table>
  <tr>
    <td align="center"><img src="docs/media/wet.png" width="240" alt="02 · Wet Asphalt"><br><b>02 · Wet Asphalt</b></td>
    <td align="center"><img src="docs/media/record.png" width="240" alt="REC · First bar"><br><b>REC · First bar</b></td>
    <td align="center"><img src="docs/media/edit.png" width="240" alt="EDIT · Patch settings"><br><b>EDIT · Patch settings</b></td>
  </tr>
</table>

## The road

The music shapes sections **ahead** of the car. A drum hit can put a gantry on the horizon before you pass under it. Press **GLO** to cycle City → Coast → Tunnel. While the clock runs, the new route starts building on the next bar. With the clock stopped, the route changes immediately.

<table>
  <tr>
    <td align="center"><img src="docs/media/city.png" width="240" alt="City · Sub Bass"><br><b>City · Sub Bass</b></td>
    <td align="center"><img src="docs/media/coast.png" width="240" alt="Coast · Stack"><br><b>Coast · Stack</b></td>
    <td align="center"><img src="docs/media/tunnel.png" width="240" alt="Tunnel · Stack"><br><b>Tunnel · Stack</b></td>
  </tr>
</table>

## SELECT · Choose what to play

Each of the three dials wraps after position 20. **SELECT** changes the part under your fingers. **ALGORITHM** changes how that part makes sound. **PRESETS** recalls a complete setup.

| SELECT | Positions |
| --- | --- |
| Bass | Sub Bass, Pick Bass, Octave Bass, Glide Bass |
| Lead | Solo Lead, Brass Stab, Neon Pluck, Vox Lead |
| Pad | Strings, Air Pad, Choir, Night Keys |
| Kit | Full Kit, Kicks, Claps & Snares, Hats & Cymbals |
| Ensemble | Stack, Split, Pulse, Call & Response |

**Full Kit** maps each octave to four drum groups. Play C–C♯ for kick, D–E for clap, F–G♯ for closed hat and A–B for open hat.

### Ensemble

<table>
  <tr>
    <td align="center"><img src="docs/media/stack-selection.png" width="240" alt="17 · Stack"><br><b>17 · Stack</b></td>
    <td align="center"><img src="docs/media/split.png" width="240" alt="18 · Split"><br><b>18 · Split</b></td>
    <td align="center"><img src="docs/media/pulse.png" width="240" alt="19 · Pulse"><br><b>19 · Pulse</b></td>
    <td align="center"><img src="docs/media/response.png" width="240" alt="20 · Call and Response"><br><b>20 · Call and Response</b></td>
  </tr>
</table>

Ensemble plays the last chosen instruments for all four stems. Hold EDIT and turn SELECT to focus a stem. ALGORITHM changes the focused stem's engine. A short EDIT still opens or closes the parameter view.

| Ensemble | Routing |
| --- | --- |
| Stack | Bass takes the lowest key, Lead the highest, Pad the full chord, and Kit accents the chord attack. |
| Split | The first five keys trigger Kit. The next eight play Bass. The last fourteen play Pad, with Lead on the highest key in that zone. |
| Pulse | A held chord drives a quarter-note bass pulse, an ascending lead arpeggio, a sustained Pad and Kit accents. |
| Call & Response | Bass and Pad play the input. Lead answers with the played pitches a few sixteenths later and Kit accents the reply. |

Split follows the FM-1 key positions. For incoming MIDI, the zones follow the octave setting. Pulse and Call & Response use the selected tempo while PLAY is stopped. ARP applies to solo instruments and to the lead of Stack and Split.

## ALGORITHM · Shape the sound

<table>
  <tr>
    <td align="center"><img src="docs/media/engine.png" width="240" alt="03 · Hard Sync"><br><b>03 · Hard Sync</b></td>
    <td align="center"><img src="docs/media/fm-parallel.png" width="240" alt="07 · FM Parallel"><br><b>07 · FM Parallel</b></td>
    <td align="center"><img src="docs/media/tone.png" width="240" alt="KNOB 1 · Tone"><br><b>KNOB 1 · Tone</b></td>
  </tr>
</table>

| ALGORITHM | Engines |
| --- | --- |
| Analog | Subtractive, PWM, Hard Sync, Wavefold |
| FM | 2-Op, Feedback, Parallel, Stack |
| Digital | Wavetable, Phase Distortion, Additive, Ring Mod |
| Resonance | String Pluck, Modal Bell, Reed Waveguide, Formant Voice |
| Texture | Filtered Noise, Clocked Noise, Granular, One-Shot PCM |

The selected stem's engine applies to its instruments, including loop playback. The PCM samples are synthesized for the cartridge. Night Drive shares ten pitched voices across live playing, Ensemble, the arpeggiator and the loop, with a separate backing bass voice.

**Try it.** Choose Solo Lead and hold one note. Turn ALGORITHM from Subtractive to PWM for a moving pulse, then to Hard Sync for a sharper edge. Compare the short attack of String Pluck with the ringing tail of Modal Bell.

<details>
<summary><b>What each engine does</b></summary>

| Position | Engine | What to listen for |
|---|---|---|
| 01 | Subtractive | Detuned saws on Lead and Pad, a sine and saw blend on Bass. |
| 02 | PWM | A pulse whose changing width gives sustained notes movement. |
| 03 | Hard Sync | A restarting waveform with a cutting upper register. |
| 04 | Wavefold | Peaks fold back into the wave and add harmonics. |
| 05 | FM 2-Op | One oscillator modulates another for a clear, metallic edge. |
| 06 | FM Feedback | Feedback gives the modulator a rougher buzz. |
| 07 | FM Parallel | Two modulation paths sound together. |
| 08 | FM Stack | Modulators feed one another for a denser spectrum. |
| 09 | Wavetable | A changing waveform shifts the color of a held note. |
| 10 | Phase Distortion | Bending the oscillator phase emphasizes upper harmonics. |
| 11 | Additive | Individual partials combine into one pitched sound. |
| 12 | Ring Mod | Multiplication creates sum and difference tones. |
| 13 | String Pluck | A short excitation rings through a tuned delay. |
| 14 | Modal Bell | Several resonances decay at different rates. |
| 15 | Reed Waveguide | A resonating air-column model gives sustained notes a reedy edge. |
| 16 | Formant Voice | Resonant peaks emphasize vowel sounds. |
| 17 | Filtered Noise | Filtering shapes a continuous rush of noise. |
| 18 | Clocked Noise | Discrete random steps give the sound a grainy rhythm. |
| 19 | Granular | Short grains overlap to form a textured tone. |
| 20 | One-Shot PCM | Each trigger starts a synthesized sample. |

</details>

## PRESETS · Pick a starting point

<img align="right" src="docs/media/preset.png" width="160" alt="Neon Coast preset with Air Pad at 108 BPM">

Changing presets recalls the instruments, engines, scale, envelope, tempo, groove and effects. The arpeggiator switch and your loop carry over. Try the same take at **84 BPM** in Last Call and **158 BPM** in Final Exit.

<br clear="right">

| # | Preset | Starts on | BPM | Groove | Scale |
|---|---|---|---:|---|---|
| 01 | Midnight Run | Sub Bass | 116 | Cruise | Chromatic |
| 02 | Wet Asphalt | Stack | 112 | Cruise | E Minor |
| 03 | Cross Town | Brass Stab | 121 | Chase | E Dorian |
| 04 | Night Signal | Call & Response | 105 | Cruise | E Minor |
| 05 | Neon Coast | Air Pad | 108 | Cruise | E Dorian |
| 06 | Palm Lights | Split | 102 | Half Time | E Dorian |
| 07 | Violet Tide | Choir | 96 | Cruise | E Minor |
| 08 | Ocean Glass | Night Keys | 107 | Cruise | Chromatic |
| 09 | After Hours | Strings | 88 | Half Time | E Minor |
| 10 | Last Call | Call & Response | 84 | Half Time | E Minor |
| 11 | Soft Focus | Air Pad | 92 | Half Time | E Dorian |
| 12 | Backseat Choir | Choir | 98 | Half Time | E Minor |
| 13 | Steel FM | Solo Lead | 126 | Chase | E Minor |
| 14 | Cold Alloy | Pick Bass | 128 | Chase | E Dorian |
| 15 | Relay Station | Call & Response | 120 | Chase | E Minor |
| 16 | Chrome Echo | Neon Pluck | 122 | Cruise | Chromatic |
| 17 | Hot Pursuit | Sub Bass | 144 | Chase | Chromatic |
| 18 | Tunnel Rush | Pulse | 151 | Chase | E Minor |
| 19 | Headlights | Stack | 138 | Chase | E Dorian |
| 20 | Final Exit | Pulse | 158 | Chase | E Minor |

## Panel guide

| Control | Action |
| --- | --- |
| Keys / MIDI | Play the selected instrument or Ensemble. Full Kit maps C–C♯ to kick, D–E to clap, F–G♯ to closed hat and A–B to open hat. |
| SELECT | Browse twenty instruments and Ensemble layouts |
| ALGORITHM | Choose one of twenty engines for the selected or focused stem |
| PRESETS | Browse twenty factory presets |
| KNOB 1 | Tone, 0–100 |
| KNOB 2 | Stereo delay amount, 0–75. Bass stays centered and dry. |
| KNOB 3 | Tempo, 72–168 BPM |
| KNOB 4 | Backing drum level, 0–100 |
| MASTER | Overall FM-1 output level |
| OCT− / OCT+ | Transpose the FM-1 keys by one octave |
| SCL | Cycle Chromatic, E Minor and E Dorian for pitched notes |
| ENV | Cycle Short, Classic and Long envelopes |
| LFO | Toggle vibrato and drum modulation |
| FX | Toggle the stereo delay between on and bypass |
| ARP | Toggle the ascending sixteenth-note arpeggio |
| SEQ | Cycle Cruise, Chase and Half Time backing patterns |
| PLAY | Start the backing groove and loop playback, or stop the transport. Backing bass follows the lowest key held. |
| REC | Arm a two-bar performance take and start the clock if needed. Press REC again to cancel the take. |
| GLO | Choose the next district to build ahead. With the transport running, the change is queued for the next bar. |
| EDIT | Open or close the parameter view. Hold with SELECT to focus a stem in Ensemble. |
| HOME | Return to the drive view. Hold for the firmware's cartridge picker. |
| SAVE | Store the patch, octave, selection and last completed loop |

### Groove, loop and save

- **SEQ** changes the backing rhythm. Cruise places a kick on each beat. Chase adds syncopated kicks and busy hats. Half Time leaves space around a clap on beat three.
- **REC** alone starts the clock without the backing groove. For accompaniment, press **PLAY** first. The recorder starts on a bar boundary and captures the routed notes of all four parts on a 32-step grid, up to 96 notes.
- A completed take replaces the previous loop and begins playing immediately. Press **REC** again to cancel. An empty take preserves the previous phrase.
- **SAVE** keeps the current settings and last completed loop. Wait for the save confirmation before switching cartridges. **HOME** closes the controls view. Hold it to open the firmware picker.

## MIDI

| Message | Action |
|---|---|
| Note On / Off | Play and release notes with velocity. A velocity of zero releases the note. |
| Program Change 0–3 | Recall the current Bass, Lead, Pad or Kit instrument, respectively. Controllers numbered from 1 show these as 1–4. |
| CC 7 | Set volume. |
| CC 64 | Sustain on at 64 or above. Release below 64. |
| CC 74 | Map 0–127 to Tone 0–100. |
| CC 120 / 123 | Clear live notes. |
| Pitch bend | Bend pitched voices. |
| Start / Continue / Stop | Start the transport with backing or stop playback. Use KNOB 3 for tempo. |

## Build from source

The file name `fuganotturna` preserves the original cartridge ID. The FM-1 displays **NIGHT DRIVE**. The [compiled module](fuganotturna.dock) is included.

With Python 3, Git and the JieLi toolchain installed, run the following from the repository root. On macOS, start Docker first. The [toolchain installer](https://github.com/joakimeriksson/fm1-dock/blob/1371252c22c198268bf64125edeb636020ee69b7/tools/get_toolchain.sh) is part of fm1-dock.

```sh
git clone https://github.com/joakimeriksson/fm1-dock.git ../fm1-dock
git -C ../fm1-dock checkout 1371252c22c198268bf64125edeb636020ee69b7
./build.sh ../fm1-dock
python3 ../fm1-dock/tools/hbmod.py --info fuganotturna.dock
```

On macOS, run `swift art/pack.swift > road-art.h` after editing the [source artwork](art/). To integrate with an Emuwave checkout, place the cartridge files in `instruments/fuganotturna/` and run `python3 tools/build_carts.py` from the Emuwave root with its submodules initialized.

## Credits and references

- [G33nn4ro](https://github.com/G33nn4ro) · Night Drive for the Emuwave Advent calendar.
- [Santein](https://github.com/Santein) · Creator of [Emuwave](https://github.com/Santein/emuwave), the FM-1 sound station shown in the screenshots. See the [Emuwave guide](https://github.com/Santein/emuwave#readme) for keyboard and MIDI controller mappings.
- [Joakim Eriksson](https://github.com/joakimeriksson) · [fm1-dock](https://github.com/joakimeriksson/fm1-dock) supplies the module runtime and build tools. [fm1-emu](https://github.com/joakimeriksson/fm1-emu) emulates the FM-1.
- [M-VAVE FM-1 Open](https://github.com/m-vave/fm1_open) · Hardware and firmware reference.

Night Drive is available under [GPL-3.0-only](LICENSE).
