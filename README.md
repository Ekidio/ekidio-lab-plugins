# EKIDIO LAB: free Audio Unit plugins for macOS

Ten free plugins by [EKIDIO SOUND](https://ekidio.hu). Free to use, including in commercial productions.

| Plugin | What it does | Download |
|---|---|---|
| [SUBLIME](#sublime) | Deep, clean low end | [2.0.0](https://github.com/Ekidio/ekidio-lab-plugins/releases/download/sublime-v2.0.0/EKIDIO-SOUND-SUBLIME-2.0.0.dmg) |
| [AIRTAPE](#airtape) | Silky air and presence | [1.0.0](https://github.com/Ekidio/ekidio-lab-plugins/releases/download/airtape-v1.0.0/EKIDIO-SOUND-AIRTAPE-1.0.0.dmg) |
| [HARMOVOXON](#harmovoxon) | Real-time vocoder | [1.0.0](https://github.com/Ekidio/ekidio-lab-plugins/releases/download/harmovoxon-v1.0.0/EKIDIO-SOUND-HARMOVOXON-1.0.0.dmg) |
| [CLEANEKI](#cleaneki) | Transparent mastering compressor | [2.7.2](https://github.com/Ekidio/ekidio-lab-plugins/releases/download/cleaneki-v2.7.2/EKIDIO-SOUND-CLEANEKI-2.7.2.dmg) |
| [BERGA LITE](#berga-lite) | Tube enhancer | [0.26.0](https://github.com/Ekidio/ekidio-lab-plugins/releases/download/bergalite-v0.26.0/BERGALITE-0.26.0.pkg) |
| [RADIGRID](#radigrid) | Tempo-synced stutter and glitch | [1.0.0](https://github.com/Ekidio/ekidio-lab-plugins/releases/download/radigrid-v1.0.0/EKIDIO-SOUND-RADIGRID-1.0.0.dmg) |
| [BASESTART](#basestart) | Sidechain-style pumping | [1.0.0](https://github.com/Ekidio/ekidio-lab-plugins/releases/download/basestart-v1.0.0/EKIDIO-SOUND-BASESTART-1.0.0.dmg) |
| [APEX-4K](#apex-4k) | Console channel strip | [0.7.0 beta](https://github.com/Ekidio/ekidio-lab-plugins/releases/download/apex4k-v0.7.0/EKIDIO-SOUND-APEX4K-0.7.0.dmg) |
| [TONSTER](#tonster) | Tonal booster | [0.1.2 beta](https://github.com/Ekidio/ekidio-lab-plugins/releases/download/tonster-v0.1.2/EKIDIO-SOUND-TONSTER-0.1.2.dmg) |
| [PREDESK](#predesk) | Complete channel strip | [0.1.0 beta](https://github.com/Ekidio/ekidio-lab-plugins/releases/download/predesk-v0.1.0/EKIDIO-SOUND-PREDESK-0.1.0.dmg) |

**Requirements:** macOS 11 or newer, Apple Silicon or Intel, an Audio Unit host such as Logic Pro.

## Install

1. Open the download and run the installer.
2. The installers are not notarized by Apple. If macOS cannot verify the developer, click **Done**, then open **System Settings → Privacy & Security** and click **Open Anyway**.
3. Restart your DAW. The plugins appear under **EKIDIO SOUND**.

To uninstall, delete the plugin's `.component` file from `/Library/Audio/Plug-Ins/Components`.

## SUBLIME

<img src="images/sublime.jpg" width="700" alt="The SUBLIME plugin panel">

**Deep, tight, clean low end.** Put SUBLIME on a kick, a bass or a whole mix and turn the big knob.

- **LOW END:** turn right for more weight, left to clean up a boomy track
- **PUNCH:** pick the frequency, up to 90 Hz. SUBLIME lifts the low end there and cuts the rumble below
- **HARMONIC:** narrow the boost until a single note sings, so you can tune a kick to the key of the song
- **LOW, HIGH, EXTREME:** three strengths, one click apart
- No added latency

Hear it: https://ekidio.hu/sublime/

Upgrading from 1.0? The controls are new, so set SUBLIME again in projects saved with the old version.

**[Download SUBLIME](https://github.com/Ekidio/ekidio-lab-plugins/releases/download/sublime-v2.0.0/EKIDIO-SOUND-SUBLIME-2.0.0.dmg)**

## AIRTAPE

<img src="images/airtape.jpg" width="700" alt="The AIRTAPE plugin panel">

**Silky air and analog presence, without harsh highs.** AIRTAPE recreates a classic studio trick: using the encoder of a noise reduction unit "wrong" on purpose.

- **Two cartridges:** TYPE A for silky air, STRESSOR for more punch
- **HIGH and MID buttons:** open up the top end or bring the midrange forward
- **DRY, WET and COMP:** parallel mix and compression built in
- **EKI DRAWER:** fine-tune the low, mid and high frequencies and the input drive

Watch the demos: https://ekidio.hu/airtape/

**[Download AIRTAPE](https://github.com/Ekidio/ekidio-lab-plugins/releases/download/airtape-v1.0.0/EKIDIO-SOUND-AIRTAPE-1.0.0.dmg)**

## HARMOVOXON

<img src="images/harmovoxon.jpg" width="700" alt="The HARMOVOXON plugin panel">

**Sing. Play chords. Become a choir.** A free real-time vocoder: your voice comes in through the side chain, your chords come from a MIDI keyboard or the ten built-in chord pads.

- **13 styles:** robot, choir, talk box, strings, brass, organ, angel and more
- **Up to four voices**, with glide between chords
- **EQ, echo and plate reverb** built in
- **30 presets**
- No added latency

How to load it in Logic Pro: on a software instrument track, choose **AU MIDI-controlled Effects → EKIDIO SOUND → HARMOVOXON**, then pick your vocal track as the side chain.

More: https://ekidio.hu/harmovoxon/

**[Download HARMOVOXON](https://github.com/Ekidio/ekidio-lab-plugins/releases/download/harmovoxon-v1.0.0/EKIDIO-SOUND-HARMOVOXON-1.0.0.dmg)**

## CLEANEKI

<img src="images/cleaneki.jpg" width="700" alt="The CLEANEKI plugin panel">

**See your compression. Then trust it.** A transparent compressor for the mix bus and mastering that shows you exactly what it is doing.

- **TO EVEN:** shows the loudness you lost, so you can match levels and compare fairly
- **AUTO GAIN:** keeps the loudness for you
- **LEARN view:** freeze a hit from your own track and see where attack and release act
- **Guide rings** on the knobs show your signal against the threshold and the live gain reduction
- **Drawer:** Peak Crest, Release Peak, DELTA and four display colours
- Linked, dual or Mid/Side stereo, with 7 presets

More: https://ekidio.hu/p/cleaneki.html

**[Download CLEANEKI](https://github.com/Ekidio/ekidio-lab-plugins/releases/download/cleaneki-v2.7.2/EKIDIO-SOUND-CLEANEKI-2.7.2.dmg)**

## BERGA LITE

<img src="images/bergalite.png" width="150" alt="The BERGA LITE plugin panel">

**The BERGA tube enhancer engine in a compact 500-series format.** Four knobs, richer sound in seconds.

- **BASS** and **HIGH:** enhance the bottom and the top
- **SURROUND:** a wider image
- **TUBE:** tube saturation, with its own meter

More: https://ekidio.hu/p/bergalite.html

Want full control? See the full [BERGA](https://ekidio.hu/p/berga.html).

**[Download BERGA LITE](https://github.com/Ekidio/ekidio-lab-plugins/releases/download/bergalite-v0.26.0/BERGALITE-0.26.0.pkg)**

## RADIGRID

<img src="images/radigrid.jpg" width="700" alt="The RADIGRID plugin panel">

**Tempo-synced stutters, repeats and glitches.** Paint a pattern on the grid and RADIGRID follows your bars, for transitions, drops and radio production.

- **Step grid:** repeat, stuck, reverse, tape stop and mute
- **Curves for volume, pitch, filter and pan:** draw them or set them in steps
- **BUILD:** Rise, Catch, Break and Tail patterns with six variations, plus a dice for random ones
- **TRIGGER:** follow the bars of your song or start on a hit

More: https://ekidio.hu/p/radigrid.html

**[Download RADIGRID](https://github.com/Ekidio/ekidio-lab-plugins/releases/download/radigrid-v1.0.0/EKIDIO-SOUND-RADIGRID-1.0.0.dmg)**

## BASESTART

<img src="images/basestart.jpg" width="700" alt="The BASESTART plugin panel">

**The fastest way to classic sidechain pumping.** Load it and it works, synced to your tempo.

- **Drawable volume curve:** add, drag and bend points
- **RATE:** synced to the host tempo
- **AMOUNT:** how deep it pumps
- **KICK SAFE:** smooths the curve

More: https://ekidio.hu/p/basestart.html

**[Download BASESTART](https://github.com/Ekidio/ekidio-lab-plugins/releases/download/basestart-v1.0.0/EKIDIO-SOUND-BASESTART-1.0.0.dmg)**

## APEX-4K

<img src="images/apex4k.jpg" width="700" alt="The APEX-4K plugin panel">

**A console-style channel strip with full Mid/Side processing.** Every move shows up live on the EQ curve and the compressor display.

- **4-band EQ** with high-pass and low-pass filters
- **Gate** and **VCA compressor**
- **M/S mode:** MID and SIDE each get their own filters, EQ, gate and compressor
- **ORDER switch:** choose how the EQ and dynamics are chained
- 20 presets

**Beta:** this is an early version, so controls and sound may still change before 1.0.

More: https://ekidio.hu/p/apex4k.html

**[Download APEX-4K](https://github.com/Ekidio/ekidio-lab-plugins/releases/download/apex4k-v0.7.0/EKIDIO-SOUND-APEX4K-0.7.0.dmg)**

## TONSTER

<img src="images/tonster.jpg" width="700" alt="The TONSTER plugin panel">

**A tonal booster.** Boost or cut individual musical notes, together with their octaves, to fill out a sound in key or clean up clashing notes.

- **Eight note lanes**, each with its own octaves and level
- **Reverb and delay** for every lane
- **MORPH:** glide or fade between two sets of notes
- **TRANSPOSE ALL:** move every note together
- **Live spectrum** and adjustable A4 tuning

**Beta:** this is an early version, so controls and sound may still change before 1.0.

More: https://ekidio.hu/p/tonster.html

**[Download TONSTER](https://github.com/Ekidio/ekidio-lab-plugins/releases/download/tonster-v0.1.2/EKIDIO-SOUND-TONSTER-0.1.2.dmg)**

## PREDESK

<img src="images/predesk.jpg" width="700" alt="The PREDESK plugin panel">

**A complete channel strip.** Preamp, gate, de-esser, opto compressor, EQ, tube saturation, density, Mid/Side and limiter on one panel.

- **PREAMP** with drive, low cut and phase
- **OPTO** with compressor and limiter modes
- **3-TUBE SATURATION** for the lows, mids and highs
- **Monitor reverb and delay:** hear them while you record. They switch off in an offline bounce

**Beta:** this is an early version, so controls and sound may still change before 1.0.

More: https://ekidio.hu/p/predesk.html

**[Download PREDESK](https://github.com/Ekidio/ekidio-lab-plugins/releases/download/predesk-v0.1.0/EKIDIO-SOUND-PREDESK-0.1.0.dmg)**

## More free plugins

The [EKIDIO SOUND Bundle](https://github.com/Ekidio/ekidio_sound_plugins) has 18 more plugins and an effect rack. To build your own plugin, try [PLUGTRIX FREE](https://github.com/Ekidio/plugtrix).

## License

Free to download and use. The source code is not included. See [LICENSE.md](LICENSE.md).
